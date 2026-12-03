# 草料二维码 · CaoLiao QR Code

[cli.im](https://cli.im) · [English](#caoliao-qr-code)

草料二维码让设备、物品、场所和人员各有一个码。设备贴个码，扫码做巡检，谁检的、何时检的，记录自动归档；资产贴码做盘点，设备贴码报修；产品说明书、检测报告做成码，扫码就能看。

现场的人不装 App、不建账号，扫码就能用。

草料二维码由宁波邻家网络科技有限公司开发。公司成立于 2011 年，草料二维码于 2012 年上线。

## 让 AI 用草料干活

| 想做的事 | 用哪个 |
|---|---|
| 让 AI 在草料里批量建码、搭表单和巡检计划、查询记录和统计（需要登录授权） | 管理端 MCP `https://open.cli.im/mcp`，接入说明见 [caoliao/mcp](https://github.com/caoliao/mcp) |
| 给 AI 装上草料的操作方法，配合管理端 MCP 使用 | [caoliao/caoliao-admin-skills](https://github.com/caoliao/caoliao-admin-skills) |
| 让 AI 读取一张草料码里的公开内容（不用登录） | 扫码端 MCP `https://mcp.objqr.com/mcp`，说明同样在 [caoliao/mcp](https://github.com/caoliao/mcp) |
| 在 DeepSeek Harness 里使用草料 | [caoliao/dsh-caoliao-qrcode](https://github.com/caoliao/dsh-caoliao-qrcode) |
| 用 API 对接自己的系统：活码、表单记录、标签、数据推送 | [caoliao/API](https://github.com/caoliao/API) 和[草料开放平台文档](https://cli.im/open-api/) |
| 只要生成或识别普通二维码 | [qrcode-skills](https://github.com/caoliao/qrcode-skills)（全部在本地运行）、[qrcode-remote-skills](https://github.com/caoliao/qrcode-remote-skills)、[qrcode-decode-skill](https://github.com/caoliao/qrcode-decode-skill) |
| 用 AI 管理草料扫码器里的扫码记录 | [caoliao/deepscan-skills](https://github.com/caoliao/deepscan-skills) |

两个 MCP 都已登记在 MCP 官方 Registry：`im.cli/caoliao-admin`、`im.cli/caoliao-scan`。

## 普通二维码和草料活码怎么选

- 码里只放一个网址或一段文字，印出来以后不再改：普通二维码（静态码）就够了。
- 码要贴在设备、巡检点位、产品上长期使用，扫码后要填写记录、查看历史，或者以后要改内容但不想换码：用草料活码。

## 了解更多

- [草料二维码 MCP 能做什么](https://cli.im/help/integration-and-connection/mcp-feature-intro)
- [草料开放平台文档](https://cli.im/open-api/)
- [关于草料](https://cli.im/aboutus)

---

## CaoLiao QR Code

CaoLiao QR Code ([cli.im](https://cli.im)) gives equipment, assets, places and people their own QR code. Put a code on a machine and inspections are done by scanning it: who checked and when is filed automatically. The same works for asset counts and repair requests, and for product manuals and test reports that people open by scanning.

People on site do not install an app or create an account. They just scan.

CaoLiao QR Code is made by 宁波邻家网络科技有限公司 (Ningbo, China). The company was founded in 2011, and CaoLiao QR Code launched in 2012.

### Let your AI work with CaoLiao

| What you want to do | Use |
|---|---|
| Let the AI create codes in batches, build forms and inspection schedules, and query records and statistics (sign-in and authorization required) | Admin MCP `https://open.cli.im/mcp`, setup in [caoliao/mcp](https://github.com/caoliao/mcp) |
| Give the AI CaoLiao's working instructions, used with the Admin MCP | [caoliao/caoliao-admin-skills](https://github.com/caoliao/caoliao-admin-skills) |
| Let the AI read the public content behind one CaoLiao code (no login) | Scan-side MCP `https://mcp.objqr.com/mcp`, also in [caoliao/mcp](https://github.com/caoliao/mcp) |
| Use CaoLiao in DeepSeek Harness | [caoliao/dsh-caoliao-qrcode](https://github.com/caoliao/dsh-caoliao-qrcode) |
| Connect your own system through the API: dynamic codes, form records, labels, data push | [caoliao/API](https://github.com/caoliao/API) and the [Open Platform docs](https://cli.im/open-api/en/) |
| Just generate or decode ordinary QR codes | [qrcode-skills](https://github.com/caoliao/qrcode-skills) (runs fully locally), [qrcode-remote-skills](https://github.com/caoliao/qrcode-remote-skills), [qrcode-decode-skill](https://github.com/caoliao/qrcode-decode-skill) |
| Manage scan logs in CaoLiao DeepScan with AI | [caoliao/deepscan-skills](https://github.com/caoliao/deepscan-skills) |

Both MCP servers are listed in the official MCP Registry as `im.cli/caoliao-admin` and `im.cli/caoliao-scan`.

### Static or dynamic QR code?

- A single URL or piece of text that will not change after printing: an ordinary static QR code is enough.
- A code that stays on equipment, an inspection checkpoint or a product, where scanning should open a record form, show history, or let you change the content without reprinting: use a CaoLiao dynamic QR code.

### Learn more

- [What CaoLiao QR Code MCP can do](https://cli.im/en/help/integration-and-connection/mcp-feature-intro)
- [CaoLiao Open Platform docs](https://cli.im/open-api/en/)
