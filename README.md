# justincourse-skills

## 关于 JustinCourse

[**JustinCourse（justincourse.com）**](https://justincourse.com) 是 AI 开发与实践课：系统学 Web 全栈开发，跟上 AI 前沿，用 AI 做真实项目，从环境配置走到部署上线。课程视频与图文笔记持续更新，还有学习社群可以交流提问。

- 课程目录：<https://justincourse.com/courses>
- AI 助手接入说明：<https://justincourse.com/skills>

本仓库是 JustinCourse 课程助手的公开仓库：让 AI 助手（Claude Code、Codex、Cursor、claude.ai 等）通过 MCP 读取你在 [justincourse.com](https://justincourse.com) 已有权限的课程内容。

*English summary: client config and a usage skill for the justincourse.com MCP server at `https://justincourse.com/api/mcp`. Read-only; signs in with your own justincourse.com account via OAuth, or with a personal API key for clients that only support static headers.*

## 这是什么

- 一个 MCP 服务：`https://justincourse.com/api/mcp`（无状态 Streamable HTTP，用你自己的 justincourse.com 账号通过 OAuth 登录授权；只支持请求头的客户端可改用个人 API Key）。
- 一个使用流程 skill（`skills/justincourse-courses/SKILL.md`）：告诉模型怎么定位课时、翻页、引用来源、处理锁定内容。
- 一个 Claude Code 插件 + marketplace 清单，一条命令装好服务配置和 skill。

工具名称、参数与返回结构以服务端 `tools/list` 为准，本仓库不复述。

## 能做什么

- 列出你有权限的课程，查看课程目录；
- 分页读取课时正文，以及当前服务为该课时提供的学习材料或字幕；
- 按你的权限搜索课程内容；
- 围绕课程内容提问，回答会引用课时标题并附课时链接；
- 让 Agent 按课时的学习材料动手做：材料里有步骤、文件和验收命令；
- 让 Agent 帮你挑 skill：目录里是官方发布的、我们自己做的，和少量社区作品，写明了什么时候用、什么时候别用。网页版在 <https://justincourse.com/skills#picks>。

免费用户可以读课程目录、免费预览课时和图文试读段。会员可以读取有权限的课时正文，以及当前服务为该课时提供的学习材料或字幕。具体口径见 [justincourse.com/skills](https://justincourse.com/skills)。

## 说明

能读到什么只取决于你在网站上已有的权限。

调用按点数（credits）计算，分两种：

- **每周点数**：付费会员才有，额度与会员身份有关，每周一 00:00（北京时间，UTC+8）统一重置，没用完的不累积；
- **永久点数**：每个注册账号都有一份初始额度，不过期、不重置，用完为止。

列出课程、查看目录和查询用量不扣点；查 skill 目录每周第一次扣 1 点，当周再查不扣；搜索和读取课时新的一页会扣点，本周已经读过的同一页再读不再扣点。先扣每周点数，用完再扣永久点数，两者都用完时服务会拒绝该次调用。只有买断课程、没有订阅的账号，每周点数只能用于买断过的课程和搜索。可以随时调用 `get_usage` 查看自己的用量、上限与重置时间。具体额度、计费表与调用频率上限可能调整，以介绍页 [justincourse.com/skills](https://justincourse.com/skills) 为准。

为防止批量抓取，每个账号在一段时间内能开始读的新课时有上限，目前是 24 小时 20 节、30 天 80 节，所有账号都一样，读过的课时不受影响。

## 接入方法

核实日期 2026-11-08：下面各客户端的配置写法逐一对照了当时的官方文档（链接见每一节），并在本机用 `claude` 2.1.296、`codex` 0.166.0 的 `--help` 核对了命令行参数。客户端更新很快，如与你的版本不符，以官方文档为准。

### Claude Code

**方式一：插件（含服务配置 + skill）**

```bash
claude plugin marketplace add justincourse/justincourse-skills
claude plugin install justincourse@justincourse-skills
```

在会话里也可以用 `/plugin marketplace add justincourse/justincourse-skills`，再 `/plugin install justincourse@justincourse-skills`。装好后在会话里运行 `/mcp`，选择 `plugin:justincourse:justincourse`，按浏览器提示登录授权。

**方式二：只添加 MCP 服务（不带 skill）**

```bash
claude mcp add --transport http justincourse https://justincourse.com/api/mcp
```

加 `--scope user` 可在你所有项目里可用。然后在会话里 `/mcp` 选择该服务完成登录；也可以在终端运行 `claude mcp login justincourse`。

文档：<https://code.claude.com/docs/en/mcp>、<https://code.claude.com/docs/en/plugins/install.md>、<https://code.claude.com/docs/en/plugin-marketplaces>

### Codex

在 `~/.codex/config.toml`（信任的项目里也可用 `.codex/config.toml`）添加：

```toml
[mcp_servers.justincourse]
url = "https://justincourse.com/api/mcp"
```

或用命令添加：

```bash
codex mcp add justincourse --url https://justincourse.com/api/mcp
```

然后登录授权（无本地浏览器的终端加 `--no-browser`）：

```bash
codex mcp login justincourse
```

文档：<https://developers.openai.com/codex/mcp>（会跳转到 OpenAI 的新文档地址）。

未能核实：Codex 是否需要额外的实验开关才能启用 OAuth 的 HTTP 服务（官方文档没有提到需要）；`codex mcp add` 的 OAuth 动态注册行为，官方示例只展示了带 `--oauth-client-id` 的写法，本服务支持动态客户端注册，应当不需要；以及 Codex 的插件 / skill 安装入口是否能直接使用本仓库，本仓库未针对 Codex 插件格式做适配。skill 可以用下面的通用方式安装。

### Cursor

在 `~/.cursor/mcp.json`（全局）或项目内 `.cursor/mcp.json` 添加：

```json
{
  "mcpServers": {
    "justincourse": {
      "url": "https://justincourse.com/api/mcp"
    }
  }
}
```

Cursor 对需要登录的远程服务使用授权码 + PKCE 的 OAuth 流程，默认动态注册客户端；首次使用时按提示在浏览器里登录授权。

文档：<https://cursor.com/docs/context/mcp>。未能核实：本机没有安装 Cursor，没有实际连接测试；文档未给出可用的「一键添加」链接格式，所以这里不提供。

### claude.ai（自定义连接器）

在 claude.ai 的 **Customize > Connectors** 里点 **+ Add**，选 **Add custom connector**，名称随意，服务地址填 `https://justincourse.com/api/mcp`，按提示继续；鉴权选择需要登录的方式，OAuth 客户端选官方推荐项或自动注册均可，之后在浏览器里登录 justincourse.com 授权。在对话里点输入框左下角的 **+**，选 **Connectors**，打开 justincourse 的开关即可。

官方文档说明：自定义连接器在 Free、Pro、Max、Ultra、Team、Enterprise 套餐上均可添加（Free 限一个）；Team 只有 Owner 能在组织设置里添加，Enterprise 取决于角色；连接请求从 Anthropic 云端发出，所以服务必须能被公网访问。

文档：<https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp>。未能核实：界面菜单名称随版本调整较多，以你当前看到的为准；本服务尚未在 claude.ai 上做过实际连接测试。

### 用个人 API Key 接入（只支持请求头的客户端）

能用登录授权（OAuth）的客户端仍推荐 OAuth。Cline、Qwen Code、CodeBuddy 等只支持静态请求头的客户端，可以改用个人 API Key：

1. 登录 justincourse.com，在账户页「AI 助手接入」（<https://justincourse.com/authorized-apps>）创建个人 API Key。每人最多 20 把有效 key，建议每个 Agent 单独建一把，丢了只处理那一把；有效期 30 / 90 / 365 天可选；完整 key 只在创建时显示一次，请立即保存。
2. 把 key 存进本机的 `~/.justincourse/user_key`（做法见下一节「key 存在哪里」），之后各个客户端都从这个文件读取。
3. 在客户端的 MCP 配置里，服务地址填 `https://justincourse.com/api/mcp`，传输方式选 HTTP（Streamable HTTP），加请求头 `Authorization: Bearer <你的 key>`。也可以写成 `Authorization: <你的 key>` 或 `X-API-Key: <你的 key>`。不要同时发送两个不同的 key，也不要把 key 写进服务地址。

#### key 存在哪里

约定放在你的用户目录下的 `~/.justincourse/`：

| 文件 | 内容 |
| :--- | :--- |
| `~/.justincourse/user_key` | 个人 API Key（`jck_` 开头），默认就用这个 |
| `~/.justincourse/admin_key` | 管理员 key（`jcak_` 开头），只有站点管理员会用到 |

目录权限 `700`、文件权限 `600`，文件里只有 key 本身一行。不要放进任何项目仓库。

**由你自己保存，不要交给 Agent。** 在你自己的终端里运行下面这条命令（macOS / Linux，bash 和 zsh 都可以），粘贴 key 时屏幕上不显示，也不会留在终端历史里：

```bash
mkdir -p ~/.justincourse && chmod 700 ~/.justincourse && printf '粘贴你的 key（输入时不显示）：' && IFS= read -rs k && echo && case "$k" in jck_*) (umask 077 && printf '%s' "$k" > ~/.justincourse/user_key) && echo '已保存到 ~/.justincourse/user_key' ;; *) echo '不是 jck_ 开头的 key，没有保存' ;; esac; unset k
```

macOS 上也可以用弹窗输入。这条命令可以由 Agent 代为运行：key 只输入在系统弹出的密码框里，命令输出只有「已保存」，key 不会出现在对话中：

```bash
mkdir -p ~/.justincourse && chmod 700 ~/.justincourse && k=$(osascript -e 'text returned of (display dialog "粘贴你的 JustinCourse API Key（jck_ 开头）" default answer "" with hidden answer with title "JustinCourse")') && case "$k" in jck_*) (umask 077 && printf '%s' "$k" > ~/.justincourse/user_key) && echo '已保存到 ~/.justincourse/user_key' ;; *) echo '不是 jck_ 开头的 key，没有保存' ;; esac; unset k
```

Windows PowerShell（未在 Windows 上实测）：

```powershell
$d = Join-Path $HOME '.justincourse'; New-Item -ItemType Directory -Force -Path $d | Out-Null; $s = Read-Host '粘贴你的 key（输入时不显示）' -AsSecureString; $k = [Net.NetworkCredential]::new('', $s).Password; if ($k -like 'jck_*') { [IO.File]::WriteAllText((Join-Path $d 'user_key'), $k); '已保存' } else { '不是 jck_ 开头的 key，没有保存' }; Remove-Variable k, s
```

管理员 key 的保存方式相同，只需把命令里的 `user_key` 换成 `admin_key`，`jck_` 换成 `jcak_`。

换 key 时重新运行一次即可，旧内容会被覆盖。确认文件已存在、但不显示内容：`test -s ~/.justincourse/user_key && echo 已存在`。

#### 让客户端读这个文件

**Claude Code**：用 `headersHelper`，每次连接时从文件读 key，key 不会写进 Claude Code 的配置文件。请在你自己的终端里运行（Claude Code 会话里不允许用 stdin 添加服务）：

```bash
claude mcp add-json -s user justincourse - <<'EOF'
{"type":"http","url":"https://justincourse.com/api/mcp","headersHelper":"f=\"$HOME/.justincourse/user_key\"; if [ -s \"$f\" ]; then printf '{\"Authorization\":\"Bearer %s\"}' \"$(cat \"$f\")\"; else echo '{}'; fi"}
EOF
```

文件不存在时，这段命令什么请求头都不加，Claude Code 会改走登录授权（OAuth）。这一点已在本机用 Claude Code 2.1.334 实测。上面的插件配置（`.mcp.json`）仍然只用 OAuth，不读这个文件。

**Codex**：可以继续用 OAuth（见上文）。如果要用 key，先在 `~/.zshrc` 或 `~/.bashrc` 加一行 `export JUSTINCOURSE_KEY="$(cat ~/.justincourse/user_key 2>/dev/null)"`，然后：

```bash
codex mcp add justincourse --url https://justincourse.com/api/mcp --bearer-token-env-var JUSTINCOURSE_KEY
```

**只支持静态请求头的客户端**（Cline、Qwen Code、CodeBuddy 等）：用命令行添加时，在请求头里写 `$(cat ~/.justincourse/user_key)`，例如 `--header "Authorization: Bearer $(cat ~/.justincourse/user_key)"`。这样 key 不会出现在命令和终端历史里，但会写进该客户端的用户级配置。手动编辑 JSON 配置时，按下面的通用写法，在本地把占位符换成真实 key：

```json
{
  "mcpServers": {
    "justincourse": {
      "type": "http",
      "url": "https://justincourse.com/api/mcp",
      "headers": { "Authorization": "Bearer jck_你的key" }
    }
  }
}
```

上面是通用写法，字段名以你的客户端文档为准；`jck_你的key` 是占位符，请在本地自己替换成真实 key。各客户端的具体命令见 [justincourse.com/skills](https://justincourse.com/skills) 的「更多」菜单。只支持本地（stdio）服务的客户端可以用 `mcp-remote` 转接，配置见同一页的「其他 MCP 客户端」。

安全提示：不要把真实 key 粘贴进和 Agent 的对话，也不要写进项目仓库里的文件；只放在 `~/.justincourse/` 和客户端的用户级配置里。key 泄露或不用了，随时在同一页点「更换」（名称和到期时间不变，旧 key 立即失效）或撤销，再按上面的命令换上新 key。

用 key 接入与登录授权的权限、点数和调用频率上限完全相同。

### 只安装 skill（通用方式）

支持 [`skills`](https://github.com/vercel-labs/skills) 命令行工具的客户端，可以只装使用流程 skill（不含服务配置，服务仍需按上面的方式单独接入）：

```bash
npx skills add justincourse/justincourse-skills
```

该工具会在仓库的 `skills/` 目录下查找 `SKILL.md`（对照其文档 <https://github.com/vercel-labs/skills> 核实；未实际执行安装）。

## 版本对应

| 本仓库版本 | MCP 服务端 `serverInfo.version` |
| :--- | :--- |
| 0.4.0 | 0.4.0 |
| 0.3.0 | 0.3.0 |
| 0.2.0 | 0.2.0 |
| 0.1.0 | 0.1.0 |

0.4.0 对应的服务端 `serverInfo` 为 `{ name: "justincourse", version: "0.4.0" }`。变更记录见 [CHANGELOG.md](./CHANGELOG.md)。

## 隐私与权限

- **只读**：所有工具都只读取内容，不会修改你的账号、订单或学习记录。
- **只读你已有权限的内容**：与你登录网站时能看到的一致；没有权限的课时只会返回锁定信息，不会返回正文。
- **你来控制授权**：登录授权的范围为 `courses:read offline_access`；个人 API Key 等同只读的 `courses:read`。两者都可以随时在 justincourse.com 账户页「AI 助手接入」（`/authorized-apps`）撤销，撤销后该客户端不能再访问。
- 服务端会为安全与限流记录调用日志，具体说明以介绍页为准。
- 个人 API Key 只保存在你本机的 `~/.justincourse/` 和客户端配置里。本仓库的 skill 要求 Agent 不索要、不读取、不打印 key 的内容。
- 本仓库不包含任何付费内容、测试账号、密码或密钥。

## 相关链接

- 站内介绍页：<https://justincourse.com/skills>
- 网站：<https://justincourse.com>

## 许可证

[MIT](./LICENSE)
