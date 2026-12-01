photoshop替代品,rust编写,开源
图层、遮罩、调整图层、图层样式、文字、矢量图形、画笔、实时滤镜、自由变形
支持多格式文件导入导出

核心概念:
1. 与ps相同界面和快捷键
2. 原生快速,GPU加速
3. 支持psd文件
4. 无头:所有操作命令式,支持agent命令行操控应用
5. 引擎优先:一个干净的数据文档+命令引擎,一个UI外壳

# 开始使用:
## 1. 从源码构建

```bash
git clone https://github.com/storytold/photocraft
cd photocraft
cargo run --release -p photocraft -- image.psd   # 桌面应用
cargo test --workspace                           # 测试套件
```

**开发者和 AI 代理:** 先阅读 `AGENTS.md`,再看 `docs/`。

---

## 2. 安装包

各版本的 GitHub Release 提供 macOS、Windows、Linux、FreeBSD 和网页版安装包。Linux 可选 AppImage、.deb、.rpm、压缩包或 Flatpak。

