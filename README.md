# 学习笔记

每篇开头的 `topics` 列出知识点，`source` 标记原课次。部分示例是方法片段、伪代码或反例，请结合上下文阅读。

## 从问题开始

- [为什么改了形参，调用方的数组也变了？](Languages/Java/语言基础/方法与参数传递.md)
- [两个键放进同一个桶，原来的值会被覆盖吗？](Languages/Java/集合框架/Map%20与哈希表.md)
- [收到 notify 后，为什么还要检查条件？](Languages/Java/并发编程/线程同步与通信.md)
- [同名的 CSS 规则，最后哪一条生效？](Web/CSS/继承、层叠与优先级.md)
- [关闭浏览器后，登录状态还在吗？](Web/JavaEE/Cookie%20与会话管理.md)
- [两个事务同时修改数据，会发生什么？](Database/MySQL/事务与隔离级别.md)
- [Maven 从哪里找到项目依赖？](Tools/Maven/Maven%20依赖与仓库.md)
- [第二个拦截器没有放行，谁还会执行清理逻辑？](Frameworks/SpringMVC/拦截器与执行顺序.md)

## Java

| 主题 | 笔记 |
| --- | --- |
| 语言基础 | [从源码到运行](Languages/Java/语言基础/从源码到运行.md) · [变量、类型与运算符](Languages/Java/语言基础/变量、类型与运算符.md) · [流程控制](Languages/Java/语言基础/流程控制.md) · [数组与常用操作](Languages/Java/语言基础/数组与常用操作.md) · [方法与参数传递](Languages/Java/语言基础/方法与参数传递.md) |
| 面向对象 | [类、对象与封装](Languages/Java/面向对象/类、对象与封装.md) · [static 与 final](Languages/Java/面向对象/static%20与%20final.md) · [继承与抽象类](Languages/Java/面向对象/继承与抽象类.md) · [接口与多态](Languages/Java/面向对象/接口与多态.md) · [内部类与 Lambda](Languages/Java/面向对象/内部类与%20Lambda.md) |
| 常用API | [常用输入与数值工具](Languages/Java/常用API/常用输入与数值工具.md) · [字符串与拼接](Languages/Java/常用API/字符串与拼接.md) · [对象相等性与哈希](Languages/Java/常用API/对象相等性与哈希.md) · [日期时间与系统工具](Languages/Java/常用API/日期时间与系统工具.md) |
| 集合框架 | [Collection 与泛型](Languages/Java/集合框架/Collection%20与泛型.md) · [List、Set 与排序](Languages/Java/集合框架/List、Set%20与排序.md) · [Map 与哈希表](Languages/Java/集合框架/Map%20与哈希表.md) |
| 异常处理 | [异常处理与传播](Languages/Java/异常处理/异常处理与传播.md) |
| 并发编程 | [线程与线程池](Languages/Java/并发编程/线程与线程池.md) · [线程同步与通信](Languages/Java/并发编程/线程同步与通信.md) |
| IO | [文件与目录遍历](Languages/Java/IO/文件与目录遍历.md) · [字节流、字符流与资源管理](Languages/Java/IO/字节流、字符流与资源管理.md) · [缓冲、编码与对象流](Languages/Java/IO/缓冲、编码与对象流.md) |
| 网络编程 | [TCP 与 Socket 通信](Languages/Java/网络编程/TCP%20与%20Socket%20通信.md) |
| JVM | [JVM 栈与堆](Languages/Java/JVM/JVM%20栈与堆.md) |

## 浏览器与 Web 应用

| 主题 | 笔记 |
| --- | --- |
| HTML | [从网址到网页](Web/HTML/从网址到网页.md) · [HTML 文档结构与语法](Web/HTML/HTML%20文档结构与语法.md) · [语义化标签与页面结构](Web/HTML/语义化标签与页面结构.md) · [图片、链接与多媒体](Web/HTML/图片、链接与多媒体.md) · [表单与控件](Web/HTML/表单与控件.md) |
| CSS | [CSS 规则与基础选择器](Web/CSS/CSS%20规则与基础选择器.md) · [属性选择器、伪类与伪元素](Web/CSS/属性选择器、伪类与伪元素.md) · [继承、层叠与优先级](Web/CSS/继承、层叠与优先级.md) · [盒模型与边框](Web/CSS/盒模型与边框.md) · [文档流、浮动与变换](Web/CSS/文档流、浮动与变换.md) · [待办](Web/CSS/待办.md) |
| JavaScript | [浏览器中的 JavaScript](Languages/JavaScript/浏览器中的%20JavaScript.md) · [变量与类型转换](Languages/JavaScript/变量与类型转换.md) · [运算符与短路求值](Languages/JavaScript/运算符与短路求值.md) · [分支与循环](Languages/JavaScript/分支与循环.md) · [数组与对象](Languages/JavaScript/数组与对象.md) · [函数与参数](Languages/JavaScript/函数与参数.md) · [作用域与声明提升](Languages/JavaScript/作用域与声明提升.md) |
| Java Web | [Web 请求与 URL](Web/JavaEE/Web%20请求与%20URL.md) · [Tomcat 与 Web 应用部署](Web/JavaEE/Tomcat%20与%20Web%20应用部署.md) · [Servlet 映射与生命周期](Web/JavaEE/Servlet%20映射与生命周期.md) · [Servlet 请求与响应](Web/JavaEE/Servlet%20请求与响应.md) · [Cookie 与会话管理](Web/JavaEE/Cookie%20与会话管理.md) · [ServletContext 与资源加载](Web/JavaEE/ServletContext%20与资源加载.md) |

