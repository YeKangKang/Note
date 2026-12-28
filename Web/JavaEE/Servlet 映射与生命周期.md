---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "Web", "Servlet"]
topics: ["URL 匹配", "web.xml", "@WebServlet", "HttpServlet", "生命周期", "并发请求"]
source: ["v1.0.0 / Day23_1", "v1.0.0 / Day23_2"]
---

# Servlet 映射与生命周期

两个用户同时请求 `/login`，容器可以让不同线程调用同一个 Servlet 实例。先看路径如何选中这个实例，再看哪些数据只能留在本次请求里。

## 容器如何匹配请求路径

假设应用部署在 `/shop`，请求 `/shop/login?name=Tom`。容器去掉应用上下文路径，用 `/login` 做 Servlet 映射。查询参数不参与匹配。

1. 先找精确映射，例如 `/login`。
2. 再找最长路径前缀，例如 `/user/*`。
3. 然后尝试扩展名映射，例如 `*.do`。
4. 最后由默认 Servlet 处理，常见用途是提供静态文件。若资源不存在，可以返回 404。

如果同时注册了 `/user/list` 和 `/user/*`，访问 `/user/list` 会命中前者。参见 [Servlet 规范第 12 章](https://jakarta.ee/specifications/servlet/6.0/jakarta-servlet-spec-6.0#mapping-requests-to-servlets)。

## Servlet 接口概述

`Servlet`（Server Applet）是 JavaEE 中的服务端组件，用于处理浏览器或客户端请求，并把处理结果写入响应。

### 按模块组织入口

课程示例把同一模块的操作集中在一个 Servlet 中。

- 使用统一的功能入口路径（如 `/login`），避免为每个子功能都注册一个新的 Servlet
- 通过请求参数（如 `/login?action=check`）在 Servlet 内部分流处理逻辑，而非将 `/login/check` 作为一个新路径注册

> 一个 Servlet 可作为某个模块的统一入口，再通过参数值判断具体子功能，提升维护性与扩展性。

## Servlet 的实现方式

### 使用 web.xml 配置映射

**Servlet 类**

```java
public class HelloServlet extends HttpServlet {
    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        System.out.println("POST method called…");
    }

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        System.out.println("GET method called…");
        resp.getWriter().write("Hello from HelloServlet!");
    }
}
```

**web.xml 配置**

```xml
<servlet>
    <servlet-name>hello</servlet-name>
    <servlet-class>com.example.demo1.HelloServlet</servlet-class>
</servlet>

<servlet-mapping>
    <servlet-name>hello</servlet-name>
    <!-- 配置多个 URL 路径映射到同一个 Servlet -->
    <url-pattern>/hello</url-pattern>
    <url-pattern>/hi</url-pattern>
    <url-pattern>/greeting</url-pattern>
</servlet-mapping>
```

- **`<servlet-name>`**：中间名，用作 URL 路径与 Servlet 类的桥梁（早期规范所需）
- **`<servlet-class>`**：映射的 Servlet 类全限定名
- **`<url-pattern>`**：URL 路径，**可配置多个路径对应同一个 Servlet**

### 使用注解配置映射（Servlet 3.0 起）

```java
/* 注解方式映射多个 URL 到当前 Servlet 类 */
@WebServlet(urlPatterns = {"/hello", "/hi", "/greeting"})
public class HelloServlet extends HttpServlet {
    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        System.out.println("POST method called…");
    }

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        System.out.println("GET method called…");
        resp.getWriter().write("Hello from HelloServlet!");
    }
}
```

**`@WebServlet()` 注解常用参数：**

| 参数名          | 作用                           | 示例                                                       |
| --------------- | ------------------------------ | ---------------------------------------------------------- |
| **`name`**      | Servlet 的名称（中间名）         | `@WebServlet(name = "hello")`                              |
| **`urlPatterns`** | 显式配置路径数组                 | `@WebServlet(urlPatterns = {"/a", "/b"})`                  |
| **`value`**     | `urlPatterns` 的简写形式         | `@WebServlet("/hello")` 或 `@WebServlet({"/a", "/b"})`     |
| **`loadOnStartup`** | 控制 Servlet 是否懒加载（默认 `-1` 懒加载，`≥0` 表示预加载） | `@WebServlet(value = "/hi", loadOnStartup = 1)`            |

> **`@WebServlet("/hello")`** 或 **`@WebServlet({"/hello", "/hi"})`** 是实际使用中更推荐的写法，它们是 `value` 参数的简写形式。

## Servlet 实现类

在实际开发中，自定义 `Servlet` 实现类通常继承 `HttpServlet`，仅重写需要的方法即可，避免实现 `Servlet` 接口的全部方法。

### 常用方法

| 方法         | 说明                   |
|--------------|------------------------|
| `doGet()`    | 处理 GET 请求（查询、页面加载） |
| `doPost()`   | 处理 POST 请求（表单提交）     |

## Servlet 生命周期

Servlet 生命周期由接口中三个核心方法控制：

- `init()`：初始化方法，**仅执行一次**
- `service()`：用于处理请求和响应，每次请求都会调用
- `destroy()`：销毁方法，容器移除实例前调用，例如应用正常停止或重新部署时

> **默认情况下，Servlet 会在首次访问时创建**（懒加载）。也可以通过在 `web.xml` 使用 `<load-on-startup>`，或在 `@WebServlet` 注解中配置，使其在服务器启动时初始化。

## 并发请求与实例字段

同一 JVM 中，同一个 Servlet 声明通常对应一个实例。多个 URL 可以映射到它，多个线程也可能同时调用它的 `service()`。

- 用户名、请求参数等放在方法的局部变量或请求属性中。
- 避免使用可变实例字段保存请求状态。否则后到的请求可能改写前一个请求正在使用的值。
- 确实需要共享可变数据时，检查访问是否线程安全。使用 `synchronized` 时尽量缩小范围，避免串行处理所有请求。

**相关笔记**　[Tomcat 与 Web 应用部署](Tomcat%20与%20Web%20应用部署.md) · [Servlet 请求与响应](Servlet%20请求与响应.md) · [ServletContext 与资源加载](ServletContext%20与资源加载.md)
