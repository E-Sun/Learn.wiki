# Spring StateMachine(SSM)

官方文档：https://docs.spring.io/spring-statemachine/docs/2.2.0.RELEASE/reference/



## 概念

* finite-state machine 有限状态机（缩写：FSM，简称：状态机）
* 是表示有限个状态及状态之间的转移和动作等行为的一种数学模型。



## 应用场景

* 适用于以流程性、状态变化为主轴的项目。
* 应用逻辑中有大量判断需要转换状态。



## 要素

现态、条件、动作、次态

* State：状态
* Transitions & Action：转换及动作，动作不是必须的。
* Guard：检测器，检测是否满足状态切换的条件
* Event：事件，发送到状态机并驱动状态更改。



## 使用

### 业务逻辑

* 初始状态：状态一。
* 状态一，经过事件一，进入状态二。
* 状态二，经过事件二，进入选择（选择时也是一种状态）
* 选择时，达到条件后，进入正确状态；未达到条件时，进入错误状态。



### 运行逻辑

* 先执行guard() 中的方法，再执行action(Action<S, E> var1) 中的方法。
* 如果想捕获action() 中发生异常，可以通过实现action(Action<S, E> var1, Action<S, E> var2) 的第二个参数来处理。也可以直接实现action(Actions.errorCallingAction(Action<S, E> var1, Action<S, E> var2))。
* 最后执行`@WithStateMachine`注解的类对应的转换方法。



### 添加依赖

pom.xml

```xml
<project>
    <dependencies>
        <!--Spring 状态机-->
        <dependency>
            <groupId>org.springframework.statemachine</groupId>
            <artifactId>spring-statemachine-core</artifactId>
            <version>2.2.0.RELEASE</version>
        </dependency>
    </dependencies>
</project>
```



### 设置状态

CustomStates.java

```java
public enum CustomStates {
    FIRST_STATE,
    SECOND_STATE,
    CHOICE_STATE,
    TRUE_STATE,
    FALSE_STATE
}
```



### 设置事件

CustomEvents.java

```java
public enum CustomEvents {
    FIRST_EVENT,
    SECOND_EVENT
}
```



### 添加运行配置

* 应用于企业级项目时，不再通过`@EnableStateMachine`和`@EnableStateMachineFactory`注解来配置状态机（因为目前动态构造状态机时，将使用同一实例），而是使用Builder 建造器模式构造状态机。
* 状态机建造器的Configuration、States、Transitions 暂时无法连缀配置。
* 配置自动启动时，框架将无法监听到状态机启动事件，除非在配置中注册监听器。
* beanFactory()，设置BeanFactory，使Spring 可以管理状态机的配置，用于关联action。
* 设置machineId，与`@WithStateMachine`注解的对应id 的类进行绑定，匹配指定状态过渡动作。
* monitor()，设置监听，获取过渡和动作的耗时。需要注意Transition 的source 可能为空（初始化）。
* 必须在状态和转换中都进行定义，choice 才能正常触发。withChoice()，不会执行过渡动作，可在first() 中的guard 可设置判断完成后的业务逻辑action（可设置多个），以及在last() 中设置action。
* 可以在定义状态时，设置进入、退出action，除initial 状态的action只会执行一次外，其他状态反复转换时，每次都会执行action。
* end 状态只能触发一次。
* 状态action 与进入、退出action 的运行方式不同，如果在状态action 完成之前就退出状态，就可以取消action 的执行。源码中action 是通过封装在Runnable 中的TaskScheduler 运行的，可以随时通过ScheduledFuture 取消，所以action 中的逻辑需要捕获InterruptedException。
* stateDoActionPolicy(StateDoActionPolicy.IMMEDIATE_CANCEL)，设置在状态转换时，立即取消上一个状态未完成的action。
* stateDoActionPolicy(StateDoActionPolicy.TIMEOUT_CANCEL) 配合stateDoActionPolicyTimeout(10, TimeUnit.SECONDS)，设置在状态转换时，限时等待上一个状态的action 完成。如果超过期限还未完成，上一个状态的action 将被取消。
* 不建议使用`@Bean`注入配置，否则默认情况下这些配置只有1个实例，这将不适用于动态传入业务参数。

