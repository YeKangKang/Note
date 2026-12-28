---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "Web", "Servlet", "HTTP"]
topics: ["Cookie 作用域", "Max-Age", "JSESSIONID", "HttpSession", "会话超时"]
source: ["v1.0.0 / Day24_1"]
---

# Cookie 与会话管理

关闭浏览器后再打开，登录状态还在吗？先看浏览器是否仍会发送会话标识，再看服务端对应的会话是否还有效。这两个期限分别控制。

## 会话概念

一次登录和后续访问可能跨越多个 HTTP 请求。要把这些请求关联起来，常见做法是让浏览器保存会话标识，由服务器据此找到会话数据。

- **Cookie** 由浏览器保存，匹配条件满足时随请求发送。
- **Session** 在服务端保存会话数据。Servlet 容器常用名为 `JSESSIONID` 的 Cookie 传递会话标识。

同一个浏览器的多个标签页可能共用会话。会话标识也需要保护。

## Cookie

### 概念
`Cookie` 是一种 **客户端会话技术**，本质上是由服务器发送并保存在浏览器中的一小段文本数据。浏览器会按域、路径、有效期及安全属性等条件决定是否发送这些数据，用于识别用户身份和记录用户状态。

- **生命周期：**生命周期默认为会话，可通过 `setMaxAge` 设置过期时间。
- **唯一性：**同 `(name, path, domain)` 的 `Cookie` 只能有一个，后者覆盖前者。
- **作用域：**`Cookie` 的作用域由 `Path` 和 `Domain` 决定，浏览器还会检查有效期等条件。

> 浏览器和服务器的每次请求可以携带多个 `Cookie`，每个 `Cookie` 保存一对键值对。

### 常用 Cookie API

| 方法                                  | 描述                                   |
| ------------------------------------- | -------------------------------------- |
| **`Cookie[]`** `getCookies()`         | `HttpServletRequest` 获取所有 `Cookie` |
| **`void`** `addCookie(Cookie)`        | `HttpServletResponse` 添加 `Cookie`    |
| **`Cookie`** `Cookie(String, String)` | 创建 `Cookie` 对象                     |
| **`String`** `getName()`              | 获取 `Cookie` 名称                     |
| **`String`** `getValue()`             | 获取 `Cookie` 值                       |
| **`void`** `setValue(String)`         | 设置 `Cookie` 值                       |
| **`void`** `setPath(String)`          | 设置 `Cookie` 作用路径                 |
| **`String`** `getPath()`              | 获取 `Cookie` 路径                     |
| **`void`** `setMaxAge(int)`           | 设置 `Cookie` 生命周期（秒）           |
| **`int`** `getMaxAge()`               | 获取 `Cookie` 生命周期                 |

### 删除 Cookie
通过创建一个过期的 Cookie，使其 `name`、`path`、`domain` 与目标 Cookie 相同，并发送给客户端替换目标 Cookie。

```java
Cookie c = new Cookie("cName", "");	// 用于替换目标 Cookie
c.setMaxAge(0);  // 设置过期
response.addCookie(c);  // 发送给客户端，客户端会自动删除过期 Cookie
```

## Session

### 概念
**`Session`** 存储在服务器端，用于在多个请求之间保持会话状态。通过唯一的 `Session ID` 区分不同会话。

- **生命周期：** 课程示例按 30 分钟空闲超时说明，实际取决于应用和容器配置。`setMaxInactiveInterval` 的单位为秒。
- **唯一对应：** 每个会话通过浏览器端的唯一 `Session ID` 区分。

> Session 通常会在第一次会话时发送一个名为 `JSESSIONID` 的 Cookie 给浏览器来区分不同的会话。

### 常用 Session API

| 方法                                      | 描述                                                        |
| ----------------------------------------- | ----------------------------------------------------------- |
| **`HttpSession`** `getSession()`          | `HttpServletRequest` 获取 `Session` 对象，不存在则创建      |
| **`HttpSession`** `getSession(false)`     | `HttpServletRequest` 获取 `Session` 对象，不存在返回 `null` |
| **`void`** `setAttribute(String, Object)` | 存储/更新数据到 `Session`                                   |
| **`Object`** `getAttribute(String)`       | 从 `Session` 获取数据                                       |
| **`void`** `removeAttribute(String)`      | 从 `Session` 删除数据                                       |
| **`String`** `getId()`                    | 获取当前 `Session` ID                                       |
| **`void`** `setMaxInactiveInterval(int)`  | 设置最大非活动时间                                          |
| **`int`** `getMaxInactiveInterval()`      | 获取最大非活动时间                                          |
| **`void`** `invalidate()`                 | 使当前 `Session` 失效                                       |

### Cookie 有效期与服务端超时
**反例**　下面尝试把会话标识保留两天。即便浏览器仍发送它，服务端会话也可能因超时或调用 `invalidate()` 而失效。手动重发 Cookie 还可能与容器设置的路径或安全属性不一致。

```java
HttpSession session = req.getSession();
Cookie c = new Cookie("JSESSIONID", session.getId());	// 制作一个用于替换 SessionID 的 Cookie
c.setMaxAge(60 * 60 * 24 * 2);  // 设置生命周期为两天
response.addCookie(c);
```

> 参阅 [MDN 的 Cookie 说明](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies) 和 [Servlet 规范的会话超时说明](https://jakarta.ee/specifications/servlet/6.0/jakarta-servlet-spec-6.0#session-timeouts)。

**相关笔记**　[Servlet 请求与响应](Servlet%20请求与响应.md) · [ServletContext 与资源加载](ServletContext%20与资源加载.md)
