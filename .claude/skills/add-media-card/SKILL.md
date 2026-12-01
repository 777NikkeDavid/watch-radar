---
name: add-media-card
description: 用户用日常语言安利一部或多部作品、标记看完或补写短评时，整理项目根目录的 data.js。
---

# 整理书影音卡片

1. 读 data.js。按书名号、上下文拆分多部作品。去标题两端空格、书名号，统一全半角及英文字母大小写后查重；同名歧义或无法确认作品时询问用户。
2. 新增时跳过已有标题。每条写唯一且稳定的 id、title、type、duration_label、duration_bucket、moods、why_saved、status（todo）、review_note（空字符串）、added_date（当地 YYYY-MM-DD）。
3. type 限电影 / 书籍 / 播客 / 剧集。duration_bucket 限 30分钟内 / 1-2小时 / 长篇慢看。按本次阅读、收听或观看计划归档，duration_label 写“计划读20分钟”等；未给时长可写“估算：分段听半小时”。心情 moods 选 1–2 个：轻松下饭 / 治愈放松 / 深度思考 / 通勤碎片 / 热血提神。缺少理由留空；不编造片长、具体集数、作品或个人经历。
4. 标记已看时按标题定位原记录，更新 status 为 done，将用户感想原意写入 review_note；没有新感想则保留原值。找不到时告知用户，避免另建记录。
5. 保留 window.DEFAULT_MEDIA_ITEMS 数组和其余记录。核对必填字段、唯一 ID、标题及 JS 语法。回报新增、跳过、更新的标题，提示刷新网页。网页上的个人修改优先；恢复示例会清除本地修改。