CustomStateMachineBuilder.java

```java
@Component
public class CustomStateMachineBuilder {
    
    public StateMachine<CustomStates, CustomEvents> build(BeanFactory beanFactory, String id) throws Exception {
        StateMachineBuilder.Builder<CustomStates, CustomEvents> builder = StateMachineBuilder.builder();
        // 基本配置
        builder.configureConfiguration()
            .withConfiguration()
            .beanFactory(beanFactory)
            .machineId(id)
            .listener(new StateMachineListenerAdapter<CustomStates, CustomEvents>() {
                @Override
                public void stateChanged(State<CustomStates, CustomEvents> from, State<CustomStates, CustomEvents> to) {
                    // 切换到to.getId() 状态
                }
            })
            .stateDoActionPolicy(StateDoActionPolicy.IMMEDIATE_CANCEL);// 设置在状态转换时，立即取消上一个状态未完成的action。
        // 配置过渡监听
        builder.configureConfiguration()
            .withMonitoring()
            .monitor();
        // 配置状态
        builder.configureStates()
            .withStates()
            .initial(CustomStates.FIRST_STATE)// 初始状态
            .chioce(CustomStates.SECOND_STATE)
            .states(EnumSet.allOf(CustomStates.class));// 有限的状态集
        // 配置状态过渡
        builder.configureTransitions()
            .withExternal()// 当前状态过渡由状态机外部触发
            .source(CustomStates.FIRST_STATE)// 初态
            .target(CustomStates.SECOND_STATE)// 现态
            .event(CustomEvents.FIRST_EVENT)
            .and()
            .withExternal()
            .source(CustomStates.SECOND_STATE)
            .target(CustomStates.CHOICE_STATE)
            .event(CustomEvents.SECOND_EVENT)
            .and()
            .withChoice()// 当前状态过渡目的需要判断
            .source(CustomStates.SECOND_STATE)
            .first(CustomStates.TRUE_STATE, new CustomChoiceGuard())
            .last(CustomStates.FALSE_STATE);
        return builder.build();
    }
    
    private StateMachineMonitor monitor() {
        return new StateMachineMonitor<CustomStates, CustomEvents>() {
            @Override
            public void transition(StateMachine<CustomStates, CustomEvents> stateMachine, Transition<CustomStates, CustomEvents> transition, long l) {
                
            }
            
            @Override
            public void action(StateMachine<CustomStates, CustomEvents> stateMachine, Action<CustomStates, CustomEvents> action, long l) {
                
            }
        };
    } 
}
```



CustomChoiceGuard.java

```java
public class CustomChoiceGuard implements Guard<CustomStates, CustomEvents> {
    @Override
    public boolean evaluate(StateContext<CustomStates, CustomEvents> context) {
        // 判断逻辑
        // 可以通过StateContext 获取数据
        boolean result = false;
        **BO bo = context.getMessage().getHeaders().get("key", **BO.class);
        
        if (条件) {
            result = true;
        }
        
        return result;
    }
}
```



### 设置状态转换时的操作

* `@WithStateMachine`注解的属性id 对应StateMachine 设置的machineId。
* 需要在Spring 启动类中添加`@EnableWithStateMachine`注解才能生效。

CustomEventConfig.java

```java
@WithStateMachine(id = "machineId")
public class CustomEventConfig {
    
    @OnTransition(target = "FIRST_STATE")
    public void create() {
        // 状态机初始化状态
    }
    
    @OnTransition(source = "FIRST_STATE", target = "SECOND_STATE")
    public void firstEvent() {
        // 事件一执行的业务
    }
    
    @OnTransition(source = "SECOND_STATE", target = "CHOICE_STATE")
    public void choice() {
        // 状态二过渡到选择时执行的业务
    }
}
```



