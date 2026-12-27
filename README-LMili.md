# ViaBackwards — LMili 适配版

- 原仓：https://github.com/ViaVersion/ViaBackwards （克隆时 HEAD `5816e39e`，版本 5.13.3-SNAPSHOT）
- 协议：GPL-3.0，保留原仓 `LICENSE` 与署名（authors 见 `plugin.yml`）
- 用途：允许旧版本客户端连接新版本服务端。**硬依赖 ViaVersion**（`plugin.yml` 中
  `depend: [ViaVersion]`），LMili 上需同时安装适配版 ViaVersion。
- 在 LMili 上使用 universal jar（`ViaBackwards-<version>.jar`，即上游官方发布形态，
  内含 bukkit / common / velocity / fabric 各模块）；LMili 走其中的 Bukkit 入口
  `com.viaversion.viabackwards.BukkitPlugin`。

## 改动清单

仅描述符与 CI，未改任何 Java 源码：

- 新增 `bukkit/src/main/resources/lmili.json`：id `viaversion.viabackwards`，
  通用插件声明 `"mainClass": "com.viaversion.viabackwards.BukkitPlugin"`
  （与 `plugin.yml` 的 `main` 一致，已核实），name `ViaBackwards`，
  publisher `ViaVersion`，trust `LOCAL`，type `plugin`，
  version `5.13.3-SNAPSHOT`，dependencies `[]`
  （对 ViaVersion 的硬依赖由 `plugin.yml` 的 `depend` 表达）。
  universal shadowJar 聚合 bukkit 模块资源，`lmili.json` 随之进入最终 jar 根目录。
- `bukkit/src/main/resources/plugin.yml`：上游已有 `folia-supported: true`，
  新增 `mili-supported: true`。其余项未动。
- 新增 `.github/workflows/build-release.yml`：`workflow_dispatch` + tag `v*` 触发，
  JDK 25，`bash gradlew --no-daemon :viabackwards:shadowJar -x test`，
  用 softprops/action-gh-release 上传 `build/libs/ViaBackwards-*.jar`
  （universal 模块 shadowJar 的产出目录为仓库根 `build/libs`，已核实
  `universal/build.gradle.kts`）。
- 删除克隆的 `.git` 目录（本地准备阶段）。

## 调度核查（如实记录）

对 bukkit / common / velocity / fabric 全部 341 个 Java 源文件 grep 核查
（`new Thread`、Executors/ThreadPoolExecutor、ForkJoinPool、Timer、
CompletableFuture、BukkitScheduler/getScheduler、runTask*）：

- ViaBackwards 自身**不自建线程、不建线程池、不用 BukkitScheduler**。
- 全部调度委托 ViaVersion 平台层 `Via.getPlatform()`，共三处：
  - `BukkitPlugin.onEnable`：`runSync(this::enable, 1)`（仅 lateProtocolVersionSetting 时）
  - `ViaBackwardsPlatform.enable`：`runRepeatingSync(new PlayerPacketsTickTask(), 1L)`
    （服务端协议 >= 1.21.2 时）
  - `ViaBackwardsPlatform.enable`：`runRepeatingSync(new ChestDialogViewTask(), 20L)`
    （服务端协议 >= 1.21.6 时）
- 因此在 LMili 上的实际调度行为取决于 ViaVersion 适配版的平台实现，
  本插件没有需要改走 LMili 统一调度的自有调度代码，也未做源码级调度改造。
  协议转换逻辑本身在 ViaVersion 的 Netty 管线中执行，同样由 ViaVersion 负责。

## 已知限制

- **本源码版未做 LMili 实机运行验证。** 此前压测中在 LMili 上跑通的是官方发布 jar
  加 `lmili.json` 的 repack 版；本仓库是从上游源码加描述符重新构建的版本，
  尚未在 LMili 服务器上实测，不能宣称已验证可用。
- 依赖 ViaVersion：没有适配版 ViaVersion 时本插件无法启用
  （`depend: [ViaVersion]`，且运行时要求 ViaVersion 版本不低于上游规定的最低版本，
  见 `ViaBackwardsPlatform.MINIMUM_VV_VERSION`）。
- 版本为上游快照 `5.13.3-SNAPSHOT`，非正式发布版；`mcVersionRange` 等上游声明未改。
- Fabric / Sponge 描述文件（`fabric.mod.json`、`META-INF/sponge_plugins.json`）
  及 Velocity 入口为上游原样，未做 LMili 相关改动，在 LMili 上不生效。

## 验证结果

- 本地构建成功：JDK 25 运行 Gradle 9.9.4，
  `:viabackwards:shadowJar -x test`（工具链按上游声明用 JDK 17 编译），
  `BUILD SUCCESSFUL`。产出 `build/libs/ViaBackwards-5.13.3-SNAPSHOT.jar`（1.4 MB，
  sha256 `ebbfb29be7c9a5eb98a9bb2f8966884352952371bd5332f051c15b2607d198be`）。
  注：本地网络环境下 `repo.viaversion.com` 直连超时、Gradle daemon/worker 的
  localhost 连接需 `preferIPv4Stack`，构建时用了本地 init script 绕过
  （viaversion 依赖预下载到 mavenLocal）；CI 环境无此问题，workflow 用标准命令。
- jar 内容检查通过：根目录含 `lmili.json`（id/mainClass 如上）与 `plugin.yml`
  （version 已展开为 5.13.3-SNAPSHOT，含 `folia-supported: true` 与
  `mili-supported: true`，`depend: [ViaVersion]`），
  且含主类 `com/viaversion/viabackwards/BukkitPlugin.class`。
- 未做 LMili 实机运行验证（见上）。
