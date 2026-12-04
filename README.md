# 三旬的密码学工具箱 · Sanxun Crypto Toolbox

当前版本 **v1.1.6**

用于商用密码应用安全性评估练习与教学的 Windows 桌面工具。可在本机转换编码、解析证书、分析协议报文和执行密码运算。

[Windows 桌面版下载与更新](https://github.com/SANXUN588/Sanxun-Crypto-Toolbox/releases/latest)

## 12 月 5 日更新

扩充数据处理台与 ASN.1 解析支持的文件格式，修复 ASN.1 已知问题。改进证书、时间戳、电子签章及 UKey/APDU 的解析逻辑，完善协议分析的问题提示。统一输入和输出格式，优化 AUTO 自动识别与全局计算步骤。改进安全分析的逻辑和结果结构，补充便捷功能，修复已知问题，并调整界面与布局。

## 编码转换

在「格式转换 → 编码转换」输入文本 ABC，点击「开始转换」。UTF-8 字节为 `41 42 43`，Base64 为 `QUJD`，长度为 3 字节。

![工具实际界面显示文本 ABC 的转换结果](images/example-light.png)

## 证书解析

将一张示例 X.509 证书粘贴到「证书解析」，点击「开始解析」。结果可查看使用者、颁发者、序列号及有效期。

![工具实际界面展示本地示例证书的解析结果](images/example-dark.png)

## 协议分析

这个示例分析一份合成 HAR。浏览器记录了发往 `https://service.invalid/verifyDataSign` 的 POST 请求，服务端返回 HTTP 200 和 `{"data":{"verified":true}}`。在 HTTP 业务流程或归档明细中可以查看请求和响应的对应关系。结果中的「服务端报告验签通过」来自响应字段，独立核验签名需提供完整材料。

![工具实际界面展示合成 HAR 的 HTTP 业务流程与响应](images/protocol-har.png)

## 运行与更新

Windows x64 需要 Microsoft Edge WebView2 Runtime。免安装 EXE 可直接运行。请按发布说明取得对应的 `知识库.sxpool`、`标准库.sxpool` 和 `素材库.sxpool`，与 EXE 放在同一目录。

可从「个人中心 → 检查更新」查看新版本。此功能需要连通 GitHub。升级前退出工具箱，并按发布说明确认配套资源是否需要更新。
