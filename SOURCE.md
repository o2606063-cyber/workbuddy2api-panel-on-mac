# 来源与构建说明

## 仓库定位

本仓库仅发布 WorkBuddy2API Panel `v1.13.0` 的 macOS 编译包，不以自有项目、上游官方项目或源代码维护仓库自居。

Linux、Windows、Docker 部署及最新源代码请前往：

- <https://github.com/linguo2625469/workbuddy2api-panel>
- <https://github.com/linguo2625469/workbuddy2api-panel/releases>

## 来源链

| 顺序 | 项目 | 维护者 | 说明 |
|---|---|---|---|
| 1 | [Sliverkiss/workbuddy2api](https://github.com/Sliverkiss/workbuddy2api) | Sliverkiss | 原始项目。来源仓库说明该原仓库已由原作者删除。 |
| 2 | [linguo2625469/workbuddy2api-panel](https://github.com/linguo2625469/workbuddy2api-panel) | linguo2625469 | 原项目的增强分支，也是本 Mac 编译包的直接来源。 |
| 3 | `workbuddy2api-panel-on-mac` | `o2606063-cyber` | 仅负责 macOS 编译、打包和二进制发布。 |

## 固定版本

- 上游版本：`v1.13.0`
- 上游显示版本：`v1.13.0-panel`
- 上游提交：`d66384d9e3d69655f799d7d8f2e5fba1946e00ab`
- 上游提交时间：`2026-10-08T00:49:09Z`
- 编译工具：Go 1.22.5
- 构建目标：`darwin/amd64`、`darwin/arm64`
- 构建参数：`CGO_ENABLED=0`、`-trimpath`、`-ldflags="-s -w"`

## 本仓库完成的工作

- 从上述上游提交编译 Intel 与 Apple 芯片二进制；
- 使用 `lipo` 合成 x86_64 + arm64 通用二进制；
- 进行 ad-hoc 签名并验证签名结构；
- 编写 Mac 启动脚本与中文使用说明；
- 打包压缩文件并生成 SHA-256 校验值。

本仓库未修改上游功能代码，也不发布 Linux 或 Windows 版本。

## 版权与署名

`LICENSE` 完整保留了以下版权声明：

- Copyright (c) 2026 Sliverkiss
- Copyright (c) 2026 linguo2625469

代码主体、项目名称、原有文档和相关知识产权归原作者及上游维护者所有。当前发布者不冒充原作者，也不声称获得原作者背书。

## 验证记录

- 上游完整测试：`go test ./...` 通过
- 上游静态检查：`go vet ./...` 通过
- 三个 Mach-O 架构检查通过：`x86_64`、`arm64`、`x86_64 + arm64`
- 通用包在 Intel Mac 和 macOS 12.7.6 上实际启动，管理面板返回 HTTP 200