## 数据存储与访问

| 主题 | 笔记 |
| --- | --- |
| MySQL | [MySQL 连接与账户权限](Database/MySQL/MySQL%20连接与账户权限.md) · [建表与数据增删改](Database/MySQL/建表与数据增删改.md) · [单表查询与分组统计](Database/MySQL/单表查询与分组统计.md) · [表关系与主外键](Database/MySQL/表关系与主外键.md) · [多表连接与子查询](Database/MySQL/多表连接与子查询.md) · [事务与隔离级别](Database/MySQL/事务与隔离级别.md) |
| JDBC | [JDBC 连接与查询](Database/JDBC/JDBC%20连接与查询.md) |
| Redis | [Redis 数据类型与持久化](Database/Redis/Redis%20数据类型与持久化.md) · [Jedis 连接与连接池](Database/Redis/Jedis%20连接与连接池.md) |

## 框架

| 主题 | 笔记 |
| --- | --- |
| MyBatis | [分层、DAO 与 Mapper 代理](Frameworks/MyBatis/分层、DAO%20与%20Mapper%20代理.md) · [MyBatis 配置与查询流程](Frameworks/MyBatis/MyBatis%20配置与查询流程.md) · [SQL 映射与动态条件](Frameworks/MyBatis/SQL%20映射与动态条件.md) · [MyBatis 事务与主键回写](Frameworks/MyBatis/MyBatis%20事务与主键回写.md) |
| Spring | [IoC 容器与 Bean 生命周期](Frameworks/Spring/IoC%20容器与%20Bean%20生命周期.md) · [依赖注入与数据源配置](Frameworks/Spring/依赖注入与数据源配置.md) · [组件扫描、注解配置与集成测试](Frameworks/Spring/组件扫描、注解配置与集成测试.md) · [AOP 代理、切点与通知](Frameworks/Spring/AOP%20代理、切点与通知.md) |
| Spring MVC | [DispatcherServlet 与容器分工](Frameworks/SpringMVC/DispatcherServlet%20与容器分工.md) · [请求映射与参数绑定](Frameworks/SpringMVC/请求映射与参数绑定.md) · [视图、响应体与 REST 接口](Frameworks/SpringMVC/视图、响应体与%20REST%20接口.md) · [拦截器与执行顺序](Frameworks/SpringMVC/拦截器与执行顺序.md) |

## 构建工具

| 主题 | 笔记 |
| --- | --- |
| Maven | [Maven 项目结构与 POM](Tools/Maven/Maven%20项目结构与%20POM.md) · [Maven 依赖与仓库](Tools/Maven/Maven%20依赖与仓库.md) · [Maven 生命周期与插件](Tools/Maven/Maven%20生命周期与插件.md) |

## 课程与版本

Yuheng Ye 从 2025 年 5 月开始记录这套 Java 后端基础课程，GPT-4o 协助整理初稿，GPT-6 (Codex) 按知识主题重组。最初的目标是用三个月系统学习 Java，为求职做准备。

笔记以代码示例为主，便于查阅、复习和准备面试。可在 Obsidian 或 Typora 中用大纲和关键词定位内容，也可以导出为 PDF。第一课的编译流程、JDK 与 JRE 见 [从源码到运行](Languages/Java/语言基础/从源码到运行.md)，数据类型和进制见 [变量、类型与运算符](Languages/Java/语言基础/变量、类型与运算符.md)。

[按原课次阅读](https://github.com/YeKangKang/Note/tree/v1.0.0/JavaBackEnd_Note) · [下载 v1.0.0](https://github.com/YeKangKang/Note/releases/tag/v1.0.0)
