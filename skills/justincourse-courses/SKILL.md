---
name: justincourse-courses
description: 通过 justincourse MCP 服务读取用户在 justincourse.com 有权限的课程内容、搜索课程、回答课程相关问题。当用户提到 justincourse、Justin 的课程、课程里某个课时或知识点，或想查「我买的 / 我有权限的课程」时使用。
---

# JustinCourse 课程助手使用流程

本 skill 只描述使用流程。MCP 服务 `justincourse`（`https://justincourse.com/api/mcp`）提供的工具名称、参数与返回结构，一律以服务端 `tools/list` 为准，这里不复述。

## 连接与授权

首次使用时，客户端会打开浏览器，让你登录 justincourse.com 并授权。授权随时可以撤销：账户页「已授权应用」（`/authorized-apps`）。服务全部只读，且只能读到你本来就有权限的内容。

## 流程

1. **先定位，再取内容。** 用 `search_content` 搜索，或用 `list_my_courses` / `get_course_outline` 查看课程和目录，确定是哪门课、哪个课时。有完整课程权限时，如果大纲带 `course.agentGuide`，可用它了解这门课的学习顺序和先修要求。
2. **再用 `get_lesson` 取课时内容。** 先读正文，再按 `page.nextCursor` 取回答问题需要的页。有完整课时权限时，正文之后是已有的学习材料；视频课时有材料就不附字幕，没有材料才附可用字幕。工具说明或参数里列出 `includeSubtitles` 时，才可在第一页用它选择：`true` 附字幕，`false` 不附。翻页只传课程、课时和 `cursor`，不要再传 `includeSubtitles`，游标已保留这次选择。没有列出这个参数时，不要传它，直接按游标读取。
3. **回答时引用来源。** 写明课时标题，并附该课时的链接（用工具结果里返回的页面 URL，不要自己拼）。
4. **遇到锁定内容，不要编造。** 工具返回「锁定」时，只依据返回的标题、简介等已有信息作答；说明需要哪个套餐才能查看，并给出定价页链接 https://justincourse.com/pricing 。没有取到的内容不要猜、不要凭印象补全。
5. **默认用中文回答。** 用户用其他语言提问时，跟随用户的语言。
6. **需要打开页面时。** 在 Claude Code 下可以用 `open <url>` 在浏览器里打开课时或定价页。
