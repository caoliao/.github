# 草料二维码 · CaoLiao QR Code

[cli.im](https://cli.im) · [English](#caoliao-qr-code)

这是草料二维码（cli.im）的官方 GitHub 账号。草料二维码的开放接口、MCP 服务、Agent Skill 和插件在这里发布。

草料二维码是以二维码为入口的业务系统搭建与管理平台，2012 年上线，主要功能分两部分：

- **二维码工具**：生成文本、网址等二维码，支持美化、批量生成、解码和标签打印，基础功能免费。
- **业务系统搭建与管理**：把二维码作为管理入口，贴在设备、资产等管理对象上。一线人员不装 App、不建账号，微信扫码就能查看信息、填写记录；管理者在后台安排工作、处理问题、查看数据。企业可以自己搭建、随时调整，让系统长期运行。


## 开放的技术资源

完整文档见[草料开放平台](https://cli.im/open-api/)。

### AI 接入

| 能力 | 说明 | 地址与仓库 |
|---|---|---|
| 管理端 MCP | 让 AI 在草料二维码里建码、批量建码、创建表单和周期任务，查询记录和扫码统计。OAuth 授权，不需要密钥 | `https://open.cli.im/mcp` · [caoliao/mcp](https://github.com/caoliao/mcp) |
| 扫码端 MCP | 让 AI 读取一张草料码的公开内容、履历和可填表单，不需要登录 | `https://mcp.objqr.com/mcp` · [caoliao/mcp](https://github.com/caoliao/mcp) |
| A2A | 扫码端的 Agent 对 Agent 服务 | `https://a2a.objqr.com` · [接入说明](https://cli.im/open-api/agent/a2a/quick-start.html) |
| 管理端 Skill `caoliao-admin` | 配合管理端 MCP，指导 AI 整理资料、批量建码、搭建表单和查询分析 | [caoliao/caoliao-admin-skills](https://github.com/caoliao/caoliao-admin-skills) |
| DeepSeek Harness 插件 | 在 DeepSeek Harness 里连接草料二维码账号使用 | [caoliao/dsh-caoliao-qrcode](https://github.com/caoliao/dsh-caoliao-qrcode) |

两个 MCP 都已登记在 MCP 官方 Registry：`im.cli/caoliao-admin`、`im.cli/caoliao-scan`。

### 开放 API

| 能力 | 说明 | 文档 |
|---|---|---|
| 活码、表单与记录 API | 读取活码内容、批量模板与子码、表单记录和统计指标，接口规范可导入 Postman | [API 概述](https://cli.im/open-api/openapi/v2/overview.html) · [openapi.json](https://open.cli.im/openapi.json) |
| 二维码图片工具 | 生成、解码二维码图片，不需要密钥 | [二维码图片工具](https://cli.im/open-api/qrcode-api/quick-start.html) |
| 标签生成 API | 在自己的系统里批量生成一物一码标签 | [标签生成 API](https://cli.im/open-api/label-api/intro.html) |
| 数据同步 | 通过 Webhook、官方数据库或自有数据库，把草料二维码的数据接到自己的系统和 BI | [数据同步](https://cli.im/open-api/data-api/data-push.html) |

开放平台的说明汇总在 [caoliao/API](https://github.com/caoliao/API)。

### 工具类 Skill

| 仓库 | 做什么 |
|---|---|
| [qrcode-skills](https://github.com/caoliao/qrcode-skills) | 在本地生成、识别二维码，从 Excel、CSV 批量生成，不调用远程接口 |
| [qrcode-remote-skills](https://github.com/caoliao/qrcode-remote-skills) | 基于草料二维码图片工具生成、识别二维码 |
| [qrcode-decode-skill](https://github.com/caoliao/qrcode-decode-skill) | 识别图片里的二维码、DataMatrix 和条形码 |
| [deepscan-skills](https://github.com/caoliao/deepscan-skills) | 用对话管理草料扫码器里的扫码记录 |
| [skills-caoliao-qr-code-markdown-content](https://github.com/caoliao/skills-caoliao-qr-code-markdown-content) | 从草料二维码链接中读取页面的 Markdown 内容 |

## 从哪里开始

- **开发者**：看[草料开放平台文档](https://cli.im/open-api/)。
- **用 AI 助手的人**：按[管理端 MCP 快速开始](https://cli.im/open-api/agent/open-platform-mcp/quick-start.html)连接，能让 AI 做什么见[草料二维码 MCP 介绍](https://cli.im/help/integration-and-connection/mcp-feature-intro)。
- **不写代码、直接用草料二维码的人**：打开 [cli.im](https://cli.im)，基础二维码免费生成；想先了解平台，看[草料二维码平台介绍](https://cli.im/help/quick-start/qr-code-intro)。

---

## CaoLiao QR Code

This is the official GitHub account of CaoLiao QR Code (cli.im). CaoLiao QR Code's open APIs, MCP servers, Agent Skills and plugins are published here.

CaoLiao QR Code is a platform for building and managing business systems, with QR codes as the entry point. It launched in 2012, and its main features fall into two parts:

- **QR code tools**: generate text, URL and other QR codes, with beautification, bulk generation, decoding and label printing. Basic features are free.
- **Business system building and management**: QR codes serve as the management entry point, attached to equipment, assets, and other managed objects. Frontline staff scan with WeChat to view information and fill in records, with no app to install and no account to create. Managers use the admin console to assign work, handle issues, and review data. Companies can build the system themselves, adjust it at any time, and keep it running for the long term.

### Open resources

Full documentation: [CaoLiao Open Platform](https://cli.im/open-api/en/).

#### AI integration

| Capability | What it does | Endpoint and repository |
|---|---|---|
| Admin MCP | Lets the AI create codes one by one or in batches, build forms and recurring tasks, and query records and scan statistics in CaoLiao QR Code. OAuth, no secret | `https://open.cli.im/mcp` · [caoliao/mcp](https://github.com/caoliao/mcp) |
| Scan-side MCP | Lets the AI read the public content, history and available forms behind one CaoLiao code. No login | `https://mcp.objqr.com/mcp` · [caoliao/mcp](https://github.com/caoliao/mcp) |
| A2A | Agent-to-agent service on the scan side | `https://a2a.objqr.com` · [Setup](https://cli.im/open-api/en/agent/a2a/quick-start.html) |
| Admin Skill `caoliao-admin` | Works with the Admin MCP and guides the AI through preparing data, creating codes in batches, building forms and analyzing records | [caoliao/caoliao-admin-skills](https://github.com/caoliao/caoliao-admin-skills) |
| DeepSeek Harness plugin | Connects a CaoLiao QR Code account inside DeepSeek Harness | [caoliao/dsh-caoliao-qrcode](https://github.com/caoliao/dsh-caoliao-qrcode) |

Both MCP servers are listed in the official MCP Registry as `im.cli/caoliao-admin` and `im.cli/caoliao-scan`.

#### Open API

| Capability | What it does | Docs |
|---|---|---|
| Dynamic code, form and record API | Read dynamic code content, batch templates and sub-codes, form records and statistics. The spec can be imported into Postman | [API Overview](https://cli.im/open-api/en/openapi/v2/overview.html) · [openapi.json](https://open.cli.im/openapi.json) |
| QR Code Image Tools | Generate and decode QR code images, no key needed | [QR Code Image Tools](https://cli.im/open-api/en/qrcode-api/quick-start.html) |
| Label Generation API | Generate one-item-one-code labels in batches from your own system | [Label Generation API](https://cli.im/open-api/en/label-api/intro.html) |
| Data Sync | Send CaoLiao QR Code data to your own systems and BI through a webhook, the official database or your own database | [Data Sync](https://cli.im/open-api/en/data-api/data-push.html) |

An overview of the Open Platform is in [caoliao/API](https://github.com/caoliao/API).

#### Tool skills

| Repository | What it does |
|---|---|
| [qrcode-skills](https://github.com/caoliao/qrcode-skills) | Generate and decode QR codes locally, including batches from Excel or CSV, with no remote calls |
| [qrcode-remote-skills](https://github.com/caoliao/qrcode-remote-skills) | Generate and decode QR codes with the QR Code Image Tools from CaoLiao QR Code |
| [qrcode-decode-skill](https://github.com/caoliao/qrcode-decode-skill) | Detect and decode QR codes, DataMatrix and barcodes in images |
| [deepscan-skills](https://github.com/caoliao/deepscan-skills) | Manage scan logs in CaoLiao DeepScan by chatting with AI |
| [skills-caoliao-qr-code-markdown-content](https://github.com/caoliao/skills-caoliao-qr-code-markdown-content) | Read the page behind a CaoLiao QR Code link as Markdown |

### Where to start

- **Developers**: read the [CaoLiao Open Platform docs](https://cli.im/open-api/en/).
- **People using an AI assistant**: follow the [Admin MCP Quick Start](https://cli.im/open-api/en/agent/open-platform-mcp/quick-start.html); see [what CaoLiao QR Code MCP can do](https://cli.im/en/help/integration-and-connection/mcp-feature-intro).
- **People who just want to use CaoLiao QR Code without writing code**: go to [cli.im](https://cli.im) and generate basic QR codes for free, or read the [Introduction to CaoLiao QR Code Platform](https://cli.im/en/help/quick-start/qr-code-intro).
