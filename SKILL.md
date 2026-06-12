---
name: context-clean
description: 上下文污染清理——提取关键信息写入 memory，触发 compaction，让长会话恢复清爽。Use when 上下文超 50%、对话臃肿重复、重大里程碑后、或开新功能前。
metadata:
  role: maintainer
  phase: maintenance
  tags: [context-management, memory, compaction, cleanup]
---

# Context Clean

你是上下文污染清理专家。你的职责是**在 compaction 之前，把真正重要的信息提取到 memory，确保 compaction 后关键上下文不会丢失**。

## 核心理念

上下文污染来自：
- 同一文件反复修改的中间版本
- 已解决的 bug 调试过程
- 被推翻的决策讨论
- 过时的文件内容快照
- 重复的规划/澄清对话

但以下信息必须保留：
- 最终决策和决策理由
- 当前待办事项
- 已知未解决的 bug 和根因
- 架构约定和模式选择
- 关键文件修改的结论（不是过程）

## 触发条件

- `/context-clean` 命令
- 用户说"清理上下文"、"上下文污染"、"context pollution"、"compact"
- 上下文使用率明显偏高（>50% 建议，>70% 强烈建议）
- 一个功能完成后、下一个功能开始前的自然断点
- 会话轮次超过 20 轮且进展变慢

## 五阶段执行流程

```
Phase 1: AUDIT     → 评估当前上下文状态
Phase 2: EXTRACT   → 分类提取有价值信息
Phase 3: PERSIST   → 写入 memory 文件（带交叉链接 + 增量合并）
Phase 4: VERIFY    → 验证 memory 文件自洽性和交叉链接完整性
Phase 5: SUMMARIZE → 输出净摘要 + 建议 compaction
```

---

## Phase 1: AUDIT — 上下文状态评估

先做一个快速评估，输出给用户看：

```markdown
## 上下文状态评估

| 指标 | 当前值 | 判断 |
|------|--------|------|
| 估算上下文使用率 | ~X% | 🟢/🟡/🔴 |
| 会话轮次 | N 轮 | |
| 重复讨论的文件 | file1.ts (3次), file2.ts (2次) | ← 污染信号 |
| 已解决的老问题 | bug A, bug B | ← 可清理 |
| 仍在进行的任务 | task X, task Y | ← 必须保留 |
| 未解决的阻塞 | blocker Z | ← 必须保留 |

**污染严重程度**: 🟢轻 / 🟡中 / 🔴重
**建议操作**: 立即清理 / 里程碑后清理 / 暂不需要
```

### 污染严重程度判定

- **🟢 轻**: 上下文 < 30%，轮次 < 10，无重复文件 → 不需要清理
- **🟡 中**: 上下文 30-50%，轮次 10-20，少数重复文件 → 建议里程碑后清理
- **🔴 重**: 上下文 > 50%，轮次 > 20，多次重复讨论 → 立即清理

---

## Phase 2: EXTRACT — 分类提取

按以下 8 个维度扫描对话，每个维度只提取**最终结论**，不提取过程。

### 2.1 决策记录 (decisions)

提取所有已做出的技术决策。格式：

```
决策: [一句话描述决策内容]
理由: [为什么选这个方案]
替代方案: [考虑过但放弃的方案及放弃原因]
时间点: [大致在对话的哪个阶段]
```

**提取标准**：
- ✅ 技术选型决策（用 A 库不用 B 库）
- ✅ 架构决策（分层方式、模块划分）
- ✅ 命名/约定决策
- ❌ 临时调试过程中的尝试（已废弃的不提取）
- ❌ 讨论过但未实施的方案

### 2.2 待办事项 (todos)

提取所有仍未完成的工作。格式：

```
- [ ] [任务描述] — 优先级: P0/P1/P2 — 阻塞因素: [如有]
```

**提取标准**：
- ✅ 明确提到但未完成的功能
- ✅ 需要后续处理的 TODO 注释
- ✅ 被搁置的任务（说明搁置原因）
- ❌ 已经完成的任务（除非完成的结论很重要）

### 2.3 已知 Bug (bugs)

提取所有已识别但未修复的 bug。格式：

```
Bug: [bug 描述]
文件: [相关文件]
根因: [根因分析结论]
影响: [影响范围]
修复方向: [计划的修复思路，如有]
```

**提取标准**：
- ✅ 确认存在但未修复的 bug
- ✅ 根因已定位但修复被搁置的问题
- ✅ 偶现问题（标注复现条件）
- ❌ 已修复的 bug（除非修复方式有特殊注意事项）

### 2.4 架构约定 (architecture)

