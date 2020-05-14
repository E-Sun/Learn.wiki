# SSM Learning

## SSM 框架

Spring + SprintBoot + MyBatis

Database : MySQL

Build : Maven



### Spring 家族

Spring 是一个轻量级的控制反转(IoC)和面向切面(AOP)的容器框架

Spring MVC 是一个web框架，属于Spring 的一个模块

Spring Boot 是简化了Spring 配置的快速开发整合包

Spring Cloud 是构建于Spring Boot 之上的服务治理框架



### SpringMVC VS SpringBoot

* SpringMVC属于一个企业WEB开发的MVC框架，涵盖面包括前端视图开发、文件配置、后台接口逻辑开发等，XML、config等配置相对比较繁琐复杂；
* SpringBoot框架相对于SpringMVC框架来说，更专注于开发微服务后台接口，不开发前端视图；



### SpringBoot和SpringCloud

* SpringBoot使用了默认大于配置的理念，集成了快速开发的Spring多个插件，同时自动过滤不需要配置的多余的插件，简化了项目的开发配置流程，一定程度上取消xml配置，是一套快速配置开发的脚手架，能快速开发单个微服务；
* SpringCloud大部分的功能插件都是基于SpringBoot去实现的，SpringCloud关注于全局的微服务整合和管理，将多个SpringBoot单体微服务进行整合以及管理；SpringCloud依赖于SpringBoot开发，而SpringBoot可以独立开发；



## Spring MVC 分层设计

entity (model/domain)

* 实体层，用于存放实体类，与数据库中的属性值基本保持一致，实现get/set 方法
* PO（Persistent Object 持久层对象）
* DTO（Data Transfer Object 数据传输对象）
* VO（Value Object 值对象\页面对象） 

mapper (dao)

* 对数据库进行数据持久化（CRUD）操作

service

* 业务层，提供接口给controller 调用
* 独立service\impl 目录，放置业务接口实现类

controller (web)

* 控制层，调用service 接口控制具体模块的业务流程



## Spring 工程目录结构：

* project
  * src
    * main
      * java
        * {package}
          * config
          * controller
          * entity
          * mapper
          * service
            * impl
          * SsmApplication.java
      * resources
        * application.properties
    * test
      * java
        * {package}
          * SsmApplicationTests.java
  * pom.xml



SsmApplication.java

* Spring Boot 启动类，使用@SpringBootApplication注解
* Spring Boot 启动类放在工程根目录下
* 隐式包含@Configuration、@EnableAutoConfiguration、@ComponentScan
* 在启动类main() 函数中调用SpringApplication.run() 启动程序



application.properties

* Spring Boot 全局配置文件，对一些默认配置进行修改

* 配置属性

  ```properties
  user.name=zhangsan
  ```

* 项目中使用配置属性

  ```java
  @Value("${user.name}")
  private String name
  ```



SsmApplicationTests.java

* 测试类，使用@SpringBootTest 注解



pom.xml



## Spring Boot Annotation（注解）

@SpringBootApplication

* 隐式包含@Configuration、@EnableAutoConfiguration、@ComponentScan




@Configuration

* 用于定义配置类，使用@Configuration 注解的类内部包含一个或多个被@Bean 注解的方法
* Spring 的容器会根据它来生成IoC 容器去装配Bean
* 应避免将使用@Configuration 注解的类放在默认软件包中，否则Spring 会扫描类路径中所有jar 中的所有类，导致程序发生错误无法启动



@EnableAutoConfiguration

* 将符合自动配置条件的bean 定义加载到IoC 容器



@ComponentScan

* 自动扫描使用@Component、@Service、@Controller、@Repository 等注解的类，并加载到ApplicationContext 中
* 无参注解将自动扫描当前包及子包中使用@Component 注解的类



@Component

* 表明哪个类被扫描进入Spring IoC容器
* 如果不设置name，默认取首字母小写的类名表示Bean 的名称



在Spring 中把每一个需要管理的对象称为Spring Bean（简称Bean）

@Component 是任何Spring 托管组件的通用构造类型

@Service 用于服务层注解，表示该类持有业务逻辑

@Repository 用于数据持久层注解，充当数据库存储库

@Controller 

* 控制器注解，通过调用Service 处理业务
* 返回页面内容

@RestController

* 构造型（stereotype）注解，一个支持REST的控制器
* 返回Json、XML或其他文本，等效于@Controller 注解类+@ResponseBody 注解方法



