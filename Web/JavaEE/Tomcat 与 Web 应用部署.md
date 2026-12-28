---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "Web", "Tomcat"]
topics: ["端口配置", "WAR", "WEB-INF", "IDEA 部署", "应用上下文路径"]
source: ["v1.0.0 / Day22_2"]
---

# Tomcat 与 Web 应用部署

Tomcat 启动了，访问项目却返回 404，先核对端口、应用上下文路径和应用内路径。比如 `/shop/login` 中，若应用挂载在 `/shop`，交给应用匹配的路径就是 `/login`。

## Tomcat 服务器

Tomcat 是一个开源的轻量级 Web 服务器，支持 JavaEE 中部分规范，如 `Servlet`、`JSP`、`EL 表达式` 等。课程用它在本机部署和调试 Java Web 应用。

> 每新建一个 Web 项目时，可复制一份 Tomcat 压缩包并解压，将解压目录配置到 IDEA 或其他 IDE 中使用。

### Tomcat 目录

| 目录名     | 作用说明 |
|------------|----------|
| `bin/`     | 启动/关闭脚本等（如 `startup.sh`、`shutdown.bat`） |
| `conf/`    | 全局配置（如端口、编码、权限）含 Tomcat 自带的：`server.xml`、`web.xml`、`tomcat-users.xml` 等 |
| `lib/`     | 运行依赖的 jar 包 |
| `webapps/` | Web 应用部署目录（默认扫描） |
| `logs/`    | 运行日志输出 |
| `work/`    | 缓存目录（如 JSP 编译生成的 Servlet 文件） |
| `temp/`    | 临时文件目录 |
| 其他文件   | 如 `LICENSE`、`README` 为附属说明文档，可忽略 |

> 版本提示见 [Tomcat 10 迁移说明](https://tomcat.apache.org/migration-10.html)。Tomcat 9 使用 `javax.servlet`，Tomcat 10 起使用 `jakarta.servlet`。示例的依赖、导入和容器版本需要匹配。

## Tomcat 启动

- Tomcat 启动方式：运行 `startup.sh`（或 `.bat`）脚本，关闭用 `shutdown.sh`

- 课程中出现的端口如下。实际监听哪些端口要看 `conf/server.xml` 和连接器是否启用。
  - `8005`：关闭端口（接收 shutdown 命令）

  - `8080`：主 HTTP 服务端口

  - `8009`：AJP 连接器端口（与 Apache 协作用）

> 若多个 Tomcat 实例绑定同一端口，将出现端口冲突错误

## Web 项目

Web 项目可打包为 `.war` 文件部署到 Tomcat 的 `webapps/` 下，Tomcat 启动时会自动识别并运行该项目。

开发阶段通过 IDE（如 IDEA）配置本地 Tomcat 并绑定运行配置后，可无需手动打包 `.war`，IDEA 会构建临时部署结构并挂载至虚拟目录运行。

### 传统项目的资源结构

```text
MyWebProject/
├── src/                  → Java 源码目录（如 Servlet、Listener 等）
│   └── com/example/...
├── web/                  → Web 根目录（部署后的公开访问起点）
│   ├── index.jsp         → 首页页面
│   ├── static/           → 静态资源目录（JS/CSS/图片）
│   └── WEB-INF/          → 私有资源目录（不可被客户端直接访问）
│       ├── web.xml       → 部署描述符
│       ├── lib/          → 第三方依赖（非 Maven 项目）
│       └── classes/      → 编译输出目录（自动生成）
└── pom.xml / build.xml   → 构建工具配置文件
```

- **`src/`：**源码目录，仅用于开发维护，不参与直接部署
- **`web/`：**Web 根目录，部署入口
  - **静态资源：**静态资源应放在 `web/` 根目录或其子目录中（如 HTML、CSS、JS、图片）
  - **`WEB-INF/`：**私有资源目录，<u>**不可被客户端直接请求访问**</u>，包含：
    - `web.xml`：配置 Servlet、Filter、Listener 等
    - `classes/`：编译生成的 `.class` 文件
    - `lib/`：需要随应用部署的依赖，使用 Maven 时通常由打包插件放入

> 现代 Maven Web 项目采用标准目录结构，**`web/` 被规范为 `src/main/webapp/`**，其中包含 `WEB-INF/web.xml` 等配置文件。**项目源码和资源也被明确划分为 `main` 和 `test` 两个部分**，确保构建过程清晰、规范。

## IDEA 中配置 Tomcat

以课上配置了构建步骤的本地 Tomcat 为例，点击 Run 后的流程如下。

1. **将项目打包为标准的 Web 应用结构**（含 `WEB-INF` 等），并放入 Maven 管理的 `target/` 目录（或自定义输出目录）
2. 将此结构映射为 Tomcat 的虚拟部署目录（Application Context）

> 核对运行配置中的 Application Context。例如端口为 `8080`、应用路径为 `/shop`，可从 `http://localhost:8080/shop/` 开始检查。

**相关笔记**　[Web 请求与 URL](Web%20请求与%20URL.md) · [Servlet 映射与生命周期](Servlet%20映射与生命周期.md) · [ServletContext 与资源加载](ServletContext%20与资源加载.md)
