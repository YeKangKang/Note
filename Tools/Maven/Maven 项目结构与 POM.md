---
authors: ["Yuheng Ye", "GPT-4o", "GPT-6 (Codex)"]
tags: ["Maven", "Java"]
topics: ["pom.xml", "标准目录", "构建产物", "Archetype"]
source: ["v1.0.0 / Day28_1", "v1.0.0 / Day28_2"]
---

# Maven 项目结构与 POM

打开一个 Maven 项目，先读根目录的 `pom.xml`，再看 `src` 下的源码和资源。构建生成的文件集中放在 `target`，清理后可以重新生成。

## Maven 概述

Maven 是一个 Java 项目管理工具，基于 POM (项目对象模型) 的思想，提供统一的项目结构、依赖管理和构建流程。

- **依赖管理**：解析依赖关系、下载构件，并在版本冲突时按规则选择版本
- **项目构建**：基于生命周期进行编译、打包、清理、部署
- **结构统一**：标准化的模块化结构

### Maven 核心组成

| 组成                | 说明                                             |
| ------------------- | ------------------------------------------------ |
| **`pom.xml`**       | 项目核心配置文件                                 |
| **生命周期 / 阶段** | Maven 构建的预定义流程                           |
| **依赖管理**        | 自动解析和管理依赖的资源                         |
| **仓库**            | 依赖资源存放地                                   |
| **插件**            | 包含操作目标的功能集合，用于编译、打包等构建任务 |

## POM 常用标签（项目对象模型）

`pom.xml` 是 Maven 项目的核心配置文件，定义了项目的依赖、构建方式、插件使用等，其常用标签为：

- **坐标**：`groupId`、`artifactId`、`version`
- **依赖列表**：`dependencies`
- **构建、插件列表**：`build`、`plugins`
- **模块结构**：`modules`（多模块项目）
- **仓库地址**：`repositories`（用于定位依赖来源）
- **继承、属性**：`parent`、`properties`

> POM 可视为 Maven 的“说明书”，告诉它该怎么构建项目、用什么工具、去哪里找资源。

## Maven 项目结构

### 工程目录结构（标准 Java 项目）

```bash
my-app/
├── pom.xml                # 项目构建描述文件（核心）
├── src/                   # 源代码根目录
│   ├── main/              # 主程序代码
│   │   ├── java/          # Java 源码
│   │   ├── resources/     # 配置文件、资源文件（不编译）
│   └── test/              # 测试代码
│       ├── java/          # 测试源码
│       └── resources/     # 测试资源文件
└── target/                # 编译输出目录（Maven 自动生成）
```

### 构建产物结构（target）

```bash
target/
├── classes/                 # 编译后的主程序 class 文件
├── test-classes/            # 编译后的测试 class 文件
├── my-app-1.0-SNAPSHOT.jar  # 打包产物（取决于 packaging 类型）
├── generated-sources/       # 插件生成的源码（如 Lombok）
└── surefire-reports/        # 测试报告（配合 Surefire 插件）
```

## Archetype 项目模板

Archetype 是 Maven 提供的项目模板机制，用于快速生成标准化项目骨架，常见原型：

- `maven-archetype-quickstart`：普通 Java 项目骨架
- `maven-archetype-webapp`：Web 项目骨架

```bash
# 使用 Maven 命令行生成 Web 项目骨架（等价于 IDEA 中选择 Web 模板）

mvn archetype:generate \
  -DgroupId=com.yuheng \                           	# 设置 groupId
  -DartifactId=my-app \                          		# 设置 artifactId
  -Dversion=1.0 \                                  	# 设置 version（默认 1.0-SNAPSHOT）
  -DarchetypeArtifactId=maven-archetype-webapp \  	# 使用的 Archetype 模板名
  -DinteractiveMode=false                          	# 关闭交互模式，使用默认值快速生成
```

> Web 模板生成的目录随模板版本而异。若只生成了 `src/main/webapp`，可按需补上 Java 源码、资源和测试目录。

> 下方是带参数注释的示意命令。在 Bash 或 zsh 中执行前，删除每行末尾的注释和空白，让续行反斜杠紧挨换行符。

**相关笔记**　[Maven 依赖与仓库](Maven%20依赖与仓库.md) · [Maven 生命周期与插件](Maven%20生命周期与插件.md) · [Java · 从源码到运行](../../Languages/Java/语言基础/从源码到运行.md)
