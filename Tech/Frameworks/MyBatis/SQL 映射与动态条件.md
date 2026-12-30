---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "MyBatis", "SQL"]
topics: ["CRUD", "resultMap", "参数占位符", "@Param", "动态 SQL", "foreach"]
source: ["v1.0.0 / Day30_2"]
---

# SQL 映射与动态条件

按多个可选条件查询时，先确认 Mapper 参数在 XML 里叫什么，再检查最终拼出的条件。查到了行却读不到属性时，回头核对列名与结果映射。

## CRUD 操作

基于 DAO 模式的 MyBatis 开发，本质上围绕 **“实体类 + 接口方法 + 映射文件”** 三个核心构件展开，实现业务逻辑与 SQL 执行的解耦。

- 编写实体类（如 User.java）
- 定义 Mapper 接口方法（无需实现）
- 编写/修改 XML 映射配置文件（SQL 映射）

> 以下示例使用 Mapper 接口代理和 XML 映射。

## SQL 映射文件中的 CRUD 标签

| 标签名         | 用途 | 常见属性                                                     |
| -------------- | ---- | ------------------------------------------------------------ |
| **`<select>`** | 查询 | `id`、`resultType`/`resultMap`、`parameterType`（结果集映射见下文） |
| **`<insert>`** | 插入 | `id`、`useGeneratedKeys`、`keyProperty`（见 [MyBatis 事务与主键回写](MyBatis%20事务与主键回写.md)） |
| **`<update>`** | 更新 | `id`、`parameterType`（动态更新见下文 `<set>`） |
| **`<delete>`** | 删除 | `id`、`parameterType`                                        |

## 结果集映射（`resultMap` / `resultType`）

**MyBatis 会将查询结果封装为 `resultType` 指定的类型**。若为 JavaBean 类型，则按列名与属性名的对应关系完成字段映射。

### `resultMap` 手动映射

当数据库字段名与 Java 对象属性名不一致（如 `user_id` 与 `userId`）时，默认的同名匹配可能漏掉该属性。可以在 SQL 中给列起别名、配置 `resultMap`，或对下划线命名启用驼峰自动映射。

```xml
<resultMap id="userMap" type="User">				<!-- 指定映射结果的目标类 -->
  <id column="user_id" property="userId"/>   				<!-- 主键字段映射（<id> 标签） -->
  <result column="username" property="userName"/>		<!-- 普通字段映射（ <result> 标签） -->
</resultMap>

<!-- 使用 resultMap 进行结果集映射（替代 resultType） -->
<select id="findAll" resultMap="userMap">...</select>
```

### 启用驼峰自动映射（在核心配置文件中）

```xml
<settings>
  <setting name="mapUnderscoreToCamelCase" value="true"/>
</settings>
```

## 参数占位符（`#{}` / `${}`）

|           | 名称             | 安全性                    | 行为说明                             |
| --------- | ---------------- | ------------------------- | ------------------------------------ |
| **`#{}`** | **预编译占位符** | 按值绑定，避免参数被当作 SQL 语法       | 生成 `?` 占位符，由 JDBC 按类型绑定值 |
| **`${}`** | **文本替换标记** | 不安全，可能发生 SQL 注入 | 将值直接拼接入 SQL，无任何处理      |

> 数据值用 `#{}`，外面无需再加引号。列名和排序方向属于 SQL 结构，若使用 `${}`，须先将输入映射到预先允许的列名和方向。下例中的 `sort.field` 和 `sort.order` 都要经过这一步。

## 参数传递机制

MyBatis 3 处理多个参数或带 `@Param` 的参数时，会建立参数名到值的映射。单个未标注的普通对象通常直接传给映射语句。

| 参数类型          | 映射文件访问方式        | 说明                          |
| ----------------- | ----------------------- | ----------------------------- |
| **多个参数，未标注** | `#{param1}`、`#{param2}` 等 | 通用编号从 1 开始。`arg0` 等名称取决于编译选项与配置                  |
| **`@Param` 注解** | `#{注解名}`             | 语义清晰**（推荐）**          |
| **JavaBean 对象** | `#{字段名}`             | 类型安全，IDE友好**（推荐）** |
| **`Map` 类型**    | `#{key}`                | 直接以键访问                  |

