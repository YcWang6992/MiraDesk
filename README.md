# MiraDesk

An agent skill connecting ChatGPT and Gemini Web with local Codex and Antigravity: read-only workspace access via MCP, shared skills, and planning, review and execution across existing conversations.

**把 ChatGPT、Gemini 网页版，与本地 Codex、Antigravity（AGY）桌面端和 CLI 连成一支配合默契的团队。**

告别在网页和本地窗口间来回复制代码、手动传文件，也告别单一模型的老毛病——网页端直接读你电脑里的真实项目，两个桌面端在你已经建好、正开着的原对话里双向实时互通，GPT 与 Gemini 围绕同一目标分工互补、互相把关。

---

## 为什么好用

### 1. 网页端直接看本地项目，告别复制粘贴
只需说一句把某个目录接到网页端，本地 Agent 就会帮你打通只读连接（支持自有域名或零成本 Cloudflare `workers.dev`）。接通后，**ChatGPT 网页版**和**Gemini 网页版**可以直接读取你电脑里的源码、文档、表格和最新修改——大局规划留在网页端，动手核查与落地交给本地，两边始终看的是同一版真实文件。

### 2. GPT × Gemini 跨家族互补：默认 T2 三拍 + 实证短板校准
两个模型各有强项，也各有系统性短板：
- **Gemini / AGY** 擅长理解真实意图、顶层立意、视觉排版与流畅表达，但容易过度乐观、脑补跳步或顺从迎合；
- **GPT / Codex** 擅长底层源码与数据深核、边界排错与重后端落地，但容易过度防御、保守僵化或陷入局部隧道视野。

MiraDesk 采用单一通用判准：**只要点名双方协作且仍存在方向、结构、内容或方案取舍，默认一律走 T2 三拍制衡**（仅目标与做法已完全唯一时降为 T1 快审），并默认**纯继承宿主模型配置**。动手前先按**两大家族的优势主责与短板避坑**拆活（跨家族两端协作时，在场的本地端或网页端即完整承担所属家族的全部优势主责——例如 `AGY ↔ Codex` 时，AGY 完整承担 Gemini 侧的顶层立意、叙事成稿与视觉排版，Codex 完整承担 GPT 侧的架构深审、数据核查与重后端落地）：
1. **第 1 拍（Gemini / AGY，轻探查立意）**：只扫少量高层入口快速给出主线方向、定性骨架或初稿，不浪费额度深挖全量细节，将待查项留给第 2 拍；
2. **第 2 拍（GPT / Codex，带主线目标核查 + 独立整体见解）**：带着主线目标一次核清底层源码与原始数据，同时跳出第 1 拍框子主动给出整体构想与更优方案（适配 **GPT-6.3 Astra** 等高推理模型，不止于小修小补，必要时还可产出概念示意图供对比）；
3. **第 3 拍（逐条定案 + 按专长分工落地）**：Gemini 侧逐条取舍定案后分工实施——前端界面、视觉与图表渲染由 AGY 主导，重后台计算、大规模数据处理与纯后端运维由 Codex 主导。同家族跨端协作则由网页端牵头规划、本地接力落地。

### 3. 两个桌面端实时互通，全过程可视化
以前跨 Agent 协作常常是“在看不见的后台 CLI 里跑完扔回一段字”。现在无论从 **AGY Desktop** 联系 **Codex Desktop**，还是从 **Codex Desktop** 联系 **AGY Desktop**，都可以直接把任务发进你**已经建好、正开着的桌面原对话**里：
- **AGY → Codex Desktop**：自动避开桌面写锁冲突，通过官方 `codex queue` 投递到由 Codex Desktop 持有的原线程队列里实时流式执行，并按唯一请求标识精确拿回该轮回复；
- **Codex → AGY Desktop**：直连运行中的 AGY Desktop 本地服务，先确认目标对话处于空闲再续聊（不打断正在运行的轮次），实时渲染全过程，也支持在对应项目下新建桌面可见对话；
- 无桌面端运行或需要显式走无头后台批处理（`--surface cli`）时，走官方 CLI。

