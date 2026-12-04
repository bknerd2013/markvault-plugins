# MarkVault · 拾页

[English](README.md) | 简体中文

1. 打开拾页设置中的**连接 AI 工具**，确认第 1 步已就绪。授权文件会自动准备并保存在收藏文件夹内。试用期和有效的付费授权均可使用。
2. 从卡片点击**复制仓库地址**，按下方的桌面应用路径添加 marketplace，再安装 `markvault`。
3. 新建对话，说一句：**“请连接我的拾页库并统计收藏数。”** AI 会自动寻找收藏库；若找到多个，请选择你使用的那个。

付费授权文件从签发起最多 14 天进入 7 天宽限期。授权或授权文件较早到期时，宽限期也会提前开始。授权仍有效时，联网打开安装了拾页的浏览器即可更新授权文件。

仓库地址：`https://github.com/bknerd2013/markvault-plugins`

- **Claude**：自定义 → 插件 → 添加 → 添加市场 → 从仓库添加 → 粘贴地址并选择 **使用“…”** → 同步 → 发现 → 点 Markvault 的 + 添加插件。
- **Codex**：插件 → ⚙ → 添加 → 添加插件市场 → 粘贴地址到「来源」 → 添加市场 → 个人 → 点 MarkVault 的 + 安装插件。

完整步骤见[图文指南](https://markvault.app/zh/guide/ai-tools/)。

仓库内的[安装步骤配图](../../README.zh-CN.md#setup-screenshots)包括两家应用的菜单、地址对话框、插件列表、安装完成态、首次工具确认和演示库回复。

![拾页连接 AI 工具卡片](https://markvault.app/img/guide/step1-card-gui-localized-zh.webp)

Claude 的本地插件需要 Node.js 22 或更高版本；Codex 自带 Node 运行环境。归档保留在本机。插件会在 `~/.markvault/cache/` 另存一份搜索用的副本，含帖子正文、作者和链接；卸载不会删掉它，不想留，可以让 AI 工具清除拾页缓存，也可以手动删除这个文件夹。只有你提出要求时才会写入概览图表。自动更新的授权会在下次调用时生效。

## 在概览页生成图表

复制下面的提示词：

```text
请使用 MarkVault MCP 分析我的 X 收藏。回复和三个写回区块中的所有展示文字都使用简体中文，包括主题名、标题、标签、purpose 和 method，即使收藏或旧结果使用其他语言。检索关键词保留匹配收藏所需的原语言。先用 search_bookmarks 抽样查看不同时期的内容，识别 6 到 10 个主题，并列出每个主题的关键词。再用 count_bookmarks 按月统计各主题的命中数，同时告诉我没有命中任何主题的收藏占比。如果未命中超过一成，再调用一次 count_bookmarks 并把 unmatched_sample 设为 30，查看这些没有归入任何主题的收藏，为它们的共同内容补充关键词或新增主题后重新统计，最多补一轮。最后用 write_overview_block 写回三个概览区块：主题分布，id 为 theme-share，使用 bars；各主题的占比随时间变化，id 为 theme-trend，使用 lines，unit 为 percent；主题与年份的交叉表，id 为 theme-by-year，使用 table，matrix 为 true，主题作为行、年份作为列，unit 为 percent。在 method 中说明使用了多少组关键词，以及如何匹配。
```

打开拾页的概览页即可查看图表。再次使用相同提示词，会更新同名区块。

## 更新已安装的插件

先在桌面应用里检查更新，保留现有插件和市场。

### Claude：检查插件更新

自定义 → 插件 → 我的 → Markvault → ⋯ → 检查更新 → 更新

1. **检查前，打开已安装的 Markvault，记下版本** 截图中为 1.0.4，来源为正式 markvault-plugins 市场。

2. **在插件的 ⋯ 菜单中选择「检查更新」**

3. **「更新」变为可点击后，点击更新** 本次点击「更新」之前，页面仍显示 1.0.4。

4. **核对版本和启用开关；如果更新时间仍未变，退出并重新打开 Claude，再次核对**

### Codex：从市场升级插件

设置 → 插件 → 市场 → markvault-plugins → 升级

点击 markvault-plugins 旁的「升级」，等待按钮停止转圈。本次验证中，已安装的插件随市场一并更新，没有单独的「更新插件」步骤。然后在设置的「插件 → MarkVault」中核对「版本」，并确认插件仍已启用。「markvault-plugins 市场已升级」在没有新版本时也会出现，须以版本号判断结果。

更新后新建对话，请 MarkVault 连接收藏库并统计收藏数；出现工具连接确认时同意，再与自己的收藏库核对。36 条是演示库的数量，不是每位用户都应得到的结果。

[更新步骤配图](https://markvault.app/zh/guide/ai-tools/#plugin-updates)

## 其他方式：终端（高级）

```sh
claude plugin marketplace add bknerd2013/markvault-plugins && claude plugin install markvault@markvault-plugins
```

```sh
codex plugin marketplace add bknerd2013/markvault-plugins && codex plugin add markvault@markvault-plugins
```
