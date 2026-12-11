# 三旬的密码学工具箱 · Sanxun Crypto Toolbox

当前版本 **v1.1.7**

用于商用密码应用安全性评估练习与教学的 Windows 桌面工具。可在本机转换编码、解析证书、分析协议报文和执行密码运算。

[Windows 桌面版下载与更新](https://github.com/SANXUN588/Sanxun-Crypto-Toolbox/releases/latest)

## 12 月 11 日更新

优化密码运算的操作和结果展示，SM2 算法新增协同签名，重构协同签名随机数异常分析。改进安全分析逻辑、证书链验证、CRL 核验，以及时间戳解析和核对。完善工具箱使用手册，修复实际使用中发现的问题，优化工具箱整体实现。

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
