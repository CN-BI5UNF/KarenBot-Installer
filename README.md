# KarenBot Installer

简体中文 | [English](README_EN.md) | [English quick reference](#english)

KarenBot Installer downloads and installs the separately released KarenBot components. It supports the native GTK4 GUI and browser-based WebUI on the operating systems listed below. It is not tied to a single chat connector: NapCat is one of several supported QQ/OneBot implementations.

- Installer release: [`v2.0.0-alpha`](https://github.com/CN-BI5UNF/KarenBot-Installer/releases/tag/v2.0.0-alpha)
- KarenBot latest release: [`v2.1.3-alpha`](https://github.com/CN-BI5UNF/KarenBot/releases/tag/v2.1.3-alpha)
- Installer license: [Apache-2.0](LICENSE)

## 简体中文

KarenBot Installer 是独立的安装器仓库。它从 KarenBot 发行版下载并安装后端和所选界面，不把 KarenBot 应用打包进安装器本体；当前不构建 deb/rpm 包。

### 支持范围

| 类别 | 支持范围 |
| --- | --- |
| Windows | Windows 10/11 x64；原生 GUI 和 WebUI |
| Linux | x64、ARM64；原生 GUI 和 WebUI |
| 原生 GUI | Linux 使用系统 GTK4/libadwaita/PyGObject；Windows 使用 GTK4 便携运行时 |
| 聊天接入 | QQ / OneBot 11（NapCat、LLOneBot、Lagrange、go-cqhttp 等）和 Telegram |

NapCat 是 QQ/OneBot 11 生态中的一种协议端，不是 KarenBot 唯一支持的平台。KarenBot 的完整功能和系统要求见[主仓库 README](https://github.com/CN-BI5UNF/KarenBot)。当前推荐安装 KarenBot `v2.1.3-alpha`（Latest 普通发行版，非预发布）。

### 安装

下载现有安装器 `v2.0.0-alpha`：[Windows x64](https://github.com/CN-BI5UNF/KarenBot-Installer/releases/download/v2.0.0-alpha/KarenBot-Installer.exe) · [Linux x64](https://github.com/CN-BI5UNF/KarenBot-Installer/releases/download/v2.0.0-alpha/KarenBot-Installer-linux-x64) · [Linux ARM64](https://github.com/CN-BI5UNF/KarenBot-Installer/releases/download/v2.0.0-alpha/KarenBot-Installer-linux-arm64) · [SHA256 校验清单](https://github.com/CN-BI5UNF/KarenBot-Installer/releases/download/v2.0.0-alpha/SHA256SUMS.txt)。

**Linux：**下载并校验安装脚本与安装核心，然后选择 GUI 或 WebUI。以下命令固定使用安装器 `v2.0.0-alpha`，并校验两份 SHA256：

```bash
curl -fLO https://github.com/CN-BI5UNF/KarenBot-Installer/releases/download/v2.0.0-alpha/install.sh
printf '%s  %s\n' '624538f2c167b091ee32e17cdc2c9322e3c857f94619723b1e1fd7375d759d01' 'install.sh' | sha256sum -c -
KAREN_INSTALLER_REF=v2.0.0-alpha \
KAREN_INSTALLER_SHA256=0c5fa39a5a4ac15726cd70708c2e34488703dfec067d07efdb8594b197821309 \
bash install.sh --online --frontend webui --tag v2.1.3-alpha
```

将最后一行的 `webui` 改成 `gui` 可安装原生 GUI。Linux GUI 需要发行版提供 GTK4、libadwaita 和 PyGObject。若网络无法连接 GitHub，可从可信渠道获取同一发行版的 `install.sh`，并按上述 SHA256 校验后运行。

**Windows：**启动 `KarenBot-Installer.exe` 后，选择 WebUI 可直接从 KarenBot 发行版安装 `v2.1.3-alpha`。原生 GUI 会安装现有便携包中内置的应用版本；安装后可在「设置 → 更新」中选择 `v2.1.3-alpha`。

**交互式安装：**Linux 可以运行 `bash install.sh` 进入终端向导；也可以省略上面的安装参数，让安装器显示交互菜单。Windows 使用安装器窗口。

### 界面与局域网访问

- **原生 GUI** 提供桌面窗口。Linux 使用系统 GTK4；Windows 使用安装器 Release 中的 `KarenBot-Windows-x64.zip` 便携运行时。
- **WebUI** 通过浏览器访问，不需要 GTK。启动器默认只监听本机地址 `127.0.0.1`。
- 如需让同一局域网中的设备访问 WebUI，请在 WebUI 的“设置 → 网络”中启用局域网访问，或在配置中设置 `webui.allow_lan: true`，然后重启服务。访问令牌仍应保持启用；不要将服务暴露到不可信网络。

### 常用命令

| 命令或参数 | 作用 |
| --- | --- |
| `--frontend gui` / `--frontend webui` | 选择原生 GUI 或 WebUI |
| `--online` | 从 KarenBot Release 在线安装 |
| `--tag v2.1.3-alpha` | 指定 Linux 或 Windows WebUI 在线安装的 KarenBot 版本；Windows 原生 GUI 使用便携包中的版本 |
| `--dir <路径>` | 指定安装目录 |
| `--source-dir <路径>` | 从本地源码安装，适合开发和离线测试 |
| `--archive <文件>` | 从本地 tar/zip 安装包安装 |
| `--no-fonts` | 跳过中文字体下载 |
| `--no-shortcut` | 不创建桌面/开始菜单快捷方式 |
| `--mirror <名称>` | 固定下载镜像；用 `--list-mirrors` 查看可用名称 |
| `--require-verified` | 严格校验模式；拒绝没有可信 SHA256 的资产 |
| `--uninstall --dir <路径>` | 卸载指定的 KarenBot 安装 |
| `--keep-data` | 卸载程序时保留运行数据和自定义人格备份 |

卸载前请确认目标目录。默认卸载会删除程序及运行数据；需要保留数据时同时使用 `--keep-data`，或在 GUI 确认窗口中选择保留数据。

### 数据与安全

- 在线安装读取 KarenBot Release 的 `modules.json`，并按其中的 SHA256 校验组件资产。
- Windows GUI 便携包（由 `windows-gui-package.json` 声明）和人格包也会按发行版校验信息验证。`--require-verified` 可要求严格校验；不要在不可信网络中使用未校验下载选项。
- WebUI 默认仅本机可访问。启用局域网访问后，请保留访问令牌并限制网络暴露范围。
- 程序和运行数据分开保存。默认安装目录为 Linux `~/.local/opt/karenbot`、Windows 系统盘根目录下的 `KarenBot`；升级替换程序文件时会迁移旧版数据。
- 升级或卸载前建议备份配置、聊天记录和自定义人格。新版在“设置 → 备份”中可分别选择配置、凭据、聊天、RAG、工作区、表情包、提供商预设和人格；开始前会显示各类数据大小。恢复前可查看备份内与当前目标的各类大小、覆盖数量和安全提示，再选择要恢复的类别并一键恢复。恢复过程中会生成自动回滚备份；备份 ZIP 未加密，凭据类别可能包含可用于解密 API 密钥的文件。

### 构建与开发

正式构建由 [GitHub Actions](https://github.com/CN-BI5UNF/KarenBot-Installer/actions) 完成，目标为 Windows x64、Linux x64 和 Linux ARM64。Windows 构建还会生成 GTK4 GUI 便携包，并在 CI 中测试安装和启动。macOS 当前没有对应的官方构建产物。

本地轻量检查：

```bash
python -m compileall -q karen_install.py gui_install.py scripts/
bash -n install.sh
python -m pytest tests/test_installer.py tests/test_bootstrap.py tests/test_windows_packaging.py -q
python -m ruff check karen_install.py gui_install.py scripts/ tests/
```

请勿在内存有限的目标机上运行 PyInstaller；完整平台构建请使用 GitHub Actions。Windows 构建产物未签名，系统可能显示 SmartScreen 提示。

## English

KarenBot Installer is maintained separately from the application repositories. It downloads the backend and selected frontend from a KarenBot release; the application itself is not bundled into the installer executable. It does not currently build deb/rpm packages.

### Support

| Category | Supported configurations |
| --- | --- |
| Windows | Windows 10/11 x64; native GUI and WebUI |
| Linux | x64 and ARM64; native GUI and WebUI |
| Native GUI | System GTK4/libadwaita/PyGObject on Linux; portable GTK4 runtime on Windows |
| Chat integrations | QQ / OneBot 11 (including NapCat, LLOneBot, Lagrange, and go-cqhttp) and Telegram |

NapCat is one QQ/OneBot 11 implementation, not the only chat platform KarenBot supports. See the [main repository README](https://github.com/CN-BI5UNF/KarenBot) for application features and requirements. The recommended KarenBot release is `v2.1.3-alpha` (Latest normal release, not a pre-release).

### Install

**Linux:** download and verify the installer script and installer core, then select the GUI or WebUI. These commands pin installer `v2.0.0-alpha` and verify both SHA256 hashes:

```bash
curl -fLO https://github.com/CN-BI5UNF/KarenBot-Installer/releases/download/v2.0.0-alpha/install.sh
printf '%s  %s\n' '624538f2c167b091ee32e17cdc2c9322e3c857f94619723b1e1fd7375d759d01' 'install.sh' | sha256sum -c -
KAREN_INSTALLER_REF=v2.0.0-alpha \
KAREN_INSTALLER_SHA256=0c5fa39a5a4ac15726cd70708c2e34488703dfec067d07efdb8594b197821309 \
bash install.sh --online --frontend webui --tag v2.1.3-alpha
```

Replace `webui` on the last line with `gui` to install the native GUI. The Linux GUI requires GTK4, libadwaita, and PyGObject from the distribution. If GitHub is unreachable, obtain `install.sh` for the same release through a trusted source and verify it with the SHA256 above before running it.

**Windows:** download `KarenBot-Installer.exe` from the [installer release](https://github.com/CN-BI5UNF/KarenBot-Installer/releases/tag/v2.0.0-alpha). Select WebUI to install `v2.1.3-alpha` directly. Native GUI uses the application version in the existing portable bundle; after installation, select `v2.1.3-alpha` under **Settings → Updates**.

**Interactive setup:** run `bash install.sh` on Linux to open the terminal wizard, or omit installation options to use the installer's interactive menu. On Windows, use the installer window.

### Frontends and LAN access

- **Native GUI** runs as a desktop application. Linux uses system GTK4; Windows uses the `KarenBot-Windows-x64.zip` portable runtime from the installer release.
- **WebUI** runs in a browser and does not require GTK. Its launcher listens on `127.0.0.1` by default.
- To allow access from devices on the same LAN, enable LAN access under **Settings → Network** in WebUI, or set `webui.allow_lan: true` in the configuration and restart the service. Keep the access token enabled and do not expose the service to untrusted networks.

### Common options

| Command or option | Purpose |
| --- | --- |
| `--frontend gui` / `--frontend webui` | Select the native GUI or WebUI |
| `--online` | Install online from a KarenBot release |
| `--tag v2.1.3-alpha` | Select the online application release on Linux or for Windows WebUI; Windows native GUI uses the bundle's embedded version |
| `--dir <path>` | Set the installation directory |
| `--source-dir <path>` | Install local source for development or offline testing |
| `--archive <file>` | Install from a local tar/zip archive |
| `--no-fonts` | Skip Chinese font downloads |
| `--no-shortcut` | Do not create desktop or Start Menu shortcuts |
| `--mirror <name>` | Pin a download mirror; use `--list-mirrors` to see available names |
| `--require-verified` | Require trusted SHA256 verification |
| `--uninstall --dir <path>` | Uninstall the specified KarenBot installation |
| `--keep-data` | Preserve runtime data and custom persona backups during uninstall |

Confirm the target directory before uninstalling. By default, uninstall removes the application and runtime data. Use `--keep-data` or choose the data-preserving option in the GUI confirmation dialog to retain data.

### Data and security

- Online installation reads `modules.json` from the KarenBot release and verifies component archives against its SHA256 values.
- The Windows GUI bundle (described by `windows-gui-package.json`) and persona archive are also checked against release verification data. Use `--require-verified` for strict verification; do not allow unverified downloads on untrusted networks.
- WebUI is local-only by default. When enabling LAN access, keep its access token enabled and limit network exposure.
- Application files and runtime data are stored separately. Default install locations are `~/.local/opt/karenbot` on Linux and `KarenBot` at the Windows system-drive root. Upgrades replace application files and migrate legacy data.
- Back up configuration, chat history, and custom personas before upgrading or uninstalling. In the application, **Settings → Backup** lets you select configuration, credentials, chats, RAG, workspace, emoji, provider presets, and personas individually, with per-category size estimates before creation. Before restoring, review each category’s archive/current size, overwrite count, and warnings, then select the categories and run one-click restore. A rollback snapshot is created automatically; backup ZIP files are not encrypted, and the credentials category can contain material that allows API keys to be decrypted.

### Builds and development

Official builds run through [GitHub Actions](https://github.com/CN-BI5UNF/KarenBot-Installer/actions) for Windows x64, Linux x64, and Linux ARM64. The Windows workflow also builds a portable GTK4 GUI bundle and tests installation and launch. There is currently no official macOS build.

Run lightweight local checks with:

```bash
python -m compileall -q karen_install.py gui_install.py scripts/
bash -n install.sh
python -m pytest tests/test_installer.py tests/test_bootstrap.py tests/test_windows_packaging.py -q
python -m ruff check karen_install.py gui_install.py scripts/ tests/
```

Avoid running PyInstaller on memory-constrained target devices; use GitHub Actions for full platform builds. Windows artifacts are unsigned and may show a SmartScreen warning.

### License

KarenBot Installer is distributed under the [Apache License 2.0](LICENSE).

喜欢就给一个start吧 Ciallo～(∠・ω< )⌒☆