### 4. 高效增量通信与渐进式结构，大幅提升跨平台 Token 效率
多轮跨端协作最耗时间与 Token 的，往往不是推理本身，而是让模型在聊天框里逐行搬运大表、反复复读背景，或在每次调用时加载冗长的低频规则。MiraDesk 从结构与协议源头双管齐下：
- **薄壳主控 + 按需加载**：`SKILL.md` 精简为高信号核心协议，将网页运行时细则（`references/web-collab.md`）、双桌面排障与建桥指南按场景拆入 `references/` 按需读取；
- **传引用，不搬运全文**：大块数据、明细表、完整代码与改动直接留在工作区既有文件或 `git diff`（批量明细由脚本落盘），跨端只传路径、摘要与关键坐标；
- **传增量，内外有别**：跨端只聚焦结论、改变决策的新信息、待拍板项与当前步生效边界，面向用户仍整理成完整清晰的交付；`peer.py` 派发时自动附带源头通信契约，并支持 `--reply-file` 原样落盘长回复。

### 5. 四个名字一喊就通，本地技能还能共享
无论从哪一端发起，用四个明确名字就能直接点名：

| 你在对话里喊的名字 | 默认去向 | 适用场景 |
| :--- | :--- | :--- |
| **Gemini** | Gemini 网页版 | 长文立意、方向规划、直读本地目录做整体把关 |
| **GPT / ChatGPT** | ChatGPT 网页版 | 网页端架构讨论、严谨复核、直读本地项目改动 |
| **AGY / Antigravity** | 本地 AGY（优先桌面原会话，否则 CLI） | 顶层立意、叙事成稿与润色、前端界面与视觉图表排版渲染 |
| **Codex** | 本地 Codex（优先桌面原会话，否则 CLI） | 架构与底层代码深核、精确数据验收、重计算与纯后端运维 |

此外，内置的 `peer.py list` 可以按项目和标题直接查出两个桌面端已建好的会话 UUID；内置的 `share_skill.py` 能让 Codex 和 AGY **共用同一份个人/项目技能目录**，只维护一套源码，不再到处复制粘贴。

---

## 日常怎么用

装好后不需要背复杂命令，直接像跟同事说话一样交代目标和伙伴就行：

- **让网页端直接读你本机目录**
  > 把 D:/项目/示例 接到 Gemini 网页版，让它先读一遍里面的 README 和核心脚本。

- **跨模型分工把文章或项目改好**
  > 和 AGY 一起把当前项目的 README 改顺：先让它立意并重写初稿，你核对所有命令和事实后交回它定稿。

- **两个桌面端在已建好的对话里实时联动**
  > 用 `peer.py list` 找到当前项目里标题叫「首页改版」的 Codex 桌面对话，把这轮结论直接发过去接着跑。

  也可以直接把 Codex Desktop 的线程链接（`codex://threads/<UUID>`）或 AGY 对话 UUID 贴进消息里。如果要在 Codex Desktop 侧栏新开一个带项目归属的可见对话，先在 Codex 桌面点一下新建再把链接 UUID 交给 `--session` 即可（AGY Desktop 侧则可直接新建项目桌面对话）。

---

## 快速开始

需要 Python 3.9+，以及你准备使用的官方客户端（Codex / Antigravity）已登录。

1. **获取技能源码**（克隆到个人技能目录，已有 `~/.codex/skills/miradesk` 可直接复用）：
   ```sh
   git clone https://github.com/YcWang6992/MiraDesk.git "$HOME/.agents/skills/miradesk"
   ```
2. **让 AGY 共用同一份源码**：
   ```sh
   cd "$HOME/.agents/skills/miradesk"
   python scripts/share_skill.py agy .
   ```
3. **看看当前有哪些可直接联动的桌面会话**（想按某个项目筛选时加上 `--workspace <项目目录>`）：
   ```sh
   python scripts/peer.py list all
   ```

之后直接在 Codex 或 AGY 里喊伙伴名字就能开干；需要接入 ChatGPT / Gemini 网页版时，直接告诉本地 Agent 即可按内置手册引导完成。

---

## 文档与脚本导航

- [完整协作规则（SKILL.md）](SKILL.md) — 默认 T2 三拍状态机、双向防偏见制衡与低开销增量通信
- [网页端协作运行细则](references/web-collab.md) — 浏览器分工、第 2 拍网页身份隔离、MCP 实读与线程接力
- [安装与桌面交接手册](references/install.md) — 本地 CLI 检查、双桌面原会话互通、参数边界与排障
- [网页端只读连接配置](references/web-setup.md) · [零域名 `workers.dev` 全流程](references/workers-dev.md) — 让 ChatGPT / Gemini 网页版安全直读本地目录
- [个人与项目技能共享指南](references/skill-sync.md) — Codex 与 AGY 单源共用及网页技能打包
- [本地桌面与 CLI 交接脚本](scripts/peer.py) · [技能共享脚本](scripts/share_skill.py)
