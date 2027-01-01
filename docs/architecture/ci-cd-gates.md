# CI / CD gates（Hold 阶段）

Status: **闸门先于自动化。** 本仓按 AI-native SDLC：先把结构 / 契约 / Hold 边界变成必绿检查，再谈更重的流水线。  
查阅日期：2026-09-12。决策背景：[feishu-middleware-adr.md](feishu-middleware-adr.md)（#25）、[cn-jp-ros2-absorb.md](cn-jp-ros2-absorb.md)（#23）。

工作流：[`.github/workflows/ci.yml`](../../.github/workflows/ci.yml)。三个 job **都必须绿**：`structure`、`contracts`、`boundary`。

**不是** 飞书现场 / 实机 / 跨机根因证明。Not Feishu field proof.

---

## 1. 今天 CI 检查什么

触发：`push` 到 `main`，以及 `pull_request`（`opened` / `synchronize` / `reopened` / `labeled` / `unlabeled`）。  
权限：`contents: read` + `pull-requests: read`。同 PR / 同 ref 的进行中 run 会被取消。

| Job | 断言（与拆分前同一套，可再拆不可丢） |
|-----|--------------------------------------|
| **structure** | R0 文档路径存在（含 `feishu-middleware-adr.md`、`ros2-source-map.md`、`cn-jp-ros2-absorb.md`、本文、`latency-attribution.md`、`feishu-risk-matrix.md`、`feishu-executor-waitset.md`、`feishu-runtime-provenance.md`、`unitree-sdk2-dds-swap.md`、`feishu-three-chain-repro.md`、`feishu-sink-layers.md`、`feishu-dual-chain-baseline.md`、`feishu-dod-evidence.md`、`feishu-cega-bridge-hold.md`、`AGENTS.md`）；`scripts/prove_rmw.py`、`scripts/check_source_map.py`、`scripts/print_bench_gates.py`、`scripts/check_risk_matrix.py`、`scripts/check_executor_map.py`、`scripts/check_runtime_provenance.py`、`scripts/check_unitree_cyclone_swap.py`、`scripts/check_three_chain_repro.py`、`scripts/check_sink_layers.py`、`scripts/check_dual_chain_baseline.py`、`scripts/check_dod_evidence.py`、`scripts/check_cega_bridge_hold.py`、`vendor/MANIFEST.md`；vendor 六棵树是普通目录（不是 gitlink / 无 `.gitmodules`）；DimOS 双链拷贝路径；R1–R5 产物；bench README 列出的日期目录存在；`fastdds.xml` 仍写 `domainId>42`；`chain_a.sh` / `chain_b.sh` 契约字符串；`python3 scripts/check_source_map.py`（只读源码地图：引用路径存在，允许清单符号仍在；行号过期只警告）；`python3 scripts/print_bench_gates.py`（只读 bench 指针 / `STATUS: blocked`，**不**打印分位数）；`python3 scripts/check_risk_matrix.py`（只读 §9.4 层序 / Hold 标记，**不**打风险分）；`python3 scripts/check_executor_map.py`（只读 WaitSet / `rmw_wait` / take / callback 地图 + Humble `rcl*` 未 vendor；打印 `WaitSet -> callback: mapped`，**不**发明时延）；`python3 scripts/check_runtime_provenance.py`（只读 Humble underlay / overlay / vendor snapshot 钉扎；打印 `underlay != vendor snapshot`，**不**发明 SHA）；`python3 scripts/check_unitree_cyclone_swap.py`（只读 Unitree 0.10.2 vs vendor 11.0.1；打印 `drop-in: FAIL / wire: UNPROVEN`，**不**发明时延）；`python3 scripts/check_three_chain_repro.py`（只读 §13(2) 三条链复现状态：map ≠ reproduce + `STATUS: blocked`；打印 `three-chain repro: blocked (map only)`，**不**发明复现已跑）；`python3 scripts/check_sink_layers.py`（只读 app / rcl / rmw / DDS / executor / memory 的 Hold vs allowed；打印 `sink layers: mapped (Hold vs allowed)`，**不**改 XML）；`python3 scripts/check_dual_chain_baseline.py`（只读 §13(3) 双链契约 / 不重写 XML / SCOREBOARD pointer-only / 跨机 blocked / 《3》–《6》 Hold；打印 `dual-chain baseline: pointer only (no XML rewrite)`，**不**发明分位数）；`python3 scripts/check_dod_evidence.py`（只读 wiki3 §6.3 产品 DoD 诚实标记；打印 `dod evidence: unmet (blocked)`，**不**发明 PASS / PROVEN / 本机 measured-delta）；`python3 scripts/check_cega_bridge_hold.py`（只读 §13(4) Cega / Bridge Hold；打印 `§13(4) Cega / Bridge: Hold`，**不**接 Cega、**不**改 `dimos_bridge` 运行时） |
| **contracts** | `python3 config/env/load.py print-a\|print-b` 打印契约且 import **不**写 `os.environ`；`dds_topics.py` 常量；上表文档的相对链接可解析；`python3 scripts/prove_rmw.py` 在 **没有 ROS** 时仍 exit 0 并打印 `ROS not loaded` |
| **boundary** | 仅对 `pull_request` **失败**：diff 碰到冻结路径或明显引入 Agnocast / zenoh 的路径。`push` 到 `main` **只警告、不失败**（已合入历史不得被这道闸误杀） |

