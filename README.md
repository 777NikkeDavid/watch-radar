# watch-radar · 防吃灰书影音心情抽签器

朋友推荐的书和电影越攒越多，真有空时反而不知道挑哪部；这里可以按今晚的心情和空闲时间抽一张。AGENTS.md 给 Agent 定下整理规矩，自定义 Skill 把一句安利写进清单，Vibe Coding 做出的离线网页负责抽签、记短评。

## 方式一 · 在线直接体验

[打开 Watch Radar](https://777nikkedavid.github.io/watch-radar/)

## 方式二 · 下载到本地，10 秒直接用

点 GitHub 仓库右上方 **Code → Download ZIP**，解压整个文件夹，直接双击 **index.html**。用已有的浏览器就能玩，无需安装软件。选“通勤碎片”，点“帮我抽一个”。听完点“就看它”，写一句短评，就能在“已看完”里找到它。

右上角可以手动添加，也能导出整份 JSON 留底。网页改动保存在当前浏览器；移动文件、清理浏览器或换设备可能影响保存。恢复示例会清除网页改动，重新读取当前 data.js。

## 方式三 · 体验 AI Skill 一句话管理清单

在 Claude Code、Cursor 或 Codex 中打开解压后的 **watch-radar 文件夹**，把下面两句话分两次发给 Agent：

> 请按 .claude/skills/add-media-card/SKILL.md，把电影《食神》加到清单。周末想花一两个小时看点轻松下饭的。

> 请按 add-media-card 把《食神》标记为已看完，短评写“看完想去楼下点碗叉烧饭。”

每次改完刷新网页。Agent 改的是 data.js，网页只保存你的个人改动；同条记录有本地编辑时以本地版本为准。

## 项目结构一览

| 文件 | 职责 |
| --- | --- |
| AGENTS.md | 清单管家的工作约定 |
| .claude/skills/add-media-card/SKILL.md | 新增、去重和写短评的操作说明 |
| data.js | 十张起始卡片，也是 Agent 的编辑入口 |
| index.html | 离线抽签、管理和保存清单 |
| README.md | 第一次使用指南 |

界面截图位：发布后可在此粘贴 GitHub 托管的截图。

项目代码采用 [MIT License](https://opensource.org/license/mit)，版权归 watch-radar contributors（2026）所有。
