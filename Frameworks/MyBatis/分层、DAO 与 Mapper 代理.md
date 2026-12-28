---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "MyBatis"]
topics: ["三层架构", "DAO", "SqlSession", "Mapper 动态代理"]
source: ["v1.0.0 / Day30_1", "v1.0.0 / Day30_0"]
---

# 分层、DAO 与 Mapper 代理

业务层调用一个查询方法，谁来执行 SQL？对照手写 DAO 和 Mapper 代理，看看会话由谁管理、接口方法如何找到对应的语句。

## 什么是框架？

框架提供可复用的代码结构，封装重复的底层操作。例如，MyBatis 负责执行 JDBC 语句和读取结果集，业务代码通过接口调用查询。

## 软件分层

软件分层是一种工程化设计思想。通过将系统按**功能职责进行拆分**，形成结构清晰、职责分明的层级体系，提升系统的可维护性、可扩展性与复用性。

- **高内聚：**每一层**只负责自己该做的事情**，职责单一、逻辑集中
- **低耦合：**各层通过**接口进行交互**，相互独立，便于解耦与替换

| 层级 | 职责 | 常见组件 |
| ---------- | -------------------- | ---------------------------- |
| **表现层** | 接收请求，调用业务，响应数据 | `Controller` / `Web` |
| **业务层** | 校验、逻辑处理、事务管理     | `Service`            |
| **持久层** | 执行 SQL，与数据库交互       | `Dao` / `Mapper`     |

## MyBatis 概述

MyBatis 是一个**持久层框架**，对 JDBC 进行了封装。帮助开发者解决**代码重复、硬编码、管理结果集等繁琐操作。**

- 支持 XML 或注解写 SQL
- 可自定义参数映射
- 自动将结果集映射为 Java 实体

## 什么是 DAO？

DAO（Data Access Object）是一种数据库访问层设计模式，用于封装所有数据库访问逻辑与组件，其主要目标是**解耦业务逻辑与持久化操作**，提供更清晰、更可维护的结构。DAO 层的优势包括：

- **接口隔离**：仅向上层暴露必要的数据库访问接口
- **可维护性高**：接口约定不变时，SQL 的调整可以留在持久层
- **便于测试与重构**：数据库操作抽象为独立模块，便于替换实现

> DAO 通常操作 JavaBean（POJO 实体类），通过接口 + SQL 映射文件配合完成数据库交互。

## MyBatis 中的 DAO 模式

下面两种写法都把 SQL 放在映射文件里。区别在于谁调用 `SqlSession`，以及怎样把 Java 方法关联到 SQL。

| 模式               | 实现方式                      | 特点                        |
| ------------------ | ----------------------------- | --------------------------- |
| **原始 DAO**       | 手写接口实现类 + 映射文件     | 灵活，可扩展，冗余较多      |
| **Mapper 动态代理 DAO** | 编写接口，MyBatis 自动代理实现 | 推荐，简洁高效，开发主流方式 |

> 接口与 SQL 能直接对应时，优先考虑 Mapper 代理，可以省去一层转发代码。

## 原始 DAO 实现方式

原始 DAO 方式通过手动实现接口、调用 `SqlSession` 中的方法执行映射语句来完成数据库操作。

```java
public class UserDaoImpl implements UserDao {
    private SqlSessionFactory sqlSessionFactory;

    public UserDaoImpl(SqlSessionFactory factory) {
        this.sqlSessionFactory = factory;
    }

    @Override
    public List<User> findAll() {
        try (SqlSession session = sqlSessionFactory.openSession()) {
            // 调用映射文件中的 select 语句
            return session.selectList("UserMapper.findAll");
        }
    }
}
```

- `SqlSessionFactory` 用于创建会话对象
- 示例在方法内打开会话、执行操作、关闭资源
- 推荐使用 try-with-resources 保证资源关闭

> 直接通过 `openSession()` 创建的会话不能跨线程共享。同一事务内的多次操作可复用同一个会话，用完及时关闭。

## Mapper 动态代理 DAO（推荐）

MyBatis 支持根据接口和 SQL 映射文件**自动生成接口实现类（即 DAO 对象）**，开发者只需编写 Mapper 接口与映射文件，无需关心实现类创建。

```java
// UserMapper.java
public interface UserMapper {
    List<User> findAll();
}
```

```xml
<!-- UserMapper.xml -->
<mapper namespace="org.example.mapper.UserMapper">  <!-- 关联的 Mapper 接口(全限定名) -->
  <select id="findAll" resultType="User">
    SELECT * FROM user
  </select>
</mapper>
```

```java
// 获取 Mapper 代理对象
SqlSession session = sqlSessionFactory.openSession();
UserMapper mapper = session.getMapper(UserMapper.class);
List<User> users = mapper.findAll();
```

- MyBatis 自动为接口生成代理实现类
- 方法与 SQL 映射文件中的语句一一对应
- 更符合现代分层架构思想，推荐使用

> 相比原始 DAO，Mapper 动态代理 **无需手写实现类**，大幅提升开发效率与代码可读性。

**相关笔记**　[MyBatis 配置与查询流程](MyBatis%20配置与查询流程.md) · [依赖注入与数据源配置](../Spring/依赖注入与数据源配置.md) · [JDBC 连接与查询](../../Database/JDBC/JDBC%20连接与查询.md)