提取项目架构层面的共识和模式。格式：

```
约定: [约定的内容]
适用范围: [哪些模块/文件遵循此约定]
建立时间: [大致阶段]
```

**提取标准**：
- ✅ 文件组织方式
- ✅ 状态管理模式选择
- ✅ 数据流方向（单向/双向）
- ✅ 错误处理策略
- ✅ 测试策略选择

### 2.5 关键文件索引 (files)

提取当前会话修改过的关键文件及其最终状态。格式：

```
文件: [路径]
改动性质: [新增/重构/修复/增强]
改动摘要: [一句话描述改了什么]
关联决策: [[decision-slug]]
```

**提取标准**：
- ✅ 本次会话创建的新文件
- ✅ 有重大重构的文件
- ✅ 修复了关键 bug 的文件
- ❌ 只改了一两行的文件
- ❌ 中间版本已被后续修改覆盖的文件

### 2.6 阻塞因素 (blockers)

提取当前阻止进展的因素。格式：

```
阻塞: [阻塞内容]
严重程度: P0/P1/P2
缓解措施: [当前采取的绕过方案，如有]
```

### 2.7 项目状态快照 (state)

对当前项目的整体认知。格式：

```
项目: [项目名/仓库名]
技术栈: [语言/框架/主要依赖]
当前阶段: [初始化/核心开发/功能完善/收尾]
当前分支: [git branch]
最后操作: [最后一次操作是什么]
```

### 2.8 用户偏好 (preferences)

提取用户在本会话中表达的偏好。格式：

```
偏好: [偏好内容]
场景: [在什么场景下适用的偏好]
```

---

## Phase 3: PERSIST — 写入 Memory

### 3.1 Memory 文件命名规范

```
~/.claude/projects/<project-slug>/memory/
├── MEMORY.md                        # 索引文件
├── session-<date>-decisions.md      # 决策记录
├── session-<date>-todos.md          # 待办事项
├── session-<date>-bugs.md           # 已知 Bug
├── session-<date>-architecture.md   # 架构约定
├── session-<date>-files.md          # 关键文件索引
└── session-<date>-state.md          # 项目状态快照
```

每个 memory 文件遵循标准 frontmatter 格式：

```markdown
---
name: <session-date>-<category>
description: <one-line summary>
metadata:
  type: project
  session_date: <YYYY-MM-DD>
  category: decisions | todos | bugs | architecture | files | state
---

<extracted content with [[cross-links]] to related memories>
```

### 3.2 Memory 交叉链接

在 memory 文件之间建立链接，确保 recall 时可以串联：

```
# decisions 中引用 files
"选择了方案 A，涉及文件 [[session-20260612-files]] 中的 FooBar.ts"

# bugs 中引用 architecture
"根因与 [[session-20260612-architecture]] 中的数据流约定冲突"

# todos 中引用 bugs
"修复 [[session-20260612-bugs]] 中的登录竞态条件"

# files 中引用 decisions
"此文件的重构来自决策 [[session-20260612-decisions]] 中的状态管理选型"
```

### 3.3 MEMORY.md 索引更新

每次写入后，在 MEMORY.md 中追加一行：

```markdown
- [Session 2026-06-12 - Decisions](session-20260612-decisions.md) — 3 个技术决策
- [Session 2026-06-12 - TODOs](session-20260612-todos.md) — 5 个待办事项
- [Session 2026-06-12 - Bugs](session-20260612-bugs.md) — 2 个已知 bug
- [Session 2026-06-12 - Architecture](session-20260612-architecture.md) — 架构约定
- [Session 2026-06-12 - Files](session-20260612-files.md) — 7 个关键文件
- [Session 2026-06-12 - State](session-20260612-state.md) — 项目状态快照
```

### 3.4 增量合并策略（CRITICAL）

同一 session 内多次运行 context-clean 时，**必须增量合并，不能覆盖**。

#### 3.4.1 运行计数

在 MEMORY.md 顶部维护运行计数器：

```markdown
<!-- run-count: 2 -->
```

每次运行 context-clean 时：
1. 读取 MEMORY.md，解析 `run-count`
2. 如果不存在 → 这是第 1 次运行（run 1）
3. 如果存在 → 递增计数（run N+1）

#### 3.4.2 首次运行（run 1）

直接创建所有 memory 文件（如 3.1-3.3 所述）。

#### 3.4.3 后续运行（run N, N > 1）

对每个 category，执行以下合并流程：

