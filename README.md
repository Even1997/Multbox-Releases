<p align="center">
  <img src="assets/multbox.png" width="88" height="88" alt="">
</p>
<h1 align="center">Multbox</h1>
<p align="center">在一个窗口管理小红书、抖音和视频号。写一份稿，按平台改内容，按账号分发。</p>

<p align="center">
  <a href="https://github.com/Even1997/Multbox-Releases/releases/latest/download/Multbox-Setup-Windows-x64.exe"><strong>下载 Windows 安装版</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/Even1997/Multbox-Releases/releases/latest/download/Multbox-Windows-x64-MultChrome.zip">便携版 ZIP</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/Even1997/Multbox-Releases/releases/latest">更新日志与校验值</a>
  &nbsp; · &nbsp;
  <a href="#加入群交流">加入群交流</a>
</p>

<p align="center">
  <sub>Windows x64 · 0.16.5 · 两个版本均内置 MultChrome，支持自动更新</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/overview-dark.png">
    <img src="assets/overview.png" alt="Multbox 数据概览，查看多个账号的作品表现与趋势" width="100%">
  </picture>
  <br>
  <sub>数据概览 · 本页截图均使用演示数据</sub>
</p>

## 安装与更新

| 使用场景 | 怎么做 |
| --- | --- |
| 第一次使用 | [下载安装程序（127.5 MiB）](https://github.com/Even1997/Multbox-Releases/releases/download/v0.16.5/Multbox-Setup-Windows-x64.exe)，双击安装后从开始菜单打开。可选创建桌面快捷方式。 |
| 想免安装运行 | [下载便携版（174.2 MiB）](https://github.com/Even1997/Multbox-Releases/releases/download/v0.16.5/Multbox-Windows-x64-MultChrome.zip)，完整解压到可写目录。保留原文件夹名和 `runtime` 目录，双击 `Multbox.exe`。 |
| 已在用 0.16.2 至 0.16.4 公开完整版 | 在「设置 → 应用与更新」检查更新，下载后再点一次「重启更新」。原有便携版可继续使用，无需重装。 |

**从 0.16.5 起，更新默认在退出时安装。** Multbox 启动后会检查更新，持续运行时每 24 小时复查。新版下载完成后，保存编辑、关闭账号浏览器，等同步和上传任务结束，再正常退出。下次打开就是新版。

- **收起到托盘不会安装。** 如果关窗口后 Multbox 仍在运行，请从托盘菜单退出。
- 想立即更新或关闭自动更新，可到「设置 → 应用与更新」操作。
- 当前公开版仅支持 Windows x64。Windows 安装程序和应用未做 Authenticode 签名，系统可能提示未知发布者。可先[核对文件校验值](#下载校验与第三方声明)。

## 添加账号与同步作品

1. **登录账号**　在「账号矩阵」点「添加账号」，选择平台，在右侧官方页面登录。各账号的登录资料相互隔离。同一平台有多个账号时，可以加备注、分组或置顶。
2. **同步作品**　在账号详情点「同步作品」，后台会读取作品、封面和可用指标。进度见「账号与同步」。按 `Ctrl + K` 可以快速找到账号、发文、任务或作品。

## 一篇稿怎么发给多个账号

以门店上新为例。先在「发文管理」写好产品介绍，选好照片。小红书保留图文，抖音换成制作过程短片，视频号配上短标题。不同门店的地址可以在最后核对时按账号修改。

| 平台 | 可准备的内容 | 编辑时注意 |
| --- | --- | --- |
| 小红书 | 图文、视频 | 图文的首图是封面，可调整图片顺序 |
| 抖音 | 图文、视频 | 视频可另选一张封面，上传后请检查预览 |
| 视频号 | 视频 | 通用稿只有图片时，点「单独添加视频」，或先存为草稿 |

1. **选平台**　在通用稿上添加目标平台。默认跟随通用稿，点「单独编辑」即可分别修改。同一平台还能复制出多个版本。
2. **分配账号**　点「保存并去发布」进入发布中心。已保存的稿件点「去发布」。选好平台和账号后，可以统一用一个版本、轮流分配多个版本，或逐个指定。点「最终核对」检查各账号的素材顺序、文案、封面和时间。
3. **准备上传**　点「开始准备」后，Multbox 才会将素材上传到对应平台并填写内容。在「发布任务」可设置同时准备 1 或 2 个账号。
4. **确认发布**　在「发布任务」逐个打开待核对的官方页面。**最后一步由你在平台上确认发布。** 本机排期只做提醒，定时发布需在平台页面设置并确认。

<details>
<summary>查看发布中心的编辑与预览界面</summary>

![在发布中心核对通用稿、素材顺序和图文预览](assets/editor.png)

</details>

> **视频兼容性**　素材库可导入 MP4、MOV。随附的标准 MultChrome 无法在网页内预览 H.264 / AAC。平台要求读取画面或时长时，上传或核对可能中断。重试前请先看官方后台，避免重复上传。

## 看懂数据

| 想知道什么 | 去哪里看 |
| --- | --- |
| 最近一周发布的作品，哪篇表现最好？ | 「运营报表 → 作品表现」按发布日期筛选，显示这些作品截至上次记录的累计值。零值参与排名，缺失值跳过，同分并列。 |
| 某一天实际记录了多少新增粉丝？ | 「手工日报」按填报日期统计。点图表中的一天查看明细，再点「查看整期」恢复汇总。 |
| 为什么有些趋势线断开了？ | 「账号趋势」在日期缺失或数据来源切换时断开。平台未返回的指标不会补成 0。 |

## 常用设置

<details>
<summary>切换版本、卸载与账号兼容</summary>

- 从 0.16.1 轻量版迁移，或从便携版切换到安装版时，请先保存编辑、备份工作区并退出旧程序，再运行安装程序。程序路径变化后，请更新快捷方式和 MCP 客户端配置并重连。
- 自动更新沿用原安装路径。请把素材原件和个人文件放在程序目录外。
- 安装版可通过 Windows「已安装的应用」卸载。卸载会保留本机账号、登录资料、稿件和素材。
- 已绑定系统 Chrome 的账号沿用原浏览器，请保留系统 Chrome。需要重新验证时，请登录原账号。启用 MultChrome 后，请使用 0.16 或更高版本打开工作区。

</details>

<details>
<summary>给不同账号分配独立 IP</summary>

在「IP 池」导入代理，再到「编辑账号 → 独立 IP」选择。未写协议时默认 HTTP。仅 Windows 上的 MultChrome 账号支持此设置。代理密码明文保存在本机，请勿分享工作区。

</details>

<details>
<summary>连接 Codex 等 MCP 客户端</summary>

保持 Multbox 打开，在「设置 → MCP 连接」启用并复制配置，添加到本机客户端。可以按账号读取已核验的后台页面、编辑稿件和准备上传。登录、安全验证和最终发布仍由本人完成。

启用后，同一系统用户下能运行 Multbox 的本机客户端可以访问全部账号，读取页面文字和正在编辑的内容。请只连接你信任的客户端。不再使用时可在设置中停用。

</details>

## 加入群交流

QQ群 **1134592217**。在 Multbox 侧栏底部点「加入群交流」。如果没有打开 QQ，可在「设置 → 应用与更新」复制群号，到 QQ 搜索并申请加入。

反馈问题时请带上版本号、平台和复现步骤。截图请遮住账号、二维码、验证码和代理信息。

## 下载校验与第三方声明

在下载目录打开 PowerShell，按下载的文件选择一条命令。把结果与[对应版本发布说明](https://github.com/Even1997/Multbox-Releases/releases)中的 SHA-256 对照。

```powershell
Get-FileHash .\Multbox-Setup-Windows-x64.exe -Algorithm SHA256
Get-FileHash .\Multbox-Windows-x64-MultChrome.zip -Algorithm SHA256
```

`multbox-update.json` 是应用读取的更新清单，无需手动下载。自动更新时，应用会验证清单的 Ed25519 签名，再核对 ZIP 的大小和 SHA-256。

<details>
<summary>更新签名公钥</summary>

Ed25519 公钥（原始 32 字节，Base64）

```text
TZb0dHz6Md1vuMGzuC/TC7OXmHbx8HKqNxoiq7l4Wfc=
```

</details>

请从 [Releases](https://github.com/Even1997/Multbox-Releases/releases) 下载应用。GitHub 自动生成的 Source code 归档只包含本仓库的说明和图片。

Windows 包内含 MultChrome 的 LICENSE 和 CREDITS.html。对应上游版本见 [Chromium](https://chromium.googlesource.com/chromium/src/+/d5259508ce2741a8a95a777bc5322901f84ffbf2) 和 [FFmpeg](https://chromium.googlesource.com/chromium/third_party/ffmpeg/+/69fcec9338cdd9f1c48ee80851c2edbb337328b7)。
