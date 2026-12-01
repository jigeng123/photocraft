# 核心概念
`Cargo.toml` 是 Rust 项目的**配置清单文件(manifest)**,由 Rust 的包管理和构建工具 **Cargo** 读取。它用 TOML 格式写成,描述这个项目是什么、依赖什么、怎么构建。
**相关文件**-`Cargo.lock`:自动生成,记录依赖的精确版本,保证构建可复现。不用手动编辑。

[src](file:///c:/Users/Administrator/Desktop/photocraft/photocraft/Cargo.toml)：
## 主要内容

| 部分                 | 作用                                                                                          |
| -------------------- | --------------------------------------------------------------------------------------------- |
| `[package]`          | 整个项目的元信息:`名称name`、`版本version`、Rust edition、作者、许可证等                      |
| `[dependencies]`     | 运行时依赖的其他 crate(来自 crates.io、Git 或本地路径)                                        |
| `[dev-dependencies]` | 仅测试、示例、基准测试用的依赖                                                                |
| `[features]`         | 可选功能开关,可以按需启用某些代码或依赖(前面提到的 feature 名称就定义在这里)                  |
| `[workspace]`        | 默认整个项目是工作区,但是可以分工作区解耦管理项目各个部门,这时候使用workspace来组织各个工作区 |
| `[profile.*]`        | 编译优化选项,如 release 模式的优化级别                                                        |

>crate=模块/库/包

# 实际内容介绍

## 1. Workspace配置
Workspace:项目的各个部门
哪些目录属于此项目的各个部门,各部门的先后顺序,默认构建时哪些部门参与(一些特殊部门不进行参与构建)

- `resolver`依赖解析器版本
- `members`:`crates/` 下所有库、`apps/` 下所有应用、以及 `xtask`自动化任务,都属于这个 workspace。
- `default-members`:在根目录直接运行` cargo build / cargo test / cargo check `等命令时,默认作用的成员。
### workspace.package

这一段定义了整个工作区共享的包元信息。各个crate 不必各自重复填写,只需声明"继承"即可,这样所有 crate 的版本、edition(rust语言版本)、许可证、`rust-version`最低 Rust 版本能保持一致。


### workspace.dependencies
项目所有的依赖总目录
所有 crate 用到的依赖,在这里统一声明来源、版本和 feature。

使用方法
在根目录的配置中**声明**一个依赖
```toml
[workspace.dependencies]
serde = { version = "1", features = ["derive", "rc"] }
photocraft-geom = { path = "crates/geom" }
```
具体crate成员使用此依赖
```toml
[dependencies]
serde.workspace = true
photocraft-geom.workspace = true
```

#### 2. 依赖的四种来源写法

| 写法                    | 含义                                | 例子                                                     |
| ----------------------- | ----------------------------------- | -------------------------------------------------------- |
| `"1"`                   | 从 crates.io 取,版本满足 `^1`       | `thiserror = "2"`                                        |
| `{ version, features }` | crates.io,并指定 feature            | `serde = { version = "1", features = ["derive", "rc"] }` |
| `{ path = "..." }`      | 本地路径(workspace 内部 crate)      | `photocraft-geom = { path = "crates/geom" }`             |
| `{ git, rev }`          | 从 Git 仓库取,**钉死到某个 commit** | `craft = { git = "...craft-libs", rev = "f0f9bb38..." }` |
| `package = "..."`       | 重命名,将一个依赖的名字重命名       |                                                          |


>crates.io 是 Rust 官方的包注册中心(package registry),网址是 https://crates.io 。它是 Rust 生态里发布和下载 crate 的中央仓库,类似 npm(JavaScript)、PyPI(Python)
>指定 feature:一个库可能支持很多功能,但每个使用者只用其中一部分

#### 各依赖简介

##### (1) 通用craft 框架

`craft`,`craft-tracked`,`craft-ui-macros`
都是作者自己的craft通用框架 **craft-libs**(github仓库)。`craft` 是总入口,通过 `craft::ui::…` 访问各子模块。`default-features = false` 表示关闭默认 feature,只启用需要的,减小体积和编译时间。

##### (2) internal
PhotoCraft 专属 crate

| crate                      | 功能简介(推断)                         |
| -------------------------- | -------------------------------------- |
| `photocraft-geom`          | 几何基础模块                           |
| `photocraft-color`         | 色彩模块                               |
| `photocraft-raster`        | 像素栅格数据模块                       |
| `photocraft-raw`           | 相机 RAW 格式模块                      |
| `photocraft-tablet`        | 数位板输入模块                         |
| `photocraft-ipp`           | 图像处理管线模块                       |
| `photocraft-doc`           | **文档模型**:图层树、画布、图层属性等  |
| `photocraft-ops`           | 对文档的操作/命令                      |
| `photocraft-compose`       | **图层合成**:混合模式、蒙版,CPU 合成器 |
| `photocraft-gpu`           | **GPU 加速**:WebGPU/WebGL2 合成与渲染  |
| `photocraft-paint`         | 绘画/笔刷引擎,像素级处理               |
| `photocraft-algo`          | **滤镜与图像算法**                     |
| `photocraft-vector`        | 矢量图形(路径、形状)                   |
| `photocraft-text`          | 文字排版与字体加载                     |
| `photocraft-io`            | 文件的打开/保存、导入导出整合          |
| `photocraft-format`        | 文件格式相关                           |
| `photocraft-automation`    | 自动化:动作录制/批处理/脚本            |
| `photocraft-plugins`       | 插件系统                               |
| `photocraft-engine`        | 编辑引擎总入口                         |
| `photocraft-engine-core`   | 引擎核心                               |
| `photocraft-engine-paint`  | 引擎的绘画部分                         |
| `photocraft-engine-vector` | 引擎的矢量部分                         |
| `photocraft-ui-egui`       | **基于 egui 的界面实现**               |
| `photocraft-testkit`       | 测试工具                               |
| `craft-plist`              | 属性列表(plist)解析                    |
| `craft-psd`                | Photoshop PSD 读写                     |
| `craft-affinity`           | Affinity 文件格式支持                  |
| `photocraft-codecs`        | 位图编解码(PNG/JPEG 等)                |
| `photocraft-formats`       | 文件格式汇总层                         |



##### (4) external:外部能力
同样来自 craft-libs 的格式和工具库:

| crate                                  | 用途                                                   |
| -------------------------------------- | ------------------------------------------------------ |
| `craft-cms`                            | ICC 色彩管理                                           |
| `craft-heif`                           | HEIC/HEIF 解码                                         |
| `craft-pdf`                            | PDF                                                    |
| **各图像文件格式格式能力**             |                                                        |
| `craft-jpeg/tiff/svg/-raw`             | 各图像格式                                             |
| `craft-ora/kra/xcf/pdn/zip`            | 分层文件格式及压缩容器                                 |
| `craft-metadata`                       | EXIF 读写                                              |
| `craft-develop/crs`                    | RAW 显影相关                                           |
| **其他**                               |                                                        |
| `craft-i18n`                           | 界面多语言(注释说明翻译目录在编译时由 `build.rs` 嵌入) |
| `craft-update`                         | 应用更新检查                                           |
| `craft-nightly`                        | nightly 版本的配置隔离与启动协议                       |
| **常用第三方库**                       |                                                        |
| `thiserror`                            | 简化错误类型定义                                       |
| `serde` / `serde_json`                 | 序列化与 JSON                                          |
| `clap`、`clap_complete`、`clap_mangen` | 命令行解析、补全脚本、man 手册                         |
| `arc-swap`                             | 无锁地替换 `Arc`                                       |
| `bytemuck`                             | 安全的字节级类型转换(无需 `unsafe`)                    |
| `flate2`                               | zlib/deflate 压缩(这里用纯 Rust 的 `zlib-rs`)          |
| `encoding_rs`                          | 文本编码转换                                           |
| `image`                                | 图像库(关掉默认 feature)                               |
| `zune-core`                            | 解码有损 DNG 的 JPEG 瓦片                              |
| `proptest`                             | 属性测试                                               |
| `eframe`、`egui`、`egui_kittest`       | GUI 与 UI 测试(回到你最初问的 egui)                    |
| `rfd`                                  | 原生文件选择对话框                                     |
| `log`                                  | 日志门面                                               |
| `chrono`                               | 日期时间                                               |
| `rayon`                                | 数据并行                                               |
| `rustc-hash`                           | 更快的哈希                                             |
| `criterion`                            | 基准测试                                               |
| `getrandom`                            | 系统随机数                                             |
| `web-time`                             | 在原生和 wasm 上都可用的单调时钟                       |

---
