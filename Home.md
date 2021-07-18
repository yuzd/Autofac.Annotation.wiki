Welcome to the Autofac.Annotation wiki!

大家好，欢迎关注autofac.Annotation项目
- 本项目是autofa的一个扩展组件，[autofac](https://github.com/autofac/Autofac)是一个老牌的DI容器框架 ，支持netframework和netcore
- Annotdation是注解的意思，在java项目里面 注解的概念和 csharp里面的 Attribute 的概念是一样的。

# 本项目的目的

基于参考 Java的 Spring注解方式开发思想，

所有autofac容器的注册 和 装配 都是依赖标签来完成。

这样一来 一方面很容易分清楚 哪些是DI 哪些非DI， 哪些是拦截器，哪些需要拦截器，轻松实现切面编程，
代码也好看，吸收java的spring框架的优越的地方，配合.net语法的优越性，编程效率能够大大提升。

# 支持的标签一览
标签名称|使用位置 | 使用说明 
---|---|---
AutoConfiguration|打在class上面 | 自动装配class里面带有Bean标签的方法
Bean|打在方法上面 | 配合AutoConfiguration标签使用
Component|打在class上面| 自动注册
Autowired|打在构造方法的Parameter，类的Property，类的Field | 自动装配
PropertySource|打在class上面| 配合Value标签使用，设置Value的数据源，支持json,xml,支持资源内嵌
Value|打在构造方法的Parameter，类的Property，类的Field| 静态/动态(例如nacos)数据装配，支持强大的EL表达式
Pointcut|打在class上面 | 切面配置,一个切面拦截N多个对象,配合Before After AfterReturn AfterThrows Around 实现拦截器链
Import|打在继承了ImportSelector的class上面 | 扩展注册Component
Order|打在了class上面,和Compoment一起使用| 值越小的越先加载
Conditional|打在class或者方法上面| 条件加载,自定义实现的
ConditionOnBean|打在标有Bean注解的方法上面| 条件加载
ConditionOnMissingBean|打在标有Bean注解的方法上面| 条件加载
ConditionOnClass|打在class或者方法上面| 条件加载
ConditionOnMissingClass|打在class或者方法上面| 条件加载
ConditionOnProperty|打在class或者方法上面| 条件加载
ConditionOnProperties|打在class或者方法上面| 条件加载
PostConstruct|打在方法上面| 当类初始化完成后调用
PreDestory|打在方法上面| 当容器Dispose前调用
# 欢迎追求代码极客精神的你来试用和反馈,我们一起完善！

