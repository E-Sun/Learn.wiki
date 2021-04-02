# Quartz.Net

任务调度系统Quartz 的C# 实现



Quartz API的关键接口和类：

- `IScheduler` -与调度程序进行交互的主要API。
- `IJob` -由希望由调度程序执行的组件实现的接口。
- `IJobDetail` -用于定义Jobs的实例。
- `ITrigger` -定义将执行给定作业的时间表的组件，该作业可以具有多个关联的触发器
- `JobBuilder` -用于定义/构建JobDetail实例，该实例定义Jobs的实例。
- `TriggerBuilder` -用于定义/构建触发器实例。
- `SchedulerBuilder` -用于定义/构建调度程序实例，需要Quartz 3.1或更高版本。



一个`Scheduler`的生命周期是由它的创作界，通过`SchedulerFactory`和它的调用`Shutdown()`方法。创建`IScheduler`界面后，可以使用该界面添加，删除和列出作业和触发器，以及执行其他与调度相关的操作（例如暂停触发器）。但是，调度程序在使用该`Start()`方法启动之前，实际上不会对任何触发器（执行作业）起作用。



调度程序每次（每次）执行作业时，都会在调用其`Execute(..)`方法之前创建该类的新实例。这种行为的后果之一是作业必须具有无争议的构造函数。另一个后果是，在作业类上定义数据字段是没有意义的，因为在作业执行之间不会保留它们的值。



`JobDataMap`可用于保存任何数量的您希望已提供给作业实例在执行时（序列化）的对象。`JobDataMap`是`IDictionary`接口的实现，并具有一些用于存储和检索基本类型数据的便捷方法。



如果您在作业类中添加了具有set访问器的属性，这些属性与JobDataMap中的键名称相对应，则Quartz的默认JobFactory实现将在实例化该作业时自动调用这些setter，从而避免了需要显式获取该值。但在使用自定义JobFactory时，默认情况下不维护此功能。



Job执行期间在JobExecutionContext上找到的JobDataMap起到了方便的作用。它是在JobDetail上找到的JobDataMap和在Trigger上找到的JobDataMap的合并，后者中的值将覆盖前者中的任何同名值。