@Bean

* 使用@Bean 注解的方法将会被AnnotationConfigApplicationContext 或AnnotationConfigWebApplicationContext 类进行扫描，并用于构建bean 定义，注册到Spring 的IOC容器

* @Bean 注解的方法名将默认成该bean定义的id，自定义bean的id`@Bean(name="customname")`

* @Bean 默认作用域为单例作用域，可通过@Scope("prototype") 注解设置为原型作用域

* 可以使用initMethod 和destroyMethod 属性定义生命周期方法，也支持JSR-250 规定的@PostConstruct 和 @PreDestroy 注解

  ```java
  public class CustomBean {
      
      public void init() {
          System.out.println("Bean 初始化");
      }
      
      public void destroy() {
          System.out.println("Bean 销毁");
      }
  }
  
  @Configuration
  public class CustomConfiguration {
      @Bean(name="customBean", initMethod="init", destroyMethod="destroy")
      public CustomBean buildBean() {
          return new CustomBean();
      }
  }
  
  @SpringBootApplication
  public class MyApplication {
      private static ApplicationContext applicationContext;
      
      public static void main(String[] args) {
          applicationContext = SpringApplication.run(MyApplication.class, args);
          CustomBean cb = applicationContext.getBean("customBean");
          // 运行程序将在控制台输出“Bean 初始化”
      }
  }
  ```

@Autowired 使用bean（默认单例）



@Value 引用配置属性



@EnableScheduling 循环调用

@Scheduled 用于启动定时任务

* 用于注解无参无返回值的方法
* Spring Boot 启动类添加@EnableScheduling 注解，开启循环调用
* 设置循环调用间隔时间@Scheduled(fixedDelay = int)，单位：毫秒
* 多任务时同步执行
* Spring Boot 启动类添加@EnableAsync 注解，定时任务的具体方法添加@Async 注解，实现异步执行定时任务



## IoC

* IoC（Inversion of Control 控制反转）
* DI（Dependency Injection 依赖注入）



## AOP

* AOP（Aspect Oriented Programming 面向切面编程），OOP（Object Oriented Programming 面向对象编程）的一种补充
* AOP 框架自动创建AOP 代理（静态代理AspectJ，动态代理Spring AOP）
* AOP 优势
  * 集中处理某一关注点/横切逻辑
  * 可以方便的添加/删除关键点/横切
  * 侵入性少，增强代码的可读性和可维护性
* AOP 主要使用场景：事务管理、日志、缓存、权限、异常处理等



## MyBatis

### MyBatis

* MyBatis 是支持定制化SQL、存储过程及高级映射的数据持久层/对象关系映射（ORM）框架
* 避免了注册驱动、手动设置参数、获取结果集等JDBC 过程性代码
* 使用XML 或注解来配置和映射原生信息，将接口和Java POJO（Plain Old Java Objects 普通Java 对象）映射成数据库中的记录
* 添加mybatis-spring-boot-starter/mybatis-plus-boot-starter 依赖，在application.properties 中进行Configuration 配置（引入 MyBatis-Plus 之后不要再次引入 MyBatis 以及 MyBatis-Spring，以避免因版本差异导致的问题。）
* MyBatis 开发的核心组件为Mapper（映射器），提供SQL 和POJO 的映射关系



### MyBatis Plus (MP)

* 一个MyBatis 增强工具，在 MyBatis 的基础上只做增强不做改变，简化开发、提高效率
* MP 注入了常用的CRUD
* 注解
  * @TableName("表名")
  * @TableId(value = "主键字段名", type = IdType.AUTO) IdType.AUTO 表示数据库自增
  * @TableField("字段名")
* BaseMapper\<T>



### MyBatis Annotation（注解）

@MapperScan 扫描Mapper



## Demo

### 新建Spring 项目

* IDEA -> New Project -> Spring Initializr
* Project SDK: 使用本地JDK版本
* Choose Initializr Server URL: Default: https://start.spring.io
* Next
* Spring Initializr Project Settings
  * Group: \<company\>（例：com.esun）
  * Artifact: \<project>（例：ssm）
  * Type: Maven Project/Gradle Project
  * Language: Java
  * Packaging: Jar/War
  * Java Version: 8（支持lambda）
  * Version: 项目版本
  * Name: 和Artifact 保持一致
  * Description: 项目描述
  * Package: \<Group>.\<Artifact>（例：com.esun.ssm）
  * Next
