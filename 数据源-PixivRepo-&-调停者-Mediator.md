**注意：本文提到的调停者与设计模式中的调停者模式没有任何关联，纯粹是因为这个名字够中二所以这么叫（）**

为了避免多次网络请求，我们在加载数据过后，会保存到本地的MongoDB中。因此，每次加载数据的流程是这样的：

```
             [（若缓存不存在）加载网络数据] -> [写缓存] -> [返回网络数据]
          /
 [读缓存] 
          \
             [（若缓存存在）返回缓存数据]
```

试想当一个请求正在加载网络数据时，又收到另一个相同的请求。如果我们不做任何控制，这个请求又会经过`[读缓存]->[加载网络数据]->[写缓存]->[返回网络数据]`的流程。显然，我们希望上一个请求加载网络数据完毕后，直接使用那个请求的网络数据。因此，我们需要人为干预加载数据流程。

**当前设计存在必须让下游把数据全部拉完才触发更新的问题，将来可能会将整个设计推倒。**

解决方案：

1. create_task后台读入所有数据（丧失了AsyncGenerator的优势）
2. 放弃AsyncGenerator，直接返回List
3. 实现断点缓存

主要考虑下游到底需要什么。现在是读入所有数据后再做随机抽选，将来改进算法期望能实现读一个数据就判断是否要接受。

# 设计

## 本地和网络数据源

我们的数据源接口定义如下：

```python
class AbstractPixivRepo(ABC):
    @abstractmethod
    async def illust_detail(self, illust_id: int) -> Illust:
        raise NotImplementedError()

    @abstractmethod
    async def user_detail(self, user_id: int) -> User:
        raise NotImplementedError()

    @abstractmethod
    async def search_illust(self, word: str) -> AsyncGenerator[LazyIllust, None]:
        raise NotImplementedError()

    @abstractmethod
    async def search_user(self, word: str) -> AsyncGenerator[User, None]:
        raise NotImplementedError()

    @abstractmethod
    async def user_illusts(self, user_id: int) -> AsyncGenerator[LazyIllust, None]:
        raise NotImplementedError()

    @abstractmethod
    async def user_bookmarks(self, user_id: int = 0) -> AsyncGenerator[LazyIllust, None]:
        raise NotImplementedError()

    @abstractmethod
    async def recommended_illusts(self) -> AsyncGenerator[LazyIllust, None]:
        raise NotImplementedError()

    @abstractmethod
    async def related_illusts(self, illust_id: int) -> AsyncGenerator[LazyIllust, None]:
        raise NotImplementedError()

    @abstractmethod
    async def illust_ranking(self, mode: RankingMode, range: Tuple[int, int]) -> List[LazyIllust]:
        raise NotImplementedError()

    @abstractmethod
    async def image(self, illust: Illust) -> bytes:
        raise NotImplementedError()
```

所有获取插画列表的接口返回的是一个AsyncGenerator，其他接口则直接返回数据。illust_ranking是一个例外。

这个接口的实现类有`LocalPixivRepo`和`RemotePixivRepo`，分别代表本地和网络数据源。其中我们让LocalPixivRepo在无缓存数据时抛出`NoSuchItemError`。

## 混合数据源

我们定义三个AsyncGenerator的工厂方法，用于混合本地和网络数据源。也就是我们上文提到的`[读缓存]->[加载网络数据]->[写缓存]->[返回网络数据]`的流程。

（其实这里才是设计模式里调停者模式的应用）

其中：
- `mixin`用于混合直接返回数据的接口。注意我们返回的仍是一个AsyncGenerator，这是为了方便下文提到的调停者使用；
- `mixin_agen`用于混合返回AsyncGenerator的接口；
- `mixin_append_agen`用于混合返回AsyncGenerator，且可以增量缓存的接口（user_bookmarks、user_illusts）；

