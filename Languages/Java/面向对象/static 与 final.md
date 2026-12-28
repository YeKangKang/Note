---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "OOP"]
topics: ["类变量", "静态方法", "静态初始化块", "final 类", "final 方法", "final 引用"]
source: ["v1.0.0 / Day3_2", "v1.0.0 / Day4_2", "v1.0.0 / Day6_1"]
---

# static 与 final

`static` 决定成员归类还是归实例，`final` 限制重新赋值、重写或继承。两者可同时使用。即使字段是 `static final`，它引用的容器仍可能允许修改内容。

## static 关键字

### static 修饰变量与方法

| 对象级（非static） | 类级（static） |
|--------|----------------|
| 每个对象一份 | 所有对象共享一份 |

- **静态变量**：归属于类，内存中只有一份，所有对象共享。
- **静态方法**没有当前实例。访问实例成员时，需要显式提供对象引用。

```java
public class Util {
    public static int square(int x) {
        return x * x;
    }
}
Util.square(5); // 直接通过类调用
```

## 类成员与初始化顺序

类变量随类存在。销毁一个实例不会清空类变量，特定类的初始化块通常只执行一次。

### static 变量（类变量）

```java
public class Student {
    static int count = 0;     // 所有 Student 对象共享
    String name;
    public Student(String name) {
        this.name = name;
        count++;
    }
}
```

### static 方法（类方法）

```java
public class Tool {
    public static void greet() {
        System.out.println("Hello!");
    }
}
Tool.greet(); // 通过类名调用
```

### static 代码块（静态初始化块）

```java
static {
    System.out.println("静态代码块运行");
}
```

- 通常在类初始化时执行一次，常用于初始化静态资源。

## `final` 关键字使用总结

`final` 表示“不可更改”，可修饰类、方法、变量。

### 修饰类

```java
final class A {}
```
- 表示该类不能被继承。
- 常用于 API 中如 `String`、`Integer` 等安全性要求高的类。

### 修饰方法

```java
public final void print() {}
```
- 表示该方法不能被子类重写。

### 修饰变量（常量）

#### 基本类型

```java
final int a = 10;
a = 5; // 报错
```

#### 引用类型

```java
final Cat c = new Cat();
c = new Cat(); // 报错
c.name = "黑猫"; // 成员属性可改
```
- 被 `final` 修饰的变量**只能初始化一次，之后不可重新赋值**
- `final` 引用不能指向新对象，但对象内容可变。

#### 成员变量初始化方式

- 显式初始化：`final String NAME = "白猫";`
- 构造方法内初始化：
```java
final String NAME;
public Cat(String name) {
    this.NAME = name;
}
```

**相关笔记**　[类、对象与封装](类、对象与封装.md)
