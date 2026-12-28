---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "SpringMVC", "HTTP"]
topics: ["视图解析器", "ResponseBody", "消息转换器", "REST", "RestController", "PathVariable"]
source: ["v1.0.0 / Day34_1", "v1.0.0 / Day34_2"]
---

# 视图、响应体与 REST 接口

Controller 返回同一个字符串，为什么有时打开页面，有时直接显示文字？关键在于返回值由视图解析器还是消息转换器处理。再用用户资源的增删改查对照 REST 路径和请求方法。

## 响应概述

在 SpringMVC 中，**响应是服务器处理请求后返回给客户端的内容**，可能包括页面跳转、JSON 数据、文件流、状态码等。Controller 方法的响应行为由**返回值类型与是否使用注解（如 `@ResponseBody`）共同决定**。

常见响应方式：

- **视图响应**：返回 `String` 类型视图名，交由 **视图解析器** 拼接路径并跳转到对应页面资源
- **对象数据响应**：使用 `@ResponseBody` 等声明，让 **消息转换器** 把对象写入响应体，例如输出 JSON

> 通常返回值即为响应结果（`void` 除外）。大多数响应通过**视图解析器**或**消息转换器**处理，少数如文件下载、状态码设置等由控制器方法自行处理响应内容。

## 视图响应

当 Controller 方法返回值为 `String`，且未加 `@ResponseBody`（即未指示用消息转换器处理）时，Spring MVC 默认将其视为**逻辑视图名**，交由视图解析器处理。

以 `InternalResourceViewResolver` 为例，解析器把逻辑视图名与配置的 **前缀** 和 **后缀** 拼接成页面路径。

> **实际视图名** = 视图解析器前缀 + **逻辑视图名** + 视图解析器后缀

```java
@RequestMapping("/home")
public String home() {
    return "index"; // 由视图解析器拼接生成实际页面路径（如 /WEB-INF/views/index.jsp）
}
```

### 配置视图解析器

视图解析器属于 **SpringMVC 的组件**，用于拼接逻辑视图名为完整路径并跳转页面。一个 MVC 容器中可以注册多个视图解析器，SpringMVC 会按照优先级顺序依次调用，并使用第一个成功解析的视图资源。

常见视图解析器：

- `InternalResourceViewResolver`：拼接 JSP 路径
- `ThymeleafViewResolver`：用于 Thymeleaf 模板引擎

#### XML 配置方式（`spring-mvc.xml`）

```xml
<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
    <property name="prefix" value="/WEB-INF/views/" /> <!-- 前缀 -->
    <property name="suffix" value=".jsp" /> <!-- 后缀 -->
</bean>
```

#### 配置类方式（`SpringMvcConfig`）

```java
@Bean
public InternalResourceViewResolver viewResolver() {
    InternalResourceViewResolver resolver = new InternalResourceViewResolver();
    resolver.setPrefix("/WEB-INF/views/"); // 前缀
    resolver.setSuffix(".jsp");	// 后缀
    resolver.setOrder(0); // 数字越小，优先级越高
    return resolver;
}
```

> 在注册了多个视图解析器的情况下，可通过 `setOrder()` 方法控制优先级。

## 对象数据响应（`@ResponseBody`）

`@ResponseBody` 让返回值跳过视图解析器，由匹配的 **消息转换器（HttpMessageConverter）** 写入响应体。字符串可以直接作为文本返回。若要把 POJO、集合或数组输出成 JSON，手动配置 MVC 时应检查以下几项。

- **引入依赖**：如 `jackson-databind`

- **启用注解驱动**：`@EnableWebMvc` / `<mvc:annotation-driven />`

```java
@RequestMapping("/getPOJO")
@ResponseBody // 返回对象数据，自动序列化为 JSON
public User getPOJO() {
    return new User("Yuheng", 9999);
}
```

> `@RequestBody` 与 `@ResponseBody` 都会触发消息转换机制，用于对象与 JSON 的自动序列化 / 反序列化。

## REST 风格概述

REST（Representational State Transfer）是一种接口设计风格，强调通过统一、语义明确的方式使用 HTTP 协议操作资源。下面的前后端分离示例使用 JSON 表示资源。

REST 风格以 **URI 表示资源**，以 **请求方法（如 GET、POST、PUT、DELETE）表达操作行为**，避免在 URL 中使用动词暴露操作意图。

- **URI（统一资源标识符）**：用于标识资源集合或其中的单个资源

- **请求方法**：表示客户端意图的 HTTP 动作（如 `GET`/`POST`/`PUT`/`DELETE` 等）
- **命名建议**：URI 使用**资源名复数形式**，避免动词式命名（如 `/users`）

| URI 路径   | 请求方法 | 操作说明     |
| ---------- | -------- | ------------ |
| `/users`   | GET      | 查询所有用户 |
| `/users/1` | GET      | 查询指定用户 |
| `/users`   | POST     | 新增用户     |
| `/users/1` | PUT      | 更新用户     |
| `/users/1` | DELETE   | 删除用户     |

## RESTful 接口实现（`@RequestMapping` + `@PathVariable`）

RESTful 用于描述符合 REST 风格的接口实现，通常在**类上用 `@RequestMapping` 定义统一 URI 前缀**，**方法上通过请求类型注解映射具体操作**。

```java
@Controller("userController")
public class UserController {

    @RequestMapping(value = "/users/{id}", method = RequestMethod.PUT) // 处理 PUT 请求
    @ResponseBody
    public String update(@PathVariable("id") int id, @RequestBody User userUpdate) { ... }
}
```

- **`@RequestMapping(value = ..., method = ...)`**
  - **`value`**：**映射路径**，可使用 `{}` 占位符表示路径变量
  - **`method`**：**指定请求类型**，用于明确请求语义
- **`@PathVariable("id")`**
  - 将 URI 中 `{id}` 的值绑定到方法参数
  - 启用 `-parameters` 编译参数可省略名称

## REST 开发常用注解参考

| 注解                                  | 说明                                                      |
| ------------------------------------- | --------------------------------------------------------- |
| **`@RestController`**                 | 组合 `@Controller` 与 `@ResponseBody`，返回值交给消息转换器写入响应体    |
| **`@RequestMapping`**                 | 可用于类上统一定义 URI 前缀，或通过 `method` 指定请求类型 |
| **`@GetMapping` / `@PostMapping` 等** | 请求方法语义注解，简化传统 `@RequestMapping` 写法         |
| **`@PathVariable`**                   | 绑定 URI 中的路径变量到方法参数                           |
| **`@RequestBody`**                    | 接收请求体中的 JSON 数据                                  |

```java
@RestController("userController") // @Controller + @ResponseBody
@RequestMapping("/users")
public class UserController {

    @PutMapping("/{id}") // 语义化请求映射
    public String update(@PathVariable("id") int id, @RequestBody User userUpdate) { ... }
}
```

**相关笔记**　[请求映射与参数绑定](请求映射与参数绑定.md) · [DispatcherServlet 与容器分工](DispatcherServlet%20与容器分工.md)
