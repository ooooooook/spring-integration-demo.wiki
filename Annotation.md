# 注解使用

SI框架既然是Spring体系下的"轮子"，自然体现了Spring的思想精髓——那就是可以随处复用的单例Bean。

SI中的管道、端点都是可注册进Spring IOC容器的Bean，SI通过组合这些Bean的方式实现更高级的数据处理流。

SI框架提供了系列注解&接口帮助我们进行消息组件的Bean声明。

TODO https://docs.spring.io/spring-integration/docs/current/reference/html/index.html

## 与Java DSL桥接

以下flow使用了名为"polled"的MessageSource和名为"direct"的OutputChannel

```java
@Bean
public IntegrationFlow bridgeFlow() {
    return IntegrationFlow.from("polled")
    .bridge(e -> e.poller(Pollers.fixedDelay(5000).maxMessagesPerPoll(10)))
    .channel("direct")
    .get();
}
```
