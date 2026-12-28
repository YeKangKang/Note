---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Redis", "Java", "Jedis"]
topics: ["Jedis", "JedisPool", "JedisPoolConfig", "连接借还", "JedisConnectionFactory"]
source: ["v1.0.0 / Day29_2"]
---

# Jedis 连接与连接池

同样是调用 `close()`，直接创建的 `Jedis` 对象会关闭连接，从池里借出的对象则通常会归还连接。并发访问时让多个线程共享连接池，每次操作单独借用连接。

## Redis 的 Java 客户端驱动

Java 访问 Redis 可以选择不同的客户端。下面保留课程使用的 `Jedis` 和 `JedisPool` 写法，便于阅读已有项目。

> 从 Jedis 7.2.0 起，[新版连接 API](https://redis.io/docs/latest/develop/clients/jedis/connect/) 提供内置连接池的 `RedisClient`，旧的 `JedisPool` 已被弃用。

- **Jedis** 的单个连接对象不适合跨线程共享，可通过连接池复用。
- **Lettuce：**基于 Netty，线程安全，支持异步与响应式，适合多线程共享连接场景
- **Redisson：**线程安全，封装丰富，支持分布式锁、队列等高级功能，适用于分布式需求

## Jedis

直接用 `new Jedis(host, port)` 创建单个连接，适合演示一次完整的请求。

> 许多方法名和 Redis 命令相对应，例如 `jedis.set` 和 `jedis.get`。

### 客户端连接对象（`Jedis`）

| 方法                                   | 含义                   |
| -------------------------------------- | ---------------------- |
| **`new Jedis(String host, int port)`** | 创建连接对象           |
| `auth(String password)`                | 使用已有密码认证当前连接           |
| `select(int index)`                    | 选择数据库索引         |
| `close()`                              | 释放连接或将其归还给连接池 |

> 下例直接创建了 `Jedis`，没有使用连接池，末尾的 `close()` 实际会关闭连接。`auth` 是登录认证，示例密码仅作占位。

**例：建立连接对象并与服务器交互**

```java
Jedis jedis = new Jedis("127.0.0.1", 6379); // 建立连接
jedis.auth("123456"); // 设置密码（可选）
jedis.select(0); // 选择数据库（可选）

jedis.set("name", "zhangsan");
String name = jedis.get("name");
jedis.close(); // 关闭连接（归还到连接池）
```

## JedisPool 的连接借还

`JedisPool` 统一管理可复用的连接。池可以共享，借到的每个 `Jedis` 实例应由当前调用方独占。

- 有空闲连接时直接复用，必要时在容量上限内创建新连接
- 访问 Redis 时从池中获取 Jedis 对象，用完归还
- 用 `try-with-resources` 管理借出的对象，确保发生异常时仍会调用 `close()`

### 配置连接池参数（`JedisPoolConfig`）

| 方法                        | 含义                                                 |
| --------------------------- | ---------------------------------------------------- |
| **`new JedisPoolConfig()`** | 创建连接池配置对象                                   |
| `setMaxTotal(int max)`      | 最大连接数（`借出 + 空闲 ≤ maxTotal`）               |
| `setMaxIdle(int max)`       | 最大空闲连接数，归还时超出限制的连接会被销毁                     |
| `setMinIdle(int min)`       | 目标空闲连接数，是否定期补足还取决于空闲检查配置 |

### 创建连接池（`JedisPool`）

| 方法                                    | 含义                         |
| --------------------------------------- | ---------------------------- |
| **`new JedisPool(config, host, port)`** | 创建连接池对象（有多种重载） |
| `getResource()`                         | 从连接池获取 Jedis 实例      |
| `close()`                               | 关闭连接池                   |

> 下面的工具类从类路径下的 `redis.properties` 读取配置。每次调用 `getJedis()` 后，由调用方归还借出的连接。`closeJedisPool()` 用于应用关闭时释放整个池。

### 工具类封装示例：JedisConnectionFactory

```java
public class JedisConnectionFactory {
    private static final JedisPool jedisPool;
    private static final int maxTotal;
    private static final int maxIdle;
    private static final int minIdle;
    private static final int port;
    private static final String host;

    // 静态初始化块：类加载时读取配置并初始化连接池
    static {
        // 从类路径下的 redis.properties 读取连接池配置参数
        ResourceBundle rb = ResourceBundle.getBundle("redis");
        maxTotal = Integer.parseInt(rb.getString("redis.maxTotal"));
        maxIdle = Integer.parseInt(rb.getString("redis.maxIdle"));
        minIdle = Integer.parseInt(rb.getString("redis.minIdle"));
        port = Integer.parseInt(rb.getString("redis.port"));
        host = rb.getString("redis.host");

        // 构造 JedisPoolConfig 对象并设置参数
        JedisPoolConfig config = new JedisPoolConfig();
        config.setMaxTotal(maxTotal);
        config.setMaxIdle(maxIdle);
        config.setMinIdle(minIdle);

        // 创建 JedisPool 连接池对象
        jedisPool = new JedisPool(config, host, port);
    }

    // 对外提供 Jedis 连接对象
    public static Jedis getJedis() {
        return jedisPool.getResource();
    }

    // 关闭连接池（通常用于程序关闭时释放资源）
    public static void closeJedisPool() {
        if (jedisPool != null) {
            jedisPool.close();
        }
    }
}

```

**相关笔记**　[Redis 数据类型与持久化](Redis%20数据类型与持久化.md)
