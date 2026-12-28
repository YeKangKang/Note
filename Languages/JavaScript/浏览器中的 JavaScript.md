---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["JavaScript", "Web"]
topics: ["脚本引入", "ECMAScript", "DOM", "BOM", "输入输出", "编译与解释"]
source: ["v1.0.0 / Day17_2", "v1.0.0 / Day18_1"]
---

# 浏览器中的 JavaScript

把脚本引入网页后，JavaScript 引擎执行代码，浏览器提供访问页面、弹出对话框等接口。调试时要分清脚本何时运行，以及运行时能访问哪些页面元素。

## JavaScript 简介

在浏览器里，JavaScript 可以响应点击、校验表单、读写页面内容。

- **执行方式**：浏览器内置引擎负责解析和执行脚本，开发者可以直接在 HTML 中引入源码。
- **用途广泛**：最初用于表单验证，后发展为网页特效、服务器端（Node.js）、桌面程序等

## HTML / CSS / JS 关系

- `HTML`：定义页面的**结构与语义**
- `CSS`：负责**样式与视觉**呈现
- `JavaScript`：实现**交互逻辑**与**功能行为控制**

三者相互配合，共同构成现代网页。

## 浏览器执行机制

浏览网页时，以下两个组件配合工作。

| 组件       | 说明                                                         |
|------------|--------------------------------------------------------------|
| 渲染引擎（内核） | 负责解析 HTML、CSS 并绘制页面                               |
| JavaScript 引擎 | 负责解析和执行 JS 脚本（如 V8、SpiderMonkey）             |

> 普通内嵌脚本会在 HTML 解析器遇到它时执行。若脚本访问写在后面的元素，此时页面中可能还找不到它。

## JavaScript 的组成

编写浏览器脚本时，需要区分语言本身与浏览器提供的接口。

| 组成部分     | 说明 |
|--------------|------|
| `ECMAScript` | JS 的语法规范和语言标准（如变量、函数、控制语句等） |
| `DOM` | **文档对象模型** (Document Object Model)，用于操作网页中的 HTML 元素 |
| `BOM` | **浏览器对象模型** (Browser Object Model)，用于与浏览器窗口交互，如弹窗、跳转等 |

## JS 代码的书写位置

JavaScript 可以出现在 HTML 的以下位置：

### 行内式

将 JS 写在 HTML 标签的事件属性中：

```html
<button onclick='alert("Hi")'>点击</button>
```

- 这里 HTML 属性用了单引号，JavaScript 字符串用了双引号，避免过早截断属性值。
- 仅适用于非常简短的逻辑代码

### 内嵌式（script 标签）

通过 `<script>` 标签直接书写 JS 代码：

```html
<script>
  console.log("页面加载");
</script>
```

- `<script>` 可写在 `<head>` 或 `<body>` 中
- 内嵌的普通脚本加 `defer` 无效。如果要访问尚未解析的元素，可以移动脚本或监听 `DOMContentLoaded`。
- 放在 `</body>` 前时，前面的 HTML 已经解析完毕。

### 外部文件（推荐）

将 JS 独立至 `.js` 文件中，再通过 `src` 引入：

```html
<script src="main.js"></script>
```

- 在 `head` 引用外部普通脚本，可写 `<script src="main.js" defer></script>`，使其在文档解析完成后按顺序执行。见 [MDN 脚本加载顺序](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script#defer)。
- 注意：一旦使用 `src`，标签内部的 JS 内容将被忽略

## 注释语法

与 Java 相同，JS 支持：

```javascript
// 单行注释

/*
 多行注释
*/
```

## 常用输入 / 输出方法

| 方法             | 说明                               |
|------------------|------------------------------------|
| `alert(msg)`     | 弹出警示框，常用于提示用户信息     |
| `console.log(x)` | 在浏览器开发者工具中输出调试信息   |
| `prompt(msg)`    | 弹出输入框，获取用户输入（返回字符串或 null） |

## 解释执行与即时编译

编译和解释可以出现在同一条执行路径里。以常用 Java 和 JavaScript 运行环境为例。

- **Java** 源文件通常先由 `javac` 编译为字节码。JVM 可以解释执行字节码，也可以把频繁执行的代码即时编译为机器码。
- **JavaScript** 源码可直接交给浏览器。以 V8 为例，引擎内部可以生成并解释执行字节码，也可以进行即时编译。

**相关笔记**　[HTML 文档结构与语法](../../Web/HTML/HTML%20文档结构与语法.md) · [变量与类型转换](变量与类型转换.md)