> 推荐优先使用 **JavaBean** 或 **`@Param`** 作为传入参数，提高代码可维护性与类型安全。

### 补充说明

#### 嵌套对象访问

若传入的参数对象中某字段本身是一个对象（即“**值为对象**”），MyBatis 支持通过 **`#{字段.值对象属性}`** 或 **`${字段.值对象属性}`** 的方式访问其内部属性。

```xml
<select id="findAllCityByOrder" resultType="City">
  SELECT * FROM user
  WHERE city = #{address.city}           <!-- 绑定嵌套属性：值使用 #{ } -->
  ORDER BY ${sort.field} ${sort.order}   <!-- 拼接结构性语句：使用 ${ } -->
</select>
```

> 对于传入的 JavaBean 参数对象，MyBatis 支持通过连续访问嵌套对象的 `getter` 方法获取属性值，即使内部字段为 `private`，只要存在对应的 `getXxx()` 方法即可正常访问。

#### `Collection` / `List` / `Set` / `array` 作为参数

只有一个集合或数组参数，且未使用 `@Param` 时，MyBatis 提供以下默认键名。

- **集合类**（`Collection` / `List` / `Set`）
  - 添加通用 key：`collection`
  - `List` 还可用 `list`，`Set` 没有对应的默认 `set` 键
- **数组**（`T[]`）
  - 添加 key：`array`

>  这些 key 可用于 `<foreach>` 等标签访问，但**仍推荐使用 `@Param("ids")` 这类写法明确命名，并在 `collection` 中使用 `ids`**，避免因默认键名混淆导致的取值错误。

## 动态 SQL 标签

MyBatis 提供一组动态 SQL 标签，用于根据不同参数构建出可变的 SQL 语句。典型场景包括条件查询、字段更新、批量操作等。

### `<if>`：条件判断

用于按需拼接 SQL 片段，`test` 属性中写入逻辑表达式。

```xml
<if test="userName != null and userName != ''">
  user_name = #{userName}  <!-- 若 userName 有值，则拼接该条件 -->
</if>
```

> `test` 使用 OGNL 表达式。XML 属性中可写 `and` 和 `or`，这样无需单独转义 `&`。

------

### `<where>`：自动拼接 WHERE 子句

自动补全 `WHERE` 关键字，并去除首个条件的 `AND` / `OR`。

```xml
<where>
  <if test="userName != null">AND user_name = #{userName}</if>
  <if test="age != null">AND age = #{age}</if>
</where>
```

> 没有任何条件成立时，`<where>` 不输出内容。若用于更新或删除，需提前避免条件为空导致全表操作。

------

### `<choose>`：条件分支（多选一）

模拟 `switch-case`，只选择第一个满足的分支。无满足条件时执行 `otherwise`。

```xml
<choose>
  <when test="userName != null">user_name = #{userName}</when>
  <when test="age != null">age = #{age}</when>
  <otherwise>1=1</otherwise>  <!-- 可配合 <where> 使用 -->
</choose>
```

------

### `<set>`：拼接 UPDATE 中的 SET 子句

有赋值项时，`<set>` 添加 `SET` 并移除末尾多余的逗号。调用前仍要检查是否至少有一项可更新。

```xml
<set>
  <if test="userName != null">user_name = #{userName},</if>
  <if test="age != null">age = #{age},</if>
</set>
```

------

### `<foreach>`：批量操作

可用于遍历 **数组、集合、`Map` 等可迭代参数**，生成多个 SQL 片段，常用于构造 `IN (...)`、批量插入、批量删除等场景。

```xml
<foreach collection="array" item="item" open="(" separator="," close=")">
  #{item}  <!-- 每一项作为一个参数 -->
</foreach>
```

- `collection`：被遍历的参数名（建议使用 `@Param` 注解明确）
- `item`：当前迭代元素的变量名
- `open` / `close`：拼接前后的符号（如括号）
- `separator`：分隔符号（如 `,`  `OR`  `AND` 等）

**相关笔记**　[MyBatis 配置与查询流程](MyBatis%20配置与查询流程.md) · [MyBatis 事务与主键回写](MyBatis%20事务与主键回写.md)
