---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Maven", "Java"]
topics: ["clean", "default", "site", "生命周期阶段", "插件目标", "mvn 命令"]
source: ["v1.0.0 / Day28_2"]
---

# Maven 生命周期与插件

执行 `mvn clean package` 时，Maven 先清理旧产物，再沿默认生命周期执行到打包阶段。编译、测试和打包各由绑定到相应阶段的插件目标完成。

## Maven 构建执行机制

### 生命周期（Lifecycle）

Maven 有三套独立的内置生命周期。命令行可以指定某个阶段，也可以直接指定插件目标。

- **clean**：清理产物
- **default**：构建流程（编译、打包等）
- **site**：生成站点文档

### 阶段（Phase）

每个生命周期由多个阶段组成，阶段按顺序执行。

| 常见阶段     | 所属生命周期 | 说明                      |
| ------------ | ------------ | ------------------------- |
| **clean**    | clean        | 删除构建产物（如 target） |
| **validate** | default      | 校验项目结构和参数        |
| **compile**  | default      | 编译主源码                |
| **test**     | default      | 执行测试                  |
| **package**  | default      | 打包为 jar/war            |
| **install**  | default      | 安装至本地仓库            |
| **deploy**   | default      | 部署至远程仓库            |

> `mvn 阶段` 指令会从该阶段所属生命周期的**起始阶段开始顺序执行**，直到目标阶段，并执行这些阶段中绑定的所有插件目标（goal）。

### 插件与目标（Plugin & Goal）

插件可通过 `<executions>` 把目标绑定到阶段。下方的 `demo-plugin` 是用于说明结构的占位插件。直接调用插件目标时，例如 `mvn dependency:tree`，可以查看项目的依赖树，无需先执行整套打包流程。

- **插件（Plugin）**：构建功能模块，一个插件可包含多个目标（Goal）
- **目标（Goal）**：插件中的具体执行任务，可与生命周期阶段绑定执行

```xml
<build>
  <plugins>
    <plugin>
      <groupId>org.example</groupId>
      <artifactId>demo-plugin</artifactId>
      <version>1.0</version>
      <executions>
        <execution>									<!-- 每个 execution 只能绑定一个 phase-->
          <phase>compile</phase>           <!-- 绑定执行阶段 -->
          <goals>
            <goal>do-something</goal>      <!-- 执行目标，可添加多个 <goal> 标签 -->
          </goals>
        </execution>
      </executions>
    </plugin>
  </plugins>
</build>
```

**相关笔记**　[Maven 项目结构与 POM](Maven%20项目结构与%20POM.md) · [Maven 依赖与仓库](Maven%20依赖与仓库.md)