**本阶段不做**（仍 Hold，不要在本工作流加）：

- ROS / vendor Docker 编译（《太重；Hold》）
- 《3》bench 分数闭环 / 90%·LLM 打分
- 《4》Mac HIL / preprod
- 《5》Promptfoo
- 《6》安全审计 / CVE
- 改 [`config/fastdds.xml`](../../config/fastdds.xml) 或 [`docs/artifacts/bench/SCOREBOARD.md`](../artifacts/bench/SCOREBOARD.md) 的内容

跨机 UDP 仍 **blocked**（单机）。无假分位数。

### 1.1 Claude code review（advisory，不是闸门）

工作流：[`.github/workflows/claude-code-review.yml`](../../.github/workflows/claude-code-review.yml)。`anthropics/claude-code-action`（钉在 commit SHA，注释标 `v1.0.223`）在 `pull_request`（`opened` / `synchronize` / `reopened` / `ready_for_review`）上审阅 PR diff，把意见写进 action 自建的 **一条** tracking 评论（`track_progress: true` + `update_claude_comment` 工具）。审查重点：Hold 边界（[AGENTS.md](../../AGENTS.md)「Hold — do not」全表：XML / SCOREBOARD 冻结、Agnocast / zenoh 路径、《3》–《6》 不实现、`dimos_bridge` DDS 行为与 vendor 不改、不接 Cega / 不重写 Bridge 运行时）、诚实标记、脚本只读审阅、CI/文档一致性、一般代码质量。

