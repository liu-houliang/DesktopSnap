# 桌面定格 (DesktopSnap) [![Microsoft Store](https://img.shields.io/badge/Microsoft%20Store-Get%20it-blue?style=flat-square&logo=microsoft)](https://apps.microsoft.com/detail/9n88rj6d0js3?hl=zh-CN) [![CodeQL](https://github.com/liu-houliang/DesktopSnap/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/liu-houliang/DesktopSnap/actions/workflows/github-code-scanning/codeql)  [![Security - VirusTotal](https://img.shields.io/badge/VirusTotal-Clean-brightgreen?style=flat-square&logo=virustotal)](https://www.virustotal.com/gui/file-analysis/ZDg5YWM3NDAzYzUxYWI1MDJjMWQ3NDRiYjA0MzRlM2E6MTc3MzgyMTkxNQ==)

简体中文 | [English](README.md)

**维护状态：免安装版已停止维护。** v1.0.5 是最终开源版本。源码和 ZIP 下载继续保留，可按 MIT 许可证使用和自行构建。后续修复和新功能将在微软商店版发布，现有基础功能继续免费。

<p align="center">
  <img src="screenshots/preview.jpg" alt="界面截图" width="800">
</p>

**桌面定格** 是一款轻量且强大的 Windows 桌面图标布局管理工具。它可以为您记录下桌面图标的“快照”，并能在任何时候瞬间恢复。对于使用多显示器、频繁切换分辨率的用户，或者在退出全屏游戏后发现桌面图标乱掉的玩家来说，这是一款必备神器。

## 🌟 功能特色

- **图标快照**：保存多份桌面布局记录，随时自由切换。
- **多显示器支持**：智能处理跨显示器的布局，支持各种复杂的排列组合。
- **分辨率与 DPI 适配**：自动监测分辨率或 DPI 的变动，并提供“按比例缩放”功能，确保图标在不同环境下都能保持在相对位置。
- **视觉预览**：在恢复布局前，可以直观地查看到每个图标所在的位置及显示器分布。
- **全局快捷键**：支持自定义快捷键，一键保存或恢复最新一次的快照。
- **自动备份**：在系统启动或关闭时自动创建临时备份，防止以外导致的图标混乱。
- **系统托盘运行**：支持最小化到系统托盘，静默运行，不占用任务栏。
- **多语言支持**：原生支持简体中文和英文。
- **现代 UI 设计**：基于 WinUI 3 构建，拥有流畅、原生且美观的 Windows 11 风格界面。

## 🚀 快速上手

1. **创建快照**：点击“新建桌面快照”记录下当前的图标排列。
2. **预览**：在左侧列表中点击任意快照，右侧将显示其包含的图标和显示器布局预览。
3. **恢复**：点击“恢复此布局”，图标将自动归位。
4. **设置**：开启“开机自动启动”，让您的桌面始终受到保护。

### 运行环境要求
- Windows 10 版本 1809 (Build 17763) 或更高版本。
- **仅支持 x64 系统**。
- .NET 8.0 SDK 或更高版本（仅从源码构建时需要）。

## 📦 安装方式

### 1. 微软商店 (推荐)
直接从微软商店下载，支持自动后台更新和更安全的安装体验。

<a href="https://apps.microsoft.com/detail/9n88rj6d0js3?hl=zh-CN">
  <img src="https://get.microsoft.com/images/zh-cn%20dark.svg" width="160"/>
</a>

### 2. 便携版 (GitHub Releases)
1. 从 [GitHub Releases](https://github.com/liu-houliang/DesktopSnap/releases) 下载最终免安装版 v1.0.5 的 ZIP。
2. 将 ZIP 文件解压到您喜欢的位置。
3. 运行 `DesktopSnap.exe` 即可启动程序。

## 🔨 构建指南

您可以使用命令行进行构建：

```bash
dotnet publish -f net8.0-windows10.0.19041.0 -c Release -r win-x64 --self-contained true -p:Platform=x64                                  
```

## 🛠️ 技术栈

- **WinUI 3**：提供现代化的用户界面。
- **H.NotifyIcon**：提供稳定的系统托盘功能。
- **Win32 API**：用于底层桌面图标控制和全局快捷键注册。

## 🌐 语言设置

程序会自动检测系统语言（支持中英文）。您也可以在设置菜单中手动切换语言。

## 🌐 联系我

- **个人博客**: [liuhouliang.com/post/desktop-snap](https://liuhouliang.com/post/desktop-snap/)

## 📄 许可协议

本项目采用 [MIT 许可证](LICENSE)。