* Dependencies: 根据项目需要添加依赖
* Spring Boot: 2.2.7（当前稳定版）
* Next



`注：以下使用<package>表示工程根目录com.esun.ssm`



### 添加依赖

pom.xml

```xml
<dependencies>
	<!--MyBatis Plus-->
    <dependency>
    	<groupId>com.baomidou</groupId>
        <artifactId>mybatis-plus-boot-starter</artifactId>
        <version>3.3.0</version>
    </dependency>
    
    <!--MySQL-->
    <dependency>
    	<groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <scope>runtime</scope>
    </dependency>
    
    <!--Lombok-->
    <dependency>
    	<groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <optional>true</optional>
    </dependency>
    
    <!--Test-->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
        <exclusions>
            <exclusion>
                <groupId>org.junit.vintage</groupId>
                <artifactId>junit-vintage-engine</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
</dependencies>
```



### 配置数据源

application.properties

```properties
#数据源配置
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.url=jdbc:mysql://ip:port/db
spring.datasource.username=root
spring.datasource.password=root
```

`注：ip:port表示数据库IP地址与端口，db表示数据库名称`



### 设计表结构

表名：t_person

|   字段名   |  类型   |    描述    |
| :--------: | :-----: | :--------: |
|     id     |   int   | 编号，主键 |
| firstname  | varchar |     姓     |
| secondname | varchar |     名     |



### 创建实体类

\<package>.entity.Person.java

```java
@TableName("t_person")
@Data
public class Person {
    
    @TableId(value = "id", type = IdType.AUTO)
    private int id;
    
    @TableField(value = "firstname")
    private String firstName;
    
    @TableField(value = "secondname")
    private String secondName;
}
```



### 创建DAO（Mapper）

\<package>.mapper.PersonMapper.java

```java
@Repository
public interface PersonMapper extends BaseMapper<Person> {
    // 继承BaseMapper后，自动实现提供常规CRUD操作
}
```



### 创建配置类

\<package>.config.MyBatisPlusConfig.java

```java
@Configuration
@MapperScan("com.esun.ssm.mapper")
public class MyBatisPlusConfig {
    // 自动扫描并装载指定目录下的Mapper
}
```



### 创建接口及实现类

\<package>.service.IPersonService.java

```java
public interface IPersonService extends IService<Person> {
    // 继承MyBatis Plus 的IService 接口，提供通用服务
}
```

\<package>.service.impl.PersonServiceImpl.java

```java
@Service
public class PersonServiceImpl extends ServiceImpl<PersonMapper, Person> implements IPersonService {
    // 继承MyBatis Plus 的ServiceImpl 并指定Mapper 与实体类，实现服务接口后，自动完成具体服务实现
}
```



### 测试

SsmApplicationTest.java

```java
@RunWith(SpringRunner.calss)
@SpringBootTest
class SsmApplicationTests {
    
    @Autowired
    private IPersonService personService;// IoC/DI 自动注入IPersonService 实现类PersonServiceImpl
    
    /**
     * 全表查询
     */
    @Test
    void listPerson() {
        List<Person> personList = personService.list();
        personList.forEach(System.out::println);
    }
}
```



### 运行程序

SsmApplication.java

```java
@SpringBootApplication
public class SsmApplication {
    
    public static void main(String[] args) {
        SpringApplication.run(SsmApplication.class, args);
    }
}
```

注：Spring Boot Maven 插件在项目中检索`public static void main()`并标记为启动类。



### 创建控制器实现WEB 功能

\<package>.controller.PersonController.java

```java
@RestController
@RequestMapping(value = "/person")
public class PersonController {
    
    // "/person"表示模块名称，浏览器访问http://localhost:8080/person
    
    private IPersonService personService;
    @Autowired
    public void setPersonService(IPersonService personService) {
        this.personService = personService;
    }
    
    @GetMapping(value = "/persons")
    public List<Person> getPersons() {
        // "/persons"表示接口名称，接口测试工具（例：Postman）发起Get 请求http://localhost:8080/person/persons
        return personService.list();
    }
    
    @GetMapping(value = "/person")
    public Person getPersonByName(@RequestParam(value = "name", defaultValue = "Tom") String name) {
        return personService.getPersonByName(name);
    }
}
```



### 访问WEB

* 命令行执行`curl localhost:8080/person/persons`
* 浏览器访问http://localhost:8080/person/persons
* Postman 发送GET 请求`localhost:8080/person/persons`