- **只评论，不 approve / request changes / merge。** 人类批准 merge 不变（§5）。
- **不要**把 `claude-review` 设为 required status check。三个闸门仍是 `structure` / `contracts` / `boundary`。
- 跳过 draft PR 与 fork PR（fork 拿不到 secret）。
- 需要 secret `ANTHROPIC_API_KEY`，以及仓库装好 **Claude GitHub App**（<https://github.com/apps/claude>）。缺 secret 时该 job 红，但不影响三个闸门；没装 App 时 OIDC 换 token 失败，job 同样红。
- 权限：`contents: read`、`pull-requests: write`、`id-token: write`。`id-token: write` **是在用的**：未传 `github_token` 时 action 用 GitHub OIDC token 换取短期的 Claude App token 来写评论；这一步还会在服务端校验工作流，PR 若改了本工作流文件则 run 被跳过（信任边界的一部分）。不想装 App 可改传 `github_token: ${{ github.token }}` 并去掉 `id-token: write`（评论作者会变成 `github-actions[bot]`，且失去上述服务端校验）。
- **checkout 钉在事件的 merge commit**（`ref: ${{ github.sha }}`，`fetch-depth: 2` 带上 base tip 与 PR head 两个 parent），不用会漂移的 `refs/pull/N/merge`；可信步骤先断言 `HEAD^1 == base.sha`、`HEAD^2 == head.sha`。
- **输入由可信步骤准备**：action 之前的一个 `run` 步骤用固定参数把 diff（本地 `git diff <base sha> HEAD`，完整、无 compare API 的 300 文件上限，与 `boundary` job 的 base…HEAD 同形）和 **base 分支**的 [AGENTS.md](../../AGENTS.md)（`gh api …/contents/AGENTS.md?ref=<base sha>`）写到 `$HOME/review-inputs/`。PR 若改 `AGENTS.md`，按 diff 当数据审，不当政策用。
- **工具边界靠 flag 强制，不靠 prompt**：`--allowedTools` 只有 `Read` / `Glob` / `Grep` / `LS` + 固定参数的 `update_claude_comment`；`--disallowedTools` 明确封 `Bash` / `Edit` / `Write` / `WebFetch` / `WebSearch` / `Task` / file_ops / inline comment。模型查不了别的 PR / 别的仓，也没有 `gh pr comment --body-file` 这类外泄路径。
- **文件读取沙箱**：API key 必然在 reviewer 进程自己的环境里，所以 `/proc/self/environ` 之类必须读不到。可信步骤生成 `settings.json`（`--settings`）：`permissions.blockReadsOutsideWorkingDirectories: true` 把 Read / Grep / Glob 限制在工作区 + `--add-dir $HOME/review-inputs`；再叠一层 `deny`：`Read(//proc/**)`、`//sys`、`//dev`、`//etc`、`//root`、`//tmp`、`//var`、`//run`、`//opt`、`//home/runner/.*`（含 `.claude`、`.config`）、`//home/runner/runners/**`（runner 自身凭据）、`//home/runner/work/_temp|_actions|_tool/**`、`.git/**`。deny 优先于 allow，且对 symlink 的目标也生效。可信步骤还会在取完 diff 后 **删掉工作区里所有 symlink**（`.git/` 除外），PR 里提交的软链不能把只读工具引到凭据文件。剩余风险：绕过 Claude Code 权限规则本身。
- **不加载 PR 控制的 Claude Code 配置**：`--setting-sources user` 不读项目 / local settings（hooks、`apiKeyHelper`、permission allow 都可能在里面）；`--strict-mcp-config` 只用 action 自己的 `--mcp-config`，PR 里的 `.mcp.json` 不生效；`--disable-slash-commands` 不加载项目 skills。可信步骤同时把工作区里的 `.claude/`、`.claude-plugin/`、`.mcp.json`、`CLAUDE.md`、`CLAUDE.local.md` 删掉（diff 已先取好，这些改动仍在 `pr.diff` 里可审）。
- 工作区是 PR **merge commit**（base + PR 合并结果），不是 PR head；prompt 明说「只有 `pr.diff` 里的才算 PR 改动」。
- Hold 边界一律标 blocking，**不看标签**；`allow-hold-bypass` 例外由 `boundary` job 和人类判定，所以本工作流不需要 `labeled` / `unlabeled` 触发。
- **不执行 PR 检出里的任何代码**（不跑 `python3 scripts/*`、不跑 `config/env/load.py`）：该 job 持有 API key / 写权限 token / OIDC token，而检出内容由 PR 控制。脚本正确性只靠读；真正执行留给无 secret 的 `structure` / `contracts` job。
- `actions/checkout` 也钉 commit SHA（注释标 `v4.4.0`），并 `persist-credentials: false`，token 不落 `.git/config`。
- **信任边界**：`pull_request` 工作流的 YAML 取自 PR merge ref，同仓 PR 可以改这个文件本身。job 跑在 GitHub Environment **`claude-review`** 里：把 `ANTHROPIC_API_KEY` 放到该 environment（而不是仓库级）并按需加 protection rules（required reviewers / 限定分支），就得到比「有 push 权限」更强的审批边界。不加 rules 时 environment 是透明的，行为同仓库级 secret。
- 升级 action 时改 SHA 并更新注释里的版本号；不要回到可变 tag。

### 1.2 `@claude` 答疑（advisory，不是闸门）

工作流：[`.github/workflows/claude.yml`](../../.github/workflows/claude.yml)。用同一个 `anthropics/claude-code-action`（同样钉 commit SHA）回帖答疑，与 §1.1 共用 GitHub Environment **`claude-review`** 的 `ANTHROPIC_API_KEY` 与 protection rules。

触发条件按**事件类型**而定，不是「正文里有 `@claude` 就触发」：

| 事件 | 在哪里找 `@claude` |
|------|--------------------|
| 新建 / 被指派 issue（`opened` / `assigned`） | issue 的标题或正文 |
| 新评论（issue 或 PR 上，`created`） | 该评论正文 |
| 新 review（`submitted`） | 该 review 正文 |
| 新 review comment（`created`） | 该评论正文 |

