插件使用依赖注入的设计模式来管理组件，具体的实现在context.py文件中。由于设计上所有的组件都是单例，所以实现非常简单。

# 设计

## 数据结构

Context类作为依赖注入的容器，保存着所有的Bean（或者Bean的工厂方法，如果一个Bean是懒加载的话）。`_container`是一个字典，保存Bean的实例。`_lazy_container`是一个字典，保存Bean的工厂方法。

另外，`_parent`指定了容器父亲。这允许我们以树形结构组织我们的容器，根节点是插件的顶级容器，每个子模块内部可以创建自己的容器，并选择性地将Bean注册到自己的容器或顶级容器中。这样做的好处是可以保护子模块中的一些Bean，使其不允许在子模块以外访问。这样的设计也有助于我们将来实现容器生命周期的细化（例如每次指令创建一个容器，并将指令的信息保存到这个容器中，指令处理完毕后销毁这个容器）。

## 注册Bean

Context类提供多个以register开头的方法用于注册Bean。

- `register(key, bean)`：注册一个Bean
- `register_lazy(key, bean_initializer)`：注册一个Bean的工厂方法，当需要这个Bean时再构造（实现懒汉单例模式）
- `register_singleton(*args, **kwargs)`：装饰器工厂，用于装饰Bean的类/工厂方法，以注册懒加载的Bean
- `register_eager_singleton(*args, **kwargs)`：装饰器工厂，用于装饰Bean的类/工厂方法，不同的是会立刻构造这个Bean并注册

另外，`bind_to(key, src_key)`方法用于将key绑定到src_key，通常用于将抽象类绑定到具体实现类。

## 获取Bean

通过Context类的`require(key)`方法可以获取Bean。实现如下：

```python
    def require(self, key: Type[T]) -> T:
        if key in self._binding:
            return self.require(self._binding[key])
        elif key in self._container:
            return self._container[key]
        elif key in self._lazy_container:
            self.register(key, self._lazy_container[key]())
            del self._lazy_container[key]
            return self._container[key]
        elif self._parent is not None:
            return self._parent.require(key)
        else:
            raise KeyError(key)
```

实现十分简单，这里不再赘述。

由于目前没有多线程场景，故未加锁。

## 通过注解获取Bean

Context提供了`inject(cls)`装饰器，修改类的`__getattr__(name)`方法来实现在类中通过注解获取Bean。具体实现为遍历`cls.mro()`，对每一个基类判断是否存在对应注解。若在所有MRO中都未找到，则调用原本的`__get_attr__`。

```python
    def inject(self, cls: Type[T]):
        old_getattr = getattr(cls, "__getattr__", None)
        if getattr(old_getattr, "is_injector", False):  # to deal with class inheritance
            old_getattr = None

        def __getattr__(obj: T, name: str):
            for c in cls.mro():
                ann = inspect.get_annotations(c, eval_str=True)
                if name in ann and ann[name] in self:
                    return self[ann[name]]

            if old_getattr:
                return old_getattr(obj, name)
            else:
                for c in cls.mro()[1:]:
                    c_getattr = getattr(c, "__getattr__", None)
                    if c_getattr:
                        return c_getattr(obj, name)

        setattr(__getattr__, "is_injector", True)
        setattr(cls, "__getattr__", __getattr__)
        return cls
```

类中可以通过这样的形式定义依赖的Bean：

```python
@context.inject
@context.register_eager_singleton()
class Scheduler:
    apscheduler: AsyncIOScheduler
    repo: SubscriptionRepo
    pd_factory_mgr: PostDestinationFactoryManager

    # ...
```