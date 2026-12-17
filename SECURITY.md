# 安全与隐私策略 (Security & Privacy Policy)

## 1. 用户隐私与 API Key 零落盘保证

在使用 [BestAITop API 检测 (`https://bestaitop.com/detect`)](https://bestaitop.com/detect) 时：

- 用户输入的 API Key **仅用于当次实时探测请求**，不会写入数据库、不会写入日志、不会以任何形式在服务端持久化存储。
- 站点不含强制账号登录体系，不收集用户个人身份信息。
- 探测接口部署了严格的内网/回环地址拦截（抗 SSRF）、请求速率限制与响应沙盒隔离策略。

## 2. 安全漏洞反馈（负责任披露）

如果你在 `https://bestaitop.com` 上发现任何潜在安全问题（例如 XSS、SSRF、CSP 绕过或异常信息泄露）：

- **请勿在公开 Issue 中直接披露可复现的攻击载荷**。
- 请优先使用 GitHub 的 **Private Vulnerability Reporting**（仓库页面 → `Security` → `Report a vulnerability`）私密提交，或通过邮件联系维护者。
- 我们会在收到报告后尽快核实并修复。
