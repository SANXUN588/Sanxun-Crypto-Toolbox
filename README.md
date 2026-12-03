# 三旬的密码学工具箱 · Sanxun Crypto Toolbox

面向商用密码应用安全性评估练习与教学的 Windows 桌面工具。可以转换数据格式、计算摘要、解析证书和协议报文。数据输入、计算和结果查看均在本机完成。

**[下载离线示例 ZIP](https://github.com/SANXUN588/Sanxun-Crypto-Toolbox/archive/refs/heads/main.zip)** · **[Windows 桌面版下载与更新](https://github.com/SANXUN588/Sanxun-Crypto-Toolbox/releases)**

## 先试一个例子

解压示例 ZIP，进入 `example` 文件夹，双击 `index.html`。用浏览器即可操作，无需安装软件、运行命令或连接网络。

![浅色界面，左侧显示 ABC 的十六进制和 Base64，右侧展开演示证书字段](images/example-light.png)

| 可以试什么 | 操作和预期结果 |
| --- | --- |
| 对照文本编码 | 默认的 `ABC` 占 3 字节，十六进制为 `41 42 43`，Base64 为 `QUJD`。把输入换成“三旬”，可看到 6 个 UTF-8 字节。 |
| 阅读证书字段 | 点击「查看示例字段」，展开主体、签发者和序列号。字段来自固定样例，便于了解结果的排版。 |
| 切换主题 | 点击右上角「深色主题」，输入和已展开的字段会保留。 |

<details>
<summary>查看深色主题和中文输入截图</summary>

![深色界面，输入三旬后显示对应的六个 UTF-8 字节](images/example-dark.png)

</details>

## 在桌面工具中分析一条 HTTP 事务

示例 ZIP 中还包含 [verify.har](example/verify.har)。这是合成的浏览器网络记录，描述向演示地址 `service.invalid` 发送的一次请求，可以在本地回看。

1. 在桌面版打开「协议分析」，通过「选择数据包」导入 `example/verify.har`，点击「开始分析」。
2. 展开 HTTP 业务流程或归档明细，可看到一条发往 `/verifyDataSign` 的 POST 请求和状态码为 `200` 的响应。
3. 响应正文中的 `verified` 为 `true`，所以界面标记「服务端报告验签通过」。这是记录中的服务端声明。样例只提供了演示值，无法据此独立确认签名有效。

![协议分析工具展示演示 HAR 的业务流程、响应标记和归档明细](images/protocol-har.png)

## 安装与更新

正式版本在 [GitHub Releases](https://github.com/SANXUN588/Sanxun-Crypto-Toolbox/releases) 提供。请下载版本附件中以 `windows-portable.exe` 结尾的主程序。若列表为空，说明首个公开版本尚待发布，离线示例仍可直接使用。GitHub 自动生成的 Source code 压缩包包含说明、截图和示例。

1. Windows x64 电脑需要 Microsoft Edge WebView2 Runtime。将下载的 EXE 放在本地文件夹，双击即可运行。
2. 部分功能需要配套的 `知识库.sxpool`、`标准库.sxpool` 或 `素材库.sxpool`。按该版本发布说明取得相应文件，与 EXE 放在同一目录。缺库时，软件会提示哪些功能受影响。
3. 更新时先退出工具箱，再替换主程序。请查阅对应版本的发布说明，确认原有资源库能否继续使用。支持新更新地址的桌面版本可以从「个人中心 → 检查更新」打开下载页。

发布附件可能未做 Windows 代码签名。可用 PowerShell 的 `Get-FileHash -Algorithm SHA256 -LiteralPath '下载文件的完整路径'` 计算摘要，与该版本附件的 SHA-256 对照。

## 界面源码

桌面版使用 [AppNotice.vue](example/components/AppNotice.vue) 显示操作提示，使用 [AppDisclosureArrow.vue](example/components/AppDisclosureArrow.vue) 表示展开状态。[离线示例源码](example/index.html) 与桌面提示条共用 [notices.css](example/notices.css)。
