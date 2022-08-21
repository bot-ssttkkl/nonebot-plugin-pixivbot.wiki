[nonebot_plugin_pixivbot/utils/expires_lru_dict.py](https://github.com/ssttkkl/nonebot-plugin-pixivbot/blob/main/src/nonebot_plugin_pixivbot/utils/expires_lru_dict.py)

带过期时间的LRU字典是怎么回事呢？LRU字典大家都很熟悉，可是带过期时间的LRU字典是怎么回事呢？下面就让小编带大家一起了解吧。带过期时间的LRU字典，其实就是可以设置元素在一个时间之后过期的字典，大家可能会很惊讶元素怎么会过期呢？但事实就是这样，小编也感到非常惊讶。（）

# 设计

一个ExpiresLruDict数据结构由一个data（OrderedDict）实现LRU、一个expires_heap（Heap）维护元素过期时间的升序排序。OrderedDict内部实现是哈希表+链表，这里不再赘述。

数据节点定义如下：

```python
@dataclass(frozen=True)
@total_ordering
class ExpiresNode(Generic[_KT, _VT]):
    key: _KT
    value: _VT
    expires_time: datetime

    def __le__(self, other: "ExpiresNode"):
        return self.expires_time < other.expires_time
```

当我们对数据结构进行任何操作时，都先进行一个称为collate的操作：将expires_heap中已过期的节点弹出。如果此节点与data[key]对应节点相等则从data删除（下面会解释为什么会存在不相等的情况）。collate完毕后，如果是插入操作且空间不足（字典大小达到maxsize），则弹出data中最早未被访问的节点。注意此时我们不会从expires_heap中弹出该节点，因为堆只支持弹出顶部节点。

插入操作中，我们构造节点并同时插入data与expires_heap中。删除操作中，我们只从data中删除，并不会从expires_heap中弹出该key。

容易看出，假如我们先将某个key插入，再删除，再插入同一个key，此时expires_heap就存在同一个key的两个节点，一个是有效的，另一个是无效的。因此collate操作需要判断expires_heap与node的节点是否相等。

由于执行删除操作以后节点仍存在expires_heap中，假如删除操作在短时间内执行得很频繁，就会出现expires_heap膨胀的问题。因此需要在expires_heap大小达到一定门限值（当前设定为两倍maxsize）时重新构建。这个操作称为collate_expires_heap，在插入操作后执行。