---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "OOP"]
topics: ["成员内部类", "匿名内部类", "函数式接口", "Lambda 表达式", "目标类型"]
source: ["v1.0.0 / Day6_1", "v1.0.0 / Day9_2"]
---

# 内部类与 Lambda

需要就地提供一段行为时，先看调用方需要的类型。函数式接口可以用 Lambda 表达式；要继承类或实现多个方法时，匿名内部类更合适。

## 成员内部类

```java
class Car {
    class Engine {
        // 内部类
    }
}
```

### 特性说明

- 内部类可访问外部类的所有成员（包括 `private`）
- 内部类会单独编译成 `.class` 文件：如 `Car$Engine.class`
- 外部类需通过外部对象创建内部类对象：
```java
Car car = new Car();
Car.Engine engine = car.new Engine(); // 通过外部对象创建内部类对象
```
> 写法 `new Car().new Engine()` 虽然合法，但不推荐（外部对象无法复用）

## 匿名内部类

匿名内部类是实现了父类/接口的**匿名子类对象**，用于**快速定义并创建一次性使用的子类实例**。

### 语法形式

```java
ParentType obj = new ParentType() {
    @Override
    public void method() {
        // 实现/重写方法
    }
};
```

### 编译机制说明

- 匿名类继承你指定的类/接口（本质是 `extends` / `implements`）
- 编译器会自动生成一个无名类，类似 `ParentType$1.class`

### 使用场景

- 常用于接口/抽象类作为方法参数时
```java
makeSound(new Animal() {
    @Override
    public void sound() {
        System.out.println("Meow");
    }
});
```

## Lambda 表达式

### 只有函数式接口类型才可使用 Lambda 表达式

**Lambda 表达式是一种仅用于函数式接口类型的语法糖**，其本质是创建一个**函数式接口的匿名实现对象**（引用类型）。该匿名对象可作为参数传递，或赋值给变量，从而支持函数式编程场景。

函数式接口需满足：

- 接口中**只能包含一个抽象方法**，包括自身定义及从父接口继承的方法在内
- 可含多个 `default` / `static` 方法

```java
@FunctionalInterface
interface MyFunc {
    void run();	// 有且只有一个抽象方法，包括自身定义及父类接口继承的方法
    static void log(String s) {}
    default void help() {}
}
```

> **Lambda 表达式只能用于函数式接口**。函数式接口是指只包含一个抽象方法的接口，如常见的 `Runnable`（无参无返回）、`Function<T, R>`（一参一返回）等。

### Lambda 语法结构 & 简化规则

#### 标准语法结构

```java
(参数列表) -> {
    // 方法体
    return 返回值;
}
```

#### 简化规则

| 条件 | 可省略 |
|------|----------|
| 参数类型可推断 | 参数类型 |
| 仅一个隐式类型参数 | 小括号 |
| 方法体为单个合适的表达式 | `{}`、`;`、`return` |

- 上下文**参数类型明确可推断**：可省略【参数类型】

  - 上下文可推断：`Function<Integer, Integer> f = x -> 2 * x;`
  - 反例（编译失败）：`Object o = (Integer x) -> 2 * x;`。目标类型 `Object` 不是函数式接口，显式写出参数类型也无济于事。

- **仅有一个参数且省略了参数类型**：可省略【`()`】
  - 只有一个参数：`Function<Integer, Integer> f = x -> 2 * x;`
  - 没有 / 有多个参数：`BiFunction<Integer, Integer, Integer> f = (a, b) -> a + b;`

- **方法体为单个合适的表达式**：可省略【`{}`、`;`、`return`】
  - 仅有一行代码（即使有返回值）：`Function<Integer, Integer> f = x -> 2 * x;`
  - 有多行代码：见下面的示例

### 使用示例

```java
// 没有参数和返回值
Runnable r = () -> System.out.println("Running");

// 有参数有返回值，仅一行代码可省略 {}
Function<Integer, Integer> f = x -> x * x;

// 多行代码：不能省略 ;、{}、return，但可省略参数括号（仅1个参数）
Function<Integer, Integer> g = x -> {
    int y = x + 1;
    return y * y;
};

// 函数式接口作为参数
public static void calc(Function<Integer, Integer> func) {
    int result = func.apply(5);
    System.out.println("输出：" + result);
}

// ✅ 方式 1：直接传入 Lambda 表达式（等价于匿名对象）
calc(x -> x + 10); // 输出：15

// ✅ 方式 2：传入已声明的函数式接口变量（Lambda 表达式的返回对象）
calc(f);           // 输出：25
```

> Lambda 表达式等价于创建函数式接口的**匿名实现对象**。

**相关笔记**　[接口与多态](接口与多态.md) · [线程与线程池](../并发编程/线程与线程池.md)
