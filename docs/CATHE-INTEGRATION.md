# CATHE RENTAL × RustDesk 集成

本分支是 CATHE RENTAL 的开发分支，不是上游官方版本，也不是已经发布的产品。

## 上游来源

- 上游仓库：<https://github.com/rustdesk/rustdesk>
- 基线：标签 `1.5.5`，Git commit `c8fcee54fa301850cbe22190e0c2dc38ba4f67bf`
- 主项目许可证：GNU Affero General Public License v3.0，原文见仓库根目录 `LICENCE`。
- Git 子模块：`libs/hbb_common`；对应版本由此分支 Git 记录中的 gitlink 固定，获取源码时须运行 `git submodule update --init --recursive`。

## 修改记录

- 2026-12-22：新增本文，记录来源和发布门槛。尚未修改上游 RustDesk 代码或制作集成二进制。
- 后续每次修改均应在 Git 历史和本节记录修改路径、日期、目的和对应提交；保留原有版权和许可证声明。

## 发布门槛

发布的每个二进制版本，都必须能关联其准确的源码 commit、完整对应源码及构建/安装脚本，包含适用的第三方许可证和声明。下载页与应用内须清晰提供源码和 AGPL-3.0 许可证入口。任何 CATHE 代码若与 RustDesk 组合成受 AGPL 覆盖的同一作品，也随对应源码按适用许可发布；是否构成衍生作品及商标使用应由合格法律顾问按实际架构确认。

对租赁硬件或其他 User Product 的分发，还须核对 AGPL-3.0 第 6 节的安装信息要求。请勿将 API 密钥、设备 token、租客凭据、管理员密码或私钥提交进公开源码、构建日志、发布包或第三方许可证清单。

## 源码获取与初步构建

```sh
git clone --branch cathe-integration-1.5.5 https://github.com/AnJianhe/rustdesk.git
cd rustdesk
git submodule update --init --recursive
```

RustDesk 桌面 Flutter 客户端还需 Rust、Flutter、vcpkg 和平台依赖。上游构建说明及 `.github/workflows/flutter-build.yml` 为依据；CATHE 可复现的固定版本构建脚本、所有依赖及最终产品改动尚未完成，不能将这段克隆命令当作已验证的一键构建。
