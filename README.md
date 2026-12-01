# AI 额度助手

Windows 10/11 x64 的 AI 额度悬浮球，可查看 Codex、Antigravity 和 Claude 的额度；Claude 统一入口支持第三方 API 额度与桌面本机任务状态、会话名称，并支持点击返回本机 Cowork 会话。

[下载最新 Windows 版本](https://github.com/stengger/ai-quota-assistant-releases/releases/latest)

安装版：双击名称以 -Setup.exe 结尾的文件，按向导安装。之后在开始菜单打开「AI 额度助手」。
便携版：将 ZIP 完整解压到自己可写的文件夹，打开「AI额度助手.exe」。请保留 _internal、许可证和 ClaudeStatusBridge.exe。

单击悬浮球看额度，右键查看任务。进入设置可启用 Codex、Antigravity 或 Claude，并配置对应的数据来源。
Antigravity 额度优先直接读取正在运行的客户端，无需安装 Antigravity Tools。请先启动并登录 Antigravity，再刷新助手。Tools 仅作为未发现客户端时的可选兼容接入。
Claude 统一入口：在通用设置启用「显示 Claude 额度」，进入 Claude 设置选择「CC Switch 第三方 API」，保存后刷新。只读 CC Switch 中 Claude Desktop 当前服务，支持已启用的 Bearer GET /v1/usage 模板；无需状态栏或任务 Hooks，也不需要 CC Switch 保持运行。原有状态栏接入模式继续保留。
在悬浮球设置中点击「检查更新」，有新版时点击「下载并安装更新」。

从旧便携版切换为安装版：先在旧版设置中移除自己启用的 Claude 接入、开机启动和启动联动，再退出助手。安装后可将旧版的 settings.json 复制到安装目录下的 app 文件夹；若原来启用了 Claude 接入，复制设置后、首次打开新版前，在复制后的 settings.json 中将 claude_status_cache 的值改为两个英文双引号（空字符串）。新版会使用新目录里的缓存。打开新版后再启用所需接入。继续使用便携版可直接在球内升级，程序路径保持原位。
卸载前请先在助手设置里移除已启用的接入和开机启动，然后退出。安装版可在 Windows 的「已安装的应用」中卸载。程序旁的个人设置和缓存由你自行保留或删除。

公开下载与版本说明：https://github.com/stengger/ai-quota-assistant-releases/releases/latest
