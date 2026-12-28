---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Maven", "Java"]
topics: ["构件坐标", "仓库", "settings.xml", "镜像", "依赖传递", "版本冲突", "scope"]
source: ["v1.0.0 / Day28_1", "v1.0.0 / Day28_2"]
---

# Maven 依赖与仓库

依赖下载失败，先核对坐标、仓库和镜像。依赖已经下载，运行时仍然找不到类，再检查最终选中的版本和它在哪些阶段可用。

## 坐标 (Coordinates)

Maven 用 `groupId`、`artifactId` 和 `version` 标识一组发布产物。下面的 POM 片段只展示这三项。

```xml
<project>
  <groupId>org.mybatis</groupId>         <!-- 项目所属组织（通常是域名反写） -->
  <artifactId>mybatis</artifactId>       <!-- 模块名，唯一标识名称 -->
  <version>3.5.10</version>              <!-- 版本号 -->
</project>
```

> 同一版本可能同时发布主 JAR、源码和文档，定位具体文件还要看扩展名和分类符（classifier）。例如源码包通常带 `-sources.jar` 后缀。

## 仓库（Repository）

Maven 仓库用于存放构建所需的依赖资源，分为本地仓库和远程仓库。

### 仓库类型

| 类型         | 说明                                      |
| ------------ | ----------------------------------------- |
| **本地仓库** | 保存下载的依赖和本机安装的构件，默认在 `~/.m2/repository` |
| **中央仓库** | Maven 官方公共仓库，包含大量开源组件      |
| **私有仓库** | 企业部署用于内部共享或加速载入            |

> 本地仓库没有可用构件，或需要检查更新时，Maven 会按生效的仓库配置访问远端。私服可以通过镜像配置代理中央仓库，此时下载请求直接发往私服。

## settings.xml 配置

Maven 会合并安装目录中的 `conf/settings.xml` 和用户目录中的 `~/.m2/settings.xml`。同一项配置发生冲突时，用户配置优先。

个人电脑上的仓库位置、镜像等配置可以只写进用户文件。

### 修改本地仓库路径

```xml
<settings>
  <localRepository>绝对路径</localRepository>
</settings>
```

### 配置镜像仓库

```xml
<mirrors>
  <mirror>
    <id>镜像标识符（自定义命名，需在 mirrors 中唯一）</id>
    <mirrorOf>指定要替换的仓库，一般为 central</mirrorOf>
    <name>镜像名称（描述用，无实际作用）</name>
    <url>镜像地址（通常为 CDN 加速后的仓库）</url>
  </mirror>
</mirrors>
```

> 将 `<mirrors>` 放在 `<settings>` 下。`mirrorOf` 决定镜像替代哪些仓库，例如 `central` 只匹配中央仓库。

## 依赖管理

### 依赖声明与传递

依赖管理即对 `<dependencies>` 中引入的资源（如 Jar 包）的配置控制，主要包括：

- **依赖配置**：通过 `pom.xml` 中的 `<dependencies>` 标签声明当前项目所需的外部资源（Jar 包）。
- **依赖传递**：Maven 根据依赖范围解析间接依赖。未另行管理版本时，通常优先选择路径较短的版本，深度相同则先声明者优先。`optional` 表示下游项目默认不继承这项依赖，`exclusions` 用于排除某条路径带来的间接依赖。
- **依赖范围**：通过 `<scope>` 标签设置依赖在编译、运行、测试、打包等阶段的可见性和参与度。

> 依赖配置是“**把书买回来并放到书架上**”【取操作】，`import` 是“**到书架找书看**”【编译器找操作】

### 依赖范围表（scope）

表中“传递”表示通常能否作为间接依赖传给下游，“打包”以常见 WAR 为例。普通 JAR 默认不把依赖一起打进包。`import` 用在 `dependencyManagement` 中导入类型为 `pom` 的 BOM，只引入版本管理信息。

| Scope               | 编译 | 运行 | 测试 | 传递 | 打包 | 用途说明                            |
| ------------------- | ---- | ---- | ---- | ---- | ---- | ----------------------------------- |
| **compile（默认）** | ✅    | ✅    | ✅    | ✅    | ✅    | **主业务模块**（Spring）            |
| **provided**        | ✅    | ❌    | ✅    | ❌    | ❌    | **容器提供**（servlet-api，Tomcat） |
| **runtime**         | ❌    | ✅    | ✅    | ✅    | ✅    | **编译时用不到**（JDBC 驱动）       |
| **test**            | ❌    | ❌    | ✅    | ❌    | ❌    | **测试框架**（JUnit）               |
| **import**          | ❌    | ❌    | ❌    | ❌    | ❌    | **仅用于 BOM 版本导入**             |

> 接口或功能由容器提供实现的依赖应设置为 `provided`，**因为添加依赖的目的只是为了通过编译，其具体实现由容器在运行时提供**。

**依赖管理示例**

> 原例用于说明标签。实际引用 Connector/J 8.0.33 时，按[官方 Maven 坐标](https://dev.mysql.com/doc/connector-j/en/connector-j-installing-maven.html)将下方的 `groupId` 改为 `com.mysql`，即 `com.mysql:mysql-connector-j:8.0.33`。

```xml
<dependencies>
  <dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <version>8.0.33</version>
    <scope>runtime</scope>       <!-- 依赖范围 -->
    <optional>true</optional>     <!-- 声明为可选依赖，不传递给下游项目 -->
    <exclusions>                  <!-- 排除上游传递依赖，避免冲突 -->
      <exclusion>
        <groupId>org.slf4j</groupId>	<!-- 不需要version，排除所有版本 -->
        <artifactId>slf4j-api</artifactId>
      </exclusion>
    </exclusions>
  </dependency>
</dependencies>
```

**相关笔记**　[Maven 项目结构与 POM](Maven%20项目结构与%20POM.md) · [Maven 生命周期与插件](Maven%20生命周期与插件.md)
