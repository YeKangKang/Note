---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "MyBatis", "SQL"]
topics: ["自动提交", "commit", "useGeneratedKeys", "keyProperty", "selectKey"]
source: ["v1.0.0 / Day30_2"]
---

# MyBatis 事务与主键回写

插入后对象已经拿到了 ID，为什么其他会话还查不到记录？主键回写发生在语句执行阶段，事务是否提交还要看会话配置和提交时机。

## MyBatis 事务

以下以 MyBatis 独立使用 JDBC 事务为例。无参 `openSession()` 默认关闭自动提交，该设置作用于整个会话。

- **查询操作（`select`）**：可参与当前事务。普通只读查询通常无需单独调用 `commit()`
- **修改操作（`insert` / `update` / `delete`）**：默认 **不自动提交**，成功后调用 `commit()` 提交，失败时调用 `rollback()` 回滚

```java
SqlSession session = sqlSessionFactory.openSession(); // 手动提交模式（默认）
session.insert(...);
session.commit(); // 显式提交事务
```

**启用自动提交事务：**

```java
SqlSession session = sqlSessionFactory.openSession(true); // 自动提交模式
```

> `openSession(true)` 开启自动提交。如果多个写操作必须一起成功或失败，应保留手动提交模式，或交由外部事务管理器统一控制。

## 主键回写（用于 `INSERT`）

MyBatis 支持将数据库生成的主键值**自动回写**到传入对象中字段，常用于 `INSERT` 操作（例如后续作为外键使用等场景）。

### `useGeneratedKeys`：适用于支持 JDBC 自增主键的数据库（推荐）

```xml
<insert id="addUser" useGeneratedKeys="true" keyProperty="id">
  INSERT INTO user (username, password) VALUES (#{username}, #{password})
</insert>
```

- **`useGeneratedKeys="true"`**：启用 JDBC 的主键自动回写机制
- **`keyProperty="id"`**：指定 JavaBean 中接收主键的字段名

> 示例由数据库生成自增主键。驱动需支持返回生成的键，参数对象中也要有能接收键值的可写属性。

### `<selectKey>`：通过额外的查询获取主键

```xml
<insert id="addUser">
  INSERT INTO user (username, password)
  VALUES (#{username}, #{password})
  <selectKey keyProperty="id" resultType="int" order="AFTER">
    SELECT LAST_INSERT_ID()
  </selectKey>
</insert>
```

- **`keyProperty="id"`**：指定 JavaBean 中接收主键的字段名
- **`resultType="int"`**：指定查询结果的类型

- **`order="AFTER"`**：指定 `selectKey` 在 `INSERT` 执行之后运行（常用于获取数据库生成的主键）；若为 `BEFORE`，则在插入前执行（适用于主键需预生成的场景）
- `LAST_INSERT_ID()`：MySQL 的函数，用于获取最近插入记录的自增主键

> `selectKey` 提供更明确的执行控制，可用于非自增主键或需要先生成主键再插入的场景。

**相关笔记**　[MyBatis 配置与查询流程](MyBatis%20配置与查询流程.md) · [SQL 映射与动态条件](SQL%20映射与动态条件.md) · [事务与隔离级别](../../Database/MySQL/事务与隔离级别.md)
