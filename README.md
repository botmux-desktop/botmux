# botmux

<p align="center">
  <img src="cover.svg" alt="botmux" width="760">
</p>

<p align="center">
  在飞书里像拉同事一样，把 Claude Code、Codex 等 AI 编程工具拉进群干活。<br>
  让它们写代码、查问题、做评审，或定时汇报进展。<br>
  手机上随时看进度、追问和打断，回到电脑还能接着处理同一个任务。
</p>

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [botmux-Windows-x64.7z](../../releases) | Run installer → launch botmux |
| **Linux x64** | [botmux-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [botmux-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |
| **macOS Intel** | [botmux-macOS-x64.dmg](../../releases) | Open DMG → drag to Applications |

> **Mac 用户**：GitHub Releases 提供已签名、公证的原生 Swift `Botmux.app`（支持 Apple Silicon `arm64` 与 Intel `x64`，要求 macOS 13.0+）。双击即可直接打开引导控制台扫码/添加机器人，无需先在终端初始化；内置运行时自动植入 `~/.botmux/app-runtime/botmux`，支持跟随配置自动更新/应用内更新，并在缺失或失效时自动写入 `~/.botmux/bin/botmux` CLI shim 供终端与 Agent 会话使用。

## 2 步上手

开始前，先确认要用的 AI CLI 已安装、登录，并能在终端里正常对话。

### 1. 扫码配置第一个机器人

```bash
botmux setup
```

按向导用飞书扫一次码，选择 CLI 和默认工作目录。应用创建、权限配置和发布会自动完成；扫码人自动成为管理员。

### 2. 启动，拉进群开干

```bash
botmux start
```

首次启动若询问存储方式，直接回车使用默认设置。把机器人拉进飞书话题群或普通群，然后发一句：

```text
@机器人 看看这个项目怎么构建，并跑一下测试。
```

机器人会边干活边更新卡片，完成后给出结果。不想建群，直接私聊机器人也可以。

### 企业微信智能机器人

支持独立企业微信 WebSocket 网关，复用本机 core-only 执行层，提供私聊/群内 @ 文字连续对话，不使用话题。运行 `botmux setup`（已有机器人时先选「添加新机器人」），在「飞书应用来源」末尾的「企业微信」分区选「扫码创建新机器人」，或对已在企业微信里创建好的机器人选「手动输入 BotID/Secret」；也可在 `botmux dashboard` 的「添加机器人」里点「改为添加企业微信机器人」。再用要授权的企业微信账号私聊发送配对码，完成后自动保存配置并上线。

## 日常能怎么用

- **写代码、修问题** — 「@机器人 帮我修复这个报错，并补上测试。」进度和结果都在飞书里看。
- **排查故障、值班答疑** — 把机器人拉进值班群，@ 它分析日志、定位问题。
- **一起做代码评审** — 让不同 AI 机器人分别检查同一个改动、互相补充。
- **定时汇报** — 「每个工作日早上总结昨天完成的工作和今天的风险。」
- **出门在外继续跟进** — 在手机上追问、打断，或打开浏览器直接操作。
- **接着处理手边的任务** — 把电脑上跑到一半的会话接进飞书，或搬到另一个群继续。

## 更多能力与文档

- **本地 CLI 启动器**：通过 Dashboard 配置兼容启动器的路径与参数，保存到机器人配置并跨升级保留。
- **ByteCloud 读写身份分离**：已审计读取默认用机器账号，写入和未登记业务命令默认用当前执行人的个人授权；支持通过配置指定机器身份例外，适用于受支持的 Linux 隔离会话。
- **支持的 AI 工具**：已适配包括本地 NCA、AtomCode、CodeBuddy Code、Qoder CLI 在内的 30+ CLI / Agent。
- **多机器与团队协作**：可自托管开源的中心化平台，单机使用不需要它。
- **多副本集群部署**：支持多副本资源池、排空滚动发布、跨副本 Trigger 转发与 Prometheus 集群观测（单机默认模式无需配置）。

## License

MIT
