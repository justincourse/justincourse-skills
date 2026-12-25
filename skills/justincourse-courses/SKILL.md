---
name: justincourse-courses
description: 通过 justincourse MCP 服务读取用户在 justincourse.com 有权限的课程内容、搜索课程、回答课程相关问题。当用户提到 justincourse、Justin 的课程、课程里某个课时或知识点，或想查「我买的 / 我有权限的课程」时使用。
---

# JustinCourse 课程助手使用流程

本 skill 只描述使用流程。MCP 服务 `justincourse`（`https://justincourse.com/api/mcp`）提供的工具名称、参数与返回结构，一律以服务端 `tools/list` 为准，这里不复述。

## 连接与授权

首次使用时，客户端会打开浏览器，让你登录 justincourse.com 并授权。授权随时可以撤销：账户页「已授权应用」（`/authorized-apps`）。服务全部只读，且只能读到你本来就有权限的内容。

只支持请求头的客户端可以改用个人 API Key（`jck_` 开头），本机约定存放在 `~/.justincourse/user_key`；管理员 key（`jcak_` 开头）存放在 `~/.justincourse/admin_key`。涉及 key 时，Agent 必须遵守：

- **不经手 key。** 不要让用户把 key 发进对话，不要读取、打印、复制 key 文件的内容，不要把 key 写进项目文件、提交或日志。用户主动贴出 key 时，提醒对方去账户页撤销这把 key，再新建一把。
- **只检查文件在不在。** 需要确认时只运行 `test -s ~/.justincourse/user_key && echo 已存在`，不要用 `cat`、`head` 之类会输出内容的命令。
- **保存由用户自己完成。** 让用户在自己的终端里运行 README「key 存在哪里」一节的无回显命令。在 macOS 上，可以代为运行那一节的弹窗命令：key 只输入在系统密码框里，输出只有「已保存」。
- **配置客户端时引用文件，不写明文。** 用 README「让客户端读这个文件」一节的写法，例如 Claude Code 的 `headersHelper`，或命令里的 `$(cat ~/.justincourse/user_key)`。

## 流程

1. **先定位，再取内容。** 用 `search_content` 搜索，或用 `list_my_courses` / `get_course_outline` 查看课程和目录，确定是哪门课、哪个课时。有完整课程权限时，如果大纲带 `course.agentGuide`，可用它了解这门课的学习顺序和先修要求。
2. **要动手做事时，先读学习材料。** 用户要你按课时搭建、配置或发布东西，而工具参数里列出了 `startWith` 时，第一次调用 `get_lesson` 传 `startWith: "material"`，直接从写给 AI 助手的学习材料读起，里面有步骤、可粘贴的文件和验收命令。返回 `MATERIAL_UNAVAILABLE` 提示时，说明这一节没有材料，改读正文。需要弄清原因时再读正文。`startWith` 只在第一页传，翻页由游标保留。两种读法的页各算各的，同一段文字用两种方式读会各扣一次点数，选定一种就不要来回换。
3. **只是问问题时，用 `get_lesson` 取课时内容。** 先读正文，再按 `page.nextCursor` 取回答问题需要的页。有完整课时权限时，正文之后是已有的学习材料；视频课时有材料就不附字幕，没有材料才附可用字幕。工具说明或参数里列出 `includeSubtitles` 时，才可在第一页用它选择：`true` 附字幕，`false` 不附。翻页只传课程、课时和 `cursor`，不要再传 `includeSubtitles`，游标已保留这次选择。没有列出这个参数时，不要传它，直接按游标读取。
4. **回答时引用来源。** 写明课时标题，并附该课时的链接（用工具结果里返回的页面 URL，不要自己拼）。
5. **遇到锁定内容，不要编造。** 工具返回「锁定」时，只依据返回的标题、简介等已有信息作答；说明需要哪个套餐才能查看，并给出定价页链接 https://justincourse.com/pricing 。没有取到的内容不要猜、不要凭印象补全。
6. **默认用中文回答。** 用户用其他语言提问时，跟随用户的语言。
7. **节省点数。** 搜索和读取课时新的一页会扣点（本周已读过的同一页再读不扣点），列课程、看目录、查用量不扣点。先用目录和搜索定位，只读回答问题需要的页，不要为了「看全」把整门课翻一遍。用户问还剩多少用量时，调用 `get_usage`。
8. **点数用完时。** 工具返回 `USAGE_LIMIT_EXCEEDED` 时不要重试。告诉用户已用和上限；每周点数上限大于 0 时，说明会在返回的重置时间恢复；永久点数不会重置。返回里带 `weeklyScope: "purchased_courses"` 时，说明这位用户的每周点数只能用于买断过的课程，这一节不在其中。返回里带 `pricingUrl` 时，可以把链接给用户，说明订阅后有每周点数。本周已读过的页仍可再读。
9. **读取课时数到上限时。** 工具返回 `LESSON_READ_LIMIT` 时不要重试，也不要换课时继续试。这是防止批量抓取的限制，所有账号都一样。告诉用户 `retryAfterSeconds` 之后可以读新的课时，读过的课时不受影响。不要为了备份或整理而逐节读取整门课。
10. **需要打开页面时。** 在 Claude Code 下可以用 `open <url>` 在浏览器里打开课时或定价页。
