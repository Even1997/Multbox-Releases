# Multbox

Multbox 是一款本地桌面工具，用于管理小红书、抖音和视频号账号，整理素材与稿件，同步作品数据。内容准备完成后，由你在各平台官方页面确认发布。

[下载 Windows x64 完整版](https://github.com/Even1997/Multbox-Releases/releases/latest/download/Multbox-Windows-x64-MultChrome.zip) · [版本说明和 SHA-256](https://github.com/Even1997/Multbox-Releases/releases/latest)

当前版本随附自建 MultChrome。Mac 版将在内置 MultChrome 并验证通过后发布。

## Windows 完整版

1. 下载 `Multbox-Windows-x64-MultChrome.zip`。在 PowerShell 运行 `Get-FileHash .\Multbox-Windows-x64-MultChrome.zip -Algorithm SHA256`，与版本说明的摘要比对。
2. 完整解压到可写目录，保留解压后的文件夹名和 `runtime` 目录，打开 `Multbox.exe`。请将素材和个人文件保存在程序目录外。
3. 在「账号矩阵」选择平台并登录。新建受管账号使用随附的 MultChrome。已绑定系统 Chrome 的旧账号会沿用原浏览器，请保留系统 Chrome。

**从 0.16.1 轻量版迁移**需要手动安装一次。请保存编辑、退出程序、备份工作区并解压到新目录。更新快捷方式。已连接 MCP 的用户请从新程序复制配置并重连客户端。

标准内核不支持网页内预览 H.264 / AAC。要求先读取视频时长或画面的平台可能无法完成上传。

## 接收更新

首次安装支持在线更新的版本后，可以在「设置 → 应用与更新」手动检查，或开启自动检查和下载。下载完成后，先保存修改，关闭账号浏览器，待同步和发布任务结束，再点击「重启更新」。安装路径保持不变，当前版本号以设置页为准。

更新清单 `multbox-update.json` 使用 Ed25519 签名，客户端还会校验安装包的 SHA-256。此版 Windows 程序未使用 Authenticode 签名。清单签名只用于应用更新校验。

<details>
<summary>更新签名公钥</summary>

Ed25519 公钥（原始 32 字节，Base64）

```text
TZb0dHz6Md1vuMGzuC/TC7OXmHbx8HKqNxoiq7l4Wfc=
```

</details>

## 下载范围

此仓库仅提供公开版安装包、更新清单和使用说明。GitHub 自动生成的 Source code 归档只包含本仓库中的说明文件。

Windows 包内含 MultChrome 的 LICENSE 和 CREDITS.html。对应上游版本见 [Chromium](https://chromium.googlesource.com/chromium/src/+/d5259508ce2741a8a95a777bc5322901f84ffbf2) 和 [FFmpeg](https://chromium.googlesource.com/chromium/third_party/ffmpeg/+/69fcec9338cdd9f1c48ee80851c2edbb337328b7)。