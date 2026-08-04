# LaTeX 写作 Dev Container 模板

# 🧠 面向 LLM 的摘要

- 避免使用来源不明的 Docker 镜像，采用官方镜像 `texlive/texlive`
- 避免编写 Dockerfile，充分利用 Dev Container Features
- 避免自定义 LaTeX Workshop，使用其内置的 Latexmk 配方

# 📚 概述

这是一个旨在提供舒适 LaTeX 写作体验的 Dev Container 模板。
本模板力求保持简洁，并具备良好的通用性。
如果您有任何改进建议或需求，欢迎通过 Issue 或 Pull Request 告诉我们。
详细信息请参阅以下文章：

- [面向信息技术领域的 Dev Container LaTeX 环境搭建](https://zenn.dev/fjktkm/books/8bec1228335d98)
- [使用 Dev Container 搭建 LaTeX 环境的最佳实践](https://zenn.dev/nitmic/articles/6206fd0f4b52d8)

# ✅ 运行要求

运行本模板需要安装以下软件：

- [Docker](https://www.docker.com/)
- [Visual Studio Code（VS Code）](https://code.visualstudio.com/)
- [Remote Development Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)

最近，使用安装在 WSL 中的 Docker Engine 也已经相当稳定（截至 2025 年 12 月）。
如果您已经受够了 Docker Desktop 的不稳定，不妨尝试一下这种方式。

# 🚀 使用方法

## 1. 克隆仓库

点击 GitHub 仓库页面右上角的“Use this template”按钮，创建一个新仓库。
然后，将新建的仓库克隆到本地。
您可以使用任何喜欢的方式，但个人推荐使用 [GitHub Desktop](https://desktop.github.com/)。

## 2. 在 VS Code 中打开仓库

启动 VS Code，然后打开已克隆仓库所在的文件夹。
如果使用 GitHub Desktop 进行克隆，建议在克隆完成后点击显示的“Open in Visual Studio Code”按钮，这样更加方便。

## 3. 在 Dev Container 中打开

点击窗口左下角的“><”图标，然后选择“在容器中重新打开”。
首次启动 Dev Container 时需要下载容器镜像，因此可能需要等待一段时间。

## 4. 编辑 LaTeX 文件

Dev Container 启动后，您可以立即开始编写 LaTeX 文档。
本模板提供了 `LuaLaTeX`、`pLaTeX`、`upLaTeX` 和 `pdfLaTeX` 示例项目。
编辑并保存文件后，系统会自动开始编译，并在 `dist/` 文件夹中生成 PDF。

点击 `dist/` 文件夹中生成的 PDF 即可查看。
由于支持实时预览，您可以将 TeX 文件和 PDF 左右并排显示，从而获得类似 Overleaf 或 Cloud LaTeX 的舒适写作体验。

# 🌐 Remote SSH、Dev Container 与 Claude Code

如果 VS Code 先通过 Remote SSH 连接远程电脑，再在远程电脑上打开本 Dev Container，网络链路如下：

```text
Claude Code（容器）
	-> 远程电脑 127.0.0.1:15721
	-> SSH RemoteForward
	-> 本地电脑 127.0.0.1:15721
```

本模板通过 `runArgs` 让 Dev Container 在运行时使用远程电脑的 host 网络，并为 Claude Code 设置：

```text
ANTHROPIC_BASE_URL=http://127.0.0.1:15721
```

注意：`build.options` 中的 `--network=host` 只影响镜像构建过程，不能让已经启动的容器共享远程电脑网络；容器运行时必须通过 `runArgs` 设置。修改 `.devcontainer/devcontainer.json` 后，需要执行 `Dev Containers: Rebuild and Reopen in Container`，仅重新打开终端不会应用网络参数。


在 Dev Container 终端中确认基础地址和端口：

```sh
printf '%s\n' "$ANTHROPIC_BASE_URL"
curl --fail --silent --show-error --max-time 5 http://127.0.0.1:15721/ >/dev/null
```

根路径返回 `404` 也可能表示隧道已经连通，只是网关没有根路由。还可以在 Claude Code 中执行 `/status`，检查 API provider、Base URL 和认证配置。

如果 SSH 报告远程端口无法监听，请先检查远程电脑的 `15721` 是否被其他进程占用，并确认远程 SSH 服务允许 TCP forwarding（`AllowTcpForwarding yes`）。
