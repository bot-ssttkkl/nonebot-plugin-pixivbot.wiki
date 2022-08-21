为了避免多次网络请求，我们在加载数据过后，会保存到本地的MongoDB中。因此，每次加载数据的流程是这样的：

```
             [（若缓存不存在）加载网络数据] -> [写缓存] -> [返回网络数据]
          /
 [读缓存] 
          \
             [（若缓存存在）返回缓存数据]
```

试想当一个请求正在加载网络数据时，又收到另一个相同的请求。如果我们不做任何控制，这个请求又会经过`[读缓存]->[加载网络数据]->[写缓存]->[返回网络数据]`的流程。显然，我们希望上一个请求加载网络数据完毕后，直接使用那个请求的网络数据。因此，我们需要人为干预加载数据流程。

# 数据源设计

我们的数据源接口定义在`AbstractPixivRepo`抽象类中：[nonebot_plugin_pixivbot/data/pixiv_repo/abstract_repo.py](https://github.com/ssttkkl/nonebot-plugin-pixivbot/blob/main/src/nonebot_plugin_pixivbot/data/pixiv_repo/abstract_repo.py)。这个接口的实现类有`LocalPixivRepo`和`RemotePixivRepo`，分别代表本地和网络数据源。

`LocalPixivRepo`包装了对MongoDB的读写。我们让其在无缓存数据时抛出`NoSuchItemError`，在缓存数据过期时抛出`CacheExpiredError`。

`RemotePixivRepo`包装了对pixivpy_async的调用。

所有接口都通过AsyncGenerator返回数据。并且除了数据外，还应该生成`PixivRepoMetadata`用于表示数据的信息。定义如下：

```python
class PixivRepoMetadata(BaseModel):
    update_time: datetime = datetime.now(timezone.utc)
    pages: Optional[int]
    next_qs: Optional[dict]
```

- `update_time`：数据保存时间。对于本地数据源为数据保存到数据库的时间，对于远程数据源为当前时间。
- `pages`：当前已经生成了多少页数据。对于只生成一个数据的方法（`illust_detail`、`user_detail`、`image`），这个参数为空。
- `next_qs`: 下一页的查询参数。对于只生成一个数据的方法（`illust_detail`、`user_detail`、`image`），这个参数为空。

并且我们规定，生成器生成的第一个元素必须是`PixivRepoMetadata`，随后每个`PixivRepoMetadata`生成时机必须是在一个整页读取完后。（意思是下游接收到`PixivRepoMetadata`代表着一页或多页读取完毕，但是一页读取完毕后不是必须生成一个`PixivRepoMetadata`。事实上远程数据源会在一页读取完毕后生成一个`PixivRepoMetadata`，本地数据源会在所有数据读取完毕后生成一个`PixivRepoMetadata`。）

## 调停者设计

我们应用调停者模式，定义三个方法用于混合本地和网络数据源。也就是我们上文提到的`[读缓存]->[加载网络数据]->[写缓存]->[返回网络数据]`的流程。[nonebot_plugin_pixivbot/data/pixiv_repo/mediator.py](https://github.com/ssttkkl/nonebot-plugin-pixivbot/blob/main/src/nonebot_plugin_pixivbot/data/pixiv_repo/mediator.py)

### `mediate_single`

`mediate_single`用于混合只生成一个有效数据（非`PixivRepoMetadata`的数据）的接口。其设计也非常简单，先尝试从本地数据源获取数据，若数据不存在或过期（抛出`NoSuchItemError`或`CacheExpiredError`异常）则从远程数据源获取数据并写入本地。

### `mediate_many`

`mediate_many`用于混合生成多个有效数据的接口。流程为先从本地获取数据，本地数据读取完后从`PixivRepoMetadata`取`next_qs`继续从远程获取数据并写入本地。直到获取的有效数据项达到max_item或获取的页数达到max_page停止。若数据不存在或过期（抛出`NoSuchItemError`或`CacheExpiredError`异常）则直接从远程数据源获取数据并写入本地。

### `mediate_append`

`mixin_append_agen`用于混合生成多个有效数据，且可以在头部增量缓存的接口（user_bookmarks、user_illusts）。在头部增量缓存的意思是当缓存过期后，从远程获取数据并写入本地的过程中，一旦远程数据与本地数据相交就停止，并复用本地的剩余缓存数据。

本地数据存在且未过期、或者本地数据不存在时，其流程与`mediate_many`相同。差异点为本地数据过期时，先从远程获取数据并写入本地，一旦远程数据与本地数据相交就停止。然后读取更新后的本地数据，本地数据读取完后取`next_qs`继续从远程获取数据并写入本地。直到获取的有效数据项达到max_item或获取的页数达到max_page停止。

## 缓存管理器设计

正如文章开头所述，缓存管理器的意义在于干预多个请求对同一个数据的加载。设计分为两部分：`SharedAsyncGeneratorContextManager`与`SharedAsyncGeneratorManager`

### `SharedAsyncGeneratorContextManager`

`SharedAsyncGeneratorContextManager`用于缓存AsyncGenerator生产过的数据，从而让多个消费者共享一个原始生成器。（不要将这里的缓存和先前提到的MongoDB缓存混淆）

具体实现为在消费者进入上下文时提供一个生成器用于访问数据。访问迭代器时首先迭代缓存，当缓存迭代完毕、新数据未生产时从原始生成器获取新数据，并加入缓存。我们还需要加锁避免重复调用`__anext__`。

与此同时，我们还记录了消费者的个数，用于在所有消费者都退出后停止原始生成器并回收这个上下文管理器。（并不会立刻回收，而是实施LRU的缓存管理策略）

[nonebot_plugin_pixivbot/utils/shared_agen.py](https://github.com/ssttkkl/nonebot-plugin-pixivbot/blob/main/src/nonebot_plugin_pixivbot/utils/shared_agen.py)

### `SharedAsyncGeneratorManager`

`SharedAsyncGeneratorManager`是一个抽象类，负责管理`SharedAsyncGeneratorContextManager`上下文管理器以及创建原始生成器。对于相同的标识符，应该获取到相同的上下文管理器。回收上下文管理器的时机也由`SharedAsyncGeneratorManager`控制。

上下文管理器在消费者数量变化时通知`SharedAsyncGeneratorManager`。当消费者数量为0时，若该标识符设置了过期时间，则放入`self._paused_ctx_mgr`中（`self._paused_ctx_mgr`为支持设置过期时间的LRU字典，参考：[ExpiresLruDict 带过期时间的LRU字典](https://github.com/ssttkkl/nonebot-plugin-pixivbot/wiki/ExpiresLruDict-%E5%B8%A6%E8%BF%87%E6%9C%9F%E6%97%B6%E9%97%B4%E7%9A%84LRU%E5%AD%97%E5%85%B8)）。当下一次又有对该标识符的访问时，直接从`self._paused_ctx_mgr`中获取该上下文管理器并返回。若未设置过期时间则直接回收。

[nonebot_plugin_pixivbot/utils/shared_agen.py](https://github.com/ssttkkl/nonebot-plugin-pixivbot/blob/main/src/nonebot_plugin_pixivbot/utils/shared_agen.py)

## 混合数据源设计

将上述的所有东西组合起来就是我们的混合数据源`PixivRepo`。

[nonebot_plugin_pixivbot/data/pixiv_repo/repo.py](https://github.com/ssttkkl/nonebot-plugin-pixivbot/blob/main/src/nonebot_plugin_pixivbot/data/pixiv_repo/repo.py)