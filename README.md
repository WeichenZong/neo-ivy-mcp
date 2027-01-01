# Néo-Ivy Education · MCP

[中文接入页](https://www.neoivyedu.com/zh/mcp/) · [English setup](https://www.neoivyedu.com/en/mcp/) · [Guide en français](https://www.neoivyedu.com/fr/mcp/) · [校务系统](https://system.neoivyedu.com/)

用本人的校务账号连接 AI 助手，查看自己的课表或办理已授权的校务。这里提供公开的接入说明、配置示例和一个可选的 Skill。使用学校托管的服务，无需在本机运行服务器。

师生分别在自己的助手里添加连接，使用各自的 AI 账号和额度。学校不索取助手的 API 密钥。请使用符合本人年龄、地区及组织规定的服务。学校网页「账号设置 → AI 连接」可复制服务器地址、核对授权和撤销连接。已有连接未显示新工具时，先在助手里刷新工具列表，必要时重新授权。

## 开始连接

1. 在支持远程 MCP 的应用中，添加名为 `neo-ivy` 的服务器。选择 **Streamable HTTP**，复制下面这条完整地址。

   ```text
   https://system.neoivyedu.com/api/mcp
   ```

2. 登录方式选 **OAuth**。如果应用询问客户端注册方式，选择 **自动注册（DCR）**。学校要求 PKCE S256，暂不支持 CIMD。若只能用 CIMD、手填密钥或运行外部程序，请改用[校务系统](https://system.neoivyedu.com/)。
3. 请本人在 `system.neoivyedu.com` 核对应用、账号和权限。建议先保留基础只读，按需勾选额外权限。授权后，AI 服务可能接收查询结果。只连接你信任的应用。
4. 在对话中用下面的提示自检。应用无法连接、提示过期或显示的账号有误时，先停止操作，回学校网页检查登录和授权。

**不要把密码、验证码、令牌、回调链接或私人档案发给 AI，也不要把它们放进配置示例或公开提问。**

## 给 AI 的统一提示

可直接复制到你信任的助手。只有当前应用具备相应接入能力时，它才能调用工具。粘贴文字本身不会开通权限。

> 请参考 https://github.com/WeichenZong/neo-ivy-mcp 的说明和配置，在当前应用支持时配置连接和适用的 Skill。请先检查当前应用能否使用支持 Streamable HTTP 和 OAuth 动态注册（DCR）的远程 MCP。学校服务器是 `https://system.neoivyedu.com/api/mcp`。如果需要添加连接，请指导我操作，由我本人在学校网页登录授权。如果无法接入，请直接告诉我，并指向 `https://system.neoivyedu.com/`。
>
> 连接后，先用 `school_overview` 和 `school_capabilities` 核对当前账号、可用工具和权限。先只读自检，用我的语言告诉我几件现在可以做的事，不显示个人资料，不修改任何记录。不要猜测、建议或透露未获授权的操作和财务信息。
>
> 后续遇到语音听不清、同名、日期含糊或缺少必要信息，先问我。时间按蒙特利尔当地时间复述，说明具体年月日和起止时间。涉及金额，先核对币种、金额、每小时单价或总价。提交变更前复述对象、范围和影响，等我明确同意。学校网页上需要逐笔确认的操作由我本人完成。分清待确认、已提交和已完成，结果不明时先查状态，避免重复提交。

## 哪些问题可以问

以当前账号实时返回的权限为准。每次更换账号、重新授权或权限变化后，重新自检。以下仅是各类账号可能用到的示例。

| 账号 | 可以这样问 |
| --- | --- |
| 学生 | “我下一节课什么时候开始？提前 20 分钟是几点？” “我还有多少欠费？” “帮我申请一节新课，提交前让我核对。” |
| 老师 | “按蒙特利尔时间列出我的本周课表。” “帮我核对本人上一期的工资单。” |
| 家长 | “按照已绑定的孩子分别列出下周上课时间。” |
| 排课员 | “根据这次授权，看看我可以协助安排哪些课程。” |
| 管理员 | “根据我的权限，概括当前可用的财务、系统维护和数据分析功能。” |

- 课表可通过 `school_schedule` 查询。`school_upcoming` 可计算下一节或指定课程的提醒时间，并生成可保存为 .ics 的日历内容。导入后如遇改课，须重新核对时间。要收到通知，请在校务系统设置提醒，或明确同意由支持提醒的应用创建，并核对创建结果。
- 授权范围内的普通操作可能直接生效。改课、财务、人员和权限等敏感变更仍需本人返回学校网页逐笔确认。课程申请已经提交时，还要等学校处理。
- 可随时回校务系统撤销授权。连接有效期最长跟随原学校登录会话。断开应用后也可回学校核对授权状态。

## 发送和查看学校通知

2.21.0 支持按群体或个人发通知。请先从 `school_capabilities` 核对当前账号的工具。全权管理员可用 `school_bulletin`，例如“请拟一条通知给所有老师和家长，内容是周六从东门进校，先让我核对人数和正文”。全校包括老师、家长、学生、全权管理员和排课员。可混选群体和个人，指定个人还需名册读取授权。同一账号只收一份。原有 `school_announce` 只面向学生。

管理员本人须回学校页面核对收件范围、人数和原文后确认。结果不明时先查操作状态，避免重复发送。发送完成表示写入收件箱，已开启推送的设备还会排队接收提醒，不能据此判断对方已读。请在本人的手机上开启通知，锁屏提示不显示正文。

家长用 `school_notices` 查看自己的通知，指定孩子时只看该孩子可共享的事项。得到授权后，可用 `school_family_read` 将本人的单条通知标为已读。校内账号使用 `school_read`。

## 用语音画课堂白板

文字或语音均可。要画图，先在学校网页授权「直接提交普通操作」。绘图权限不包含读取白板或接管他人的画面。家长、访客或只读授权不能绘图。

- 老师、全权管理员和当班网课监督员展示自己的白板时，AI 绘图默认开启。切换展示后，原白板指令失效。
- 老师在自己的白板上打开成员栏，允许学生批注、AI 绘图和移动白板。老师可以随时撤销，不需要为学生登录 AI 助手。
- 学生在老师的白板上点「批注」后，AI 绘图默认开启，可向自己的助手下指令。学生只能新增全班可见的图形、文字和函数图。关闭批注、老师撤权或结束展示会停止绘图。

点一次「AI」关闭自己的绘图连接，再点一次恢复。当前课堂页面会记住手动关闭，重新进入课堂时恢复默认。默认开启只是等待已授权助手的指令，不会自动打开麦克风或发送笔迹。断网或授权异常导致关闭时，先检查连接再点开。

学生可以先说“查一下可预约的课”，或“帮我申请一节数学新课，提交前让我核对日期和时长”。新课申请需授权普通操作，提交后等待学校审批。预约已有课或申请取消需选择「提交待确认的操作」，每次回学校网页确认。提交不代表排课成功。老师可以查询本人课表和提醒，点名需逐笔确认。

- “把 sin(x) 画成蓝色实线，cos(x) 画成红色虚线，共用坐标轴和网格。横轴从负二π到二π。”
- “在右上角用深蓝色、36 号衬线体写 y = 2x + 1。” 接着说 “把刚才的文字改成 48 号等宽字体。”
- “画 8 列 6 行的虚线方格，再画一条 S 形曲线。” 可以拖动两个编号控制点，也可以请助手调整最近一条曲线。

用工具栏的撤销按钮可以整组撤回最近一次绘图。函数图是数值采样，三角函数用弧度。语音和工具调用能否同时使用取决于所选助手。语音由所选助手处理，请勿口述个人资料。

## 把选中的手写公式排成数学公式

只有展示本人白板的主讲人可以使用手写识别。选择能接收 MCP 图片的助手，确认白板 AI 已开启。请勿框选学生资料或其他个人信息。

1. 用「框选、移动或缩放」圈住自己写的公式，点「AI 识别公式」。对助手说“请把我框选的笔迹转成 LaTeX，送回白板让我确认，只转写，不求解。”
2. 本次展示首次发送时，核对预览、助手名称和回调地址。确认后，助手只能取走这一次选中的本人手写笔迹。下一次仍要自己框选并点发送。选区请求 60 秒内有效。
3. 看到排版预览后核对符号、上下标和分数线。确认后才会替换原笔迹，支持一次撤销。取消或预览超时（45 秒）会保留原笔迹。

学校按请求转发选区，不保存识别图片。接收方按其自身政策处理图片。助手无法提取整板、屏幕、文件或其他人的笔迹。切换展示后需重新开启。若助手不支持图片或看不清，保留手写内容，核对后再发起。

## 在不同应用里添加

应用版本、订阅和组织政策都会影响入口。校务系统 2.20.9 使用虚构账号验证了独立 OAuth 授权、新课申请、预约确认，以及课堂白板 AI 绘图默认开启和一键关闭。下面按各产品官方文档列出配置方式，未逐款完成真实账号联调。只合并需要的配置项，保留已有设置。

| 应用 | 连接方法 |
| --- | --- |
| [ChatGPT 网页版](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) | 在 Plugins 中查找添加自定义 MCP 的入口，填写服务器地址，选 OAuth 和 [DCR](https://developers.openai.com/plugins/build/auth)。某些工作区须由管理员先配置或发布。 |
| [Codex](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) | 在 MCP 服务器设置里添加 Streamable HTTP 地址，或将 [TOML 示例](examples/codex.toml) 合并到 `~/.codex/config.toml`。使用客户端的 OAuth 登录入口。Codex CLI 可在本机使用 `codex mcp login neo-ivy` 打开浏览器授权。 |
| [Claude](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) | 在 Connectors 添加自定义连接器，选 OAuth 和 **Automatic registration (DCR)**。组织账号可能需要所有者先添加。 |
| [Claude Code](https://code.claude.com/docs/en/mcp) | 可将 [HTTP 连接示例](examples/claude-code.json) 合并进可信项目的 `.mcp.json`。从客户端完成 OAuth 授权。 |
| [Gemini 网页](https://support.google.com/gemini/answer/17209137?hl=en) | 符合条件时在 Settings → Connected Apps 添加服务器。Google 当前限美国境内年满 18 岁的英语个人账号用户，并有历史记录设置要求。加拿大或学校账号可能无法使用此入口。 |
| [Gemini CLI](https://geminicli.com/docs/tools/mcp-server/) | 将 [JSON 示例](examples/gemini-cli.json) 中的连接合并到 `~/.gemini/settings.json`，使用 `httpUrl` 并按浏览器提示登录。普通 Gemini 网页和手机应用未必有此入口。 |
| Muse、Dot 或其他应用 | 只有当前版本支持自定义远程 MCP、OAuth DCR、PKCE S256 和学校允许的回调时才可尝试。Muse、Dot 尚未实测。找不到入口时，使用[校务系统](https://system.neoivyedu.com/)。 |

## 可选的 Skill

[neo-ivy](skills/neo-ivy/SKILL.md) 帮兼容的助手处理课表、提醒、语音歧义和变更确认。它不能替你登录或增加权限。若应用不支持本地 Skill，使用上面的统一提示即可。

1. 查看 [SKILL.md](skills/neo-ivy/SKILL.md) 和 [OpenAI 界面配置](skills/neo-ivy/agents/openai.yaml)。
2. 将整个 `skills/neo-ivy` 文件夹复制到所选客户端的技能目录下，保留文件夹名称和 `agents` 子目录。若已有同名文件夹，先核对内容。
3. 在客户端刷新技能或重新打开会话。试问“请只读检查我的学校连接，列出下一节课的日期和时间。”如果只加载了 Skill，仍需先在应用中连接学校的 MCP 服务。

| 客户端 | 个人技能目录 | 验证方式 |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `~/.agents/skills/neo-ivy/` | 在提示中明确提及 `$neo-ivy`。 |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/neo-ivy/` | 在本地会话中查看 `/neo-ivy`。 |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `~/.gemini/skills/neo-ivy/` | 检查已发现的技能。若已通过共享的 `.agents/skills` 目录识别，无需重复复制。 |

目录中的 `~` 表示当前用户的主目录。

## 连接失败时

- 如果没有自定义 MCP 选项，请确认当前产品和工作区是否开放相关功能，或直接使用[官网接入页](https://www.neoivyedu.com/mcp/)中的校务登录入口。
- 如果注册或回调被拒绝，请确认使用的是 DCR 和 PKCE S256，并核对下方兼容范围。请勿改用转发站、共享账号或手动粘贴令牌。
- 若工具列表为空或与登录账号不符，先检查学校授权，刷新客户端工具列表并重新自检。提交变更后遇到断线，先查看学校网页中的实际结果。

<details>
<summary>客户端回调兼容范围</summary>

这些地址由客户端生成。用户只需填写本页开头的 MCP 服务器地址。学校接收以下回调格式，允许某种回调格式不代表产品的所有版本都支持连接。

- ChatGPT 使用 `https://chatgpt.com/connector_platform_oauth_redirect` 或 `https://chatgpt.com/connector/oauth/{id}`。
- Claude 网页使用 `https://claude.ai/api/mcp/auth_callback`。
- Google 生产回调包括 `https://oauth-redirect.googleusercontent.com/r/{id}`、`https://oauth-redirect.googleusercontent.com/a/{id}` 和 `https://vertexaisearch.cloud.google.com/oauth-redirect`。
- Antigravity 使用 `https://antigravity.google/oauth-callback`。
- 本地客户端可用 HTTP 回环地址，主机限 `localhost`、`127.0.0.1` 或 `[::1]`，须有 1024 至 65535 的显式端口。路径只可用英文字母、数字、斜杠、下划线、连字符、点和波浪号。

上面的 `{id}` 由英文字母、数字、下划线或连字符组成。注册时使用规范化地址，不附加查询参数、片段、用户信息或百分号转义。

</details>