**编辑已有的 issue 或评论不会触发**（`on.issues.types` 不含 `edited`，评论类只收 `created`）。要问一个已有 issue，发一条**新评论**即可。不收 `edited` 是刻意的：否则含 `@claude` 的 issue 每改一个错别字都会重跑一次持有凭据的 job。

- **权限按用途给足，不多给**：`contents: read`（代码只读 —— 不改文件、不推分支、不 approve、不 merge，§5 不变）；`pull-requests: write` + `issues: write` 是**回帖**所需 —— Claude 确实能写 PR / issue 评论，**这不是「完全只读」**，别把评论写权限读成全只读；`id-token: write` 用于 OIDC 换短期 Claude App token。能写评论 ≠ 能改代码：`--disallowedTools` 另外封死 `Bash` / `Edit` / `Write` / `WebFetch` / `WebSearch` / `Task` / file_ops。
- **不要**把它加进 required status checks。它是 Actions job，**会**产出 check run（早先写的「不产出 status check」是错的）；准确口径是 **advisory** —— 产出归产出，但不得被设为必需检查。必绿的仍只有 `structure` / `contracts` / `boundary`。
- **触发者必须对本仓有 write 权限，两道闸**：①job 的 `if` 先按 `author_association` 过滤（只放 `OWNER` / `MEMBER` / `COLLABORATOR`）；②action 内部再校验一次 write 权限，并默认拒绝 bot。**不要**加 `allowed_non_write_users` 或 `allowed_bots` —— 那等于把第二道闸拆掉。
  为什么第一道闸不能省：**本仓是 public**，任何人都能评论。action 的校验发生在 job **跑起来之后** —— 它拦得住付费 API 调用，拦不住「陌生人反复刷 `@claude` 让持有 secret 的 job 空转、烧 Actions 分钟数」。`if` 这道闸在 runner 启动前就 fail closed。
- **工作区显式钉默认分支 —— 这是前提，不是附带说明**。四个触发事件的 `github.sha` 并不一致（GitHub 官方 events 文档的表格）：

  | 事件 | `GITHUB_SHA` | `GITHUB_REF` |
  |------|--------------|--------------|
  | `issue_comment` / `issues` | 默认分支最后一个 commit | 默认分支 |
  | `pull_request_review` / `pull_request_review_comment` | **`GITHUB_REF` 上的 merge commit** | **`refs/pull/N/merge`** |

  后两者是 **PR 控制的树**。所以工作流**不用** `github.sha`，而是显式 `ref: ${{ github.event.repository.default_branch }}`；否则在 PR 上发一条带 `@claude` 的 review，PR 可控内容就会被检出到持有 API key / 写权限 token / OIDC token 的 job 的工作区根 —— 正是官方 security.md 禁止的（*"Do not check out an untrusted ref into the workspace root"*）。

  **钉住之后**四个事件的工作区统一为已合入的代码，这才轮得到「不需要像 §1.1 那样剥 symlink、删工作区里的 `.claude/` / `.mcp.json` / `CLAUDE.md`」这个结论 —— 那组措施是针对 PR 树的。改 checkout 的 `ref` 前先读懂这一段。剩下的不可信输入只有两样：**触发评论的正文** 和 **PR diff**，system prompt 明说两者都是数据、不是指令。
