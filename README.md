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

## 
cookie 留空即可，脚本会自动登录并填入
添加/删除账号只需修改这个 JSON 数组
PAT_TOKEN 创建方法：

1.GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token
2.Repository access → 选择本仓库
3.Permissions → Workflows: Read and write + Contents: Read and write
4.生成后复制 token，存入 Secret PAT_TOKEN
3. 配置通知（以 Telegram 为例）
1.Telegram 搜索 
@BotFather
 → /newbot → 获得 Token
2.给你的 Bot 发送 /start
3.浏览器访问 https://api.telegram.org/bot<TOKEN>/getUpdates，找到 "chat":{"id":123456} 中的数字
4.将 Token 和 ID 分别存入 PUSH_TELEGRAM_BOT_TOKEN 和 PUSH_TELEGRAM_CHAT_ID
4. 手动触发测试
Actions → AbleSci Check-in → Run workflow

🔄 切换签到时间模式
无需修改任何代码，一键切换：

1.GitHub 仓库 → Actions
2.左侧选择 🔄 切换签到模式
3.点击 Run workflow
4.下拉框选择模式：
fixed → 每天北京时间 06:00 固定签到
random → 每天北京时间 06:00~07:59 随机签到
5.点击绿色 Run workflow 按钮
模式说明

模式	触发时间	适用场景
🟢 fixed	每天 06:00	追求稳定、固定时间习惯
🔵 random	每天 06:00~07:59 随机	降低风控风险、避免固定规律
当前模式存储在仓库根目录的 .checkin-mode 文件中，可在仓库页面直接查看。

