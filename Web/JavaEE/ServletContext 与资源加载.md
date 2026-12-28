---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "Web", "Servlet"]
topics: ["应用作用域", "初始化参数", "共享属性", "getRealPath", "类路径资源"]
source: ["v1.0.0 / Day24_2"]
---

# ServletContext 与资源加载

所有用户共用的配置可以放在应用上下文里。读取配置文件时，先分清它位于 Web 应用根目录还是类路径，再决定从哪里打开输入流。

## ServletContext 概述

一个 Web 应用在同一 JVM 中通常有一个 `ServletContext`，在应用启动时初始化，停止时销毁。这个应用的 Servlet 可以用它读取配置、共享属性和加载资源。

把页面标题等公共配置放在应用范围内，把用户登录状态放在会话里。多个应用部署在同一台 Tomcat 上时，各自拥有独立的上下文。

## InitParameter（初始化参数）

初始化参数存储在 `web.xml` 文件中，使用 `<context-param>` 标签声明，这些参数在 Web 容器启动时被初始化到 `ServletContext` 对象中。

- **共享参数：** `InitParameter` 对当前应用内的组件可见，但主要用于 Web 容器的配置和参数设置。
- **不可修改（只读）：** 在初始化后，任何成员都无法修改 `InitParameter`。

> `InitParameter` 常用于存储配置信息，如数据库连接、路径设置等。

**示例：**

```xml
<context-param>
    <param-name>paramName</param-name>	<!-- InitParameter 名称（键） -->
    <param-value>paramValue</param-value>	<!-- InitParameter 值 -->
</context-param>
```

## Attribute（全局属性）

应用可以用名称存取属性。并发修改共享对象时，要考虑线程安全。

- **数据共享：** `Attribute` 主要用于 同一应用内各功能之间的数据共享。
- **可修改：** 应用运行过程中，应用内的组件都可以对 `Attribute` 进行修改。

## 常用 API

### 添加/获取全局属性

| 方法                                            | 描述                    |
| ----------------------------------------------- | ----------------------- |
| **`void`** `setAttribute(String, Object)`       | 添加/修改全局属性键值对 |
| **`Object`** `getAttribute(String)`             | 获取全局属性值          |
| **`void`** `removeAttribute(String)`            | 移除指定的全局属性      |
| **`Enumeration<String>`** `getAttributeNames()` | 获取所有键的枚举        |

> 全局属性在 当前应用中可见，应用内组件都可以**访问和修改**。

### 获取初始化参数

| 方法                                                | 描述                       |
| --------------------------------------------------- | -------------------------- |
| **`String`** `getInitParameter(String)`             | 获取初始化参数的值         |
| **`Enumeration<String>`** `getInitParameterNames()` | 获取所有初始化参数键的枚举 |

> 初始化参数在 `web.xml` 中声明，Web 容器启动后初始化并加载到 `ServletContext` 对象中，**全局可见但无法再次修改**。

### 资源加载 & 路径

| 方法                                            | 描述                                 |
| ----------------------------------------------- | ------------------------------------ |
| **`String`** `getRealPath(String)`              | 获取文件或目录的**绝对路径**         |
| **`URL`** `getResource(String)`                 | 获取指定路径资源的 **URL 对象**      |
| **`InputStream`** `getResourceAsStream(String)` | 获取指定路径资源的**输入流**         |
| **`Set<String>`** `getResourcePaths(String)`    | 获取指定目录下所有资源的**路径集合** |

## 资源加载

`ServletContext` 从 Web 应用根目录查找以 `/` 开头的资源。应用以未解压的 WAR 运行时，`getRealPath` 可能返回 `null`。只需读取内容时，可以直接取流并检查资源是否存在。

### 通过 `getRealPath` 获取资源绝对路径

```java
String realPath = getServletContext().getRealPath("/WEB-INF/classes/config.properties");
InputStream is = new BufferedInputStream(new FileInputStream(realPath));	// 通过绝对路径创建资源流
```

### 通过 `getResourceAsStream` 获取资源流

```java
InputStream is = getServletContext().getResourceAsStream("/WEB-INF/classes/config.properties");	// 直接获取资源流
```

### 通过类加载器获取资源流

```java
InputStream is = getClass().getClassLoader().getResourceAsStream("config.properties");
```

> `ClassLoader.getResourceAsStream` 从类路径查找，资源名通常不带开头的 `/`。读取完成后要关闭输入流。

**相关笔记**　[Cookie 与会话管理](Cookie%20与会话管理.md) · [Tomcat 与 Web 应用部署](Tomcat%20与%20Web%20应用部署.md)
