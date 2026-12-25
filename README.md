# AI 额度助手

在 Windows 桌面上查看 Codex、Antigravity 和 Claude 的额度。左键展开额度详情，右键查看当前应用的任务和会话。

当前版本 **1.11.3**。拆分后的详情面板就近展开。右键单击已展开的球，任务列表在原窗口显示，再次右键或按 `Esc` 返回。[本版使用说明](https://github.com/stengger/ai-quota-assistant-releases/releases/tag/v1.11.3)

固定 Antigravity 周额度时，同组 5 小时额度用尽后，球上保留周额度数字，外圈显示常亮红色实线。悬停可查看原因和服务提供的重置时间。红色分段光效仍表示消耗过快。

额度配速会将已用比例与当前窗口已过时间作比较。悬浮球上的配速刻度可对照当前用量与均匀用量，展开详情可按额度组查看各窗口的配速与建议。可在「设置 → 通用 → 配速提示」开启可选的外圈光效和「慢点蹬／可以猛蹬」趣味文案气泡，也可关闭配速提示。

选择 Claude Desktop 的第三方 API 余额来源后，可从任务卡片返回本机 Cowork 会话。

**[下载 Windows 安装版或便携 ZIP](https://github.com/stengger/ai-quota-assistant-releases/releases/latest)**

- **安装版**　下载文件名以 `-Setup.exe` 结尾的安装包，双击并按向导安装，然后从开始菜单打开。
- **便携版**　将 ZIP 完整解压到可写文件夹，双击 `AI额度助手.exe`。请保留同目录的 `_internal`、`ClaudeStatusBridge.exe` 和许可证文件夹。

## 界面预览

单击悬浮球可查看当前额度和重置倒计时，在球上滚动鼠标滚轮可切换已启用的应用。以下截图取自 v1.8.4，额度和会话名称均为演示数据。

![悬浮球显示剩余 72%，展开后可查看 Codex 的 5 小时额度、重置倒计时和任务状态](docs/previews/overview.png)

<details>
<summary>查看任务列表和偏好设置</summary>

| 任务与会话 | 通用设置 |
| --- | --- |
| ![深色任务页按当前和已结束分组，显示等待处理、运行中和已完成的示例任务](docs/previews/tasks.png) | ![浅色设置页可勾选 Codex、Antigravity 和 Claude，配置自动切换和刷新间隔](docs/previews/settings.png) |

</details>

## 使用前需要安装什么

**安装版和便携版都自带 Python 和 Qt 运行库。** 在 Windows 11 x64 或 Windows 10 x64（1809 及以上）上可直接打开，启动助手无需另装 Python、PySide6、Node.js 或 Git。在线更新和 Claude Code 接入使用系统自带的 Windows PowerShell。

在「设置 → 通用 → 应用与悬浮球」勾选想看的应用并保存。首次启动默认只启用 Codex。只用 Antigravity 或 Claude，也可以选中它再取消 Codex。启用多个应用后，可在此处切换「合并显示」或「按应用拆分」。

| 想查看的内容 | 需要准备什么 |
| --- | --- |
| Codex 的 ChatGPT 订阅额度 | 在本机 Codex 登录 ChatGPT 订阅账号。助手会查找可用的 Codex CLI（`codex.exe`），包括桌面端运行时里的副本。提示找不到时，可在助手的「Codex → 高级路径与环境变量 → Codex CLI 路径」选择已有文件，本机没有时再安装 CLI。 |
| Codex 的第三方 API 额度 | 在 Codex 配好受支持的服务（如 Sub2API、帅 API）和对应的密钥。直连时助手按现有配置查询。帅 API 的账户余额需在平台开启密钥查询权限。使用 CC Switch 聚合时，还需要在 CC Switch 启用聚合并让 Codex 连接其本地代理。 |
| OpenAI API 组织费用 | 使用 OpenAI API 连接，并将有组织费用读取权限的管理员密钥放入 `OPENAI_ADMIN_KEY` 环境变量。 |
| Antigravity 额度 | 优先读取正在运行的 Antigravity 客户端。客户端未运行时，自动复用 T3 Code 或 Antigravity CLI/ACP 的本机登录。若没有可用的本机登录，仍兼容 Antigravity Tools 当前账号。 |
| Claude Desktop · 第三方 API 余额 | 在 CC Switch 中选好 Claude Desktop 当前服务并启用受支持的 `Bearer GET /v1/usage` 额度查询模板。配置后可关闭 CC Switch。要查看 Cowork 任务，还需在 Claude 桌面端打开过本机会话。 |
| Claude Code · 状态栏额度 | 使用能提供额度窗口的账号登录本机 Claude Code，在助手的 Claude 设置中点击「安装状态栏接入」，重新打开 Claude Code 并发起一次请求。要记录任务状态，再点击「安装任务 Hooks」。 |

## 升级与卸载

安装版和便携版都可在悬浮球设置中点击「检查更新」，有新版时选择「下载并安装更新」。

**从便携版迁移到安装版**　先在旧版设置中移除自己启用的 Claude 接入、开机启动和启动联动，再退出助手。安装后可将旧版的 settings.json 复制到安装目录下的 app 文件夹；若原来启用了 Claude 接入，复制设置后、首次打开新版前，在复制后的 settings.json 中将 claude_status_cache 的值改为两个英文双引号（空字符串）。新版会使用新目录里的缓存。打开新版后再启用所需接入。继续使用便携版可直接在球内升级，程序路径保持原位。

卸载前请先在助手设置里移除已启用的接入和开机启动，然后退出。安装版可在 Windows 的「已安装的应用」中卸载。程序旁的个人设置和缓存由你自行保留或删除。
