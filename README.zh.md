# Qwen 国际版深链缺少 URL 校验，导致 JSBridge 泄露访问令牌

[English](README.md)

`com.tongyi.intl` 2.2.0 (versionCode 2020000) 的漏洞研究与 PoC。

## 文档

| 文件 | 内容 |
|---|---|
| [`REPORT.zh.md`](REPORT.zh.md) | 主报告 |
| [`poc/`](poc/) | PoC 代码 |
| [`tools/md2pdf.py`](tools/md2pdf.py) | Markdown 转 PDF |

## 边界

仅使用本人账号测试 Android 2.2.0，未涉及第三方账号或数据；iOS 及其他版本未测。

## 许可证

[MIT](LICENSE)
