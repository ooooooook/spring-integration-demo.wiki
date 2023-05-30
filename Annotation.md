# 注解说明

SI框架既然是Spring体系下的"轮子"，自然体现了Spring的思想精髓——那就是可以随处复用的单例Bean。

SI中的管道、端点都是可注册进Spring IOC容器的Bean，SI通过组合这些Bean的方式实现更高级的数据处理流。

SI框架提供了系列注解&接口帮助我们进行消息组件的Bean声明。

## 注解配置例子

通过注解声明flow的步骤如下：

1. 通过 `@EnableIntegration` 开启注解配置

2. 使用 `@Bean` 注册MessageSource和IntegrationFlow实例

```java
@Configuration
@EnableIntegration
public class MyConfiguration {

    @Bean
    public AtomicInteger integerSource() {
        return new AtomicInteger();
    }

    @Bean
    public IntegrationFlow myFlow(AtomicInteger integerSource) {
        return IntegrationFlow
                    .fromSupplier(integerSource::getAndIncrement, 
                         c -> c.poller(Pollers.fixedRate(100)))
                    .channel("inputChannel")
                    .filter((Integer p) -> p > 0)
                    .transform(Object::toString)
                    .channel(MessageChannels.queue())
                    .get();
    }
}
```

## @EnableIntegration说明

`@EnableIntegration` 注解作用链，层级关系说明调用层次

```
@EnableIntegration 
    @Import(IntegrationRegistrar.class) 
        registerDefaultConfiguringBeanFactoryPostProcessor
        registerIntegrationConfigurationBeanFactoryPostProcessor
        registerMessagingAnnotationPostProcessors
        registerGatewayProxyInstantiationPostProcessor
```

`@EnableIntegration` 会使用BeanDefinition注册器注册SI相关Bean，四个注册方法负责注册不同类型的Bean。

> 下面文档中以 `#` 开头的inline block都是指BeanName

### registerDefaultConfiguringBeanFactoryPostProcessor

注册 `#DefaultConfiguringBeanFactoryPostProcessor` ，这个Bean负责注册SI框架的内置组件。

内置组件如下：

- 设置内置channel
  
  - nullChannel
  
  - errorChannel

- 设置名为 "taskScheduler" 的内置线程池，这个线程池默认的参数配置为：
  
  - poolSize: ${spring.integration.taskScheduler.poolSize}
  
  - threadNamePrefix: task-scheduler-
  
  - rejectedExecutionHandler: CallerRunsPolicy
  
  - errorHandler: #integrationMessagePublishingErrorHandler

- 设置SI框架消息的内置ID生成器
  
  - 默认是获取Spring IoC容器里面类型为 `org.springframework.util.IdGenerator` 的Bean设置进去MessageHeaders的静态Filed `idGenerator` 内。

- 加载SI框架全局配置属性
  
  - 配置路径：`classpath*:META-INF/spring.integration.properties`

- 注册SpEL表达式函数 `jsonPath` 和 `xpath` 

- 注册 `messageBuilderFactory` ，默认是 DefaultMessageBuilderFactory

- ....还有好几个方法，有需要再进来看吧~~

### registerIntegrationConfigurationBeanFactoryPostProcessor

注册`#integrationConfigurationBeanFactoryPostProcessor`，这个Bean负责加载SI框架的初始化器。

从`classpath*:META-INF/spring.factories` 加载初始化器的实现类，然后实例化调用initialize方法

```properties
org.springframework.integration.config.IntegrationConfigurationInitializer=\
  xxxxIntegrationConfigurationInitializer
```

>  这是SpringBoot标准的加载器，地球人都懂

### registerMessagingAnnotationPostProcessors

注册 `#org.springframework.integration.internalMessagingAnnotationPostProcessor` ，默认注册的是 MessagingAnnotationPostProcessor 的实例，这个Bean注册了一系列的Bean注解后置处理器，以下是关键的代码片段:

```java
this.postProcessors.put(Filter.class, new FilterAnnotationPostProcessor());
this.postProcessors.put(Router.class, new RouterAnnotationPostProcessor());
this.postProcessors.put(Transformer.class, new TransformerAnnotationPostProcessor());
this.postProcessors.put(ServiceActivator.class, new ServiceActivatorAnnotationPostProcessor());
this.postProcessors.put(Splitter.class, new SplitterAnnotationPostProcessor());
this.postProcessors.put(Aggregator.class, new AggregatorAnnotationPostProcessor());
this.postProcessors.put(InboundChannelAdapter.class, new InboundChannelAdapterAnnotationPostProcessor());
this.postProcessors.put(BridgeFrom.class, new BridgeFromAnnotationPostProcessor());
this.postProcessors.put(BridgeTo.class, new BridgeToAnnotationPostProcessor());
```

注册了9个SI框架注解，想知道注解具体做了哪些增强处理可以进去相应的AnnotationPostProcessor查看代码~~

### registerGatewayProxyInstantiationPostProcessor

注册 `#gatewayProxyBeanDefinitionPostProcessor` ，默认注册的是 GatewayProxyInstantiationPostProcessor 实例，它会识别标注在接口上的 `@MessagingGateway` 注解然后做增强处理。它会为使用了@MessagingGateway的接口生成一个代理实现，代理实现类为 `AnnotationGatewayProxyFactoryBean` 
