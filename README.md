<div align="center">

**[English](#english)** &nbsp;|&nbsp; **[中文](#中文)** &nbsp;|&nbsp; **[日本語](#日本語)**

</div>

---

<div id="english">

## English

**Claude Code skill for context pollution cleanup.** Extracts critical information to memory BEFORE compaction, so nothing important gets lost.

### The Problem

Long Claude Code sessions accumulate "context pollution":

- Intermediate file versions from repeated edits
- Debugging dead-ends (5 attempts, only the last one worked)
- Overturned decisions and abandoned approaches
- Stale file snapshots replaced by later edits
- Repeated planning/clarification conversations

When the context window fills up, compaction kicks in. But compaction is lossy — it summarizes the conversation and **may drop important details** like bug root causes, open TODOs, or architectural decisions.

### The Solution

`context-clean` runs a 5-phase pipeline BEFORE compaction:

```
Phase 1: AUDIT     → Assess context pollution level
Phase 2: EXTRACT   → Pull out valuable info into 8 categories
Phase 3: PERSIST   → Write to memory files with cross-links
Phase 4: VERIFY    → Validate consistency (no "false memories")
Phase 5: SUMMARIZE → Output a clean summary + compaction advice
```

After running, critical context lives in persistent memory files. When compaction happens (or a new session starts), the memory system auto-recalls everything you need.

### Installation

```bash
git clone https://github.com/chaos-refuge/context-clean.git ~/.claude/skills/context-clean
```

Or symlink:

```bash
ln -s /path/to/context-clean ~/.claude/skills/context-clean
```

### Usage

```
/context-clean
```

The skill will:

1. **Audit** — shows pollution level (🟢🟡🔴) and identifies clutter
2. **Extract** — pulls key info into 8 dimensions: decisions, TODOs, bugs, architecture, files, blockers, state, preferences
3. **Persist** — writes to `~/.claude/projects/<project>/memory/` with `[[cross-links]]`
4. **Verify** — catches contradictions before they become "false memories"
5. **Summarize** — clean snapshot of where you are and what's next

#### When to run it

| Signal | Action |
|--------|--------|
| Same file edited 3+ times | Run it |
| Debugged for an hour, only last attempt worked | Run it |
| Finished a feature, starting the next | Run it |
| Context feels bloated, progress slowing | Run it |
| About to end a long session | Run it |

#### With other ECC skills

```
Feature completed  → /context-clean (lightweight cleanup)
End of day         → /ecc:checkpoint (full project save)
Major milestone    → /ecc:checkpoint + /context-clean
Session end        → /ecc:save-session (complete archive)
```

### 8 Extraction Dimensions

| Dimension | What's kept | Memory file |
|-----------|------------|-------------|
| **Decisions** | Tech choices + rationale + rejected alternatives | `session-{date}-decisions.md` |
| **TODOs** | Open work items with priority and blockers | `session-{date}-todos.md` |
| **Bugs** | Known unfixed bugs + root cause + fix direction | `session-{date}-bugs.md` |
| **Architecture** | Layer conventions, state management, data flow | `session-{date}-architecture.md` |
| **Files** | Key files changed + nature of change | `session-{date}-files.md` |
| **Blockers** | What's blocking progress + workarounds | (merged into state) |
| **State** | Project snapshot: branch, phase, tech stack | `session-{date}-state.md` |
| **Preferences** | User preferences expressed in session | (merged into state) |

#### Cross-Linking

Memory files link to each other with `[[wiki-links]]`:

```
decisions ──→ files ──→ architecture
    │                        │
    └──→ todos ←── bugs ←────┘
```

### Incremental Merging

Multiple runs in the same session are safe:

- **Run 1**: Creates new memory files
- **Run N**: Incrementally merges — adds new items, updates changed ones, marks obsolete with `~~strikethrough~~`
- **Conflict detection**: Contradictory info preserved with `<!-- CONFLICT -->` markers
- **Empty categories**: Skipped

### Verification (Phase 4)

- Cross-link reachability check
- Internal consistency (dates, categories, no empty files)
- Cross-file contradiction detection
- MEMORY.md index accuracy
- Pass/⚠️/Fail report

### Token Savings

| Session length | Raw context | Extracted essence | Compression |
|---------------|-------------|-------------------|-------------|
| Short (~10 rounds) | ~3K tokens | ~1.5K tokens | ~50% |
| Medium (~30 rounds) | ~15K tokens | ~3K tokens | ~80% |
| Long (~60 rounds) | ~50K tokens | ~5K tokens | ~90% |
| Very long (100+ rounds) | ~120K tokens | ~8K tokens | ~93% |

The real win isn't just compression — it's **never having to re-explain where you left off**.

### Requirements

- Claude Code with memory and skill support
- Zero dependencies, zero configuration

### License

MIT — see [LICENSE](LICENSE).

[↑ Top](#context-clean)

</div>

---

<div id="中文">

## 中文

**Claude Code 上下文污染清理技能。** 在 compaction 之前将关键信息提取到 memory，确保重要内容不会丢失。

### 问题

长会话会积累「上下文污染」：

- 同一文件反复修改的中间版本
- 调试死胡同（试了 5 次，只有最后一次有效）
- 被推翻的决策和废弃的方案
- 已被后续修改覆盖的过时文件快照
- 重复的规划/澄清对话

当上下文窗口快满时，compaction 会触发。但 compaction 是有损的——它总结对话时**可能丢失重要细节**，比如 bug 根因、未完成的待办、或架构决策。

### 解决方案

`context-clean` 在 compaction 之前执行 5 阶段流水线：

```
Phase 1: AUDIT     → 评估上下文污染程度
Phase 2: EXTRACT   → 按 8 个维度提取有价值信息
Phase 3: PERSIST   → 写入 memory 文件（带交叉链接）
Phase 4: VERIFY    → 验证一致性（防止"错误记忆"）
Phase 5: SUMMARIZE → 输出净摘要 + compaction 建议
```

执行后，关键上下文存储在持久化 memory 文件中。compaction 或新会话启动时，memory 系统会自动 recall 所有信息。

### 安装

```bash
git clone https://github.com/chaos-refuge/context-clean.git ~/.claude/skills/context-clean
```

或使用软链接：

```bash
ln -s /path/to/context-clean ~/.claude/skills/context-clean
```

### 使用

```
/context-clean
```

技能会：

1. **评估** — 显示污染等级（🟢🟡🔴），识别重复讨论的文件
2. **提取** — 按 8 个维度抽取关键信息：决策、待办、Bug、架构、文件、阻塞、状态、偏好
3. **持久化** — 写入 `~/.claude/projects/<project>/memory/`，带 `[[交叉链接]]`
4. **验证** — 在错误信息固化成"记忆"之前捕获矛盾
5. **总结** — 输出干净的项目状态快照和下一步建议

#### 运行时机

| 信号 | 操作 |
|------|------|
| 同一文件改了 3 次以上 | 运行 |
| 调试了一小时，只有最后一次有效 | 运行 |
| 功能完成，即将开始下一个 | 运行 |
| 上下文感觉臃肿，进展变慢 | 运行 |
| 即将结束长会话 | 运行 |

#### 与 ECC 其他技能配合

```
功能完成 → /context-clean（轻量清理）
每日结束 → /ecc:checkpoint（完整保存）
重大里程碑 → /ecc:checkpoint + /context-clean
会话结束 → /ecc:save-session（完整存档）
```

### 8 个提取维度

| 维度 | 保留内容 | Memory 文件 |
|------|----------|-------------|
| **决策** | 技术选型 + 理由 + 放弃的方案 | `session-{date}-decisions.md` |
| **待办** | 未完成工作 + 优先级 + 阻塞因素 | `session-{date}-todos.md` |
| **Bug** | 已知未修复 bug + 根因 + 修复方向 | `session-{date}-bugs.md` |
| **架构** | 分层约定、状态管理、数据流 | `session-{date}-architecture.md` |
| **文件** | 关键文件改动 + 改动性质 | `session-{date}-files.md` |
| **阻塞** | 阻塞进展的因素 + 缓解方案 | (合并到 state) |
| **状态** | 项目快照：分支、阶段、技术栈 | `session-{date}-state.md` |
| **偏好** | 用户在会话中表达的偏好 | (合并到 state) |

#### 交叉链接

Memory 文件通过 `[[wiki-links]]` 互相链接：

```
decisions ──→ files ──→ architecture
    │                        │
    └──→ todos ←── bugs ←────┘
```

新会话召回一个 memory 时，交叉链接会自动拉取整个网络。

### 增量合并

同会话内多次运行安全：

- **第 1 次**：创建新的 memory 文件
- **第 N 次**：增量合并——新增项、更新变化项、标记废弃项（`~~删除线~~`）
- **冲突检测**：矛盾信息保留双方，加 `<!-- CONFLICT -->` 标记供人工裁决
- **空类别**：跳过不写

### 验证（第 4 阶段）

- 交叉链接可达性检查
- 内部一致性（日期、分类、无空文件）
- 跨文件矛盾检测
- MEMORY.md 索引准确性
- 输出 通过/⚠️/失败 报告

### Token 节省

| 会话长度 | 原始上下文 | 提取精华 | 压缩率 |
|----------|-----------|----------|--------|
| 短（~10 轮） | ~3K tokens | ~1.5K tokens | ~50% |
| 中（~30 轮） | ~15K tokens | ~3K tokens | ~80% |
| 长（~60 轮） | ~50K tokens | ~5K tokens | ~90% |
| 超长（100+ 轮） | ~120K tokens | ~8K tokens | ~93% |

真正的价值不是压缩比——是**再也不用重新解释上次做到哪了**。

### 依赖

- Claude Code（支持 memory 和 skill 的版本）
- 零依赖，零配置

### 许可证

MIT — 详见 [LICENSE](LICENSE)。

[↑ Top](#context-clean)

</div>

---

<div id="日本語">

## 日本語

**Claude Code のコンテキスト汚染クリーンアップスキル。** compaction の前に重要な情報を memory に抽出し、大切な内容が失われないようにします。

### 課題

長時間のセッションでは「コンテキスト汚染」が蓄積します：

- 同じファイルの繰り返し編集による中間バージョン
- デバッグの行き止まり（5 回試して最後だけ成功）
- 覆された意思決定と放棄されたアプローチ
- 後続の編集で置き換えられた古いファイルスナップショット
- 繰り返される計画/確認の会話

コンテキストウィンドウが一杯になると compaction が発生します。しかし compaction は非可逆的で——会話を要約する際に**バグの根本原因、未完了の TODO、アーキテクチャの決定**などの重要な詳細が失われる可能性があります。

### 解決策

`context-clean` は compaction の前に 5 フェーズのパイプラインを実行します：

```
Phase 1: AUDIT     → コンテキスト汚染レベルの評価
Phase 2: EXTRACT   → 8 カテゴリに価値ある情報を抽出
Phase 3: PERSIST   → クロスリンク付きで memory ファイルに書き込み
Phase 4: VERIFY    → 一貫性を検証（「誤った記憶」を防ぐ）
Phase 5: SUMMARIZE → クリーンなサマリー + compaction アドバイス
```

実行後、重要なコンテキストは永続的な memory ファイルに保存されます。compaction 後や新セッション開始時に、memory システムが自動的にすべてを再呼び出しします。

### インストール

```bash
git clone https://github.com/chaos-refuge/context-clean.git ~/.claude/skills/context-clean
```

またはシンボリックリンク：

```bash
ln -s /path/to/context-clean ~/.claude/skills/context-clean
```

### 使い方

```
/context-clean
```

スキルは以下を実行します：

1. **評価** — 汚染レベルを表示（🟢🟡🔴）、重複している議論を特定
2. **抽出** — 8 次元で重要情報を抽出：決定、TODO、バグ、アーキテクチャ、ファイル、ブロッカー、状態、設定
3. **永続化** — `~/.claude/projects/<project>/memory/` に `[[クロスリンク]]` 付きで保存
4. **検証** — 誤った情報が「記憶」として固定化される前に矛盾を検出
5. **要約** — クリーンなプロジェクト状態のスナップショットと次のステップ

#### 実行のタイミング

| シグナル | アクション |
|----------|-----------|
| 同じファイルを 3 回以上編集 | 実行 |
| 1 時間デバッグして最後の試行だけ成功 | 実行 |
| 機能完了、次を始める前 | 実行 |
| コンテキストが膨張し進行が遅くなる | 実行 |
| 長いセッションを終了する前 | 実行 |

#### 他の ECC スキルとの連携

```
機能完了   → /context-clean（軽量クリーンアップ）
一日の終了 → /ecc:checkpoint（完全プロジェクト保存）
大きなマイルストーン → /ecc:checkpoint + /context-clean
セッション終了 → /ecc:save-session（完全アーカイブ）
```

### 8 つの抽出次元

| 次元 | 保持する内容 | Memory ファイル |
|------|-------------|-----------------|
| **決定** | 技術選択 + 理由 + 棄却された代替案 | `session-{date}-decisions.md` |
| **TODO** | 未完了作業 + 優先度 + ブロッカー | `session-{date}-todos.md` |
| **バグ** | 既知の未修正バグ + 根本原因 + 修正方向 | `session-{date}-bugs.md` |
| **アーキテクチャ** | レイヤー規約、状態管理、データフロー | `session-{date}-architecture.md` |
| **ファイル** | 変更された重要ファイル + 変更の性質 | `session-{date}-files.md` |
| **ブロッカー** | 進行を妨げる要因 + 回避策 | (state に統合) |
| **状態** | プロジェクトスナップショット：ブランチ、フェーズ、技術スタック | `session-{date}-state.md` |
| **設定** | セッション中に表明されたユーザー設定 | (state に統合) |

#### クロスリンク

Memory ファイルは `[[wiki-links]]` で相互にリンクされます：

```
decisions ──→ files ──→ architecture
    │                        │
    └──→ todos ←── bugs ←────┘
```

新しいセッションで一つの memory が呼び出されると、クロスリンクがネットワーク全体を引き込みます。

### 増分マージ

同一セッション内での複数回実行は安全です：

- **1 回目**：新しい memory ファイルを作成
- **N 回目**：増分マージ——新規項目の追加、変更項目の更新、廃止項目の `~~取り消し線~~`
- **競合検出**：矛盾する情報は両方を保持し `<!-- CONFLICT -->` マーカーで手動解決
- **空カテゴリ**：スキップ

### 検証（フェーズ 4）

- クロスリンク到達可能性チェック
- 内部一貫性（日付、カテゴリ、空ファイルなし）
- ファイル間の矛盾検出
- MEMORY.md インデックスの正確性
- 合格/⚠️/不合格レポート

### トークン削減

| セッション長 | 生コンテキスト | 抽出エッセンス | 圧縮率 |
|-------------|--------------|---------------|--------|
| 短（~10 ラウンド） | ~3K tokens | ~1.5K tokens | ~50% |
| 中（~30 ラウンド） | ~15K tokens | ~3K tokens | ~80% |
| 長（~60 ラウンド） | ~50K tokens | ~5K tokens | ~90% |
| 超長（100+ ラウンド） | ~120K tokens | ~8K tokens | ~93% |

本当の価値は圧縮率ではなく——**「前回どこまでやったか」を二度と説明しなくて済むこと**です。

### 要件

- Claude Code（memory と skill サポートのあるバージョン）
- 依存関係ゼロ、設定ゼロ

### ライセンス

MIT — [LICENSE](LICENSE) を参照。

[↑ Top](#context-clean)

</div>
