# Multbox

Multbox 是一款本地桌面工具，可管理小红书、抖音和视频号账号，整理素材与稿件，同步作品数据。内容准备完成后，由你在各平台官方页面确认发布。

[下载 Windows x64 轻量版](https://github.com/Even1997/Multbox-Releases/releases/latest/download/Multbox-Windows-x64.zip) · [查看版本说明和校验值](https://github.com/Even1997/Multbox-Releases/releases/latest)

## 首次使用

1. 安装系统级 64 位 Google Chrome。轻量版使用本机 Chrome，单独保存每个账号的浏览器资料。
2. 下载 `Multbox-Windows-x64.zip`。请在 PowerShell 中运行 `Get-FileHash .\Multbox-Windows-x64.zip -Algorithm SHA256`，将结果与对应版本的校验值进行比对。
3. 将完整压缩包解压到可写位置，保留解压后的目录名和随附文件。进入该目录，双击 `Multbox.exe`。
4. 在「账号矩阵」选择平台，用自己的账号登录。未启用 MCP 时，无需配置其他客户端。

请把素材和个人文件保存在程序目录之外。若使用旧版本，请先备份工作区，保存编辑并退出原程序。已经绑定自建浏览器的账号建议继续使用原来的浏览器版本。

## 接收更新

首次安装支持在线更新的版本后，可以在「设置 → 应用与更新」手动检查，或开启自动检查和下载。下载完成后，先保存修改，关闭账号浏览器，待同步和发布任务结束，再点击「重启更新」。安装路径保持不变，当前版本号以设置页为准。

更新清单 `multbox-update.json` 使用 Ed25519 签名，客户端还会校验安装包的 SHA-256。首版 Windows 程序未使用 Authenticode 签名。清单签名只用于应用更新校验。

<details>
<summary>更新签名公钥</summary>

Ed25519 公钥（原始 32 字节，Base64）

```text
TZb0dHz6Md1vuMGzuC/TC7OXmHbx8HKqNxoiq7l4Wfc=
```

</details>

## 下载范围

此仓库仅提供公开版安装包、更新清单和使用说明。GitHub 自动生成的 Source code 归档只包含本仓库中的说明文件。macOS 版尚未发布。