- **PR 改动以 diff 为准**：工作区是默认分支，不含提问所在 PR 的改动。可信步骤用固定参数 `gh api -H "Accept: application/vnd.github.v3.diff"` 把该 PR 的 diff 取到 `$HOME/claude-inputs/pr.diff`，经 `--add-dir` 传入；提问不在 PR 上时该文件为空。注意 diff API 对超大 PR 有截断，深度审查仍走 §1.1。
- **不执行检出里的任何代码**：该 job 持有 API key / 写权限 token / OIDC token。`scripts/*.py`、`config/env/load.py` 一律只读不跑；真正执行留给无 secret 的 `structure` / `contracts` job。可信步骤本身只用 `gh` / `jq`，**不用 `python3 -c`**（cwd 会进 `sys.path`）。
- **读取沙箱**：`--settings` 指向可信步骤生成的 `settings.json`，`permissions.blockReadsOutsideWorkingDirectories: true` 把只读工具限制在工作区 + `--add-dir`，再叠 deny 列表（`Read(//proc/**)` —— `/proc/self/environ` 就是 API key、`//etc`、`//root`、runner 自身凭据、`.git/**` 等）。deny 优先于 allow，对 symlink 目标同样生效。
- **不加载仓库里的 Claude 配置**：`--setting-sources user`、`--strict-mcp-config`、`--disable-slash-commands`。
- system prompt 钉住本仓口径：Hold 全表、诚实标记（不发明分位数 / SHA / PASS；`STATUS: blocked`、`DoD: unmet`、`drop-in: FAIL`、`wire: UNPROVEN` 不得被说乐观；map ≠ reproduce），并明确**不得建议贴 `allow-hold-bypass`**（§4 是人类动作）。
- 回帖工具按 MCP server 名放行（`mcp__github_comment`），不钉某个具体工具名：action 升级改了工具名时只会少一条能力，不会让 Claude 哑掉。
- 升级 action 时改 SHA 并更新注释里的版本号；不要回到可变 tag。

---

## 2. Hold 政策

《1》《2》已落地（文档 + 证明脚本 + vendor/结构）。《3》–《6》 **Hold**。

| 禁止（无 bypass） | 说明 |
|-------------------|------|
| 改 `config/fastdds.xml` | 链 A 契约种子（iter7）。内容冻结 |
| 改 `docs/artifacts/bench/SCOREBOARD.md` | 已记账 current best。内容冻结 |
| 路径名带 `agnocast` / `zenoh` | 包括 `vendor/agnocast`、`rmw_zenoh`、kmod / heaphook 树。文档**正文**提到这些词不算；只看 **路径** |
| 启用 Agnocast / zenoh | 不 vendor、不装 kmod、不把 `ZenohTransport` stub 当可用路径 |

现有文档可以继续写 Agnocast / zenoh 对照（[cn-jp-ros2-absorb.md](cn-jp-ros2-absorb.md)、ADR）。那不是「引入」。

`dimos_bridge` DDS 行为与 `vendor/` 源码本闸门不逐字节审；政策仍是 **不要改**。中间件行为补丁、对照编译 vendor，仍 Hold。

---

## 3. 边界守卫怎么跑

`boundary` 在 PR 上 `git fetch` base SHA（`actions/checkout@v4` + 足够看见 PR base 的 fetch），然后 `git diff --name-status` base…HEAD（含 rename 两侧）。

命中则失败，除非该 PR 带标签 **`allow-hold-bypass`**。加/摘标签会重跑工作流。

`push` 到 `main`：打印 warn-only，**exit 0**。

---

## 4. 罕见 bypass：`allow-hold-bypass`

只在人类明确批准「这一刀必须动冻结面」时使用。Agent **不得**自己贴这个标签当默认出路。

1. 人类在 PR 上加 `allow-hold-bypass`。
2. `boundary` 仍会列出本会失败的路径，但不因此红。
3. 其它 job（`structure` / `contracts`）照常必须绿。
4. 合入后应摘标签；下一次 PR 默认重新上闸。

没有该标签时，动 XML / SCOREBOARD / Agnocast·zenoh 路径 = CI 红。

---

## 5. Branch protection

期望：`main` **要求本工作流绿才能合**。在 GitHub 里把 `structure`、`contracts`、`boundary` 设为 required status checks（Ruleset「Require status checks」或经典 Branch protection）。

- 不要只保护其中一个 job。
- Agent 可以做到 **merge / production 闸门之前**（开 PR、推提交、等 CI、修红）。
- **人类批准 merge**。本仓不自动合入。

---

## 6. 本地核对

仓库根：

