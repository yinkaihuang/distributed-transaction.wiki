#首先利用springboot的埋点将RMConfig注入到spring的ioc容器中
```
1.现在resources目录下面创建META-INF目录然后在这个目录中创建spring.factories文件

2.在文件中添加下面内容
org.springframework.boot.autoconfigure.EnableAutoConfiguration=cn.bucheng.rm.config.RMConfig

3.利用ConditionOnProperties和configuration注解来完成按照指定加载
@Configuration
@ConditionalOnProperty(value = "rm.global.tx.enable", matchIfMissing = true)
public class RMConfig {

    @Bean
    public RemotingClient remotingClient() {
        return new NettyRemotingClient();
    }

    @Bean
    public DataSourceAspect dataSourceAspect() {
        return new DataSourceAspect();
    }

    @Bean
    public GlobalTransactionalAspect globalTransactionalAspect(RemotingClient client) {
        return new GlobalTransactionalAspect(client);
    }

    @Bean
    public TransactionalAspect transactionalAspect(RemotingClient client) {
        return new TransactionalAspect(client);
    }

    @Bean
    public ConnectionTimoutCleaner connectionTimoutCleaner(){
        return new ConnectionTimoutCleaner();
    }

    @Bean
    public FeignRequestInterceptor feignRequestInterceptor(){
        return new FeignRequestInterceptor();
    }

    @Bean
    public NettyClientController clientController(RemotingClient client, DiscoveryClient discoveryClient){
        return new NettyClientController(client,discoveryClient);
    }

}


```

补充
```
注入spring的ioc容器中方式还有如下两种：
1.通过配置EnableXXX注解在这个组件上面添加一个Import({xxx,xxx})来完成指定类加载
2.还可以通过实现ImportBeanDefinitionRegistrar 来实现多态加载类到spring的容器中，配置Import注解或者spring.factories机制完成
```