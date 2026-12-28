---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Web", "HTML"]
topics: ["DOCTYPE", "head", "字符编码", "标签嵌套", "字符实体"]
source: ["v1.0.0 / Day12_1", "v1.0.0 / Day12_2", "v1.0.0 / Day13_2"]
---

# HTML 文档结构与语法

浏览器标签页里的标题来自 `head`，页面里看得见的标题写在 `body`。从一个完整的 HTML 文件入手，可以分清文档声明、页面配置和正文各自的作用。

## 什么是 HTML

- HTML：超文本标记语言（Hyper Text Markup Language）
- HTML 源码是纯文本，用标签标记内容的结构与语义。
- 文件扩展名通常为 `.html`，可用任何文本编辑器编写

### HTML 的特点

- 不属于编程语言，无逻辑控制结构
- 标签用于表达结构与语义（如标题、段落、列表等）
- 浏览器可识别并按语义渲染页面

### 示例标签语义

| 标签       | 语义说明       |
|------------|----------------|
| `<h1>`     | 主标题         |
| `<h2>`     | 二级标题       |
| `<p>`      | 段落           |

## HTML、CSS 和 JavaScript 的分工

| 组成层 | 作用说明                   | 对应技术  |
|--------|----------------------------|-----------|
| 结构层 | 内容结构、语义划分         | HTML      |
| 表现层 | 样式美化、字体颜色布局等   | CSS       |
| 行为层 | 动态交互、响应用户操作     | JavaScript|

- 虽然 HTML 标签也能写样式，但不推荐
- 合理分离有助于网页的可维护性与可拓展性

## HTML 文件骨架结构

`<!doctype html>` 声明文档类型，根元素 `html` 包含 `head` 和 `body`。下例保留了课程使用的 XHTML 风格写法。现代中文 HTML 页面通常写成 `<html lang="zh-CN">`。

### 示例

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
  <head>
    <meta http-equiv="Content-Type" content="text/html;charset=UTF-8">
    <title>网页标题</title>
  </head>
  <body>
    <!-- 页面可见内容 -->
  </body>
</html>
```

### 各部分含义

| 标签/部分    | 说明                                                         |
| ------------ | ------------------------------------------------------------ |
| `<!DOCTYPE html>` | 提示浏览器使用标准模式解析页面 |
| `<html>` | 根元素，`lang` 标记页面语言。普通 HTML 页面可省略示例中的 `xmlns` 和 `xml:lang` |
| `<head>`     | 页面配置区：字符集、标题、资源引用等                         |
| `<body>`     | 页面可见部分，展示用户能看到的结构和内容                     |

## 文档声明与旧版规范

现代 HTML 以 `<!doctype html>` 开头。这条声明可让浏览器使用标准模式，避免触发为旧页面保留的怪异模式。

### HTML4 与 XHTML 文档类型

旧网页的声明可能指向具体的 DTD。HTML 4.01 与采用 XML 语法的 XHTML 1.0 都有以下三种文档类型。

| 类别    | 子规范        | 特性说明 |
|---------|----------------|----------|
| HTML    | Strict         | 不允许使用表现型标签（如 `<u>`） |
|         | Transitional   | 允许使用部分表现型标签 |
|         | Frameset       | 允许使用框架等老旧标签 |
| XHTML   | Strict         | 所有标签必须小写、闭合、属性需加引号 |
|         | Transitional   | XHTML 语法 + 允许部分老标签 |
|         | Frameset       | 最宽松，允许表现型标签和框架结构 |

> 原课程使用 XHTML Frameset。阅读旧代码时要区分框架布局和 XML 的语法要求，现代 HTML 页面无需使用 Frameset。

## `<head>` 标签常见配置元素

`<head>` 标签用于声明网页配置信息，浏览器在渲染网页前会优先解析此部分内容。

### 字符集声明 `<meta charset>`

```html
<meta http-equiv="Content-Type" content="text/html;charset=UTF-8" />
```

- 告诉浏览器：接收到网页字节数据后，应以何种字符集进行解码。
- 新页面推荐保存为 UTF-8，并在文档开头写 `<meta charset="utf-8">`。
- 旧页面若以 GBK 等编码保存，却按 UTF-8 解码，即使在中文系统上也可能出现乱码。

### SEO 配置

网页中的 SEO（Search Engine Optimization，搜索引擎优化）配置有助于提升网站在搜索结果中的可见性

#### 关键词与页面描述

```html
<meta name="description" content="本网页提供食谱的查找功能" />
<meta name="keywords" content="食谱,教程,做饭,美食" />
```

- `description`：提供网页简要描述，可能作为搜索摘要展示。
- `keywords` 是旧页面常见的关键词列表，不能依赖它提升搜索排名。

#### 页面标题 `<title>`

```html
<title>京东(JD.COM) - 正品低价、品质保障、配送及时、轻松购物！</title>
```

- 显示在浏览器标签页上。
- 搜索引擎可能将它用作结果标题。

## HTML 基本语法特性

### 空白折叠（Whitespace Collapsing）

在默认的 `white-space: normal` 下，连续的普通空格会折叠，换行也会按排版规则处理。

示例：
```html
<p>test1        多空格
	换行符		tab	test2</p>
```

显示时仍会保留 `test1`、多空格、换行符、`tab` 和 `test2` 这些文字。只有它们之间的空白会发生变化。

> 需要保留换行和缩进时，可以使用 `<pre>` 或设置 `white-space: pre-wrap`。

### HTML 与 XHTML 的闭合规则

XHTML 规范要求所有标签均必须闭合：

- 普通标签用成对闭合：
  ```html
  <p>文本内容</p>
  ```
- 空标签需用 `/` 自闭合：
  ```html
  <img src="xx.jpg" />
  <meta ... />
  ```

> 普通 HTML 的 `img`、`meta` 等空元素没有结束标签，末尾的 `/` 可省略。普通元素如 `div` 则应写完整的结束标签，`<div />` 无法起到闭合作用。

## 注释与字符实体

### 注释

```html
<!-- 这是注释 -->
```

### 常见字符实体

| 实体 | 显示字符 | 名称说明 |
|------|------------|-----------|
| `&lt;` | `<` | less than（小于号） |
| `&gt;` | `>` | greater than（大于号） |
| `&amp;` | `&` | ampersand（与号） |
| `&quot;` | `"` | quotation mark（双引号） |
| `&apos;` | `'` | apostrophe（单引号，HTML5 支持） |
| `&nbsp;` |   | 不间断空格 |
| `&copy;` | © | copyright（版权符号） |

> `&nbsp;` 用于避免在空格处换行，例如 `10&nbsp;kg`。调整排版间距可使用 CSS。

**相关笔记**　[从网址到网页](从网址到网页.md) · [语义化标签与页面结构](语义化标签与页面结构.md)
