---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "Collections"]
topics: ["数组与链表", "ArrayList", "LinkedList", "HashSet", "LinkedHashSet", "Collections", "Comparable", "Comparator"]
source: ["v1.0.0 / Day7_2", "v1.0.0 / Day4_1"]
---

# List、Set 与排序

要按下标取值或保留重复项，先看 List。要去重，先看 Set。如果还要按首次插入的顺序遍历，可用 LinkedHashSet。排序时再决定是使用元素自身的顺序，还是为这次操作传入比较器。

## 常见数据结构与特点概览

### 栈（Stack）

- 特点：**后进先出（LIFO）**
- 操作限制：只允许在**栈顶**进行 `push`（压栈）与 `pop`（弹栈）
- 常见场景：方法调用栈、撤销操作、浏览器历史记录

### 队列（Queue）

- 特点：**先进先出（FIFO）**
- 操作限制：在一端入队（尾），另一端出队（头）
- 常见场景：排队系统、消息中间件、线程池任务调度

### 数组（Array）

- 特点：**连续内存块，支持随机访问**
- 查询效率高：通过索引快速访问
- 插入/删除代价高：涉及大量元素移动
- 适合：频繁查询场景

### 链表（Linked List）

- 特点：节点通过引用连接，**非连续内存**
- 增删效率高：只需修改前后引用指向
- 查询效率低：访问某个 index 时需从头遍历
- Java 中 `LinkedList` 为**双向链表**

### 红黑树（Red-Black Tree）

- 特点：**自平衡二叉搜索树**
- 解决普通 BST 插入有序数据时退化为链表的问题
- 保证操作时间复杂度为 `O(log n)`
- Java 中 `TreeMap`、`TreeSet` 的底层结构
- 哈希桶中的冲突较多时，HashMap 可以用红黑树改善查找性能。具体条件见 Map 笔记。

## List 接口与实现类

### List 接口特点

- 继承自 `Collection`，是**有序可重复集合**
- **具备索引**，支持通过索引访问、插入、删除

### 常用实现类

#### `ArrayList`

- 底层为数组结构
- 下标访问快，末尾追加的均摊成本低，在中间插入或删除通常需要移动元素。
- 适合：查询频繁、写操作少的场景

#### `LinkedList`

- 底层为双向链表结构
- 随机访问要遍历链表，头尾插入和删除开销小。按索引删除时仍需先定位元素。
- 提供头尾专用方法：
  - `addFirst()` / `addLast()`
  - `removeFirst()` / `removeLast()`
  - `push()` / `pop()`：视为栈使用
- 适合：频繁插入/删除、模拟队列/栈结构的场景

## ArrayList 类（动态数组）

### 问题背景

- 原生数组大小固定，无法动态扩容
- `ArrayList` 是 Java 提供的**动态数组容器**

### 定义方式

```java
import java.util.ArrayList;

// ✅ 推荐使用泛型限制数据类型（类型安全）
ArrayList<String> list = new ArrayList<>();      // 仅可存入 String 类型
ArrayList<Integer> nums = new ArrayList<>();     // 仅可存入 Integer 类型

// ⚠️ 原始类型（不使用泛型），不推荐
ArrayList mixedList = new ArrayList();           // 可存入任意引用类型，存在类型混杂风险
mixedList.add("Alice");
mixedList.add(123);  // 编译不报错，但运行时可能因类型转换错误崩溃
```

> ⚠️ ArrayList 不允许使用基本类型，如 `int`，请用对应包装类如 `Integer`

### 常见操作汇总

| 操作           | 示例                                | 说明                     |
|----------------|-------------------------------------|--------------------------|
| 添加元素       | `list.add("Alice");`                | 末尾添加元素             |
| 获取元素       | `list.get(0);`                      | 通过索引获取元素         |
| 替换元素       | `list.set(0, "Bob");`               | 替换指定位置元素         |
| 删除元素       | `list.remove(0);`                   | 删除指定索引的元素       |
| 获取大小       | `list.size();`                      | 当前元素个数             |
| 遍历           | `for (String s : list)`             | 增强 for 遍历元素        |

## Set 接口与 HashSet 机制

### Set 接口特点

- 继承自 `Collection`
- Set 不含重复元素。遍历次序由实现决定，例如 LinkedHashSet 保留插入顺序。

### HashSet 实现原理

- 基于 `HashMap` 实现，集合中每个元素作为 `HashMap` 的 key 存储，value 使用一个统一的占位对象（如 `PRESENT`）
- 插入流程：
  1. 通过 `hashCode()` 计算哈希值
  2. 在 OpenJDK 17 中，用扰动后的哈希值与 `capacity - 1` 做按位与，定位桶。
  3. 在桶内比较已有键，哈希值相等时再检查键的同一性或相等性。
  4. 已有相等元素时不再插入，否则添加新元素。

### 判重机制

- `hashCode()` 决定存入位置
- `equals()` 决定是否重复
- **两者必须一致重写**，才能保证判重逻辑有效

### 自定义对象判重示例（需重写两个方法）

```java
@Override
public boolean equals(Object o) {
    if (this == o) return true;
    if (o == null || getClass() != o.getClass()) return false;
    Student s = (Student) o;
    return age == s.age && Objects.equals(name, s.name);
}

@Override
public int hashCode() {
    return Objects.hash(name, age);
}
```

## LinkedHashSet

- 结构：**HashSet + 双向链表**
- 特点：在保证元素唯一性的同时，记录插入顺序
- 适合：既要判重、又要顺序可控的场景

## Collections 工具类

来自 `java.util.Collections`，用于简化集合常用操作。

| 方法                                       | 说明                     |
|--------------------------------------------|--------------------------|
| `addAll(Collection<T>, T... elements)`     | 向集合批量添加元素        |
| `shuffle(List<?>)`                         | 打乱列表元素顺序         |
| `sort(List<T>)`                            | 使用元素自身排序规则      |
| `sort(List<T>, Comparator<? super T>)`     | 使用指定比较器排序        |

> 除了前面提到的 `sort()`、`shuffle()` 等依赖顺序的方法外，`Collections` 工具类中还有大量方法的参数类型是 `Collection`，因此可以同时用于 `List` 和 `Set`。这类方法通常不依赖元素顺序，仅关注集合内容本身。

## 排序机制：`Comparable` vs `Comparator`

### `Comparable<T>` 接口

- 适用于**类自身具备固定排序规则**
- 实现 `compareTo(T o)` 方法
- 可直接用于 `Collections.sort(list)`

```java
public class Student implements Comparable<Student> {
    public int compareTo(Student o) {
        return this.age - o.age; // 升序
    }
}
```

### `Comparator<T>` 接口

- 适用于**临时指定排序规则**
- 实现 `compare(T o1, T o2)` 方法
- 用法：传入 `Collections.sort(list, comparator)`

```java
Collections.sort(list, new Comparator<Student>() {
    public int compare(Student o1, Student o2) {
        return o2.age - o1.age; // 降序
    }
});
```

### 多字段排序模板（常用写法）

```java
int result = o2.getAge() - o1.getAge(); // 年龄降序
if (result == 0) {
    result = o1.getName().charAt(0) - o2.getName().charAt(0); // 姓名升序
}
return result;
```

> 排序示例里的 `charAt(0)` 只比较姓名的第一个字符。同首字或空字符串需要另行处理。若要比较完整名称，可用 `String.compareTo`。

**相关笔记**　[Collection 与泛型](Collection%20与泛型.md) · [对象相等性与哈希](../常用API/对象相等性与哈希.md) · [Map 与哈希表](Map%20与哈希表.md)