```python
async def mixin(cache_loader: Callable[[], Union[T, Awaitable[T]]],
                remote_fetcher: Callable[[], Union[T, Awaitable[T]]],
                hook_on_cache: Optional[Callable[[T], T]] = None,
                hook_on_fetch: Optional[Callable[[T], T]] = None) \
        -> AsyncGenerator[T, None]:
    try:
        cache = cache_loader()
        if isawaitable(cache):
            cache = await cache
        if cache is None:
            raise NoSuchItemError()

        if hook_on_cache:
            cache = hook_on_cache(cache)
        yield cache
    except NoSuchItemError:
        result = remote_fetcher()
        if isawaitable(result):
            result = await result

        if hook_on_fetch:
            result = hook_on_fetch(result)
        yield result


async def mixin_agen(cache_loader: Callable[[], AsyncGenerator[T, None]],
                     remote_fetcher: Callable[[], AsyncGenerator[T, None]]) \
        -> AsyncGenerator[T, None]:
    try:
        async for x in cache_loader():
            yield x
    except NoSuchItemError:
        async for x in remote_fetcher():
            yield x


async def mixin_append_agen(cache_expired_checker: Callable[[], Awaitable[bool]],
                            cache_loader: Callable[[], AsyncGenerator[T, None]],
                            remote_fetcher: Callable[[], AsyncGenerator[T, None]],
                            cache_checker: Callable[[List[T]], Awaitable[bool]],
                            cache_appender: Callable[[List[T]], Coroutine[None, None, NoReturn]]) \
        -> AsyncGenerator[T, None]:
    if await cache_expired_checker():
        # if cache expired, pick new bookmarks from remote
        buffer = []
        async for illust in remote_fetcher():
            buffer.append(illust)
            if len(buffer) >= 20:
                exists = await cache_checker(buffer)
                await cache_appender(buffer)

                if exists:
                    break

                buffer = []
        else:
            if len(buffer) > 0:
                await cache_appender(buffer)

    async for x in cache_loader():
        yield x
```

## 调停者

首先我们设计一个类SharedAsyncGeneratorContextManager，用于缓存AsyncGenerator生产过的数据，从而让多个消费者共享一个AsyncGenerator。（不要将这里的缓存和先前提到的MongoDB缓存混淆）

具体实现为在`__enter__`时提供一个AsyncIterator。迭代时首先迭代缓存，当缓存迭代完毕、新数据未生产时调用生成器的__anext__，并将新生产的数据加入缓存。我们还需要加锁避免重复调用`__anext__`。当数据生产结束后，通过on_stop回调来完成写入MongoDB的操作。

与此同时，我们还记录了消费者的个数，用于在所有消费者都退出后停止AsyncGenerator并回收这个ContextManager。（并不会立刻停止，而是实施譬如TTL的缓存管理策略）

```python
class SharedAsyncGeneratorContextManager(AbstractContextManager, Generic[T_ITEM]):
    def __init__(self, origin: AsyncGenerator[T_ITEM, None],
                 on_stop: Callable[[List[T_ITEM]],
                                   Union[None, Awaitable[None]]],
                 on_consumers_changed: Callable[["SharedAsyncGeneratorContextManager", int], None]):
        super().__init__()
        self._origin = origin
        self._stopped = False  # whether origin has raised a StopIteration
        self._got_items = []  # items got from origin, used to replay
        self._got = 0  # count of items got from origin
        self._mutex = Lock()  # for coroutine safety
        self._consumers = 0  # count of consumer
        self._on_stop = on_stop  # callback on origin stops iteration
        self._on_consumers_changed = on_consumers_changed  # callback on a consumer enters or exits

    @property
    def consumers(self) -> int:
        return self._consumers

    async def _generator_factory(self) -> AsyncGenerator[T_ITEM, None]:
        cur = 0
        while True:
            if cur < self._got:
                yield self._got_items[cur]
                cur += 1
            else:
                if self._stopped:
                    break

                async with self._mutex:
                    try:
                        if cur == self._got:
                            new_data = await self._origin.__anext__()
                            self._got_items.append(new_data)
                            self._got += 1
                        yield self._got_items[cur]
                        cur += 1
                    except StopAsyncIteration:
                        self._stopped = True
                        x = self._on_stop(self._got_items)
                        if isawaitable(x):
                            await x

    def __enter__(self) -> AsyncGenerator[T_ITEM, None]:
        self._consumers += 1
        self._on_consumers_changed(self, self._consumers)
        return self._generator_factory()

    def __exit__(self, exc_type: Optional[Type[BaseException]],
                 exc_value: Optional[BaseException],
                 traceback: Optional[TracebackType]) -> None:
        self._consumers -= 1
        self._on_consumers_changed(self, self._consumers)

    def close(self):
        self._origin.athrow(GeneratorExit)
```