### 通过MockMvc 对WEB 进行单元测试

```java
@RestController
public class IndexController {
    
    @RequestMapping("/")
    public String index() {
        return "Hello World!";
    }
}

@SpringBootTest
@AutoConfigureMockMvc
public class SsmApplicationTests {
    
    @Autowired
    private MockMvc mockMvc;
    
    @Test
    public void testMock() {
        mockMvc.perform(MockMvcRequestBuilders.get("/").accept(MediaType.APPLICATION_JSON))
            .andExpect(MockMvcResultMatchers.status().isOk())
            .andExpect(MockMvcResultMatchers.content().string(Matchers.equalTo("Hello World!")));
    }
}
```

注：MockMvc 和Spring Test 冲突，不能同时使用。



## 启动SpringBoot 应用

### 通过IDE 启动

在IDE 中运行Application 的main() 方法



### 通过Spring Boot 的Maven 插件启动

* 打开命令行窗口（开始>运行>cmd）
* 进入应用的根目录
* 执行命令`mvn spring-boot:run`或`.\mvnw spring-boot:run`



### 通过Maven 生成jar 后启动

* 打开命令行窗口（开始>运行>cmd）
* 进入应用的根目录
* 执行命令：

```
mvn install
cd target
java -jar xxx.jar
```

注：通过命令行启动程序后，`Ctrl + C` 结束程序。



## Lombok

@Data 用于实体类注解，自动实现get/set/toString

@NoArgsConstructor 无参构造函数



## 全局拦截Controller 异常并统一处理

### 创建自定义ControllerAdvice

使用@ControllerAdvice 注解拦截处理普通请求，返回Map。

```java
@ControllerAdvice
public class CustomControllerAdvice {
    
    @ResponseBody
    @ExceptionHandler(value = Exception.class)
    public Map errorHandler(Exception ex) {
        Map map = new HashMap();
        map.put(codeKey, errorCode);
        map.put(messageKey, ex.getMessage());
        return map;
    }
}
```



使用@RestControllerAdvice 注解拦截处理Restful请求，返回Json。

```java
@RestControllerAdvice
public class CustomControllerAdvice {
    
    @ExceptionHandler(value = Exception.class)
    public JSONObject errorHandler(Exception ex) {
        JSONObject json = new JSONObject();
        json.put(codeKey, errorCode);
        json.put(messageKey, ex.getMessage());
        return json;
    }
}
```



### 添加ModelAttribute

```java
@ControllerAdvice
public class CustomControllerAdvice {
    
    @ModelAttribute
    public void addAttributes(Model model) {
        model.addAttribute(key, value);
    }
    
    ...
}
```



### 获取ModelAttribute

```java
/**
 * 普通请求
 */
@Controller
public class GeneralController {
    
    @RequestMapping(api)
    public Map api(@ModelAttribute(key) Object value) {
        // key 对应自定义ControllerAdvice 中使用@ModelAttribute 注解的方法中的key。
        Map map = new HashMap();
        map.put(codeKey, code);
        map.put(messageKey, message));
        return map;
    }
    
    ...
}
```



### 拦截处理自定义异常

```java
public class CustomException extends RuntimeException {
    
    private int code;
    
    private String message;
    
    public CustomException(int code, String message) {
        this.code = code;
        this.message = message;
    }
    
    public int getCode() {
        return code;
    }
    
    public void setCode(int code) {
        this.code = code;
    }
    
    public String getMessage() {
        return message;
    }
    
    public void setMessage(String message) {
        this.message = message;
    }
}

@ControllerAdvice
public class CustomControllerAdvice {
    
    @ResponseBody
    @ExceptionHandler(value = Exception.class)
    public Map errorHandler(Exception ex) {
        Map map = new HashMap();
        map.put(codeKey, errorCode);
        map.put(messageKey, ex.getMessage());
        return map;
    }
    
    @ResponseBody
    @ExceptionHandler(value = CustomException.class)
    public Map customErrorHandler(CustomException ex) {
        Map map = new HashMap();
        map.put(codeKey, ex.getCode());
        map.put(messageKey, ex.getMessage());
        return map;
    }
}
```



### 在Controller 中抛出自定义异常

```java
@Controller
public void GeneralController {
    
    @RequestMaping(api)
    public Map api() throws Exception {
        throw new CustomException(errorCode, message);
    }
}
```



