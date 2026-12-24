# FolderSpan Homebrew Tap

[English](#english) | [中文](#中文)

---

## 中文

本仓库是 [FolderSpan](https://folderspan.com/) 的官方 Homebrew Tap，用于在 macOS 上通过 Homebrew Cask 安装与更新 **FolderSpan Pro**。

### 系统要求

- macOS 12 Monterey 或更高版本（`depends_on macos: :monterey`）
- 同时支持 Apple Silicon（`arm64`）与 Intel（`x64`）
- 安装包为通过 Developer ID 签名并完成 Apple 公证的 `.pkg` 发行包

### 安装

```bash
brew tap qqv0v6ge/tap
# Homebrew 7+ 首次使用第三方 Tap 时需先执行一次信任：
brew trust qqv0v6ge/tap
brew install --cask qqv0v6ge/tap/folderspan
```

### 更新

```bash
brew update
brew upgrade --cask qqv0v6ge/tap/folderspan
```

### 卸载与清理

仅卸载应用本体（保留本地应用数据）：

```bash
brew uninstall --cask folderspan
```

彻底卸载并清理本地数据与窗口状态（`zap`）：

```bash
brew uninstall --cask --zap folderspan
```

`zap` 将移除以下用户目录：

- `~/Library/Application Support/FolderSpan`
- `~/Library/Saved Application State/com.folderspan.savedState`

### 版本策略与许可说明

- 按 FolderSpan 多平台渠道策略，Homebrew Cask 等通用 macOS 包管理器默认分发 **FolderSpan Pro**（当前基线 `v2.0.0`）。
- 开源 / 自由软件发行渠道（如 Nixpkgs、F-Droid、AppImageHub 等）提供普通版（`no-pro`，自有源码采用 Apache License 2.0）。
- Pro 版包含闭源商业功能模块（`proMain`），具体授权边界与第三方声明请参阅上游 [LICENSING.md](https://github.com/Qqv0V6ge/FolderSpan/blob/v2.0.0/LICENSING.md)。

### 维护者校验命令

在 macOS 上修改 Cask 后可执行：

```bash
brew style qqv0v6ge/tap
brew audit --cask --online qqv0v6ge/tap/folderspan
```

---

## English

Official Homebrew Tap for [FolderSpan](https://folderspan.com/), providing Homebrew Cask distribution of **FolderSpan Pro** for macOS.

### Requirements

- macOS 12 Monterey or later (`depends_on macos: :monterey`)
- Supports both Apple Silicon (`arm64`) and Intel (`x64`)
- Installs the Developer ID-signed and Apple-notarized `.pkg` release artifact

### Install

```bash
brew tap qqv0v6ge/tap
# Homebrew 7+ 首次使用第三方 Tap 时需先执行一次信任：
brew trust qqv0v6ge/tap
brew install --cask qqv0v6ge/tap/folderspan
```

### Upgrade

```bash
brew update
brew upgrade --cask qqv0v6ge/tap/folderspan
```

### Uninstall & Cleanup

Remove the application only (keeps local user data):

```bash
brew uninstall --cask folderspan
```

Uninstall and remove local application data and saved state (`zap`):

```bash
brew uninstall --cask --zap folderspan
```

`zap` removes the following paths:

- `~/Library/Application Support/FolderSpan`
- `~/Library/Saved Application State/com.folderspan.savedState`

### Edition Policy & Licensing

- Following FolderSpan's distribution policy, general-purpose macOS package managers such as Homebrew Cask distribute **FolderSpan Pro** (currently `v2.0.0`).
- Open-source / free-software channels (such as Nixpkgs, F-Droid, and AppImageHub) distribute the Standard (`no-pro`) edition whose first-party code is licensed under Apache License 2.0.
- The Pro edition includes proprietary modules (`proMain`). See [LICENSING.md](https://github.com/Qqv0V6ge/FolderSpan/blob/v2.0.0/LICENSING.md) for licensing scope and third-party notices.

### Maintainer Verification

Run on macOS after updating any Cask:

```bash
brew style qqv0v6ge/tap
brew audit --cask --online qqv0v6ge/tap/folderspan
```