我们的调停者就负责创建AsyncGenerator、管理SharedAsyncGeneratorContextManager、数据生产结束写入MongoDB。相同的identifier应该获取到相同的SharedAsyncGeneratorContextManager。回收SharedAsyncGeneratorContextManager的时机也由Mediator控制（尚未实现）。

AbstractMediator，只包含SharedAsyncGeneratorContextManager管理的逻辑：

```python
class AbstractMediator(ABC, Generic[T_ID]):
    def __init__(self):
        self._ctx_mgr = {}
        self._stopped_ctx_mgr = {}  # TODO: Cache Control, with exact expires time

    @abstractmethod
    def agen_factory(self, identifier: T_ID, *args, **kwargs) -> AsyncGenerator[T_ITEM, None]:
        raise NotImplementedError()

    @abstractmethod
    def on_agen_stop(self, identifier: T_ID, items: List[T_ITEM]) -> Union[None, Awaitable[None]]:
        raise NotImplementedError()

    def on_consumers_changed(self, identifier: T_ID,
                             ctx_mgr: SharedAsyncGeneratorContextManager[T_ITEM],
                             consumers: int):
        if identifier in self._stopped_ctx_mgr and consumers > 0:
            logger.debug(f"[mediator] {identifier} re-started")
            del self._stopped_ctx_mgr[identifier]
            self._ctx_mgr[identifier] = ctx_mgr
        elif identifier in self._ctx_mgr and consumers == 0:
            logger.debug(f"[mediator] {identifier} stopped")
            del self._ctx_mgr[identifier]
            self._stopped_ctx_mgr[identifier] = ctx_mgr

    def get(self, identifier: Any, *args, **kwargs) -> SharedAsyncGeneratorContextManager[T_ITEM]:
        if identifier in self._stopped_ctx_mgr:
            return self._stopped_ctx_mgr[identifier]
        elif identifier in self._ctx_mgr:
            return self._ctx_mgr[identifier]
        else:
            self._ctx_mgr[identifier] = SharedAsyncGeneratorContextManager(
                origin=self.agen_factory(identifier, *args, **kwargs),
                on_stop=lambda items: self.on_agen_stop(identifier, items),
                on_consumers_changed=lambda ctx_mgr, consumers: self.on_consumers_changed(
                    identifier, ctx_mgr, consumers)
            )
            return self._ctx_mgr[identifier]
```

Mediator的具体实现，以及应用Mediator实现的PixivRepo。只要把上文所述的所有东西结合在一起：

