# **Spring Boot**

<!-- TOC depthFrom:1 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [**Spring Boot**](#spring-boot)
	- [静态资源访问](#静态资源访问)
		- [默认配置](#默认配置)
	- [模板引擎](#模板引擎)
	- [数据源配置](#数据源配置)
		- [嵌入式数据库支持](#嵌入式数据库支持)
		- [生产数据库支持](#生产数据库支持)
		- [连接JNDI数据源](#连接jndi数据源)
	- [Spring Data JPA](#spring-data-jpa)
	- [日志管理](#日志管理)
		- [格式化日志](#格式化日志)
		- [日志输出](#日志输出)
			- [控制台输出](#控制台输出)
			- [文件输出](#文件输出)
		- [日志级别控制](#日志级别控制)
		- [自定义日志配置](#自定义日志配置)
		- [自定义输出格式](#自定义输出格式)
	- [Web应用的统一异常处理](#web应用的统一异常处理)

<!-- /TOC -->

## 静态资源访问
### 默认配置
默认提供静态资源目录位置需置于`classpath`下,目录名需符合如下规则：
- /static
- /public
- /resources
- /META-INF/resources

举例：可以在`src/main/resources`目录下创建`static`,在该位置放一个图片文件。启动程序后，尝试访问<code>http://localhost:8080/D.jpg</code>。如能显示图片，配置成功。

## 模板引擎
在动态HTML实现上提供了多种模板引擎的默认配置支持，Spring Boot提供了默认配置的模板引擎主要有以下几种：
- Thymeleaf
- FreeMarker
- Velocity
- Groovy
- Mustache

Spring Boot建议使用这些模板引擎，`避免使用JSP` ,如一定要使用JSP将无法实现Spring Boot的多种特性。

当你使用上述模板引擎中的任何一个，他们默认的模板配置路径为：`src/main/resources/templates`。当然也可以修改这个路径，具体修改方法可以在各模板引擎的配置属性中查询并修改。



## 数据源配置
### 嵌入式数据库支持
嵌入式数据库通常用于开发和测试环境，不推荐用于生产环境。Spring Boot提供自动配置的嵌入式数据库有H2、HSQL、Derby，不需要提供任何链接配置就能使用。

例如，直接在`pom.xml`中引入如下配置实用HSQL
```xml
<dependency>
  <groupId>org.hsqldb</groupId>
  <artifactId>hsqldb</artifactId>
  <scope>runtime</scope>
</dependency>
```
### 生产数据库支持
以MySQL数据库为例，先引入MySQL连接的依赖包，在`pom.xml`中加入：
```xml
<dependency>
  <groupId>mysql</groupId>
  <artifactId>mysql-connector-java</artifactId>
  <version>5.1.21</version>
</dependency>
```
在`src/main/resources/application.properties`中配置数据源信息
```properties
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3306/test
spring.datasource.username=root
spring.datasource.password=mysql
```
### 连接JNDI数据源
当你将应用部署于应用服务器上的时候想让数据源由应用服务器管理，那么可以使用如下配置方式引入JNDI数据源。
```properties
spring.datasource.jndi-name=java:jboss/datasources/customers
```


## Spring Data JPA

在`pom.xml`中添加依赖：

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```
在`src/main/resources/application.properties`中配置数据连接信息（嵌入式数据库不用配置）、自动创建表结构的设置。使用MySQL示例如下：
```properties
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3306/test?createDatabaseIfNotExist=true&useUnicode=true&characterEncoding=utf-8
spring.datasource.username=root
spring.datasource.password=mysql

spring.jpa.properties.hibernate.hbm2ddl.auto=create-drop
```
`spring.jpa.properties.hibernate.hbm2ddl.auto`是Hibernate的配置属性，主要作用是：自动创建、更新、验证数据库表结构。该参数的几种配置如下：
- `create`：每次加载hibernate时都会删除上一次的生成的表，然后根据你的model类再重新来生成新表，哪怕两次没有任何改变也要这样执行，这就是导致数据库表数据丢失的一个重要原因。
- `create-drop`：每次加载hibernate时根据model类生成表，但是sessionFactory一关闭,表就自动删除。
- `update`：最常用的属性，第一次加载hibernate时根据model类会自动建立起表的结构（前提是先建立好数据库），以后加载hibernate时根据model类自动更新表结构，即使表结构改变了但表中的行仍然存在不会删除以前的行。要注意的是当部署到服务器后，表结构是不会被马上建立起来的，是要等应用第一次运行起来后才会。
- `validate`：每次加载hibernate时，验证创建数据库表结构，只会和数据库中的表进行比较，不会创建新表，但是会插入新值。

创建数据访问接口UserRepository，继承接口JpaRepository,该接口本身实现了创建（save）、更新（save）、删除（delete）、查询（findAll、findOne）等基本操作函数，。
其他请见[Spring-data-jpa](spring-data-jpa.md)

## 日志管理
在所有内部日志中使用`Commons Logging`,但是默认配置也提供对常用日志的支持，如：Java Util Logging、Log4J、Log4J2和Logback。每种Logger都可以通过配置实用`控制台`或者`文件`输出日志内容

### 格式化日志
默认日志输出格式：
```
2016-04-13 08:23:50.120  INFO 37397 --- [      main] org.hibernate.Version    : HHH000412: Hibernate Core {4.3.11.Final}
```
输出内容元素具体如下：

- 时间日期 — 精确到毫秒
- 日志级别 — ERROR, WARN, INFO, DEBUG or TRACE
- 进程ID
- 分隔符 — `---` 标识实际日志的开始
- 线程名 — 方括号括起来（可能会截断控制台输出）
- Logger名 — 通常使用源代码的类名
- 日志内容

### 日志输出
#### 控制台输出
默认配置了`ERROR`、`WARN`和`INFO`级别的日志输出到控制台
可以通过两种方式切换日志级别：
- 在运行命令道加入`--debug`标志，如：`$ java -jar myapp.jar --debug`
- 在`application.properties`中配置`debug=true`，该属性值为true时，核心Logger（包含嵌入式容器、Hibernate、Spring）会输出更多内容。

#### 文件输出
默认配置只会输出到控制台，并不会记录到文件中，但通常生产环境使用时都需要以文件方式记录。
若要增加文件输出，需要在`application.properties`中配置`logging.file`或者`logging.paths`属性。
- `logging.file`，设置文件，可以是绝对路径，也可以是相对路径。如：`logging.file=my.log`
- `logging.path`，设置目录，会在该目录下创建spring.log文件，并写入日志内容，如：`logging.path=/var/log`
-
\* 日志文件会在10Mb大小的时候被截断，产生新的日志文件，默认级别为：ERROR、WARN、INFO \*

### 日志级别控制
在`application.properties`中进行日志记录的级别控制。

配置格式：`logging.level.*=LEVEL`
- `logging.level`：日志级别控制前缀，*为包名或Logger名
- `LEVEL`：选项`TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, `FATAL`, `OFF`

举例：
- `logging.level.com.demoapp=DEBUG`：`com.demoapp`包下所有class以DEBUG级别输出
- `logging.level.root=WARN`：root日志以WARN级别输出

### 自定义日志配置
由于日志服务一般都在ApplicationContext创建前就初始化了，它并不是必须通过Spring的配置文件控制。因此通过系统属性和传统的Spring Boot外部配置文件依然可以很好的支持日志控制和管理。

根据不同的日志系统，你可以按如下规则组织配置文件名，就能被正确加载：
- Logback：`logback-spring.xml`, `logback-spring.groovy`, `logback.xml`, `logback.groovy`
- Log4j：`log4j-spring.properties`, `log4j-spring.xml`, `log4j.properties`, `log4j.xml`
- Log4j2：`log4j2-spring.xml`, `log4j2.xml`
- JDK (Java Util Logging)：`logging.properties`

Spring Boot官方推荐优先使用带有`-spring`的文件名作为你的日志配置（如使用`logback-spring.xml`，而不是`logback.xml`）

### 自定义输出格式
在Spring Boot中可以通过在application.properties配置如下参数控制输出格式：
- `logging.pattern.console`：定义输出到控制台的样式（不支持JDK Logger）
- `logging.pattern.file`：定义输出到文件的样式（不支持JDK Logger）

## Web应用的统一异常处理
SpringBoot提供默认error映射页面。

在实际应用中，默认的错误页面对用户来说不够友好，通常需要去实现我们自己的异常提示。
- 创建全局异常处理类：通过使用`@ControllerAdvice`定义统一的异常处理类，而不是在每个Controller中逐个定义。`@ExceptionHandler`用来定义函数针对的异常类型，最后将Exception对象和请求URL映射到`error.html`中

```java
@ControllerAdvice
class GlobalExceptionHandler {
  public static final String DEFAULT_ERROR_VIEW = "error";
  @ExceptionHandler(value = Exception.class)
  public ModelAndView defaultErrorHandler(HttpServletRequest req, Exception e) throws Exception {
      ModelAndView mav = new ModelAndView();
      mav.addObject("exception", e);
      mav.addObject("url", req.getRequestURL());
      mav.setViewName(DEFAULT_ERROR_VIEW);
      return mav;
  }
}
```
- 实现`error.html`页面展示：在`templates`目录下创建`error.html`，将请求的URL和Exception对象的message输出。

```html
<!DOCTYPE html>
<html>
<head lang="en">
    <meta charset="UTF-8" />
    <title>统一异常处理</title>
</head>
<body>
    <h1>Error Handler</h1>
    <div th:text="${url}"></div>
    <div th:text="${exception.message}"></div>
</body>
</html>
```

启动该应用，访问：<code>http://localhost:8080/hello</code>，可以看到错误提示页面。

通过实现上述内容之后，我们只需要在`Controller`中抛出`Exception`，当然我们可能会有多种不同的`Exception`。然后在`@ControllerAdvice`类中，根据抛出的具体`Exception`类型匹配`@ExceptionHandler`中配置的异常类型来匹配错误映射和处理。

(还有其他的内容没有技术，暂时写这么多)

## 构建RESTful API
主要使用`@Controller`、`@RestController`、`@RequestMapping`注解
- `@Controller`：修饰class，用来创建处理http请求的对象
- `@RestController`：Spring4之后加入的注解，原来在`@Controller`中返回json需要`@ResponseBody`来配合，如果直接用`@RestController`替代`@Controller`就不需要再配置`@ResponseBody`，默认返回`json`格式。
- `@RequestMapping`：配置url映射

**RESTful API具体设计如下：**

请求类型  | URL  | 功能说明 | SQL命令
--|---|---|--
GET  | /users  |  查询用户列表 | SELECT
POST  | /users |  创建一个用户 | INSERT
GET  | /users/id  |  根据id查询一个用户 | SELECT
PUT  | /users/id  |  根据id更新一个用户（全部信息） | UPDATE
PATCH | /users/id |  根据id更新一个用户（部分信息） | UPDATE
DELETE | /users/id | 根据id删除一个用户 | DELETE

User Entity：
```java
public class User {
    private Long id;
    private String name;
    private Integer age;
    // 省略setter和getter
}
```
Controller：
```java
@RestController
@RequestMapping(value="/users")     // 通过这里配置使下面的映射都在/users下
public class UserController {

    // 创建线程安全的Map
    static Map<Long, User> users = Collections.synchronizedMap(new HashMap<Long, User>());

    @RequestMapping(value="/", method=RequestMethod.GET)
    public List<User> getUserList() {
        // 处理"/users/"的GET请求，用来获取用户列表
        // 还可以通过@RequestParam从页面中传递参数来进行查询条件或者翻页信息的传递
        List<User> r = new ArrayList<User>(users.values());
        return r;
    }

    @RequestMapping(value="/", method=RequestMethod.POST)
    public String postUser(@ModelAttribute User user) {
        // 处理"/users/"的POST请求，用来创建User
        // 除了@ModelAttribute绑定参数之外，还可以通过@RequestParam从页面中传递参数
        users.put(user.getId(), user);
        return "success";
    }

    @RequestMapping(value="/{id}", method=RequestMethod.GET)
    public User getUser(@PathVariable Long id) {
        // 处理"/users/{id}"的GET请求，用来获取url中id值的User信息
        // url中的id可通过@PathVariable绑定到函数的参数中
        return users.get(id);
    }

    @RequestMapping(value="/{id}", method=RequestMethod.PUT)
    public String putUser(@PathVariable Long id, @ModelAttribute User user) {
        // 处理"/users/{id}"的PUT请求，用来更新User信息
        User u = users.get(id);
        u.setName(user.getName());
        u.setAge(user.getAge());
        users.put(id, u);
        return "success";
    }

    @RequestMapping(value="/{id}", method=RequestMethod.DELETE)
    public String deleteUser(@PathVariable Long id) {
        // 处理"/users/{id}"的DELETE请求，用来删除User
        users.remove(id);
        return "success";
    }

}
```

## 使用Redis数据库

### 引入依赖
在`pom.xml`中配置Spring Data Redis依赖关系：
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```
### 参数配置
在`application.properties`中加入Redis服务端的相关配置，具体说明如下：
```properties
# REDIS (RedisProperties)
# Redis数据库索引（默认为0）
spring.redis.database=0
# Redis服务器地址
spring.redis.host=localhost
# Redis服务器连接端口
spring.redis.port=6379
# Redis服务器连接密码（默认为空）
spring.redis.password=
# 连接池最大连接数（使用负值表示没有限制）
spring.redis.pool.max-active=8
# 连接池最大阻塞等待时间（使用负值表示没有限制）
spring.redis.pool.max-wait=-1
# 连接池中的最大空闲连接
spring.redis.pool.max-idle=8
# 连接池中的最小空闲连接
spring.redis.pool.min-idle=0
# 连接超时时间（毫秒）
spring.redis.timeout=0
```
其中spring.redis.database的配置通常使用0即可，Redis在配置的时候可以设置数据库数量，默认为16，可以理解为数据库的schema