### 创建并启动状态机，触发事件

CustomApplication.java

```java
@SpringBootApplication
@EnableWithStateMachine
public class CustomApplication {
        
    public static void main(String[] args) {
        SpringApplication.run(TeststatemachineApplication.class, args);
        
        try {
            CustomStateMachineBuilder builder = ApplicationContextHelper.getBean(CustomStateMachineBuilder.class);
            StateMachine machine = builder.build(ApplicationContextHelper.getApplicationContext(), "machineId");
            machine.start();
            
            machine.sendEvent(CustomEvents.FIRST_EVENT);
            Message<CustomEvents> message = MessageBuilder.withPayload(CustomEvents.SECOND_EVENT)
                .setHeader("key", value)
                .build();
            machine.sendEvent(message);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```



ApplicationContextHelper.java

```java
/**
 * Created by E.Sun on 2020/1/13
 * ApplicationContext 工具类，用于全局获取Spring Bean
 */
@Component
public class ApplicationContextHelper implements ApplicationContextAware {

    private static ApplicationContext applicationContext;

    public static ApplicationContext getApplicationContext() {
        return applicationContext;
    }

    @Override
    public void setApplicationContext(ApplicationContext applicationContext) throws BeansException {
        ApplicationContextHelper.applicationContext = applicationContext;
    }

    public static <T> T getBean(Class<T> cls) {
        return applicationContext.getBean(cls);
    }

    public static <T> T getBean(String name, Class<T> cls) {
        return applicationContext.getBean(name, cls);
    }
}
```



## 持久化

### 在状态机中保存状态

InMemoryStateMachinePersist.java

```java
@Component
public class InMemoryStateMachinePersist implements StateMachinePersist<CustomStates, CustomEvents, String> {
    // StateMachinePersist 最后一个参数可以是业务数据类对象（保存当前业务状态），此时状态机只用于恢复数据，数据中指定字段保存具体状态。
    
    private final HashMap<String, StateMachineContext<CustomStates, CustomEvents>> contexts = new HashMap<>();
    
    @Override
    public void write(StateMachineContext<CustomStates, CustomEvents> context, String key) {
        contexts.put(key, context);
    }
    
    @Override
    public StateMachineContext<CustomStates, CustomEvents> read(String key) {
        return contexts.get(key);
    }
}
```



CustomStateMachinePersisterConfig.java

```java
@Configuration
public class CustomStateMachinePersisterConfig {
    
    @Autowired
    private InMemoryStateMachinePersist persist;
    
    @Bean
    public StateMachinePersister<CustomStates, CustomEvents, String> getPersister() {
        return new DefaultStateMachinePersister<CustomStates, CustomEvents, String>(persist);
    }
}
```



使用

```java
@Autowired
private StateMachinePersister<CustomStates, CustomEvents, String> stateMachinePersister;

private void persistStateMachine(StateMachine stateMachine, String key) {
    stateMachinePersister.persist(stateMachine, key);
}

private StateMachine restore(String key) {
    CustomStateMachineBuilder builder = ApplicationContextHelper.getBean(CustomStateMachineBuilder.class);
            StateMachine stateMachine = builder.build(ApplicationContextHelper.getApplicationContext(), "machineId");
    stateMachinePersister.restore(stateMachine, key);
    return stateMachine;
}
```



### 在业务对象中保存状态

目的：获取任意状态节点状态机

CustomData.java

```java
public class CustomData {
    
    private int id;
    
    private String state;
    
    private int getId() {
        return id;
    }
    
    private void setId(int id) {
        this.id = id;
    }
    
    private String getState() {
        return state;
    }
    
    private void setState(String state) {
        this.state = state;
    }
}
```



CustomStateMachinePersist.java

