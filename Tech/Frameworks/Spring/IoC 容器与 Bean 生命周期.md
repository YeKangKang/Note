---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "Spring"]
topics: ["控制反转", "Bean 作用域", "工厂方法", "ApplicationContext", "getBean"]
source: ["v1.0.0 / Day31_1", "v1.0.0 / Day31_2"]
---

# IoC 容器与 Bean 生命周期

连续两次调用 `getBean()`，取到的是同一个对象吗？从 Bean 的注册方式、作用域和销毁回调，可以看出容器何时创建实例、何时释放资源。

## Spring 概述

Spring 的核心组件之一是 **IoC 容器**，其解耦了各模块之间的依赖关系，将应用中的各类功能模块（如业务类、工具类、适配器等）抽象为 `Bean`，交由容器统一管理。

框架核心机制包括：

- **`IoC`（控制反转）**：容器负责对象注册、创建与依赖注入
- **`AOP`（面向切面编程）**：抽离事务、日志等横切逻辑

## Spring 开发流程

```text
引入依赖（如 spring-context）
				↓
编写接口与实现类（业务逻辑模块）
				↓
配置 Spring 核心文件（如 applicationContext.xml）
				↓
注册 Bean（XML / 注解 / JavaConfig）
				↓
通过 Spring 容器获取 Bean
```

## Bean 概述

`Bean` 是**由 Spring 容器管理的对象**。容器按定义创建实例、注入依赖，是否负责销毁则取决于作用域。

> `Bean` 可通过 `<bean>` 标签或注解（如 `@Component`）声明，容器自动完成依赖注入与管理。

## `<bean>` 标签 & 属性

```xml
<bean id="userService" class="com.example.UserService"/>  <!-- 默认无参构造方式创建 Bean -->
```

| 属性名           | 说明 |
|------------------|------|
| **`id`** | Bean 标识。未指定 `id` 或 `name` 时，容器可以生成名称 |
| **`class`** | 类的全限定名。通过已有工厂 Bean 的实例方法创建对象时可以省略 |
| **`scope`**      | Bean 的作用域，生命周期 |
| **`init-method`** | 初始化方法名，在构造与依赖注入完成后调用 |
| **`destroy-method`** | 销毁方法名，容器销毁 Bean 前调用（不适用于 prototype） |
| **`factory-method`** | 创建 Bean 的方法名（静态方法 / 实例方法） |
| **`factory-bean`** | 工厂 Bean 的 ID，配合 `factory-method` 调用实例方法 |

> `init-method` 适用于所有作用域；`destroy-method` 仅对容器负责销毁的 Bean 生效，`prototype` 类型需手动销毁。

## Bean 生命周期 & 作用域（`scope`）

Spring 通过 `scope` 属性控制 Bean 的生命周期与作用域：

| 作用域                   | 生命周期                                                     |
| ------------------------ | ------------------------------------------------------------ |
| **`singleton`**（默认）  | 同一容器中的同一 Bean 定义共享一个实例。通常在上下文初始化时创建，懒加载时可推迟到首次请求       |
| **`prototype`**          | 每次向容器请求都会获得新实例。Spring 不调用销毁回调，使用者负责释放外部资源 |
| **`request`**（Web）     | 每个 HTTP 请求对应一个 Bean 实例，请求结束时销毁             |
| **`session`**（Web）     | 每个用户 Session 拥有一个 Bean 实例，Session 失效时销毁      |
| **`application`**（Web） | 整个 ServletContext 中一个实例，Web 应用关闭时销毁           |

## Bean 的三种实例化方式（XML）

通过 XML 注册并实例化 Bean 主要有三种方式。常见做法是直接使用无参构造方法，或使用 `constructor-arg` 传入构造参数；也可以委托静态工厂方法或已有工厂 Bean 的实例方法创建对象。

| 实例化方式        | 配置示例                             | 场景说明 |
|-------------------|--------------------------------------|----------|
| 无参构造          | `<bean class="Xxx"/>`                | 默认方式，推荐使用 |
| 静态工厂方法      | `<bean class="Xxx" factory-method="create"/>` | 类不可直接构造时使用 |
| 实例工厂方法      | `factory-bean + factory-method`      | 调用已注册工厂 Bean 的实例方法 |

### 默认构造方法

```xml
<bean id="userService" class="com.example.UserService"/>
```

### 静态工厂方法

```xml
<bean id="userService"
      class="com.example.StaticFactory"
      factory-method="getInstance"/> <!-- 通过静态方法实例化 Bean -->
```

### 实例工厂方法

```xml
<bean id="userFactory" class="com.example.ServiceFactory"/> <!-- 注册工厂 Bean -->
<bean id="userService"
      factory-bean="userFactory"
      factory-method="createUser"/> <!-- 通过工厂 Bean 的实例方法创建 -->
```

> 实现类注册为 Bean 时，建议**业务方通过接口类型接收 Bean，以避免类型绑定**，实现真正的解耦与面向接口编程。

## 通过 ApplicationContext 获取 Bean

### 容器接口：`ApplicationContext`

`ApplicationContext` 是 Spring 的核心容器接口，负责加载配置、创建 Bean、注入依赖、管理生命周期等。

| 实现类                                   | 说明                         |
| ---------------------------------------- | ---------------------------- |
| **`ClassPathXmlApplicationContext`**     | 从类路径加载 XML 配置        |
| **`FileSystemXmlApplicationContext`**    | 从磁盘路径加载 XML 配置      |
| **`AnnotationConfigApplicationContext`** | 加载 Java 配置类（基于注解） |

### 获取 Bean：`getBean()`

`getBean()` 方法用于从容器中获取已注册的 Bean 实例。

| 方法签名                                                | 说明                                                         |
| ------------------------------------------------------- | ------------------------------------------------------------ |
| **`Object getBean(String name)`**                       | 按 Bean ID 获取实例（需强转），适用注册了多个同类 Bean 的情况 |
| **`<T> T getBean(Class<T> requiredType)`**              | 按类型获取唯一 Bean                                          |
| **`<T> T getBean(String name, Class<T> requiredType)`** | 按 ID + 类型联合获取 Bean，适用于精确控制                    |

> 建议使用接口类型接收 Bean，避免实现类耦合，保持良好的可替换性与扩展性。

**相关笔记**　[依赖注入与数据源配置](依赖注入与数据源配置.md) · [组件扫描、注解配置与集成测试](组件扫描、注解配置与集成测试.md) · [AOP 代理、切点与通知](AOP%20代理、切点与通知.md)
