# AbleSci Auto Check-in

科研通（AbleSci.com）自动签到 GitHub Actions 项目，支持多账号、Cookie 自动续期、多渠道通知推送、积分统计、固定/随机时间一键切换。

> **免责声明**：本项目仅供个人学习与技术研究使用，请遵守目标网站的用户协议和服务条款。使用本项目产生的一切后果由使用者自行承担。

---

## ✨ 功能

- 👥 **多账号支持** —— 一次配置，所有账号自动签到
- 🔄 **Cookie 自动续期** —— 有效期 30 天，过期后自动用账号密码登录并刷新
- 🎯 **两种签到时间模式** —— 一键切换，无需改代码
  - 🟢 **固定时间**：每天北京时间 06:00 准时签到
  - 🔵 **随机时间**：每天北京时间 06:00~07:59 随机签到（降低风控风险）
- 📊 **积分统计** —— 读取网站积分页，获取总积分 + 今日变动
- 📨 **多渠道通知推送** —— Telegram / 微信 Server酱 / 飞书 / 钉钉
- 🔒 **安全防护** —— 凭据存储在 Secrets，日志与统计数据完全打码

---

## 🚀 快速开始

### 1. Fork 本仓库

点击右上角 **Fork**，建议设为 **Private**（Settings → Danger Zone → Change visibility）。

### 2. 配置 Secrets

进入 **Settings → Secrets and variables → Actions → New repository secret**：

| Secret 名称 | 必填 | 说明 |
|------------|:---:|------|
| `ABLESCI_ACCOUNTS` | ✅ | 账号凭据（JSON 格式，见下方） |
| `PAT_TOKEN` | ✅ | Personal Access Token（需 Workflows + Contents 权限） |
| `PUSH_TELEGRAM_BOT_TOKEN` | 可选 | Telegram Bot Token |
| `PUSH_TELEGRAM_CHAT_ID` | 可选 | Telegram Chat ID |
| `PUSH_SERVERCHAN_KEY` | 可选 | Server酱 SendKey |
| `PUSH_FEISHU_WEBHOOK` | 可选 | 飞书机器人 Webhook 地址 |
| `PUSH_DINGTALK_WEBHOOK` | 可选 | 钉钉机器人 Webhook 地址 |

**`ABLESCI_ACCOUNTS` 格式：**

```json
[
  {"email": "your_email@example.com", "password": "your_password", "cookie": ""},
  {"email": "your_email2@example.com", "password": "your_password2", "cookie": ""}
]
