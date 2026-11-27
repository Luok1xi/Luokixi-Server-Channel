# Luokixi Server Channel · LSI 客户端稳定更新分发频道

> 面向 **LSI（Luokixi Server Installer）** 的公开稳定更新频道仓库：通过结构化版本清单 `stable.json`、**SHA-256 强制完整性校验**与 GitHub Releases 资产分发机制，实现可校验、可回滚的客户端一键部署。

[![Release](https://img.shields.io/github/v/release/Luok1xi/Luokixi-Server-Channel?style=flat-square&color=1F5C4E)](https://github.com/Luok1xi/Luokixi-Server-Channel/releases)
[![Interactive Demo](https://img.shields.io/badge/Interactive%20Demo-校验流程交互模拟器-16A34A?style=flat-square)](#在线简易演示)
[![LSI](https://img.shields.io/badge/Min%20Installer-LSI%20%E2%89%A5%200.8.0-3B82F6?style=flat-square)](#更新与校验流程)

---

## 在线简易演示

仓库内置轻量化交互模拟器 [`demo/index.html`](demo/index.html)，无需安装 LSI 客户端即可直观查看更新清单结构与安全校验机制：

- 🌐 **在线体验（开启 GitHub Pages 后直达）**：[`https://luok1xi.github.io/Luokixi-Server-Channel/demo/`](https://luok1xi.github.io/Luokixi-Server-Channel/demo/)
- 💻 **本地直接打开**：双击 `demo/index.html`，可分别演练 **正常 SHA-256 校验通过并原子部署**，以及 **模拟下载包损坏/篡改后安全中止并保留原客户端** 的完整分支。

---

## 当前发布状态

| 字段 | 当前值 |
| :--- | :--- |
| **稳定频道状态** | 已上线（Stable） |
| **客户端版本** | `1.0.0`（`Luokixi 新人客户端基础包`） |
| **Release 标签** | [`client-1.0.0`](https://github.com/Luok1xi/Luokixi-Server-Channel/releases/tag/client-1.0.0) |
| **分发资产** | `luokixi-client-bootstrap-1.0.0.zip`（MC 1.20.1 / Forge 47.4.22 客户端基础 Mod、指南与模型资源） |
| **SHA-256 校验值** | `f30a943a1adff3ff5cceb1372647f6fe5cc25a04e69e834ae4f3eb0a7231d45d` |
| **最低安装器要求** | `LSI >= 0.8.0`（`restart: full` 完整重启生效） |

---

## 更新与校验流程

大型客户端压缩包托管于 GitHub Releases，仓库本体保持极致轻量化，仅维护清单与发布规范：

```mermaid
sequenceDiagram
    participant LSI as LSI 客户端安装器 (>= 0.8.0)
    participant Repo as Luokixi-Server-Channel (stable.json)
    participant Rel as GitHub Releases (ZIP 资产)
    participant Local as 本地 .minecraft 实例

    LSI->>Repo: 1. 拉取 stable.json 并核验 schema 与最低安装器版本
    Repo-->>LSI: 2. 返回 version、package_url 与预期 sha256
    LSI->>Rel: 3. 下载客户端引导包 luokixi-client-bootstrap-1.0.0.zip
    LSI->>LSI: 4. 计算本地 SHA-256 并严格比对（不匹配即中止）
    LSI->>Local: 5. 备份原有模组与配置目录作为回滚点
    LSI->>Local: 6. 部署新版本客户端至目标 .minecraft 实例
```

---

## 清单文件说明

- [`stable.json`](stable.json)：LSI 正式读取的稳定频道更新清单。
- [`stable.example.json`](stable.example.json)：新版本发布参考模板。

| 字段 | 类型 | 作用 |
| :--- | :--- | :--- |
| `schema` | `number` | 清单协议版本号（当前 `1`） |
| `version` | `string` | 客户端语义化版本（如 `1.0.0`） |
| `title` / `notes` | `string` | 安装器展示的更新标题与变更摘要 |
| `package_url` | `string` | GitHub Releases 目标 ZIP 下载地址 |
| `sha256` | `string` | 64 位十六进制 SHA-256 摘要，防止下载损坏或中间人篡改 |
| `restart` | `string` | 更新生效模式（`full` 表示需完整重启） |
| `minimum_installer` | `string` | 执行该清单所需的最低 LSI 版本号 |
