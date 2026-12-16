# 安装与桌面交接手册

本手册供本地 Agent 在首次安装、环境缺项、配置桌面原会话互通或排查连接故障时按需执行，只补齐用户本次需要的那一端。

## 1. 复用或获取技能源码

先检查本机是否已经有可用的个人或项目安装（例如 `~/.codex/skills/miradesk` 或 `~/.agents/skills/miradesk`），有现成的就直接复用。全新安装时，从 [GitHub Release](https://github.com/YcWang6992/MiraDesk/releases/latest) 下载本地安装包解压，或克隆仓库到 `~/.agents/skills/`：

```sh
git clone https://github.com/YcWang6992/MiraDesk.git "$HOME/.agents/skills/miradesk"
```

若本机只有 AGY 环境，先将源码放到长期保留的本地目录，再执行第 3 节登记。若旧目录里已有同名副本，先按[技能同步指南](skill-sync.md)比对后再更新。升级技能不会影响已配好的网页连接。

## 2. 检查并安装官方 CLI

本地协作只在本机调用已登录的官方 `codex` 和 `agy` CLI 正常收发任务，不经过第三方反代或中转。只检查本次需要调用的那一端，确认 Python 3.9+（`python --version`）和对应 CLI（`codex --version` 或 `agy --help`）。

缺少所需 CLI 时按官方说明安装（[Codex CLI](https://developers.openai.com/codex/cli/) / [Antigravity CLI](https://antigravity.google/cli)）并核对安装位置；Windows 默认安装的 AGY 即使未加入 `PATH`，`peer.py` 也会自动查找 `%LOCALAPPDATA%/agy/bin/agy.exe`。账号登录由用户本人完成。

## 3. 让 AGY 共用同一份源码

进入刚刚安装好的 `miradesk` 目录，运行下面命令把当前实体目录登记给 AGY（可重复运行，保留原有筛选并将同一来源的 `~` 路径规范为绝对路径）：

```sh
python scripts/share_skill.py agy .
```

更多个人技能双向共享、合并旧副本与 `.agents/skills/` 用法见[技能同步指南](skill-sync.md)。

## 4. 用真实项目文件验证本地通道

切到目标项目根目录运行 `peer.py` 做一次真实读文件检查，确认返回内容与原文一致：

```powershell
python "$HOME/.agents/skills/miradesk/scripts/peer.py" agy --new --workspace . --file README.md --message "请读这个项目的 README.md，发回第一行标题。"
```

若沿用的是 `~/.codex/skills/miradesk`，替换脚本路径即可；验证本地 Codex 时把 `agy` 换成 `codex`，保持 `--workspace` 指向项目根目录。

## 5. 桌面原会话交接、参数边界与排障

`peer.py` 默认使用 `--surface auto`，在线时优先把消息直接送进两个桌面端已开着的原会话实时执行，避免后台暗箱运行：

- **先查再绑与找回历史**：用 `python scripts/peer.py list <all|agy|codex> [--workspace .] [--query 标题]` 只读列出已有会话 UUID、所属项目与锁/运行状态；重名时先列出项目与更新时间向用户确认，再按 UUID 交接。找回历史优先用 `peer.py list`，其次 `agy conversations list` 或 `codex resume`。
- **Codex Desktop → AGY Desktop（`peer.py agy --session <UUID>`）**：通过运行中 AGY Desktop 本地 `language_server`（`~/.gemini/antigravity/daemon/hub_*.json` 里的活跃进程与 CSRF 令牌）先检查会话是否处于 `RUN_STATE_IDLE`（正忙时直接报错，避免打断当前轮次），再投递消息并沿用该桌面会话已选的模型与权限；`--new` 会匹配 `~/.gemini/config/projects/*.json` 并继承运行中 AGY Desktop 宿主当前默认模型在桌面建出可见对话。需要无头执行或传 `--agent`/`--model`/`--effort` 覆盖时改用 `--surface cli`。
- **AGY Desktop → Codex Desktop（`peer.py codex --session <UUID 或 codex://threads/<UUID>>`）**：桌面端已打开或加载的线程由内置 `app-server` 持有写锁（`~/.codex/thread-writer-locks/<UUID>.lock`），此时不能走会撞锁的 `exec resume`，脚本会自动改走 `codex queue --thread <UUID> --message ...` 写入共享队列，并在本地 `rollout` 日志按请求标记与 `turn_id` 精确提取本轮回复；若 `vscode` 桌面线程尚未加载且桌面端在线，脚本会先用官方深链 `codex://threads/<UUID>` 拉起后再入队。
- **技能、角色与模型继承**：平时让接收端自行选技能，仅用户点名或计划明确依赖时传 `--skill 名称`（不带 `/` 或 `$`）；AGY 专用角色在 `--surface cli` 下传 `--agent 名称`（Desktop 模式直接写进消息并排查项目内 `.agents/agents/`），Codex 端在消息写清分工即可。所有本地入口默认纯继承宿主配置与原会话模型，仅在用户显式指定时用 CLI `--model` / `--effort` 覆盖。
- **管道输入、文件传递、落盘回执与权限边界**：
  - `codex queue` 仅支持 `--message` 且受 Windows 32,767 UTF-16 字符命令行上限约束：PowerShell 传多行提示词优先通过 UTF-8 `stdin` 管道喂给 `peer.py`（省略 `--message`），大文件统一用 `--file` 传项目内相对路径（可重复），`--attach-text` 仅用于获准短文本。
  - `peer.py` 派发时自动附带低开销增量通信契约；需将对端回复原样写入文件供后续脚本或复审读取时，传 `--reply-file <路径>`（保持标准输出 JSON 不变）。
  - 给对方路径不代表对方拥有插件、账号或执行权限；AGY 无界面 CLI 遇需弹窗审批的命令会直接停下拒绝，不建议全局放权，可改走 AGY Desktop 原会话或由有权限的一端执行并回传结果。
- **等待控制、防撞锁与单向异步交棒**：
  - Codex 桌面排队用 `--start-timeout` 检查起步（默认 30 秒），桌面轮次用 `--timeout` 等待完成（默认 0 无限等待）。遇到归档线程、锁文件不可读、`active_lock` 或超时，带回具体 ID 和状态先查原窗口或最新 `rollout-*.jsonl` 确认是否仍在运行，严禁盲目重发。
  - 若需要新开一条首轮就在 Codex Desktop 侧栏可见的带项目会话，先在桌面点新建（或打开 `codex://threads/new?path=<绝对路径>`）再把 UUID / 链接传给 `--session`；仅需静默后台批处理时才用 `--new` 或 `--surface cli`。
  - **单向异步交棒**：发起端已完成本轮立意、规划或审计并将清晰执行清单发进接收端原桌面对话后，若用户希望节省发起端额度或正在接收端窗口跟进，确认对方入队起步即可向用户交代本端结论并结束本轮，由接收端完成实施与验收后直接向用户汇报。

## 6. 按需配置或使用网页端

日常网页端协作细则（浏览器选择、第 2 拍网页身份隔离、MCP 实读与线程接力）见[网页端协作运行细则](web-collab.md)；首次搭建只读桥或修复连接见[网页只读桥配置指南](web-setup.md)。
