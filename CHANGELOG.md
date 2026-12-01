# Changelog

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
