# Spring StateMachine

## 概念

finite-state machine 有限状态机（缩写：FSM，简称：状态机）

* 是表示有限个状态及状态之间的转移和动作等行为的一种数学模型。
* 适用于以流程性、状态变化为主轴的项目。



## 要素

* State：状态
* Action & Transitions：状态变更及动作
* Guard：检测器，检测是否满足状态切换的条件
* Event：事件



## 使用

### 业务逻辑

* 初始状态：状态一。
* 状态一，经过事件一，进入状态二。
* 状态二，经过事件二，进入选择（选择时也是一种状态）
* 选择时，达到条件后，进入正确状态；未达到条件时，进入错误状态。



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



### 设置状态机建造器，配置过渡

* 状态机建造器的Configuration、States、Transitions 暂时无法连缀配置。
* 设置BeanFactory，使Spring 可以管理状态机的配置，用于关联action。
* 设置machineId，与`@WithStateMachine`注解的对应id 的类进行绑定，匹配指定状态过渡动作。
* withChoice() 不会执行过渡动作，可在first() 中的guard 可设置判断完成后的业务逻辑action（可设置多个），以及在last() 中设置action。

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
            .machineId(id);
        // 配置状态
        builder.configureStates()
            .withStates()
            .initial(CustomStates.FIRST_STATE)// 初始状态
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



### 设置事件过渡动作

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



## 其他

withInternal()、withLocal()