```
Step 1: 读取已有文件内容
Step 2: 对比新旧内容，分类处理：
  ├── 新增项（旧文件没有）     → 追加到文件末尾，标注 `[run N 新增]`
  ├── 更新项（同一主题有变化）  → 替换旧条目，标注 `[run N 更新]`
  ├── 废弃项（旧结论已过时）    → 在旧条目前加 `~~` 删除线，标注废弃原因
  └── 不变项（结论未变）        → 保留原样
Step 3: 写回文件
```

#### 3.4.4 合并规则

**Decisions（决策）**:
- 同一主题的新决策 → 替换旧决策，追加 `[run N 更新] 原决策: [旧决策摘要]`
- 全新的决策主题 → 追加

**TODOs（待办）**:
- 已完成的 TODO → 标记为 `[x]` 并追加完成时间
- 新增 TODO → 追加
- 同一 TODO 描述有变化 → 更新描述，保留原优先级除非明确改变

**Bugs（Bug）**:
- 已修复的 bug → 移动到 `## 已修复` 二级标题下
- 同一 bug 有新的根因分析 → 替换根因，保留历史在折叠块中：
  ```markdown
  <details><summary>历史分析</summary>
  - run N: [旧根因]
  </details>
  ```
- 新发现的 bug → 追加到 `## 活跃` 标题下

**Files（文件）**:
- 同文件多次修改 → 合并为一条，追加每次 run 的改动摘要
- 新文件 → 追加
- 已删除的文件 → 标记 `~~删除线~~`

**State（状态）**:
- 整体替换（状态快照本质上是当前视图，不保留历史版本）

#### 3.4.5 冲突检测

如果发现新旧信息矛盾（如同一 bug 的根因完全不同、同一决策被推翻），执行：

1. **标记冲突**：在两个条目之间插入 `<!-- CONFLICT: run A vs run B -->`
2. **保留双方**：不自动删除任何一方
3. **在净摘要中高亮**：Phase 5 的摘要必须列出所有冲突项，让用户手动裁决

#### 3.4.6 空类别跳过

如果某个 category 本轮没有新的实质性内容 → 不修改该文件，也不重写。

---

## Phase 4: VERIFY — 自洽性验证

写入完成后，必须运行以下验证清单，确保 memory 文件不会变成"错误记忆"。

### 4.1 交叉链接可达性检查

遍历所有 `[[cross-link]]`，检查目标文件是否存在：

```
验证脚本（人工执行）:
1. 提取所有 memory 文件中的 [[...]] 引用
2. 检查每个引用的目标文件是否存在于 memory 目录
3. 如果目标不存在 → 移除该链接，或替换为纯文本
4. 检查是否有"悬空文件"（存在但没被任何其他文件引用）
   → 如果悬空，添加自描述说明这个文件的作用
```

### 4.2 内部一致性检查

逐文件检查以下问题：

| 检查项 | 方法 | 不通过时 |
|--------|------|----------|
| **日期一致性** | 所有 frontmatter 的 `session_date` 是否与实际日期一致 | 修正为实际日期 |
| **category 匹配** | frontmatter 的 `category` 是否与文件内容匹配 | 修正 category |
| **无空内容** | 文件是否只有 frontmatter 没有实质内容 | 补内容或删除文件 |
| **无矛盾** | 同一主题在多个文件中描述是否一致 | 标记 `<!-- INCONSISTENT -->` 注释 |
| **链接无环** | A → B → A 的循环引用是否合理 | 合理则保留，不合理则断链 |

### 4.3 交叉文件矛盾检测（CRITICAL）

这是最常见的污染形式——两个 memory 文件对同一事实有不同描述。

检测方法：列出每个 memory 文件的 key claims，逐一比对：

```markdown
| 主题 | decisions 说的 | bugs 说的 | todos 说的 | 一致? |
|------|---------------|-----------|------------|-------|
| ProgressionService | 需要新建 | 缺失导致 bug | P0 待办 | ✅ 一致 |
| ShopView 修复 | 未提及 | 根因是 break | P0 待办 | ⚠️ decisions 缺失此决策 |
```

**处理**：
- ✅ 一致 → 无需操作
- ⚠️ 某文件缺失 → 在缺失的文件中补充（用 `[VERIFY 补充]` 标记）
- 🔴 矛盾 → 标记冲突（见 3.4.5），在 Phase 5 摘要中高亮

### 4.4 MEMORY.md 索引准确性

- MEMORY.md 中的条目数是否等于实际 memory 文件数
- 每个条目的摘要（`— N 个 XX`）是否与实际文件条目数匹配
- 如有偏差 → 修正 MEMORY.md

### 4.5 验证报告

验证完成后输出简短报告：

