Bot使用MVC的结构对项目分层。如果你不知道MVC的基本概念请百度 or Google。

Bot里与MVC结构的对应：

- Query（Front Controller），负责接收用户消息解析成指令，然后调用Handler
- Handler（Controller），负责调用Service处理指令，然后调用Postman发送消息
- Postman（View），负责向用户发送消息
- Service、Repo、Entity、……（Model），负责处理指令

Bot的模块组成及数据流如下图所示：

![dataflow](https://user-images.githubusercontent.com/17331698/182997181-152ab09a-9380-44ad-b6de-1837d25d72fd.svg)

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

Handler基类的主要代码如下：[nonebot_plugin_pixivbot/handler/handler.py](https://github.com/ssttkkl/nonebot-plugin-pixivbot/blob/main/src/nonebot_plugin_pixivbot/handler/handler.py)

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

目前实现的拦截器如下：

- DefaultErrorInterceptor：捕获异常并发送
- LoadingInterceptor：处理超过3s则发送一条“努力加载中”的消息
- SuperuserInterceptor：权限管理：超级用户
- GroupAdminInterceptor：权限管理：群管理
- BlacklistInterceptor：权限管理：黑名单
- CooldownInterceptor：权限管理：冷却时间
- RecordReqInterceptor：记录用户请求
- TimeoutInterceptor：超时取消

## 为什么要将Query和Handler分开

因为nonebot的Matcher只是单纯用于匹配用户消息并响应，也就是说在请求都是由用户消息触发这一前提之下，我们才能直接在Handler里用Matcher。但是我们的Bot还具有定时触发功能（具体见Scheduler），这时候请求就是由Bot自己触发的了。所以我们将请求处理和Matcher解耦，设计了一层Query用于将nonebot收到的用户消息传递给Handler。

而且，对于命令消息，不同的子命令使用不同的Handler处理，但是所有的命令消息都通过一个Matcher匹配。所以Matcher和Handler并不是一对一的关系。Matcher和Query才是一对一的关系。

事实上，我们有一个EntryHandler抽象类表示可以处理消息请求的Handler，EntryHandler和Query是一对一的。EntryHandler主要用于配置一些通用的拦截器（包括DefaultErrorInterceptor与BlacklistInterceptor）。

## 处理通常消息（Pixiv请求消息）

通常消息的Handler需要继承CommonHandler，同时CommandHandler继承自EntryHandler。

CommonHandler主要提供了一个Hook的PostmanManager，用于记录上一次向用户发送的插画，以实现【请求上一张插画的相关插画】功能。此外还设置了CooldownInterceptor、TimeoutInterceptor、LoadingInterceptor拦截器。

## 处理命令消息`/pixivbot`

CommandHandler直接处理`/pixivbot`开头的命令消息，并根据子命令路由到对应的SubCommandHandler。子命令的具体Handler需要继承SubCommandHandler并通过`CommandHandler.sub_command(type)`装饰器注册。

例如，清除缓存命令`invalidate_cache`的Handler实现如下：

```python
@context.inject
@context.require(CommandHandler).sub_command("invalidate_cache")
class InvalidateCacheHandler(SubCommandHandler):
    repo: PixivRepo

    def __init__(self):
        super().__init__()
        self.add_interceptor(context.require(SuperuserInterceptor))

    @classmethod
    def type(cls) -> str:
        return "invalidate_cache"

    def enabled(self) -> bool:
        return True

    def parse_args(self, args: Sequence[str], post_dest: PostDestination[UID, GID]) -> dict:
        return {}

    async def actual_handle(self, *, post_dest: PostDestination[UID, GID],
                            silently: bool = False):
        await self.repo.invalidate_cache()
        await self.post_plain_text(message="ok", post_dest=post_dest)
```

# Service

Service就是处理请求的收口。具体Service的功能及实现参考其他wiki。

# Postman

Postman负责发送消息。这是一个具有协议差异化的组件，不同协议版本都要有自己的组件。Postman的基类如下：

```python
class Postman(ProtocolDep, ABC, Generic[UID, GID]):
    @abstractmethod
    async def send_plain_text(self, message: str,
                              *, post_dest: PD):
        raise NotImplementedError()

    @abstractmethod
    async def send_illust(self, model: IllustMessageModel,
                          *, post_dest: PD):
        raise NotImplementedError()

    @abstractmethod
    async def send_illusts(self, model: IllustMessagesModel,
                           *, post_dest: PD):
        raise NotImplementedError()
```

## PostDestination

上文提到过，PostDestination为供Postman标识发送目的地的类。PostDestination也是一个具有协议差异化的类，不同协议版本还需要提供一个工厂PostDestinationFactory，通过PostIdentifier或Event构造PostDestination。

PostIdentifier是用于表示发送目的地的实体类，不同的是PostIdentifier是通用的，只包含adapter/user_id/group_id三个数据项，用于数据库和Scheduler使用。而PostDestination还可以包含一些额外信息，例如回复的消息ID等。

PostDestination及PostDestinationFactory的基类如下：

```python
class PostDestination(ABC, Generic[UID, GID]):

    @property
    @abstractmethod
    def identifier(self) -> PostIdentifier:
        raise NotImplementedError()

    @property
    def adapter(self) -> str:
        return self.identifier.adapter

    @property
    def user_id(self) -> Optional[UID]:
        return self.identifier.user_id

    @property
    def group_id(self) -> Optional[GID]:
        return self.identifier.group_id

    def __str__(self) -> str:
        return str(self.identifier)

    @abstractmethod
    def normalized(self) -> "PostDestination[UID, GID]":
        """
        返回一个不含任何附加信息（如引用消息）的PostDestination
        :return:
        """
        raise NotImplementedError()


class PostDestinationFactory(ProtocolDep, ABC, Generic[UID, GID]):
    @abstractmethod
    def build(self, bot: Bot, user_id: Optional[UID], group_id: Optional[GID]) -> PostDestination:
        raise NotImplementedError()

    @abstractmethod
    def from_event(self, bot: Bot, event: Event) -> PostDestination:
        raise NotImplementedError()

```

PostIdentifier结构如下：

```python
@dataclass(frozen=True)
class PostIdentifier(Generic[UID, GID]):
    adapter: str
    user_id: Optional[UID]
    group_id: Optional[GID]
```

## 消息模型

因为nonebot并未对通用消息建模，所以我们不能在Handler构造消息。Handler向Postman传递的是消息模型，由Postman从消息模型构造消息发送给用户。

消息模型有两个：IllustMessageModel和IllustMessagesModel，前者表示一条插画消息，后者表示多条插画消息。

```python
class IllustMessageModel(BaseModel):
    id: int = 0
    title: str = ""
    author: str = ""
    create_time: str = ""
    link: str = ""
    image: bytes = bytes(0)

    header: Optional[str] = None
    number: Optional[int] = None

    block_action: Optional[BlockAction] = None
    block_message: str = ""

class IllustMessagesModel(BaseModel):
    header: Optional[str] = None
    messages: Sequence[IllustMessageModel]

```