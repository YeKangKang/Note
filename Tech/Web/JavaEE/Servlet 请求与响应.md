---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "Web", "Servlet", "HTTP"]
topics: ["请求参数", "请求头", "响应编码", "重定向", "文件下载"]
source: ["v1.0.0 / Day23_2"]
---

# Servlet 请求与响应

同一张表单里，用户名通常只有一个值，勾选的兴趣可能有多个值。读取时先选对参数方法，写回时再根据内容选择字符流或字节流。

## `HttpServletRequest` · 客户端请求对象

`HttpServletRequest` 是服务器在调用 `doGet()` 或 `doPost()` 方法时自动传入的参数对象，**内部封装了客户端请求的全部信息**，如：路径、请求参数、请求头、请求方式、IP 等。

### 获取请求参数

| 方法                            | 返回类型                   | 用途                     |
|---------------------------------|----------------------------|--------------------------|
| **`getParameter(String)`**     | `String`                  | 获取单个字段值           |
| **`getParameterValues(String)`** | `String[]`                | 获取多值字段（如复选框） |
| **`getParameterMap()`**        | `Map<String, String[]>`   | 获取所有参数             |

**读取表单参数**

在首次读取请求体参数前设置编码。复选框未提交时，`getParameterValues` 可能返回 `null`。

```java
// 设置字符集防止乱码
req.setCharacterEncoding("UTF-8");

// 方法 1: 获取单值参数
String username = req.getParameter("username");
// 方法 2: 获取多值参数
String[] hobbies = req.getParameterValues("hobby");
// 方法 3: 获取所有请求参数
Map<String, String[]> paramMap = req.getParameterMap();
```

### 获取请求信息

| 方法                    | 说明                       |
| ----------------------- | -------------------------- |
| **`getRequestURI()`**   | 获取 URI 路径部分 `/xx/yy` |
| **`getRequestURL()`**   | 获取请求 URL（不含查询字符串）               |
| **`getMethod()`**       | 获取请求方式（GET/POST）   |
| **`getHeader(String)`** | 获取指定请求头             |
| **`getRemoteAddr()`**   | 获取连接对端的 IP，经过代理时可能是代理地址         |

## `HttpServletResponse` · 服务器响应对象

用于设置响应数据、状态码、跳转等信息，由服务器自动传入。

### 设置响应头

| 方法                             | 说明                             |
|----------------------------------|----------------------------------|
| **`setContentType(String)`**    | 设置 MIME 类型 + 编码**（推荐）** |
| **`setCharacterEncoding(String)`** | 设置字符编码**（不通知浏览器）** |
| **`setHeader(String, String)`** / **`addHeader(String, String)`** | 设置响应头**（覆盖 / 不覆盖）** |
| **`setIntHeader(String, int)`** / **`addIntHeader(String, int)`** | 设置整数类型响应头**（覆盖 / 不覆盖）** |
| **`addCookie(Cookie)`**         | 将 Cookie 发送给浏览器              |

> 推荐使用 **`setContentType("text/html;charset=utf-8")`** 统一设置响应类型与编码。

### 输出内容（文本 / 字节流）

| 方法                   | 用途                 |
|------------------------|----------------------|
| **`getWriter()`**      | 输出字符数据（文本、HTML） |
| **`getOutputStream()`** | 输出字节数据（图片）  |

> 在同一个请求处理方法中，`getWriter()` 和 `getOutputStream()` 互斥，**只能调用其中一个**。

**设置中文响应编码**

下面两段写法分别演示。应在获取 `Writer` 之前设置字符编码，按需选用其中一种。

```java
// 推荐方式：一行设置 MIME 类型 + 编码
response.setContentType("text/html;charset=utf-8");
response.getWriter().write("中文测试");

// 不推荐方式：分步设置，易遗漏
response.setCharacterEncoding("utf-8");
response.setHeader("content-type", "text/html;charset=utf-8");
response.getWriter().write("中文测试");
```

### 状态码 & 重定向

| 方法                       | 用途                           |
| -------------------------- | ------------------------------ |
| **`setStatus(int)`**       | 设置状态码（如 200、302）      |
| **`sendRedirect(String)`** | 临时重定向，浏览器重新发起请求 |

**重定向请求**

下面两段分别演示。`sendRedirect` 会提交响应，手写 302 和 `Location` 只展示客户端可见的关键字段。

```java
// 浏览器将自动重新请求指定路径
res.sendRedirect("/demo1/getImg");

// 等价于：
res.setStatus(302);
res.setHeader("Location", "/demo1/getImg");
```

## 文件下载（课堂片段）

> 此例只演示读写流程。实际下载接口应按有权限访问的文件标识查找资源，避免将请求参数直接用作文件路径和响应头。还需处理路径为空、文件不存在和读取异常，并确保输入流关闭。

```java
// 1. 获取请求参数中文件名
String fileName = req.getParameter("file-name");

// 2. 获取文件在服务器的真实路径
ServletContext context = getServletContext();
String realPath = context.getRealPath(fileName);

// 3. 设置 MIME 类型与下载响应头
String mimeType = context.getMimeType(fileName);
res.setHeader("Content-type", mimeType);
res.setHeader("Content-disposition", "attachment;filename=" + fileName);

// 4. 使用字节流完成文件读取与写出
BufferedInputStream bis = new BufferedInputStream(new FileInputStream(realPath));
OutputStream os = res.getOutputStream();
byte[] buffer = new byte[1024];
int len;
while ((len = bis.read(buffer)) != -1) {
    os.write(buffer, 0, len);
}
os.close();
bis.close();
```

**相关笔记**　[Servlet 映射与生命周期](Servlet%20映射与生命周期.md) · [Cookie 与会话管理](Cookie%20与会话管理.md) · [Web 请求与 URL](Web%20请求与%20URL.md)
