---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "JDBC", "MySQL"]
topics: ["DriverManager", "Connection", "Statement", "PreparedStatement", "ResultSet", "资源释放"]
source: ["v1.0.0 / Day27_2"]
---

# JDBC 连接与查询

Java 程序先通过驱动拿到连接，再用连接创建语句对象。查询返回结果集，更新通常返回受影响的行数。跟着一次查询看这些对象如何创建、使用和关闭。

## JDBC 概述

JDBC（Java Database Connectivity）是 Java 提供的一套操作关系型数据库的标准接口规范，常用接口位于 `java.sql` 和 `javax.sql` 包中。

- JDBC 统一连接、执行语句和读取结果的接口，具体 SQL 方言仍由数据库决定
- 各大数据库厂商负责实现 JDBC 接口并提供对应驱动（jar 包）
- JDBC 的本质：**规范接口 + 驱动实现**

## JDBC 核心对象与作用

| 对象                              | 类型 | 说明                                                      |
| --------------------------------- | ---- | --------------------------------------------------------- |
| `DriverManager`                   | 类   | 驱动管理器，注册驱动、建立连接                            |
| `Connection`                      | 接口 | 数据库连接对象，创建执行器、事务控制                      |
| `Statement` / `PreparedStatement` | 接口 | 执行 SQL 的对象（前者直接执行 SQL，后者支持预编译和参数绑定） |
| `ResultSet`                       | 接口 | 查询结果集，用于读取数据                                  |

### `DriverManager` API

| 方法                                                         | 说明                                                       |
| ------------------------------------------------------------ | ---------------------------------------------------------- |
| `Class.forName("com.mysql.cj.jdbc.Driver")`                  | 显式加载驱动类。支持 JDBC 4 自动发现的驱动通常可省略这一步                         |
| **`getConnection(String url, String user, String password)`** | **获取连接对象**，连接参数包含主机、端口、数据库、附加参数 |

### `Connection` API

| 方法                                | 说明                                        |
| ----------------------------------- | ------------------------------------------- |
| **`createStatement()`**             | **获取执行静态 SQL 的对象**                 |
| **`prepareStatement(String sql)`**  | **获取预编译 SQL 执行对象**，用 `?` 占位并通过 `setXxx` 绑定参数值，避免拼接输入 |
| `setAutoCommit(boolean autoCommit)` | 设置事务是否自动提交                        |
| `commit()`                          | 提交当前事务                                |
| `rollback()`                        | 回滚当前事务                                |

### `Statement` API

| 方法                            | 说明                   | 返回值                                             |
| ------------------------------- | ---------------------- | -------------------------------------------------- |
| **`executeUpdate(String sql)`** | 执行 **DDL / DML**     | DML 返回受影响行数，DDL 通常返回 0                              |
| **`executeQuery(String sql)`**  | 执行 **DQL**（SELECT） | 返回查询结果集（ResultSet）                        |
| `execute(String sql)`           | 执行任意 SQL 语句      | 返回 `true` 表示返回了结果集，`false` 表示无结果集 |

> `execute()` 通用但复杂，需要使用 `Statement.getResultSet()` 来获取结果集。开发中推荐使用语义明确的 `executeUpdate()` 和 `executeQuery()`。

### `ResultSet` API

| 方法                    | 说明                             |
| ----------------------- | -------------------------------- |
| `next()`                | 光标下移一行，判断是否存在下一行 |
| `getXxx(int index)`     | 根据列索引获取值（从 1 开始）    |
| `getXxx(String column)` | 根据列名获取值                   |

> 若方法与数据类型不匹配，驱动会尝试类型转换，失败时抛出异常。

## JDBC 七步法

注册驱动 → 建立连接 → 定义 SQL → 创建执行器 → 执行语句 → 处理结果 → 释放资源

下面的片段展示正常路径，省略了异常处理。实际代码可用 `try-with-resources` 管理连接、语句和结果集，即使查询或读取时抛出异常，也会按创建的逆序关闭资源。

```java
String url = "jdbc:mysql://域名:端口/数据库名?参数键值对...";
String user = "账号";
String password = "密码";

// 1. 注册驱动
Class.forName("com.mysql.cj.jdbc.Driver");
// 2. 建立连接
Connection conn = DriverManager.getConnection(url, user, password);
// 3. 定义 SQL
String sql = "SELECT * FROM category";
// 4. 创建执行器对象
Statement stmt = conn.createStatement();
// 5. 执行 SQL
ResultSet rs = stmt.executeQuery(sql);
// 6. 处理结果
while (rs.next()) {
    int cid = rs.getInt("cid");
    String cname = rs.getString("cname");
    System.out.println(cid + ", " + cname);
}
// 7. 释放资源
rs.close();
stmt.close();
conn.close();
```

**相关笔记**　[MySQL 连接与账户权限](../MySQL/MySQL%20连接与账户权限.md) · [单表查询与分组统计](../MySQL/单表查询与分组统计.md) · [事务与隔离级别](../MySQL/事务与隔离级别.md) · [Java · 字节流、字符流与资源管理](../../Languages/Java/IO/字节流、字符流与资源管理.md)
