## Autofac打标签模式 实现轻量级的EventBus

## 事件发送者

本插件自带实现了一个EventBus，可以在需要EventBus的场景下使用

```csharp
    [Component]
    public class WorkPublisher
    {
        // 事件发送者可以注入进来
        [Autowired]
        public IEventPublisher EventPublisher { get; set; }
    }
    
```


事件发布对象 |说明| 使用方法
---|---|---
IEventPublisher| 同步的事件发送者| Publish 方法
IAsyncEventPublisher | 异步的事件发送者|PublishAsync 方法

## 事件订阅者

订阅对象 |说明| 使用方法
---|---|---
IHandleEvent| 同步的事件订阅者| Handle 方法
IHandleEventAsync | 异步的事件订阅者|HandleAsync 方法

```csharp

    [Component]
    public class WorkListener1:IHandleEvent<WorkModel1>
    {
        ////也可以注入DI容器的其他类型
        [Autowired]
        public School School { get; set; }
        
        //事件接收
        public void Handle(WorkModel1 @event)
        {
            Console.WriteLine(@event.Name + School.Name);
        }
    }
    
    [Component]
    public class WorkListener2:IHandleEvent<WorkModel1>
    {
        //也可以注入DI容器的其他类型
        [Autowired]
        public School School { get; set; }
        
        //事件接收
        public void Handle(WorkModel1 @event)
        {
            
            Console.WriteLine(@event.Name + School.Name);
        }
    }
    
```

事件发送和订阅测试代码：

```csharp


        var builder = new ContainerBuilder();

        // autofac打标签模式
        builder.RegisterModule(new AutofacAnnotationModule(typeof(WorkPublisher).Assembly));

        var ioc = builder.Build();

        var publisher = ioc.Resolve<WorkPublisher>();//或者直接 ioc.Resolve<IEventPublisher>()

        //下面的Publish方法调用会触发 上面的 WorkListener1 和  WorkListener2 的 Hangdle方法
        publisher.EventPublisher.Publish(new WorkModel1());
```