## Spring Boot 2.x 配置Tomcat

application.properties

```pro
# Tomcat 默认监听端口8080
server.port=8080
```



/config/EmbeddedTomcatConfig.java

```java
@Configuration
public class EmbeddedTomcatConfig implements WebServerFactoryCustomizer<ConfigurableServletWebServerFactory> {
    
    @Override
    public void customize(ConfigurableServletWebServerFactory factory) {
        ((TomcatServletWebServerFactory)factory).addConnectorCustomizers(new TomcatConnectorCustomizer() {
            @Override
            public void customize(Connector connector) {
                Http11NioProtocol protocol = (Http11NioProtocol) connector.getProtocolHandler();
                protocol.setMaxConnections(200);
                protocol.setMaxThreads(200);
                protocol.setSelectorTimeout(3000);
                protocol.setSessionTimeout(3000);
                protocol.setConnectionTimeout(3000);
            }
        });
    }
}
```



## Spring Boot 2.x 配置启用多个监听端口

/config/EmbeddedTomcatConfig.java

```java
@Configuration
public class EmbeddedTomcatConfig implements WebServerFactoryCustomizer<ConfigurableServletWebServerFactory> {
    
    @Override
    public void customize(ConfigurableServletWebServerFactory factory) {
        Connector connector = new Connector();
        connector.setScheme("http");
        connector.setPort(8081);
        ((TomcatServletWebServerFactory)factory).addAdditionalTomcatConnectors(connector);
    }
}
```



## Spring Boot 集成fastjson

### 添加依赖

pom.xml

```xml
<project>
    <dependencies>
        <!--Web功能（包含RestTemplate，用于处理Http请求）-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <exclusions>
                <!--移除Spring Boot默认json依赖，使用fastjson-->
                <exclusion>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-starter-json</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        <!--fastjson-->
        <dependency>
            <groupId>com.alibaba</groupId>
            <artifactId>fastjson</artifactId>
            <version>1.2.58</version>
        </dependency>
    </dependencies>
</project>
```



### 配置fastjson

/config/WebMvcConfig.java

```java
@Configuration
public class WebMvcConfig implements WebMvcConfigurer {

    @Override
    public void configureMessageConverters(List<HttpMessageConverter<?>> converters) {
        //1、定义一个convert转换消息的对象
        FastJsonHttpMessageConverter fastConverter = new FastJsonHttpMessageConverter();
        //2、添加fastjson的配置信息
        FastJsonConfig fastJsonConfig = new FastJsonConfig();
        fastJsonConfig.setSerializerFeatures(SerializerFeature.PrettyFormat);
        //3、在convert中添加配置信息
        fastConverter.setFastJsonConfig(fastJsonConfig);
        //4、将convert添加到converters中
        converters.add(fastConverter);
    }
}
```



### Demo

前端数据：

```json
{
    "name": "张三",
    "password": "123456"
}
```



POJO：

```java
public class UserDTO {
    
    private String name;
    
    private String password;
    
    public String getName() {
        return name;
    }
    
    public void setName(String name) {
        this.name = name;
    }
    
    public String getPassword() {
        return password;
    }
    
    public void setPassword(String password) {
        this.password = password;
    }
}
```



Controller：

```java
@RestController
public class LogginController {
    
    @PostMapping("/loggin")
    public JsonObject logging(@RequestBody UserDTO user) {
        System.out.println(user.getName() + " " + user.getPassword());
        JSONObject result = new JSONObject();
        result.put("statusCode", 200);
        result.put("message", "登录成功");
        return result;
    }
}
```



## Spring Boot 2.x 集成Log4j2 日志框架

### 添加依赖

pom.xml

```xml
<project>
	<dependencies>
        <!--Spring Boot框架-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
            <exclusions>
                <!-- 去除旧log依赖 -->
                <exclusion>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-starter-logging</artifactId>
                </exclusion>
            </exclusions>
        </dependency>

        <!--Web项目-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <exclusions>
                <!-- 去除旧log依赖 -->
                <exclusion>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-starter-logging</artifactId>
                </exclusion>
            </exclusions>
        </dependency>

        <!--log4j2-->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-log4j2</artifactId>
        </dependency>
    </dependencies>
</project>
```



### 配置Log4j2

在项目资源目录resources 下新建log4j2.xml，进行Log4j2 配置，Spring Boot 会自动注入配置。

