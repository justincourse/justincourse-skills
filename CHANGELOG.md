# Changelog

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
