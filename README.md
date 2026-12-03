# 三旬的密码学工具箱 · Sanxun Crypto Toolbox

面向商用密码应用安全性评估练习与教学的 Windows 桌面工具。可以转换数据格式、计算摘要、解析证书和协议报文。数据输入、计算和结果查看均在本机完成。

## 下载与更新

[查看 Windows 版发布记录](https://github.com/SANXUN588/Sanxun-Crypto-Toolbox/releases)。首个正式版本发布后，可通过[最新版本](https://github.com/SANXUN588/Sanxun-Crypto-Toolbox/releases/latest)下载文件名以 `windows-portable.exe` 结尾的免安装主程序。GitHub 提供的 Source code 压缩包用于查看本页说明和界面示例。

1. Windows x64 电脑需要 Microsoft Edge WebView2 Runtime。将下载的 EXE 放在本地文件夹，双击即可运行。
2. 部分功能需要配套的 `知识库.sxpool`、`标准库.sxpool` 或 `素材库.sxpool`。按该版本发布说明取得相应文件，与 EXE 放在同一目录。缺库时，软件会提示哪些功能受影响。
3. 更新时先退出工具箱，再替换主程序。请查阅对应版本的发布说明，确认原有资源库能否继续使用。支持新更新地址的桌面版本可以从「个人中心 → 检查更新」打开下载页。

发布附件可能未做 Windows 代码签名。可用 PowerShell 的 `Get-FileHash -Algorithm SHA256 -LiteralPath '下载文件的完整路径'` 计算摘要，与该版本附件的 SHA-256 对照。

## 界面示例

下载这个仓库的 ZIP 并解压，用浏览器打开 [example/index.html](example/index.html)。示例可离线使用，点击「查看示例字段」可展开证书字段，切换浅色或深色主题可对照两种显示效果。页面使用固定的演示数据。

仓库收录了桌面版实际使用的 Vue 组件 [AppNotice](example/components/AppNotice.vue)、[AppDisclosureArrow](example/components/AppDisclosureArrow.vue) 和[提示条样式](example/notices.css)。HTML 示例直接使用同一份提示条样式。
