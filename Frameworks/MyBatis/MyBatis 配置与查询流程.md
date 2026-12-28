---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "MyBatis"]
topics: ["mybatis-config.xml", "SqlSessionFactory", "Mapper 注册", "namespace", "注解映射"]
source: ["v1.0.0 / Day30_1", "v1.0.0 / Day30_2"]
---

# MyBatis 配置与查询流程

一个 Mapper 方法如何找到 SQL？先从核心配置找到映射文件，再对照接口全名、方法名和语句标识。简单查询还可以直接写在接口注解中。

## MyBatis 开发流程（基于 Mapper 代理的 DAO 模式）

```text
引入依赖
 ↓
配置 mybatis-config.xml（注册数据源，配置类型别名包，注册 Mapper 接口 / XML映射文件）
 ↓
编写实体类
 ↓
编写 Mapper 接口
 ↓
编写 Mapper.xml 映射文件
 ↓
实现业务逻辑（读取配置，获取 SqlSession ，调用 Mapper ，返回结果）
```

## 从核心配置到执行查询

### 引入依赖

- **Jar 包**：将 MyBatis jar 包放入 classpath
- **Maven项目**：在 `pom.xml` 中定义依赖

### 核心配置文件（`mybatis-config.xml`）

MyBatis 的主配置文件，提供了框架运行所需的核心信息。主要包含：

- **类型别名配置 `<typeAliases>`**：用于<u>简化 Java 类型的全限定名</u>，在映射文件中可以直接使用类名或别名。

```xml
<typeAliases>
  <!-- 指定别名 -->
  <typeAlias alias="Author" type="domain.blog.Author"/>
  <typeAlias alias="Blog" type="domain.blog.Blog"/>
  <!-- 扫描整个包（默认使用类名为别名，大小写不敏感） -->
  <package name="domain.blog"/>
</typeAliases>
```

- **环境配置 `<environments>`**：用于<u>定义多个数据库连接环境（如 dev、prod）</u>，通过 `default` 属性切换当前激活环境。

```xml
<environments default="dev">
  <!-- 环境 1 -->
  <environment id="dev">
    <transactionManager type="JDBC"/>
    <dataSource type="POOLED">
      <property name="driver" value="com.mysql.cj.jdbc.Driver"/>
      <property name="url" value="jdbc:mysql://localhost:3306/dev_db"/>
      <property name="username" value="root"/>
      <property name="password" value="123456"/>
    </dataSource>
  </environment>
  <!-- 环境 2 -->
  <environment id="prod">...</environment>
</environments>
```

- **映射器配置 `<mappers>`**：用于<u>注册 Mapper 接口或 XML 映射文件</u>。MyBatis 启动时会加载这些信息以完成 SQL 映射绑定。

```xml
<mappers>
  <!-- 方法1：仅注册 XML 文件（不使用接口，直接通过 namespace.id 执行 SQL） -->
  <mapper resource="org/example/mapper/UserMapper.xml"/>

  <!-- 方法2：注册 Mapper 接口（推荐，自动绑定同名 XML，实现 DAO 模式） -->
  <mapper class="org.example.mapper.UserMapper"/>

  <!-- 方法3：包扫描注册接口（批量注册，要求接口与 XML 文件同名同路径） -->
  <package name="org.example.mapper"/>
</mappers>
```

> **配置项声明顺序敏感**，建议按照官方推荐顺序书写各配置项。

### 实体类（Entity）

示例用一个带有 getter 和 setter 的 JavaBean 表示一行数据。MyBatis 按查询结果的列与对象属性之间的映射关系组装对象。

> **POJO（Plain Old Java Object）：** 普通 Java 对象，不依赖框架、不继承特殊接口，常用于封装数据。

### Mapper 接口与 XML 的绑定

接口代理用于定义与数据库操作对应的方法，MyBatis 会通过代理机制自动生成其实现类，开发者无需手动编写。

- **接口与语句命名**
  - 按约定自动加载 XML 时，接口名与映射文件主名相同

  - **接口方法名** = 映射文件中对应 SQL 的 **`id`**
