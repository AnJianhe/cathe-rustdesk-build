# CATHE RENTAL × RustDesk 集成

本分支是 CATHE RENTAL 的开发分支，不是上游官方版本，也不是已经发布的产品。

## 上游来源

- 上游仓库：<https://github.com/rustdesk/rustdesk>
- 基线：标签 `1.5.5`，Git commit `c8fcee54fa301850cbe22190e0c2dc38ba4f67bf`
- 主项目许可证：GNU Affero General Public License v3.0，原文见仓库根目录 `LICENCE`。
- Git 子模块：`libs/hbb_common`；对应版本由此分支 Git 记录中的 gitlink 固定，获取源码时须运行 `git submodule update --init --recursive`。

## 修改记录

- 2026-12-22：新增本文，记录来源和发布门槛。尚未修改上游 RustDesk 代码或制作集成二进制。
- 2026-12-22：桌面设置关于页增加 CATHE 源码与 GNU AGPL-3.0 许可入口（`flutter/lib/desktop/pages/desktop_setting_page.dart`，PR #2 / commit `03ba94b8`）；保留上游版权、隐私和许可 UI。
- 2026-12-22：`.github/workflows/flutter-tag.yml` 为 tag 构建显式授予 `contents: write`，解决 fork 默认只读令牌导致的可复用工作流启动失败（`fed3eacf`）。
- 2026-12-22：新增仅构建 macOS ARM64 的工作流 `.github/workflows/cathe-macos-arm64.yml`（从上游 `flutter-build.yml` 精简，runner 为 `macos-15`，commit `4df710db`）。GitHub-hosted ARM64 runner 在本次运行中未分配到机器，构建尚未完成，不能当作已验证产物。
- 2026-12-23：新增桌面主页 CATHE 一键装机入口；将安装器 0.1.1 的脚本、agent/reset 副本、root helper、jq 与许可说明放入 `flutter/assets/cathe/`，并由 `flutter/lib/desktop/widgets/cathe_installer_card.dart` 在用户点击时释放到应用支持目录、通过 Terminal 打开。修改 `flutter/lib/desktop/pages/desktop_home_page.dart` 仅在 macOS 非 outgoing-only 主页显示入口。安装器资源来源为 `https://github.com/AnJianhe/my-website` 的 `d63d5820be8e`。此 UI 尚未经过 Flutter analyze/build 或真机运行验证，当前先记录为开发分支，不发布为成品。

后续每次修改均应在 Git 历史和本节记录修改路径、日期、目的和对应提交；保留原有版权和许可证声明。

## 发布门槛

发布的每个二进制版本，都必须能关联其准确的源码 commit、完整对应源码及构建/安装脚本，包含适用的第三方许可证和声明。下载页与应用内须清晰提供源码和 AGPL-3.0 许可证入口。任何 CATHE 代码若与 RustDesk 组合成受 AGPL 覆盖的同一作品，也随对应源码按适用许可发布；是否构成衍生作品及商标使用应由合格法律顾问按实际架构确认。

对租赁硬件或其他 User Product 的分发，还须核对 AGPL-3.0 第 6 节的安装信息要求。请勿将 API 密钥、设备 token、租客凭据、管理员密码或私钥提交进公开源码、构建日志、发布包或第三方许可证清单。

## 源码获取与初步构建

```sh
git clone --branch cathe-installer-entry https://github.com/AnJianhe/rustdesk.git
cd rustdesk
git submodule update --init --recursive
```

RustDesk 桌面 Flutter 客户端还需 Rust、Flutter、vcpkg 和平台依赖。上游构建说明及 `.github/workflows/flutter-build.yml` 为依据；CATHE 可复现的固定版本构建脚本、所有依赖及最终产品改动尚未完成，不能将这段克隆命令当作已验证的一键构建。

## 当前开发分支与验证边界

- `cathe-installer-entry` 上的安装入口和资源尚未完成 Flutter 静态分析、macOS 构建或真机 smoke test。
- 仓库中 `flutter/lib/generated_bridge.dart`、`src/bridge_generated*.rs` 等文件由构建流程生成，不应手工提交。
- 现有官网 `CATHE 一键装机` 0.1.1 是独立安装器脚本 App；它尚未内嵌本 fork 的 RustDesk 产物，仍会从官方下载 RustDesk 1.5.5。本分支的安装入口只是源码整合的第一步。
- 发布前必须从同一 commit 构建并记录 ARM64 产物哈希、签名/公证状态、完整对应源码（含子模块固定 commit 与构建/安装脚本），并通过真机远控验收。
