Bot使用MVC的结构对项目分层。如果你不知道MVC的基本概念请百度 or Google。

在Bot里也存在类似的结构：

- Front Controller：Query，负责接收用户消息解析成指令，调用Handler
- Controller：Handler，调用Model层处理业务
- View：Postman，负责向用户发送消息
- Model：Service、Repo、Entity、……，负责处理业务

借用两张Spring MVC的图：

![img1](https://user-images.githubusercontent.com/17331698/182794745-ae7cece9-7f6a-4d54-94c2-83cc6bcd72ae.png)

![img2](https://user-images.githubusercontent.com/17331698/182793986-2831abd0-8688-4619-abbc-2b48afb2bcd9.png)

图一更符合Bot当前的结构，但是图一没有反映出来Model层到底是怎么处理业务的，可以参考图二