```python
@context.inject
@context.register_singleton()
class PixivMediator(AbstractMediator[T_ID]):
    conf: Config
    local: LocalPixivRepo
    remote: RemotePixivRepo

    def illust_detail_factory(self, illust_id: int) -> AsyncGenerator[Illust, None]:
        return mixin(
            cache_loader=partial(self.local.illust_detail, illust_id=illust_id),
            remote_fetcher=partial(self.remote.illust_detail, illust_id=illust_id)
        )

    def user_detail_factory(self, user_id: int) -> AsyncGenerator[User, None]:
        return mixin(
            cache_loader=partial(self.local.user_detail, user_id=user_id),
            remote_fetcher=partial(self.remote.user_detail, user_id=user_id)
        )

    def search_illust_factory(self, word: str) -> AsyncGenerator[LazyIllust, None]:
        return mixin_agen(
            cache_loader=partial(self.local.search_illust, word=word),
            remote_fetcher=partial(self.remote.search_illust, word=word),
        )

    def search_user_factory(self, word: str) -> AsyncGenerator[User, None]:
        return mixin_agen(
            cache_loader=partial(self.local.search_user, word=word),
            remote_fetcher=partial(self.remote.search_user, word=word),
        )

    async def user_illusts_cache_expired_checker(self, user_id: int):
        update_time = await self.local.user_illusts_update_time(user_id)
        if update_time:
            return datetime.now() - update_time >= timedelta(seconds=self.conf.pixiv_user_illusts_cache_expires_in)
        else:
            return True

    def user_illusts_factory(self, user_id: int) -> AsyncGenerator[LazyIllust, None]:
        return mixin_append_agen(
            cache_expired_checker=partial(self.user_illusts_cache_expired_checker, user_id),
            cache_loader=partial(self.local.user_illusts, user_id=user_id),
            remote_fetcher=partial(self.remote.user_illusts, user_id=user_id),
            cache_checker=lambda content: self.local.user_illusts_exists(user_id, [x.id for x in content]),
            cache_appender=lambda content: self.local.update_user_illusts(user_id, content, True),
        )

    async def user_bookmarks_cache_expired_checker(self, user_id: int):
        update_time = await self.local.user_bookmarks_update_time(user_id)
        if update_time:
            return datetime.now() - update_time >= timedelta(seconds=self.conf.pixiv_user_bookmarks_cache_expires_in)
        else:
            return True

    def user_bookmarks_factory(self, user_id: int) -> AsyncGenerator[LazyIllust, None]:
        return mixin_append_agen(
            cache_expired_checker=partial(self.user_bookmarks_cache_expired_checker, user_id),
            cache_loader=partial(self.local.user_bookmarks, user_id=user_id),
            remote_fetcher=partial(self.remote.user_bookmarks, user_id=user_id),
            cache_checker=lambda content: self.local.user_bookmarks_exists(user_id, [x.id for x in content]),
            cache_appender=lambda content: self.local.update_user_bookmarks(user_id, content, True),
        )

    def recommended_illusts_factory(self) -> AsyncGenerator[LazyIllust, None]:
        return mixin_agen(
            cache_loader=self.local.recommended_illusts,
            remote_fetcher=self.remote.recommended_illusts
        )

    def related_illusts_factory(self, illust_id: int) -> AsyncGenerator[LazyIllust, None]:
        return mixin_agen(
            cache_loader=partial(self.local.related_illusts, illust_id=illust_id),
            remote_fetcher=partial(self.remote.related_illusts, illust_id=illust_id),
        )

    def illust_ranking_factory(self, mode: RankingMode) -> AsyncGenerator[List[LazyIllust], None]:
        range = 1, self.conf.pixiv_ranking_fetch_item
        return mixin(
            cache_loader=partial(self.local.illust_ranking, mode=mode, range=range),
            remote_fetcher=partial(self.remote.illust_ranking, mode=mode, range=range)
        )

    def image_factory(self, illust: Illust) -> AsyncGenerator[LazyIllust, None]:
        return mixin(
            cache_loader=partial(self.local.image, illust=illust),
            remote_fetcher=partial(self.remote.image, illust=illust),
        )

    def agen_factory(self, identifier: T_ID, *args, **kwargs) -> AsyncGenerator[T, None]:
        if identifier[0] == ILLUST_DETAIL:
            return self.illust_detail_factory(identifier[1])
        elif identifier[0] == USER_DETAIL:
            return self.user_detail_factory(identifier[1])
        elif identifier[0] == SEARCH_ILLUST:
            return self.search_illust_factory(identifier[1])
        elif identifier[0] == SEARCH_USER:
            return self.search_user_factory(identifier[1])
        elif identifier[0] == USER_ILLUSTS:
            return self.user_illusts_factory(identifier[1])
        elif identifier[0] == USER_BOOKMARKS:
            return self.user_bookmarks_factory(identifier[1])
        elif identifier[0] == RECOMMENDED_ILLUSTS:
            return self.recommended_illusts_factory()
        elif identifier[0] == RELATED_ILLUSTS:
            return self.related_illusts_factory(identifier[1])
        elif identifier[0] == ILLUST_RANKING:
            return self.illust_ranking_factory(identifier[1])
        elif identifier[0] == IMAGE:
            return self.image_factory(kwargs.get("illust", None) or args[0])
        else:
            raise ValueError("invalid identifier: " + str(identifier))

    async def on_agen_stop(self, identifier: T_ID, items: List[T]):
        if identifier[0] == ILLUST_DETAIL:
            return await self.local.update_illust_detail(items[0])
        elif identifier[0] == USER_DETAIL:
            return await self.local.update_user_detail(items[0])
        elif identifier[0] == SEARCH_ILLUST:
            return await self.local.update_search_illust(identifier[1], items)
        elif identifier[0] == SEARCH_USER:
            return await self.local.update_search_user(identifier[1], items)
        elif identifier[0] == USER_ILLUSTS:
            return await self.local.update_user_illusts(identifier[1], items)
        elif identifier[0] == USER_BOOKMARKS:
            return await self.local.update_user_bookmarks(identifier[1], items)
        elif identifier[0] == RECOMMENDED_ILLUSTS:
            return await self.local.update_recommended_illusts(items)
        elif identifier[0] == RELATED_ILLUSTS:
            return await self.local.update_related_illusts(identifier[1], items)
        elif identifier[0] == ILLUST_RANKING:
            return await self.local.update_illust_ranking(identifier[1], items[0])
        elif identifier[0] == IMAGE:
            return await self.local.update_image(identifier[1], items[0])
        else:
            raise ValueError("invalid identifier: " + str(identifier))

```

