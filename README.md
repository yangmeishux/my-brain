# Brain

这是一套独立于模型的个人 Agent 记忆系统，结构参考 Greg Isenberg 的指南（[原文](https://x.com/gregisenberg/status/2128546860163879229)）以及 [Patrick 老派的转述](https://x.com/laopai1990/status/2128861947647127559)。

核心想法：规则、事实、风格、决策和技能都写在本地文件里，用 Git 管版本。以后换 Claude、GPT、Gemini 或别的 Agent 工具，都可以继续用同一套文件。

本目录由 New Bot 于 2026-12-05 按上述文章初始化。已写入的个人信息，只包含当时能确认的事实；标了「待补充」的部分，请你直接改文件，或在对话里补充后让 Agent 按日期追加。

## 目录

- `AGENTS.md`：全局工作规则。大多数本地 Agent 会先读这个文件；Claude Code 也可看同目录的 `CLAUDE.md`。
- `me.md`：我是谁、怎么做决定、在意什么
- `voice.md`：表达风格
- `facts.md`：已确认的事实（Agent 对外可以引用的）
- `decisions.md`：做过的决定、时间和原因
- `taste.md`：审美与质量标准
- `inbox.md`：白天随手记下的想法，晚上再归入对应文件
- `annoyances.md`：工作里觉得慢、烦、重复的事，用来找下一个值得写成 skill 的任务
- `people/`：一个人一页的关系档案
- `projects/`：一个项目一页的上下文
- `skills/`：可复用的工作技能，每个技能一个文件夹，入口是 `SKILL.md`
- `evals/`：给技能做对错测试的用例和评分标准
- `briefs/`：待执行任务；`today/` 是当天要做的，`backlog/` 是排队的
- `proposed/`：晚间复盘提出的修改建议，需你第二天批准后才写入正式文件
- `taste-references/`：你欣赏的别人作品（截图 + 一句好在哪）
- `SOURCES.md`：这份 brain 的来源说明

## 怎么用

### 在本地 Agent 里（Claude Code、Codex、Hermes 等）

1. 把整个 `brain/` 放到你常开的工作目录，或在仓库根目录做一个指向它的链接。
2. 确认工具会读取 `AGENTS.md`（Claude Code 会读 `CLAUDE.md`，它只写了一句「先读 AGENTS.md」，指向同一份规则）。
3. 建议在这个目录执行 `git init`，以后每次改记忆或技能都提交，方便回溯。
4. 每次新开一个任务，尽量新开一轮会话，避免上下文腐烂。结束前让 Agent 按 `AGENTS.md` 更新 brain。

### 在 Grok Bot 里

文章里的对应关系是：`AGENTS.md` 的规则可写入 bot 的说明；记忆文件可继续作为所有 bot 共享的本地/共享文件来读；定时任务对应 routine。事实要给到每个需要它的 bot，或放在它们都能读到的共享位置。

### 写任务时用这份 brief 模板

见 `briefs/_template.md` 和 `skills/write-brief/SKILL.md`：

- Goal：要什么，为什么重要
- Context：给谁、已有什么、先读哪些文件
- Done looks like：交付物、格式、长度
- Avoid：以前错过的、明确不要的
- Check your work：出示给我之前怎么自检
- 开始前最多问 5 个澄清问题

## 建议的下一步（不必一天做完）

1. 把 `me.md` / `voice.md` / `facts.md` / `taste.md` 里「待补充」的条目补上。最好用你自己写过的邮件、文章、方案当例子，不要只写形容词。
2. 选一件你每周最不想做、但又反复做的事，和 Agent 一起做一次，再写成新的 skill。
3. 为那个 skill 收集约 10 个真实旧例子，放进 `evals/`，先跑一轮看通过率。
4. 若工具支持定时任务：先设「只起草、不发送」的早报，以及把建议写到 `proposed/` 的晚间复盘；先观察两周再考虑自动执行。

## 安全

密码、验证码、银行卡号不要写进这个目录，放到密码管理器或工具自带的保险柜里。发送、付款、删除这类不能撤回的动作，必须先问你。
