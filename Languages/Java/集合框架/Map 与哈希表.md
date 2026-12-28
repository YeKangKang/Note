---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Java", "Collections"]
topics: ["键值对", "HashMap", "LinkedHashMap", "哈希冲突", "Map 遍历", "自定义键", "不可变集合", "断点调试"]
source: ["v1.0.0 / Day8_1", "v1.0.0 / Day7_2"]
---

# Map 与哈希表

用学号查学生时，学号是键，学生对象是值。同一个键再次写入会替换旧值。不同的键即使落在同一个桶中，也可以同时存在。理解这两种情况，就能区分“更新”和“冲突”。

## Map 接口与双列集合概述

- `Map` 接口表示**双列集合**，每个元素由一个 `key` 映射一个 `value`，称为“键值对”
- 相比 `Collection` 下的单列集合（如 `List`、`Set`），`Map` 元素**成对存在**，结构如下：

```text
key1 -> value1
key2 -> value2
...
```

### 特性回顾

- `Map` 中的每个 `key` 必须唯一，不允许重复
- `value` 可重复
- 泛型参数 `K` 和 `V` 都要求引用类型。用基本类型传参时可以通过自动装箱转换。
- 例如 `Map<Integer, String>` 的键类型为 `Integer`，传入 `int` 时可以自动装箱。

## Map 的常用实现类

### HashMap

- 最常用的 `Map` 实现类，底层基于 **哈希表结构（数组 + 链表 / 红黑树）**
- 不保证元素的存取顺序
- 插入效率高，允许 `null` 键和多个 `null` 值
- 普通键通过哈希值定位桶，再比较键。HashMap 对 `null` 键有专门处理。

### LinkedHashMap

- `HashMap` 的子类，底层为**哈希表 + 双向链表结构**
- 默认保留插入顺序，也可通过构造参数配置为访问顺序。
- 插入、查询效率与 `HashMap` 相近

> `LinkedHashMap` 双向链表仅作为顺序辅助，不参与哈希定位与查找。

## Map 接口常用方法

| 方法签名                                      | 说明                                      |
|-----------------------------------------------|-------------------------------------------|
| `V put(K key, V value)`                       | 添加键值对；若键存在则覆盖旧值            |
| `V get(Object key)`                           | 根据键获取对应的值                        |
| `V remove(Object key)`                        | 删除指定键的键值对，返回被删的值          |
| `boolean containsKey(Object key)`             | 判断是否包含指定的键                      |
| `Set<K> keySet()`                             | 获取所有键的集合（`Set` 类型）            |
| `Set<Map.Entry<K,V>> entrySet()`              | 获取所有键值对组成的 `Entry` 集合        |

## 遍历 Map 的两种方式

### 使用 `keySet()`（常用于“键找值”）

```java
Map<String, String> map = new HashMap<>();
for (String key : map.keySet()) {
    String value = map.get(key);
    System.out.println(key + " = " + value);
}
```

> `keySet()` 返回键的集合视图，可以用 `map.get(key)` 查询对应的值。

### 使用 `entrySet()`（同时使用键和值）

```java
for (Map.Entry<String, String> entry : map.entrySet()) {
    System.out.println(entry.getKey() + " = " + entry.getValue());
}
```

> `Entry<K, V>` 是键值对的封装对象，调用 `getKey()` / `getValue()` 分别获取键和值。

## HashMap 怎样定位键

一次 `put(key, value)` 要回答两个问题。先确定去哪个桶查找，再判断桶内是否已有相等的键。

1. **定位桶。** OpenJDK 17 会对键的哈希值做扰动，再用表长减一作为掩码定位桶。表长为 16 时，扰动后的值 1 和 17 都会落在 1 号桶。
2. **判断相等。** 同一个桶可以容纳多个不同的键。哈希值相同还要看键是否为同一对象，或是否通过 `equals` 判等。
3. **更新或插入。** 找到相等的键就替换对应的值，否则增加新映射。好的哈希函数能让键均匀分布，减少集中在少数桶内的比较。

### 碰撞、冲突与树化

不同键的 `hashCode()` 可能相同。即使哈希值不同，映射到有限的桶时也可能发生冲突。数组负责定位桶，桶内节点可以组成链表或红黑树。

以 OpenJDK 17 的 `putVal` 为例，向已有至少 8 个节点的链表插入新键时会尝试树化。如果此时表长小于 64，会优先扩容。这是具体实现的策略，不能仅看链长推断某个桶已经变成树。

## HashMap 存储自定义对象（作为 key）

- 若两个不同实例要按字段匹配同一键，应同时实现 `equals` 和 `hashCode`。键放入映射后，参与这两个方法的字段应保持稳定。
- 以 `Student` 为键、住址为值。下面只给出方法骨架，实际实现应补全返回值。完整判重示例见文末的 List、Set 笔记。

```java
@Override
public boolean equals(Object obj) {
    // 判断姓名和年龄是否相同
}

@Override
public int hashCode() {
    // 结合姓名和年龄生成哈希码
}
```

## JDK 9：创建不可变集合的简洁语法

```java
Set<String> set = Set.of("a", "b", "c");
Map<String, Integer> map = Map.of("a", 1, "b", 2);
List<String> list = List.of("a", "b");
```

> ✅ 优点：简洁，便于快速构建集合。
> 工厂方法返回的集合不允许增删或替换元素。元素本身仍可能是可变对象。

## IDEA 调试功能简介（Debug）

- 可在代码行左侧添加“断点”，程序执行至该处暂停
- 常见调试操作：
  - `Step Over (F8)`：逐行执行
  - `Step Into (F7)`：进入方法体内部调试
  - 变量面板：查看当前作用域内变量的值
- Debug 常用于分析代码执行流程、变量值变化、异常发生位置等

参考资料见 [OpenJDK 17 · HashMap 实现](https://github.com/openjdk/jdk17u/blob/master/src/java.base/share/classes/java/util/HashMap.java)。

**相关笔记**　[对象相等性与哈希](../常用API/对象相等性与哈希.md) · [List、Set 与排序](List、Set%20与排序.md)
