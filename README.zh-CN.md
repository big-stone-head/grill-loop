# grill-loop

[English](README.md) | **简体中文** | [日本語](README.ja.md)

面向 AI 编程与推理 Agent 的**阶段门禁型 OODA 循环（Stage-Gated OODA Loop）技能**。专门处理**非线性、多阶段任务**——也就是那种「第一步刚做完，拿到的结果可能直接推翻原目标或砍掉后面两步」的工作。

常见规划模式都默认「目标一开始就是对的」：
- **`/grill-me`**：开干前一次性盘透需求，随后按定死的方向推进。
- **Plan Mode**：一次性锁死全部分阶段，然后一路执行到底。
- **`/grill-loop`**：**每次只锁当前一个阶段** → 只执行这一步 → 交付后**强制硬刹车** → 用刚产出的证据**反过来挑战原目标和后续阶段**，必要时直接切换方向。

---

## 快速安装

### 方式一：全平台 CLI 一行安装（推荐）

支持 Claude Code、Codex、Cursor、Gemini CLI、Antigravity、OpenCode、Cline、Roo Code 等主流 Agent 工具：

```bash
npx skills add big-stone-head/grill-loop
```

### 方式二：Claude Code 原生插件市场

在 Claude Code 内依次运行：

```text
/plugin marketplace add big-stone-head/grill-loop
/plugin install grill-loop@big-stone-head
```

### 方式三：Gemini CLI 扩展（自带 `/grill-loop` 命令）

```bash
gemini extensions install https://github.com/big-stone-head/grill-loop
```

### 方式四：零安装手动试用（含网页版对话）

将 [skills/grill-loop/SKILL.md](skills/grill-loop/SKILL.md) 复制到对应 Agent 的 `skills/grill-loop/` 目录；或者直接把正文粘贴到 Claude Projects、Custom GPTs 或任意对话的第一条消息中即可启用。

---

## 核心机制

```text
  [1. 静默观察]          先读代码、文档、搜索或 MCP 事实源，再发问
        │
        ▼
  [2. 入口框架审计]      直接挑出初始目标或阶段拆分里最脆弱的隐含假设
        │
        ▼
  [3. 盘清当前阶段]      每次只问 1 个问题（附推荐项），只对齐当前阶段
        │
        ▼
  [4. 门禁 1：范围锁定]  明确本阶段交付物，显式排除后续阶段，未经确认不动手
        │
        ▼
  [5. 仅执行本阶段]      严格只做锁定范围内的事，绝不顺手推进下一阶段
        │
        ▼
  [6. 门禁 2：硬刹车 + 边界挑战]
      交付即停 → 用刚产出的新证据提出至少 1 个可证伪的挑战，反推目标与后续阶段
        │
        ├── 前提被推翻？ ──▶ [转向 + 状态切割 State Cut] ──▶ 回到步骤 1
        ├── 仍有下阶段？ ──▶ 进入下一阶段（步骤 1）
        └── 全部收敛？   ──▶ [7. 退出锁定：输出最终规格与转向摘要]
```

### 为什么需要两道硬门禁

1. **门禁 1（执行前范围锁定）**：堵住 Agent 「聊着聊着把后面三步一块干了」的惯性。
2. **门禁 2（执行后强制硬刹车）**：当前阶段一交付立刻停手，而且**禁止**用「还要继续原计划吗？」敷衍收尾。Agent 必须基于最新产出，给出具体、可证伪的质疑（失效的前提、更锋利的目标，或该删改的后续阶段）。
3. **转向时的状态切割（State Cut）**：一旦确认调整方向，立刻输出 3–5 行切割清单（`Invalidated` 已作废 / `New Goal & Stages` 新目标与阶段 / `Kept` 保留成果），彻底清掉旧假设，避免上下文里残留的旧结论继续误导后续执行。

---

## 适用边界：什么时候用，什么时候别用

| 场景类型 | 是否适用 `/grill-loop` | 替代做法 |
| :--- | :--- | :--- |
| 技术选型、先做验证再开发、陌生老代码重构（调研结论常改变方案） | **适用** | — |
| 策略推演、产品方案、竞品/数据调研（第一阶段数据可能直接推翻原假设） | **适用** | — |
| 目标已经很稳，只需要动手前把细节对齐一遍 | 不适用 | 用 `/grill-me` 或 Plan Mode |
| 根因明确的单步改动（已知 Bug 修复、改名、常规接口开发） | 不适用 | 直接让 Agent 执行 |

---

## 立刻上手

在 Claude Code、Gemini CLI、Antigravity 中输入 `/grill-loop`，在 Codex 中输入 `$grill-loop`。可直接复制下面任意一句开场：

```text
/grill-loop 我们想把 Node 接口从 Express 迁到 Fastify 来降延迟。先帮我验证瓶颈到底是不是框架本身，验证完之前不要改任何业务路由。
```

```text
/grill-loop 我打算改版定价页来提升自助转化率。先审计我们目前的漏斗假设，再决定真正该做什么。
```

```text
$grill-loop 我们计划把现有单体拆成认证、计费、通知三个微服务。动手设计拆分方案前，先挑战一下这个边界划分。
```

### 第一次运行时的正常现象

- **先查资料再提问**：Agent 会先静默翻看你的仓库或工具数据，不会拿自己能查到的事反复问你。
- **开场直接挑战前提**：第一轮通常不会顺着你的话复述计划，而是直接点出你目标里最容易崩的那条假设。
- **做完第一阶段就停手**：如果 Agent 交完阶段 1 的产物就停下来质疑你的原目标，没有自动往阶段 2 跑——说明门禁 2 正在按设计工作。

---

## 微型案例节选

假设你的原始诉求是：*「把 Node API 从 Express 迁到 Fastify（阶段 1 压测 → 阶段 2 重写路由 → 阶段 3 上线）。」*

1. **阶段 1 锁定并执行**：Agent 对前 5 个核心接口跑完基准压测，立刻硬刹车。
2. **门禁 2 边界挑战**：实测显示接口 p95 为 **420 ms**，其中 Express 路由耗时仅 **1.8 ms**，而鉴权中间件里一条缺索引的 `JOIN` 占了 **380 ms**。换框架几乎无法改善 p95。
3. **转向 + 状态切割（State Cut）**：
   - **已作废（Invalidated）**：框架性能是瓶颈的假设；阶段 2–3（Fastify 重写与迁移）。
   - **新目标与阶段（New Goal & Stages）**：将 p95 延迟压到 80 ms 以内 → 新阶段 1：补齐鉴权查询索引并在同等压力下复测。
   - **保留（Kept）**：阶段 1 建立的压测基准脚本与基线数据。

完整多轮交互记录见 [examples/walkthrough.md](examples/walkthrough.md)。

---

## 仓库结构

```text
grill-loop/
├── skills/grill-loop/SKILL.md      # 核心技能本体（Agent Skills 开放标准，零依赖）
├── .claude-plugin/
│   ├── plugin.json                 # Claude Code 插件清单
│   └── marketplace.json            # Claude Code 市场索引
├── gemini-extension.json           # Gemini CLI 扩展清单
├── commands/grill-loop.toml        # Gemini CLI /grill-loop 命令定义
└── examples/walkthrough.md         # 含硬刹车与 State Cut 的完整对话示例
```

## 开源协议

[MIT](LICENSE)
