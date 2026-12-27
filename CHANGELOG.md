# Changelog

## 0.5.0 - 2026-12-27

以下变化对应 MCP 服务端 0.5.0。当前连接支持的功能以服务返回的工具说明为准。

- 新增工具 `find_skills`：返回一份挑选过的 skill 目录，包括什么时候用、什么时候别用、会碰到什么、安装命令和讲过它的课时。每周第一次查扣 1 点，当周再查不扣。
- `get_lesson` 和 `get_course_outline` 会附上课时用到的 skill。
- 社区作品要先让自己的 AI 只读检查一遍，用户同意后再装。
- skill 流程新增「用户想找 skill 时」一步。
- 仓库新增 Issue 模板，可以推荐你觉得好用的 skill。

## 2026-12-26（个人 API Key，版本不变）

- 每人的有效 key 由最多 5 把改为 20 把，可以给每个 Agent 单独建一把；账户页可以改名、更换，并查看近 30 天调用次数。
- 除 `Authorization: Bearer <key>` 外，服务也接受 `Authorization: <key>` 和 `X-API-Key: <key>`。
- 服务端工具与 `serverInfo.version` 不变，仍为 0.4.0。

## 0.4.0 - 2026-12-25

以下变化对应 MCP 服务端 0.4.0。当前连接支持的功能以服务返回的工具说明为准。

- `get_lesson` 新增参数 `startWith`：第一页传 `"material"` 时，从写给 AI 助手的学习材料读起。该课时没有材料时从正文读起，并附 `MATERIAL_UNAVAILABLE` 提示。同一段文字用两种方式读，各扣一次点数。
- 每周点数的范围：只有买断课程、没有订阅的账号，每周点数只能用于买断过的课程和搜索，`get_usage` 会返回 `weeklyScope: "purchased_courses"`。
- `USAGE_LIMIT_EXCEEDED` 附定价页链接 `pricingUrl`。
- 新增读取课时数的限制，用来防止批量抓取，所有账号都一样：24 小时内最多开始读 20 节不同的课时，30 天内最多 80 节。读过的课时可以继续读。超出时返回 `LESSON_READ_LIMIT` 和 `retryAfterSeconds`，`get_usage` 的 `lessonReads` 可以看到已用数量。
- skill 流程更新：动手做事时先读学习材料，遇到上面两种限制时不重试。

## 2026-12-03（key 本地存放约定，版本不变）

- 新增 key 本地存放约定：个人 API Key 放 `~/.justincourse/user_key`（默认），管理员 key 放 `~/.justincourse/admin_key`。README 给出用户自己保存 key 的命令：macOS / Linux 终端无回显输入、macOS 弹窗输入（可由 Agent 代为运行，key 不进对话）、Windows PowerShell。
- README 新增「让客户端读这个文件」：Claude Code 用 `headersHelper` 每次连接时从文件读取 key，文件不存在时自动改走 OAuth（已用 Claude Code 2.1.334 实测）；Codex 用 `--bearer-token-env-var`；只支持静态请求头的客户端在命令里引用 `$(cat ~/.justincourse/user_key)`。
- skill 新增 key 相关规则：Agent 不索要、不读取、不打印 key，只检查文件是否存在，配置时引用文件而不写明文。
- 插件 `.mcp.json` 仍只用 OAuth。服务端工具与 `serverInfo.version` 不变，仍为 0.3.0。

## 2026-12-03（README 更新，版本不变）

- 新增「用个人 API Key 接入」一节：只支持请求头的客户端（Cline、Qwen Code、CodeBuddy 等）可以在账户页「AI 助手接入」创建个人 API Key，用 `Authorization: Bearer` 接入；附通用配置示例与 key 的安全使用提示。
- 「隐私与权限」补充 API Key 的权限与撤销方式。服务端工具与 `serverInfo.version` 不变，仍为 0.3.0。

## 0.3.0 - 2026-12-02

以下变化对应 MCP 服务端 0.3.0。当前连接支持的功能以服务返回的工具说明为准。

- 调用改为按点数（credits）计算：付费会员有每周点数（每周一 00:00 北京时间重置），每个注册账号另有不过期的永久点数；先扣每周点数，再扣永久点数。取消原来「每天最多读取若干节课时」的上限。
- 新增 `get_usage` 工具：返回每周点数与永久点数的已用、上限、重置时间，以及各工具的扣点规则。
- 点数用完时返回错误码 `USAGE_LIMIT_EXCEEDED`，附每周与永久两种点数的已用和上限。
- README 的「说明」改为点数口径，去掉「不计入任何套餐」的表述（每周点数与会员身份有关）。

## 0.2.0 - 2026-12-01

以下变化对应 MCP 服务端 0.2.0。当前连接支持的功能以服务返回的工具说明为准。

- 有完整课时权限时，可以在课时正文之后读取已有的学习材料。视频课时只有在没有学习材料时才默认附可用字幕。
- 在 `get_lesson` 第一页用 `includeSubtitles` 选择是否附字幕，翻页时会保留这次选择。
- 有完整课程权限时，可以在课程大纲的 `course.agentGuide` 读取已有的课程学习指南。

## 0.1.0 - 2026-11-09

首个版本，对应 MCP 服务端 `serverInfo.version` 0.1.0。服务端于 2026-11-09 上线。

- Claude Code 插件与 marketplace 清单（`.claude-plugin/`）。
- `.mcp.json`：指向 `https://justincourse.com/api/mcp` 的 HTTP 服务器 `justincourse`。
- skill `justincourse-courses`：定位、取课时、引用来源、处理锁定内容的使用流程。
- README：Claude Code、Codex、Cursor、claude.ai 的接入方法。
