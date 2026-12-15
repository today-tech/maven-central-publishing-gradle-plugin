# Changelog

本文件记录本项目的重要变更。

格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

当前发布使用插件 ID `cn.infra-tech.maven-central-publishing`；标为「旧版」的条目属于原插件 ID `cn.taketoday.maven-central-publishing`。

## [Unreleased]

## [0.0.2] - 2026-12-15

### 变更

- 更新插件描述，并将 Maven POM 中的组织信息更新为 Infra Tech。
- 将 Gradle Plugin Portal 的项目链接改为 [Infra Tech 官网的插件使用指南](https://infra-tech.cn/tools/maven-central-publishing/)。

## [0.0.1] - 2026-11-28

Infra Tech 命名空间下的首个正式版本，已发布到 [Maven Central](https://central.sonatype.com/artifact/cn.infra-tech/maven-central-publishing-gradle-plugin/0.0.1)。

### 变更

- **不兼容**：Gradle 插件 ID 从 `cn.taketoday.maven-central-publishing` 改为 `cn.infra-tech.maven-central-publishing`。从 `1.0` 或 `1.0.1` 迁移时，在 `plugins` 块中使用新 ID 和版本 `0.0.1`，并在 `settings.gradle` 的 `pluginManagement.repositories` 中添加 `mavenCentral()`。继续使用旧版时保留原 ID。
- **不兼容**：插件实现工件的 Maven 坐标从 `cn.taketoday:maven-central-publishing-gradle-plugin` 改为 `cn.infra-tech:maven-central-publishing-gradle-plugin`。直接依赖实现工件的项目需要更新坐标。
- **不兼容**：Java 包名从 `cn.taketoday.publishing` 改为 `infra.publishing`。如果构建脚本直接引用 `BundleFormat`、`PublishingType` 等插件类型，请更新导入或全限定类名。

## [旧版 1.0.1] - 2026-10-18

### 新增

- 快照发布支持 Gradle 配置缓存。`-SNAPSHOT` 版本通过 `publishToMavenCentral` 发布时可以写入并复用配置缓存。

### 变更

- **不兼容**：快照发布仓库和任务名统一为 `mavenCentral`，移除 `mavenCentralSnapshots` 命名：
  - `publishAllPublicationsToMavenCentralSnapshotsRepository` → `publishAllPublicationsToMavenCentralRepository`
  - `publish<Publication>PublicationToMavenCentralSnapshotsRepository` → `publish<Publication>PublicationToMavenCentralRepository`
  - `MavenCentralPublishingPlugin.SNAPSHOT_REPOSITORY_NAME` 的值由 `mavenCentralSnapshots` 改为 `mavenCentral`。
- 快照发布复用 `mavenCentralUsername` / `mavenCentralPassword`。使用默认 Gradle 凭据时，配置缓存只保存 `mavenCentral` 凭据身份，不保存凭据值。
- 通过 `mavenCentral { credentials { ... } }` 显式设置凭据时，Gradle 会按标准行为禁用发布任务的配置缓存。
- `--dry-run` 不要求提供发布凭据；真实发布时按 `mavenCentral` 凭据身份解析凭据。

### 修复

- 修复开启配置缓存后快照发布失败并报 `The value of this property has been discarded during serialization` 的问题。
- 避免在快照发布任务执行阶段访问已被配置缓存丢弃的 `PublishToMavenRepository.repository`。

### 文档

- 补充发布插件公共常量的 Javadoc。
- 更新快照发布、保留仓库名称和配置缓存相关文档。

## [旧版 1.0] - 2026-10-18

### 新增

- 首个稳定版本。
- 正式版本通过本地 staging 仓库、ZIP/TAR.GZ bundle 和 Maven Central Portal Publisher API 发布。
- 支持多模块 publication 聚合、发布状态轮询与失败重试。
- 支持 `-SNAPSHOT` 版本直接发布到 Maven Central Snapshots。
- 提供 `mavenCentral {}` DSL，用于配置 bundle、凭据、发布类型、超时和重试策略。
- 支持 Gradle 配置缓存下的 bundle 创建与上传依赖图。

[Unreleased]: https://github.com/today-tech/maven-central-publishing-gradle-plugin/compare/v0.0.2...main
[0.0.2]: https://github.com/today-tech/maven-central-publishing-gradle-plugin/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/today-tech/maven-central-publishing-gradle-plugin/tree/v0.0.1
[旧版 1.0.1]: https://plugins.gradle.org/plugin/cn.taketoday.maven-central-publishing/1.0.1
[旧版 1.0]: https://plugins.gradle.org/plugin/cn.taketoday.maven-central-publishing/1.0