```java
@Component
public class CustomStateMachinePersist implements StateMachinePersist<CustomStates, CustomEvents, CustomData> {
    
    @Override
    public void write(StateMachineContext<CustomStates, CustomEvents> context, CustomData data) {
        // 不做持久化
    }
    
    @Override
    public StateMachineContext<CustomStates, CustomEvents> read(CustomData data) {
        StateMachineContext<CustomStates, CustomEvents> context = new DefaultStateMachineContext<CustomStates, CustomEvents>(CustomStates.valueOf(data.getState()), null, null, null, null, "machineId");// machineId 对应状态机编号
        return context;
    }
}
```



CustomStateMachinePersisterConfig.java

```java
@Configuration
public class CustomStateMachinePersisterConfig {
    
    @Autowired
    private InMemoryStateMachinePersist persist;
    
    @Bean
    public StateMachinePersister<CustomStates, CustomEvents, CustomData> getPersister() {
        return new DefaultStateMachinePersister<CustomStates, CustomEvents, CustomData>(persist);
    }
}
```



使用

```java
@Autowired
private StateMachinePersister<CustomStates, CustomEvents, String> stateMachinePersister;

private StateMachine restore(CustomData data) {
    CustomStateMachineBuilder builder = ApplicationContextHelper.getBean(CustomStateMachineBuilder.class);
            StateMachine stateMachine = builder.build(ApplicationContextHelper.getApplicationContext(), "machineId");
    stateMachinePersister.restore(stateMachine, data);
    return stateMachine;
}
```



## 指定状态下循环执行动作

TimerStates.java

```java
public enum TimerStates {
    STANDBY,
    TIMING,
    INVALID
}
```



TimerEvents.java

```java
public enum TimerEvents {
    BEGIN,
    END
}
```



CustomStateMachineBuilder.java

* action()，循环执行的动作，第一次在进入状态时延迟指定时间后运行。
* timerOnce()，在进入状态时，延迟指定时间后运行一次。

```java
@Component
public class CustomStateMachineBuilder {
    
    public StateMachine<TimerStates, TimerEvents> build(BeanFactory beanFactory, String id) throws Exception {
        StateMachineBuilder.Builder<TimerStates, TimerEvents> builder = StateMachineBuilder.builder();
        // 基本配置
        builder.configureConfiguration()
            .withConfiguration()
            .beanFactory(beanFactory)
            .machineId(id)
            .listener(new StateMachineListenerAdapter<TimerStates, TimerEvents>() {
                @Override
                public void stateChanged(State<TimerStates, TimerEvents> from, State<TimerStates, CustomEvents> to) {
                    // 切换到to.getId() 状态
                }
            });
        // 配置状态
        builder.configureStates()
            .withStates()
            .initial(TimerStates.STANDBY)// 初始状态
            .end(TimerStates.INVALID)// 结束状态
            .states(EnumSet.allOf(TimerStates.class));// 有限的状态集
        // 配置状态过渡
        builder.configureTransitions()
            .withExternal()// 当前状态过渡由状态机外部触发
            .source(TimerStates.STANDBY)// 初态
            .target(TimerStates.TIMING)// 现态
            .event(TimerEvents.BEGIN)
            .and()
            .withInternal()// 停留在当前状态
            .source(TimerStates.TIMING)
            .action(timerAction())// 循环执行的动作
            .timer(1000)// 间隔时间（单位：毫秒）
            .and()
            .withExternal()
            .source(TimerStates.TIMING)
            .target(TimerStates.INVALID)
            .event(TimerEvents.END);
        return builder.build();
    }
    
    public Action<TimerStates, TimerEvents> timerAction() {
        return new Action<TimerStates, TimerEvents>() {
            @Override
            public void execute(StateContext<TimerStates, TimerEvents> stateContext) {
                // 执行业务逻辑
            }
        };
    }
}
```



使用

按照常规的状态机运行。


