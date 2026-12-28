---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Web", "HTTP"]
topics: ["B/S 与 C/S", "URL", "静态资源", "动态资源", "HTTP 状态码"]
source: ["v1.0.0 / Day22_1", "v1.0.0 / Day23_1"]
---

# Web 请求与 URL

访问 `http://localhost:8080/shop/login?name=Tom` 时，浏览器先连接 `localhost:8080`，再请求路径 `/shop/login`。读响应时先看状态码，就能区分找不到资源、请求方法不受支持和服务端出错。

## B/S 与 C/S 架构对比

### C/S（Client / Server）架构

- 客户端通常为桌面应用程序，直接与服务器通信
- 更依赖客户端能力与资源，部署成本较高

### B/S（Browser / Server）架构

Web 编程采用 B/S 通信模式，通过浏览器访问服务器资源：

- 浏览器通过 URL 向服务器发送 HTTP 请求（request）
- 服务器响应请求，返回所需资源（response）
- 使用的协议为 HTTP（超文本传输协议）

> B/S 是 C/S 的一种形式，浏览器承担客户端的角色。

## URL 基本结构

URL（Uniform Resource Locator，统一资源定位符）用于唯一表示互联网上的资源位置。

### URL 的常见写法

```text
协议://域名:端口号/资源路径?参数=值
```

- **`协议`**：资源传输所使用的协议，如 HTTP、HTTPS、FTP 等
- **`主机名或 IP`**：服务器的网络地址（如 `google.com`），由 DNS 解析为 IP
- **`端口号`**：通信端口，HTTP 默认为 80，可自定义如 8080、8000 等
- **`资源路径`**：服务器上的资源位置，例如从站点根开始的 `/page/login.html`
- **`?参数=值`**：客户端传递给服务器的参数，常用于表单提交、查询等（如 `?name=Tom`）

> 浏览器访问的是 URL，但只有其中的“域名”部分会被 DNS 解析为 IP 地址

## 静态资源与动态资源

Web 资源按响应方式可分为静态资源、动态资源：

- 静态资源：直接存储在服务器中，请求时**原样返回**，不经过程序逻辑处理【`.html`、`.css`、`.js`、图片、视频等】

- 动态资源：每次请求由服务器**动态生成内容**，通常涉及后端逻辑与数据库交互【`.jsp`、Servlet、ASP、PHP 等】

## Web 服务器

Web 服务器（Web Server）是指能够接收来自浏览器的 HTTP 请求，并将网页资源（包括静态和动态内容）响应给客户端的软件系统。以 Java Web 为例，Tomcat 还提供 Servlet 容器，负责调用应用中实现了相应接口的组件。

- **`Tomcat`**：轻量级服务器，支持 Servlet 和 JSP 规范；
- `WebLogic`、`WebSphere`、`JBoss`：支持完整 JavaEE 企业级规范，适用于大型项目部署。

## 常见 HTTP 状态码

| 状态码 | 状态名称            | 解释                         |
| ------ | ------------------- | ---------------------------- |
| **200** | `OK`                | 请求成功                     |
| **302** | `Found`             | 临时重定向                   |
| **403** | `Forbidden`         | 权限不足，禁止访问           |
| **404** | `Not Found`         | 路径未找到                   |
| **405** | `Method Not Allowed`| 请求方法不被支持             |
| **500** | `Internal Server Error` | 服务器内部错误            |
| **503** | `Service Unavailable`   | 服务不可用（如宕机、重启中） |

**相关笔记**　[Tomcat 与 Web 应用部署](Tomcat%20与%20Web%20应用部署.md) · [Servlet 映射与生命周期](Servlet%20映射与生命周期.md)