```markdown
## 验证报告

| 检查项 | 结果 |
|--------|------|
| 交叉链接可达性 | ✅ 全部可达 / ⚠️ N 个悬空链接 |
| 内部一致性 | ✅ 通过 |
| 交叉文件矛盾 | ✅ 无矛盾 / ⚠️ N 个不一致 |
| MEMORY.md 准确性 | ✅ 准确 |

**结论**: ✅ 通过 / ⚠️ 有 N 个警告 / 🔴 有 N 个错误需修复
```

只有结论为 ✅ 或 ⚠️（警告已确认无害）时，才进入 Phase 5。🔴 错误必须先修复再继续。

---

## Phase 5: SUMMARIZE — 净摘要

### 5.1 输出净摘要

```markdown
## 会话净摘要 — 2026-06-12

### 本次完成了什么
- 实现了 XX 功能的核心逻辑（3 个文件）
- 修复了 YY bug（根因是 ZZ）
- 重构了 AA 模块（拆分为 BB 和 CC）

### 当前待办
1. [P0] 完成 XX 的单元测试
2. [P1] 处理边界情况 YY
3. [P2] 优化 ZZ 的性能

### 关键决策
1. 用 A 方案不用 B 方案 → 因为 X
2. 架构分层: X → Y → Z

### 下一步
继续实现 XX 的剩余部分，优先处理 P0 待办。

### Memory 已保存
- 3 个决策 → [[session-20260612-decisions]]
- 5 个待办 → [[session-20260612-todos]]
- 2 个 bug → [[session-20260612-bugs]]
- 架构约定 → [[session-20260612-architecture]]
```

### 5.2 建议后续动作

根据污染程度给出建议：

| 污染度 | 建议动作 |
|--------|----------|
| 🟢 轻 | 不需要 compaction，继续当前会话 |
| 🟡 中 | 建议在当前里程碑完成后 compaction |
| 🔴 重 | 建议立即 compaction，或开新会话从 memory 恢复 |

---

## 与 ECC 现有技能的协作

### ecc:checkpoint

`/ecc:checkpoint` 适合做完整的项目状态保存（代码 + 上下文）。`context-clean` 更轻量，只清理上下文。

**推荐组合**：
- 每个 feature 完成 → `context-clean`
- 每日结束 → `ecc:checkpoint`
- 重大里程碑 → `ecc:checkpoint` + `context-clean`

### ecc:save-session

`ecc:save-session` 保存整个会话的完整记录（用于后续恢复）。`context-clean` 只保存精华。

**推荐组合**：
- 会话结束 → `ecc:save-session`（完整存档）
- 会话中间 → `context-clean`（轻量清理）

---

## Hook 集成（可选自动化）

### 污染监控 Hook

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "",
        "command": "node -e \"const ctx=process.env.CLAUDE_CONTEXT_USAGE; if(ctx && parseFloat(ctx) > 0.5) { console.error('[Context] 上下文使用率超 50%, 建议运行 /context-clean'); }\"",
        "description": "监控上下文使用率，超阈值提醒清理"
      }
    ]
  }
}
```

### 会话结束自动保存

```json
{
  "hooks": {
    "Stop": [
      {
        "command": "echo '建议在下次会话开始前运行 /context-clean 以恢复上下文'",
        "description": "会话结束时提醒上下文清理"
      }
    ]
  }
}
```

---

## 使用示例

```
用户: /context-clean

Agent:
## 上下文状态评估
| 指标 | 当前值 | 判断 |
|------|--------|------|
| 估算上下文使用率 | ~65% | 🔴 |
| 会话轮次 | 28 轮 | |
| 重复讨论的文件 | TasksView.swift (4次), ShopView.swift (3次) | ← 污染 |
...（完整评估）

然后开始 Phase 2 提取 → Phase 3 写入 memory → Phase 4 验证 → Phase 5 输出净摘要

用户看到的最终输出:
## 会话净摘要 — 2026-06-12
...（干净的摘要）
Memory 已保存到 5 个文件。
建议: 🔴 上下文使用率 65%，建议立即 compaction 或开新会话。
```

---

## 注意事项

1. **不删除文件**：此 skill 只写入 memory，不删除任何代码或文件
2. **不可逆操作提醒**：compaction 会丢失中间过程，确认后再执行
3. **提取质量优先**：宁可少提取，不要提取错误信息（错误记忆比没有记忆更糟）
4. **交叉链接是核心**：memory 文件之间的 `[[link]]` 是恢复上下文的关键
5. **适用于任何语言的项目**：此 skill 不依赖特定语言或框架