src/main/resources/log4j2.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!--日志级别以及优先级排序: OFF > FATAL > ERROR > WARN > INFO > DEBUG > TRACE > ALL -->
<!--Configuration后面的status，这个用于设置log4j2自身内部的信息输出，可以不设置，当设置成trace时，你会看到log4j2内部各种详细输出-->
<!--monitorInterval：Log4j能够自动检测修改配置 文件和重新配置本身，设置间隔秒数-->
<configuration status="INFO" monitorInterval="30">
    <!--先定义所有的appender-->
    <appenders>
        <!--这个输出控制台的配置-->
        <console name="Console" target="SYSTEM_OUT">
            <!--输出日志的格式-->
            <PatternLayout pattern="[ %p ] [%-d{yyyy-MM-dd HH:mm:ss}] [ LOGID:%X{logid} ] [%l] %m%n"/>
        </console>
        <RollingFile name="RollingFileInfo" fileName="log/log.log" filePattern="log/log-%d{yyyy-MM-dd}.log">
            <!-- 只接受level=INFO以上的日志 -->
            <ThresholdFilter level="info" onMatch="ACCEPT" onMismatch="DENY"/>
            <PatternLayout pattern="[ %p ] [%-d{yyyy-MM-dd HH:mm:ss}] [ LOGID:%X{logid} ] [%l] %m%n"/>
            <Policies>
                <TimeBasedTriggeringPolicy modulate="true" interval="1"/>
                <SizeBasedTriggeringPolicy size="100MB"/>
            </Policies>
        </RollingFile>

        <RollingFile name="RollingFileError" fileName="log/error.log" filePattern="log/error-%d{yyyy-MM-dd}.log">
            <!-- 只接受level=WARN以上的日志 -->
            <Filters>
                <ThresholdFilter level="warn" onMatch="ACCEPT" onMismatch="DENY" />
            </Filters>
            <PatternLayout pattern="[ %p ] %-d{yyyy-MM-dd HH:mm:ss} [ %t:%r ] [%l] %m%n"/>
            <Policies>
                <TimeBasedTriggeringPolicy modulate="true" interval="1"/>
                <SizeBasedTriggeringPolicy/>
            </Policies>
        </RollingFile>

    </appenders>

    <!--然后定义logger，只有定义了logger并引入的appender，appender才会生效-->
    <loggers>
        <!--过滤掉spring和mybatis的一些无用的DEBUG信息-->
        <logger name="org.springframework" level="INFO"></logger>
        <logger name="org.mybatis" level="INFO"></logger>
        <root level="all">
            <appender-ref ref="Console"/>
            <appender-ref ref="RollingFileInfo"/>
            <appender-ref ref="RollingFileError"/>
        </root>
    </loggers>
</configuration>
```



### 使用日志功能

通过slf4j 使用日志功能

```java
import org.slf4j.LoggerFactory;

class Test {
        private static final org.slf4j.Logger log = LoggerFactory.getLogger(getClass());
    
    void printLog() {
        // 输出Info级别日志
    	log.info("slf4j info log");
    }
}
```



通过Lombok 使用日志功能

pom.xml

```xml
<project>
	<dependencies>
        <!--Lombok-->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <optional>true</optional>
        </dependency>
    </dependencies>
</project>
```

```java
import lombok.extern.log4j.Log4j2;

@Log4j2
class Test {
    
    void printLog() {
        log.info("lombok @Log4j2 info log");
    }
}
```



## 编译、运行项目

### 通过配置，在命令行生成jar

* 配置pom.xml

```xml
<project>
	...
    <packaging>jar</packaging>
    ...
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
                <configuration>
                    <fork>true</fork>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

* 编译项目生成jar

  命令行进入项目目录，运行命令`mvn clean package`，在项目target目录下生成xx.jar文件。



### 通过IDEA，build生成jar

* File -> Project Structure -> Project Settings -> Artifacts
* 点击"+"，选择jar -> From modules with dependencies
* Module选择主模块，Main Class选择XXApplication，JAR files from libraries选择extract to the target JAR，点击OK保存配置。
* Build -> Build Artifacts -> xx:jar -> Build，IDEA将在"项目\out\artifacts"目录下生成xx.jar文件



### 运行jar启动程序

```
java -jar xxx.jar
```



## Spring Data REST 后端数据存储

* Pivotal GemFire
* Spring Data JPA
* Spring Data MongoDB
* Spring Data Neo4j



### Pivotal GemFire