```python
@context.inject
@context.root.register_singleton()
class PixivRepo(AbstractPixivRepo):
    _mediator: PixivMediator
    _local: LocalPixivRepo

    async def invalidate_cache(self):
        await self._local.invalidate_cache()

    async def illust_detail(self, illust_id: int) -> Illust:
        logger.info(f"[repo] illust_detail {illust_id}")
        with self._mediator.get((ILLUST_DETAIL, illust_id)) as gen:
            async for x in gen:
                return x

    async def user_detail(self, user_id: int) -> User:
        logger.info(f"[repo] user_detail {user_id}")
        with self._mediator.get((USER_DETAIL, user_id)) as gen:
            async for x in gen:
                return x

    async def search_illust(self, word: str) -> AsyncGenerator[LazyIllust, None]:
        logger.info(f"[repo] search_illust {word}")
        with self._mediator.get((SEARCH_ILLUST, word)) as gen:
            async for x in gen:
                yield x

    async def search_user(self, word: str) -> AsyncGenerator[User, None]:
        logger.info(f"[repo] search_user {word}")
        with self._mediator.get((SEARCH_USER, word)) as gen:
            async for x in gen:
                yield x

    async def user_illusts(self, user_id: int = 0) -> AsyncGenerator[LazyIllust, None]:
        logger.info(f"[repo] user_illusts {user_id}")
        with self._mediator.get((USER_ILLUSTS, user_id)) as gen:
            async for x in gen:
                yield x

    async def user_bookmarks(self, user_id: int = 0) -> AsyncGenerator[LazyIllust, None]:
        logger.info(f"[repo] user_bookmarks {user_id}")
        with self._mediator.get((USER_BOOKMARKS, user_id)) as gen:
            async for x in gen:
                yield x

    async def recommended_illusts(self) -> AsyncGenerator[LazyIllust, None]:
        logger.info(f"[repo] recommended_illusts")
        with self._mediator.get((RECOMMENDED_ILLUSTS,)) as gen:
            async for x in gen:
                yield x

    async def related_illusts(self, illust_id: int) -> AsyncGenerator[LazyIllust, None]:
        logger.info(f"[repo] related_illusts {illust_id}")
        with self._mediator.get((RELATED_ILLUSTS, illust_id)) as gen:
            async for x in gen:
                yield x

    async def illust_ranking(self, mode: RankingMode, range: Tuple[int, int]) -> List[LazyIllust]:
        logger.info(f"[repo] illust_ranking {mode} {range[0]}~{range[1]}")
        with self._mediator.get((ILLUST_RANKING, mode)) as gen:
            async for items in gen:
                return items[range[0] - 1:range[1]]

    async def image(self, illust: Illust) -> bytes:
        logger.info(f"[repo] image {illust.id}")
        with self._mediator.get((IMAGE, illust.id), illust) as gen:
            async for x in gen:
                return x

```