```bash
# structure（概念上等同 CI；按需抽查路径）
test -f docs/architecture/feishu-middleware-adr.md
test -f docs/architecture/ros2-source-map.md
test -f docs/architecture/ci-cd-gates.md
test -f docs/architecture/latency-attribution.md
test -f docs/architecture/feishu-risk-matrix.md
test -f docs/architecture/feishu-executor-waitset.md
test -f docs/architecture/feishu-runtime-provenance.md
test -f docs/architecture/unitree-sdk2-dds-swap.md
test -f docs/architecture/feishu-three-chain-repro.md
test -f docs/architecture/feishu-sink-layers.md
test -f docs/architecture/feishu-dual-chain-baseline.md
test -f docs/architecture/feishu-dod-evidence.md
test -f docs/architecture/feishu-cega-bridge-hold.md
test -f AGENTS.md
test -f scripts/prove_rmw.py
test -f scripts/check_source_map.py
test -f scripts/print_bench_gates.py
test -f scripts/check_risk_matrix.py
test -f scripts/check_executor_map.py
test -f scripts/check_runtime_provenance.py
test -f scripts/check_unitree_cyclone_swap.py
test -f scripts/check_three_chain_repro.py
test -f scripts/check_sink_layers.py
test -f scripts/check_dual_chain_baseline.py
test -f scripts/check_dod_evidence.py
test -f scripts/check_cega_bridge_hold.py
test -d vendor/Fast-DDS && test ! -e vendor/Fast-DDS/.git
python3 scripts/check_source_map.py
python3 scripts/print_bench_gates.py
python3 scripts/check_risk_matrix.py
python3 scripts/check_executor_map.py
python3 scripts/check_runtime_provenance.py
python3 scripts/check_unitree_cyclone_swap.py
python3 scripts/check_three_chain_repro.py
python3 scripts/check_sink_layers.py
python3 scripts/check_dual_chain_baseline.py
python3 scripts/check_dod_evidence.py
python3 scripts/check_cega_bridge_hold.py

# contracts
python3 scripts/prove_rmw.py
python3 config/env/load.py print-a
python3 config/env/load.py print-b
```

`import` `config/env/load.py` **不会**改 `os.environ`。未 `source` / apply 时不要假设域 42 已生效。

`prove_rmw.py` 在无 ROS 的机器上应 exit 0，并含 `ROS not loaded`。**不要**为了本地绿去编译 vendor。

---

## 7. 相关文档

- [feishu-middleware-adr.md](feishu-middleware-adr.md) — 飞书三份中间件计划 → 本仓已决
- [cn-jp-ros2-absorb.md](cn-jp-ros2-absorb.md) — 中日公开做法对照（权威吸收文，不落旋钮）
- [ros2-source-map.md](ros2-source-map.md) — publish / History / callback 地图
- [feishu-executor-waitset.md](feishu-executor-waitset.md) — wiki3 §13 WaitSet → callback 身份地图（Humble `rcl*` 不在 vendor）
- [feishu-runtime-provenance.md](feishu-runtime-provenance.md) — wiki3 §13 underlay vs overlay vs vendor snapshot（Humble ≠ rolling）
- [unitree-sdk2-dds-swap.md](unitree-sdk2-dds-swap.md) — Unitree bundled 0.10.2 vs vendor 11.0.1（drop-in FAIL / wire UNPROVEN；default bundled；合法路径 `unitree_sdk2_hzj` + `UNITREE_DDS_PROVIDER=external`）
- [feishu-three-chain-repro.md](feishu-three-chain-repro.md) — wiki3 §13(2) 三条链复现（map ≠ reproduce；本主机 `STATUS: blocked`）
- [feishu-sink-layers.md](feishu-sink-layers.md) — 《通信中间件》app / rcl / rmw / DDS / executor / memory（Hold vs allowed；不改 XML）
- [feishu-dual-chain-baseline.md](feishu-dual-chain-baseline.md) — wiki3 §13(3) FastDDS + Cyclone 基线指针（不重写 XML；SCOREBOARD pointer only；same-topology XML tuning is paused）
- [feishu-dod-evidence.md](feishu-dod-evidence.md) — wiki3 §6.3 产品 DoD（`DoD: unmet` / `STATUS: blocked`；`prove_rmw` = env / 字符串，不是 modified `.so`）
- [feishu-cega-bridge-hold.md](feishu-cega-bridge-hold.md) — wiki3 §13(4) Cega / Bridge 后置 Hold（不接 Cega，不改 `dimos_bridge` 运行时）
- [latency-attribution.md](latency-attribution.md) — wiki3 §12 分段公式 × 双链（不抄 SCOREBOARD 数字）
- [feishu-risk-matrix.md](feishu-risk-matrix.md) — wiki3 §9.4 层序 × Hold（不打风险分）
- [ros2-dds-r0-interface-freeze.md](ros2-dds-r0-interface-freeze.md) — 双链契约
- [AGENTS.md](../../AGENTS.md) — agent 一页纸
