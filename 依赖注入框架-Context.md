插件使用依赖注入的设计模式来管理组件，具体的实现在context.py文件中。由于设计上所有的组件都是单例，所以实现非常简单。

# 核心代码

## 数据结构

Context类作为依赖注入的容器，保存着所有的Bean（或者Bean的工厂方法，如果一个Bean是懒加载的话）。`_container`是一个字典，保存Bean的实例。`_lazy_container`是一个字典，保存Bean的工厂方法。

另外，`Context._parent`指定了容器父亲。这允许我们以树形结构组织我们的容器，根节点是插件的顶级容器，每个子模块内部可以创建自己的容器，并选择性地将Bean注册到自己的容器或顶级容器中。这样做的好处是可以保护子模块中的一些Bean，使其不允许在子模块以外访问。这样的设计也有助于我们将来实现容器生命周期的细化（例如每次指令创建一个容器，并将指令的信息保存到这个容器中，指令处理完毕后销毁这个容器）。

## 注册Bean

Context类提供多个以register开头的方法用于注册Bean。

- `register`：注册一个Bean
- `register_lazy`：注册一个Bean的工厂方法，当需要这个Bean时再构造（实现懒汉单例模式）
- `register_singleton`：装饰器工厂，用于装饰Bean的类/工厂方法，以注册懒加载的Bean
- `register_eager_singleton`：装饰器工厂，用于装饰Bean的类/工厂方法，不同的是会立刻构造这个Bean并注册

## 获取Bean

TO BE CONTINUE