- **绑定规范**
  - 按约定自动加载时，XML 资源放在类路径下与接口同包的位置
  - 映射文件的 `namespace` = 接口类的全限定类名
  - `mybatis-config.xml` 中注册所有映射关系**（通过 `class` 手动注册 / `package` 包扫描）**

> 也可以用 `<mapper resource="..."/>` 显式加载 XML，此时不依赖同包同名的文件查找约定。通过代理调用仍要核对 `namespace` 和语句 `id`。

### Mapper 映射文件（`mapper.xml`）

映射文件内包含自定义的 SQL 语句。SQL 语句可通过 **`SqlSession`** 或 **Mapper 接口代理**调用，查询结果可由 `resultType` 或 `resultMap` 映射成对象。

- **SqlSession 调用：** `namespace.id` 仅作为逻辑路径标识，无需接口参与。
- **Mapper 代理调用：** `namespace` 表示归属接口类（全限定类名），`id` 对应接口方法名，完成动态绑定。

### 启动与业务调用

将前述配置与组件整合后，即可开始进行数据库操作。调用流程包括：

1. 加载配置文件（`mybatis-config.xml`）
2. 构建 `SqlSessionFactory`
3. 获取 `SqlSession` 实例（⚠️ 每个线程或每次操作都应使用独立实例，**`SqlSession` 本身线程不安全**）
4. 执行 SQL（推荐使用 Mapper 接口代理）
5. 关闭资源

```java
// 加载 MyBatis 配置文件
String resource = "mybatis-config.xml";
InputStream inputStream = Resources.getResourceAsStream(resource);

// 构建 SqlSessionFactory
SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);

// 获取 SqlSession
SqlSession sqlSession = sqlSessionFactory.openSession();

// SqlSession 调用（不推荐）
List<User> users = sqlSession.selectList("UserMapper.selectAll");
// Mapper 接口代理调用（推荐）
UserMapper mapper = sqlSession.getMapper(UserMapper.class);
List<User> usersFromProxy = mapper.selectAll();

sqlSession.close();
```

> 推荐使用 Mapper 接口代理方式进行开发，结构更清晰、类型安全性更高

## 用注解声明 SQL 与结果映射

MyBatis 支持使用注解在 Mapper 接口中直接声明 SQL 语句，实现快速开发与配置精简。**注解绑定接口方法，MyBatis 根据方法返回值自动推断结果集映射**。

- 适用于**简单 SQL 语句**
- 不推荐处理复杂逻辑、动态 SQL（建议改用 XML）

| 注解名     | 说明                                         |
| ---------- | -------------------------------------------- |
| `@Select`  | 声明查询语句（对应 `<select>`）              |
| `@Insert`  | 声明插入语句（对应 `<insert>`）              |
| `@Update`  | 声明更新语句（对应 `<update>`）              |
| `@Delete`  | 声明删除语句（对应 `<delete>`）              |
| `@Param`   | 显式绑定参数名                               |
| `@Results` | 映射字段与属性关系（对应 `<resultMap>`）     |
| `@Result`  | 配置单个字段映射（对应 `<id>` / `<result>`） |

### 例：使用注解进行查询与结果映射

```java
@Select("SELECT user_id, user_name, age FROM user WHERE age > #{minAge}")	// SELECT 注解
@Results({																													// 类似与 <resultMap>
    @Result(id = true, column = "user_id", property = "userId"),   	// 主键映射（id=true）
    @Result(column = "user_name", property = "userName")          	// 字段映射
    // 未声明字段（如 age）将尝试按默认规则映射
})
List<User> selectByMinAge(@Param("minAge") int minAge);		// Mapper 接口
```

**相关笔记**　[分层、DAO 与 Mapper 代理](分层、DAO%20与%20Mapper%20代理.md) · [SQL 映射与动态条件](SQL%20映射与动态条件.md) · [MyBatis 事务与主键回写](MyBatis%20事务与主键回写.md) · [Maven 依赖与仓库](../../Tools/Maven/Maven%20依赖与仓库.md)
