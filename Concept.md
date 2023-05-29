# 基本概念

Spring Integration（简称SI） 和 Apache Camel 都是基于企业集成模式（EIP）思想实现消息处理框架，在使用框架前首先需要了解里面的编程模型。

SI消息处理框架由三个基础部分组成：

- 消息（Message）
- 管道（Channel）
- 端点（Endpoint）

![](./assets/model.png)

# 消息

消息是框架进行数据处理和数据传递的基本单元，消息由 `header` 和 `payload` 组成。说明：

- header：消息头，用来存放元信息。
- payload: 载荷，用来存放消息的内容。

# 管道

管道是消息传递的通道，使用管道这一层抽象可以解除消息发送与消息接收者之间的耦合关系。通过管道可以实现诸如以下功能：

- 缓存
- 异步
- 限流，防止消费端过载
- 监测，统计消息数量、大小等
- ...

管道一般来说分为以下两种模式：

- 点对点管道（point-to-point），管道最多对应一个消息接受者
- 发布订阅管道（publish-subscribe），管道对应一个或多个消息接受者

# 消息端点

消息端点，是指一个消息处理的节点。端点之间可以通过管道连接从而实现复杂的数据处理流程。

SI中内置的消息端点类型如下表：

| 消息端点            | 描述       | 职责                                                                                                                                                 |
| --------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Message Transformer | 消息转换   | 消息结构或内容转换                                                                                                                                   |
| Message Filter      | 消息过滤   | 决定消息是否应该传输给OutputChannel                                                                                                                  |
| Message Router      | 消息路由   | 负责决定下一个应该接收消息的OutputChannel                                                                                                            |
| Splitter            | 消息切分   | 将从InputChannel接收到的消息按照一定规则切分成多个消息然后再传输给OutputChannel                                                                      |
| Aggregator          | 消息聚合   | 将从InputChannel接收到的多个消息组合成一个消息然后再传输给OutputChannel                                                                              |
| Service Activator   | 服务激活器 | 负责将service实例（某一方法）连接至消息系统。必须配置InputChannel，假如service方法有返回值，那么也需要配置OutputChannel                              |
| Channel Adapter     | 管道适配器 | 负责消息管道与外部系统的连接，适配器可以是inbound（流入）或outbound（流出）。根据适配系统的不同，适配器会将相应对象（如HttpRequest、File）映射为消息 |

