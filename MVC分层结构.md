Bot使用MVC的结构对项目分层。如果你不知道MVC的基本概念请百度 or Google。

在Bot里也存在类似的结构：

- Front Controller：Query，负责接收用户消息解析成指令，然后调用Handler
- Controller：Handler，负责调用Service处理指令，然后调用Postman发送消息
- View：Postman，负责向用户发送消息
- Model：Service、Repo、Entity、……，负责处理指令

借用两张Spring MVC的图：

![img1](https://user-images.githubusercontent.com/17331698/182794745-ae7cece9-7f6a-4d54-94c2-83cc6bcd72ae.png)

![img2](https://user-images.githubusercontent.com/17331698/182793986-2831abd0-8688-4619-abbc-2b48afb2bcd9.png)

图一更符合Bot当前的结构，但是图一没有反映出来Model层到底是怎么处理业务的，可以参考图二

# Query

负责接收用户消息解析成指令，然后调用Handler。Query的基类如下：

```python
class Query(ABC):
    @property
    @abstractmethod
    def matcher(self) -> Matcher:
        raise NotImplementedError()

    @abstractmethod
    async def on_match(self, bot: Bot, event: Event, state: T_State, matcher: Matcher):
        raise NotImplementedError()
```

通过装饰器register_query将Query注册到nonebot以及我们的依赖注入容器

```python
def register_query(context: Context):
    def decorator(cls: Type[Query]):
        if cls in context:
            q = context.require(cls)
        else:
            q = cls()
            context.register(cls, q)

        q.matcher.append_handler(q.on_match)
        logger.debug(f"registered query {cls}")
        return cls

    return decorator
```

# Handler

Handler负责调用Service，然后将结果构造成消息模型发送给Postman。Handler同时还需要处理譬如权限管理、冷却时间控制、超时控制、错误捕获等通用逻辑，因此设计了拦截器机制。

Handler基类的主要代码如下：

```python
PD = PostDestination[UID, GID]


@context.inject
class Handler(ABC):
    def __init__(self):
        self.interceptor = None

    @classmethod
    @abstractmethod
    def type(cls) -> str:
        raise NotImplementedError()

    @abstractmethod
    def enabled(self) -> bool:
        raise NotImplementedError()

    def add_interceptor(self, interceptor: Interceptor):
        if self.interceptor:
            self.interceptor = CombinedInterceptor(self.interceptor, interceptor)
        else:
            self.interceptor = interceptor

    def parse_args(self, args: Sequence[str], post_dest: PD) -> Union[dict, Awaitable[dict]]:
        """
        将位置参数转化为命名参数
        :param args: 位置参数sequence
        :param post_dest: PostDestination
        :return: 命名参数dict
        """
        return {}

    async def handle(self, *args,
                     post_dest: PD,
                     silently: bool = False,
                     disabled_interceptors: bool = False,
                     **kwargs):
        if not self.enabled():
            return

        try:
            parsed_kwargs = self.parse_args(args, post_dest)
            if isawaitable(parsed_kwargs):
                parsed_kwargs = await parsed_kwargs
        except Exception as e:
            raise BadRequestError("参数错误") from e

        kwargs = {**kwargs, **parsed_kwargs}

        if self.interceptor is not None and not disabled_interceptors:
            await self.interceptor.intercept(self.actual_handle,
                                             post_dest=post_dest,
                                             silently=silently,
                                             **kwargs)
        else:
            await self.actual_handle(post_dest=post_dest, silently=silently, **kwargs)

    @abstractmethod
    async def actual_handle(self, *, post_dest: PD,
                            silently: bool = False, **kwargs):
        """
        处理指令
        :param post_dest: PostDestination
        :param silently: 失败时不发送消息
        :param kwargs: 参数dict
        """
        raise NotImplementedError()

```

PostDestination为供Postman标识发送目的地的类，包括bot/user_id/group_id/quote_message_id等信息。由Query将nonebot Event的信息提取构造后传入。

handle为供Query调用的接口，接受位置参数。actual_handle为最终处理的逻辑，接受命名参数。parse_args则将位置参数转换为命名参数。为什么要有这一层处理？为了实现“重复上一次请求”的功能，我们设计了一个拦截器用于记录请求的参数。如果我们处理请求时需要从PostDestination提取参数使用，或是将参数进行一些转换的话，在parse_args里实现即可避免重复处理参数。

handle调用时，首先判断是否启用，然后转换参数。如果配置了拦截器，调用的就是拦截器，否则调用的是actual_handle。下面再来看看拦截器的设计：

## Interceptor

Interceptor基类如下：

```python
class Interceptor(ABC):
    @abstractmethod
    async def intercept(self, wrapped_func: Callable, *,
                        post_dest: PostDestination[UID, GID],
                        silently: bool,
                        **kwargs):
        raise NotImplementedError()
```

intercept就是一个高阶函数，第一个参数为被包装的函数（可能是下一级拦截器，也可能是actual_handle），参数签名应为(*, post_dest, silently, **kwargs)。

为了将拦截器组合成拦截链，我们还做了一个CombinedInterceptor，用于组合两个拦截器：

```python
class CombinedInterceptor(Interceptor):
    def __init__(self, x: Interceptor, y: Interceptor):
        self.x = x
        self.y = y

    async def intercept(self, wrapped_func: Callable, *,
                        post_dest: PostDestination[UID, GID],
                        silently: bool,
                        **kwargs):
        await self.x.intercept(
            partial(self.y.intercept, wrapped_func),
            post_dest=post_dest, silently=silently, **kwargs
        )
```

## 为什么要将Query和Handler分开

因为nonebot的Matcher只是单纯用于匹配用户消息并响应，也就是说在请求都是由用户消息触发这一前提之下，我们才能直接在Handler里用Matcher。但是我们的Bot还具有定时触发功能（具体见Scheduler），这时候请求就是由Bot自己触发的了。所以我们将请求处理和Matcher解耦，设计了一层Query用于将nonebot收到的用户消息传递给Handler。

而且，对于命令消息，不同的子命令使用不同的Handler处理，但是所有的命令消息都通过一个Matcher匹配。所以Matcher和Handler并不是一对一的关系。Matcher和Query才是一对一的关系。

事实上，我们有一个EntryHandler抽象类表示可以处理消息请求的Handler，EntryHandler和Query是一对一的。EntryHandler主要用于配置一些通用的拦截器（如黑名单拦截、异常捕获等）。