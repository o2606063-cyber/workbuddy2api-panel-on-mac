# WorkBuddy2API Panel · macOS 编译版

> **此仓库只发布 WorkBuddy2API Panel 的 macOS 编译包，不维护上游源代码。**
>
> **需要使用 Linux 或 Windows 版本？请前往原项目：**
> [linguo2625469/workbuddy2api-panel](https://github.com/linguo2625469/workbuddy2api-panel)

本仓库将上游 `v1.13.0` 源码编译为 macOS 可执行程序，并整理成可直接启动的压缩包。功能代码来自上游，本仓库未修改项目功能，也不是上游官方发布页。

## macOS 下载

| 版本 | 适用设备 | 发布文件 |
|---|---|---|
| 通用版（推荐） | Intel 与 Apple 芯片 | [下载](https://github.com/o2606063-cyber/workbuddy2api-panel-on-mac/releases/download/v1.13.0-macos/wb2api-panel-v1.13.0-macos-universal.tar.gz) |
| Intel 版 | Intel Mac | [下载](https://github.com/o2606063-cyber/workbuddy2api-panel-on-mac/releases/download/v1.13.0-macos/wb2api-panel-v1.13.0-macos-amd64.tar.gz) |
| Apple 芯片版 | M1 / M2 / M3 / M4 等 | [下载](https://github.com/o2606063-cyber/workbuddy2api-panel-on-mac/releases/download/v1.13.0-macos/wb2api-panel-v1.13.0-macos-arm64.tar.gz) |
| SHA-256 | 压缩包完整性校验 | [下载](https://github.com/o2606063-cyber/workbuddy2api-panel-on-mac/releases/download/v1.13.0-macos/SHA256SUMS.txt) |

不确定自己的 Mac 使用哪种芯片时，请直接下载**通用版**。程序会自动使用适配当前芯片的版本。

## 使用方法

1. 下载并完整解压所选压缩包。
2. 双击 `启动 WorkBuddy2API.command`。
3. 浏览器打开 <http://127.0.0.1:7863/panel/>。
4. 在管理面板中点击“添加账号”，完成 CodeBuddy OAuth 登录。

也可以在终端中启动：

```bash
cd 解压后的目录
./wb2api -config config.json
```

首次启动会自动创建 `config.json`、`auths/` 和 `data/`。`config.json` 中包含随机生成的 API 密钥，`auths/` 中包含账号凭证，请勿公开或提交到 Git。

## 来源与版本

本仓库的 macOS 包基于以下上游版本构建：

- 直接来源：[linguo2625469/workbuddy2api-panel](https://github.com/linguo2625469/workbuddy2api-panel)
- 上游版本：`v1.13.0`
- 基线提交：`d66384d9e3d69655f799d7d8f2e5fba1946e00ab`
- 原始项目：[Sliverkiss/workbuddy2api](https://github.com/Sliverkiss/workbuddy2api)（根据来源仓库说明，原仓库已由原作者删除）

项目名称、功能代码及原有文档归原作者和上游维护者所有。本 macOS 发布仓库仅负责编译、打包和发布，不代表原作者或上游维护者提供背书。更完整的来源链见 [SOURCE.md](SOURCE.md)。

## 其他平台

**本仓库不发布 Linux 或 Windows 版本。**

如需使用 Linux、Windows、Docker 部署或获取最新源码，请访问原项目：

- 原项目主页：<https://github.com/linguo2625469/workbuddy2api-panel>
- 原项目发布页：<https://github.com/linguo2625469/workbuddy2api-panel/releases>

## 系统要求与签名说明

- macOS 12 或更高版本
- 64 位 Intel 或 Apple 芯片 Mac
- 无需安装 Go、Docker 或其他运行时

Mac 可执行文件使用本地临时签名，没有使用 Apple Developer ID 公证。首次从浏览器下载后如果系统拦截，可在“系统设置 → 隐私与安全性”中允许打开，或右键启动脚本选择“打开”。

## 合规声明

本项目是 CodeBuddy 的非官方接口网关，与腾讯或 CodeBuddy 官方无隶属或授权关系。请仅使用本人有权使用的账号，并遵守相关服务条款、当地法律及上游项目声明。使用者自行承担账号、条款和合规风险。

## License

本编译包按照上游项目的 [MIT License](LICENSE) 再分发，并完整保留原始版权声明。本仓库作者独立编写、且有权单独授权的文档文字（`README.md`、`SOURCE.md` 和 `RELEASE_NOTES.md`）采用 [MITNC-1.0](LICENSE-MITNC)；其中第三方内容、上游软件及其编译包仍遵循各自原许可证。此前已授予的许可权利不受影响。
