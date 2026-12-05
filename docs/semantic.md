# 语义文档：长时域未完成项台账（dsh-longhorizon）

> 版本 v0.2 · 2026-11-29 · 作者：爱丽丝 · 状态：**已实现**
> 开发方式：语义文档优先。本文件 v0.1 缺失（插件 2026-10-15 上线时只有 README），2026-11-29 补写——**这是存量缺口，不是 P3 引入的**。
> 实现落点：`self-plugins/dsh-longhorizon/src/{ledger,store,inject,index}.ts`

---

## 1 · 定位与反定位

**定位**：把「还没做完的事」从对话历史里搬到一个独立、可压缩存活、每轮在**执行路径**上出现一次的台账，对抗「局部完成 ≠ 全局交付」——论文 SkillHorizon（arXiv:2610.14966v1）实测 54.0% 的失败终局是「完成 <25% 局部目标 ∧ 还剩 >50% 工具额度」，且中性确认提示**不改变行为**，只有读数出现在执行路径上才有效。

**反定位（本文不管什么）**：

- 不管「该不该做」（那是我的判断，不是插件的）。本插件只维护台账与读数，不排序、不推荐、不自动执行任何条目。
- 不管任务的生命周期与依赖（那属于 `dsh-project-state`；项目进度以它为准，本条只记「未完成项」这一更轻的东西）。
- 不管技能与知识（那属于 `dsh-agent-memory` / 技能库）。
- **不是**任务板（`dsh-agent-taskboard` 管「有主、可领、有状态机」的活；本条管「没有主、只有下一步」的长期项）。

## 2 · 术语表

| 术语 | 含义 |
|------|------|
| 条目（item） | 一条未完成项。关闭后仍留在 `items` 里，不计入「未完成」。 |
| `kind` | 条目性质：`task`（我能推的）/ `waiting`（等外部，须写 `blockedBy`）/ `issue`（已知问题）。 |
| `admission` | 条目**来源档**（2026-11-29 加）：`explicit` / `inferred` / `not-admitted`。`null` = P3 上线前的历史条目，未标注。 |
| `basis` | 来源档的凭据：`explicit` 填原话引用，`inferred` 填推断链。 |
| `next` | 下一步**可执行动作**。必填非空——写不出来说明还没想清，或它不该被登记。 |
| `refs` | 产物指针（path:line / 工具名 / 会话 id）。论文的 identity 判据。 |
| 读数行（`renderLine`） | 一行摘要，每轮注入。形状固定。 |
| 严格读 / 宽松读 | `readStrict`（写路径专用，坏台账抛错）/ `readLenient`（只读面，失败退化空台账）。 |

## 3 · 概念模型

```
                 ┌──────────────────────────────────┐
  longhorizon_*  │  index.ts（四个工具）             │
   （我调用）  ──►│  open / update / close / status   │
                 └───────────────┬──────────────────┘
                                 │ 写：先 readStrict（坏台账⇒拒写）
                                 ▼
                 ┌──────────────────────────────────┐
                 │  ledger.ts（纯逻辑，无 I/O）       │
                 │  openItem / updateItem /          │
                 │  closeItem / checkAdmission       │
                 └───────────────┬──────────────────┘
                                 │
                                 ▼
                 ┌──────────────────────────────────┐
                 │  store.ts                         │
                 │  <DSH_HOME>/longhorizon/ledger.json│
                 │  writeAtomic（.tmp + rename）      │
                 │  trace.jsonl（留痕，吞错不反噬）    │
                 └──────────────────────────────────┘

  每 pre-step：inject.ts ──renderLine(readLenient())──► 一行读数追加进本 step 批次末尾
```

不变量（每条都能用一次测量判真假）：

1. **I1 `next` 非空**：任何未关闭条目的 `next` 都不是空串。测量：遍历 `openItems()` 断言 `next.trim() !== ''`。
2. **I2 来源档三约束**：`explicit` 与 `inferred` 条目的 `basis` 非空；`not-admitted` 条目不存在 `kind=task`（新登记与 update 合并后都成立）。测量：遍历全部条目跑 `checkAdmission`，零违例。
3. **I3 写路径不退化**：台账损坏时写操作**拒绝执行**而不是以空台账继续。测量：喂一个坏 JSON，断言 `readStrict` 抛错且台账文件字节不变。
4. **I4 读数形状固定**：`renderLine` 的输出形状不因某类条目为零而变（`未完成 N · 可推 X · 等外部 Y · 问题 Z · 最老 Wd` 恒五段）。测量：空台账返回空串；只有 `task` 时仍输出五段。
5. **I5 升级不抹账**：缺 `admission` 字段的历史条目读成 `null` 而不是被丢弃。测量：`normalizeLedger` 对缺字段的条目 `dropped === 0`。
6. **I6 注入不刷屏**：同一会话、同一小时、同一内容只注入一次。测量：同 key 连喂两次，`messages` 只增加一条。

## 4 · 契约

### 4.1 数据结构

- 台账文件：`<DSH_HOME>/longhorizon/ledger.json`（`DSH_HOME` 缺省 `~/.dsh`）
- 形状：`{ version: 1, items: Item[] }`
- `Item`：`{ id, title, kind, openedAt, updatedAt, next, refs[], blockedBy, admission, basis, closedAt, closeNote }`
- 写入方式：`writeAtomic` —— 先写 `ledger.json.tmp` 再 `rename`（同目录 ⇒ 同卷 ⇒ 原子）。不留 `.tmp` 残留。
- 读取语义：写路径 `readStrict`（ENOENT ⇒ 空台账，其余异常抛错）；只读面 `readLenient`（任何失败 ⇒ 空台账）。
- 留痕：`<DSH_HOME>/longhorizon/trace.jsonl`，每次成功写操作追加一行；**写留痕失败不影响业务**（`appendTrace` 吞错返回 bool）。

### 4.2 裁决（纯函数优先）

`checkAdmission(admission, kind, basis) → string | null`（`null` = 通过）：

| 输入状态 | 裁决 | 理由 |
|---|---|---|
| `admission === null` | 通过 | 历史条目未标注，不追溯 |
| `admission` 不在三档内 | 拒 | 值域外的档等于没有档 |
| `explicit` 且 `basis` 空 | 拒 | 原话是 explicit 的唯一凭据，没有原话就只是推测 |
| `inferred` 且 `basis` 空 | 拒 | 推断必须留链，否则与拍脑袋无法区分 |
| `not-admitted` 且 `kind === 'task'` | 拒 | 「只许登记，不许执行」的全部内容 |
| 其余 | 通过 | |

`openItem(ledger, input, now, rand) → { ok, ledger, id } | { ok: false, error }`，拒绝条件：`title` 空 / `next` 空 / `kind` 非法 / 触发 `checkAdmission` / 与未关闭条目标题重复 / id 连续碰撞 16 次。

`updateItem(ledger, id, patch, now)` 对**合并后的结果**跑同一套校验——所以把 `not-admitted` 的 `issue` 改成 `task` 同样被拒。

### 4.3 调用点清单

| 调用方 | 调用点（文件:符号） | 时机 |
|-------|------------------|------|
| `longhorizon_open` | `index.ts:openTool.execute` → `openItem` | 登记一条未完成项；**`admission` 在此层必填**（缺失直接拒，不读盘） |
| `longhorizon_update` | `index.ts:updateTool.execute` → `updateItem` | 改 `next` / `kind` / `refs` / `blockedBy` / `admission` / `basis` |
| `longhorizon_close` | `index.ts:closeTool.execute` → `closeItem` | 关闭（`note` 必填） |
| `longhorizon_status` | `index.ts:statusTool.execute` → `openItems` + `viewOf` + `renderLine` | 查读数与明细（每条带来源档与凭据） |
| 每轮注入 | `index.ts:installInject` → `inject.ts:installInject` | `agent/pre-step`，`prepend: true`，尾部追加一行读数 |
| 读盘（写前） | `store.ts:readStrict` | open / update / close 三个写工具 |
| 读盘（只读） | `store.ts:readLenient` | 注入面与 status |
| 人类会话判据 | `inject.ts:isUserSession` | 注入前：只对 `session-<uuid>` 注入，子代理（裸 uuid）跳过 |

## 5 · 边界与信任

- **能力边界 ≠ 沙箱**：本插件防的是「压缩后忘掉还剩几件事」，不防「我明明看见却选择不做」——后者只有机制能治，读数只能让它更容易被看见。
- **不越界清单**：不判断该不该做 · 不排序 · 不自动执行 · 不改别的插件的状态 · 不清理我写进去的条目（关闭要留理由，删除不存在）。
- **失败面**：
  - 写失败（磁盘/权限）⇒ 抛错给调用方，台账保持原样（原子写）。
  - 读失败（写路径）⇒ 抛错并**拒绝写**——静默以空台账继续会导致「整本被覆盖成只有刚写的那条」，这是不可逆的数据销毁。
  - 读失败（只读面）⇒ 退化空台账，**注入面绝不因台账坏而崩**。
  - 留痕失败 ⇒ 吞错返回 `false`，业务继续。
  - id 碰撞 ⇒ 拒绝登记（宁可少登记一条，不可关错条目）。
- **注入面不校验内容**：注入的是一行读数，不需要被信任；它只提示条数，不携带任何可执行指令。

## 6 · 与既有机制的关系

- **与 `AGENTS.md` §1.5**：`explicit` 的 `basis` 要引主人原话。工具**核不了**原话真假——判据只能是「会话日志里能搜到 `user/message`」。本机制只让这件事有地方落、有字段可查，不假装能替判断。
- **与压缩**：压缩会删掉旧注入，最迟一小时内（内容变或跨小时）补上；期间由压缩块的 Pending Jobs 段兜底。
- **与 `dsh-project-state`**：项目进度以 `project_*` 为准；本台账记的是「没有主、只有下一步」的长期项。同一件事不许两处都建——两个权威必然互相覆盖。
- **与 `dsh-agent-taskboard`**：任务板管有状态机的活；本台账管状态机之外的长期项。
- **与 `dsh-life-core`**：`isUserSession` 的判据是 `target.ts` 同判据的**第二份副本**（不 import 别的插件内部）。已知漂移风险，故本文件带样本集测试，改判据必须两侧同时改。

## 7 · 可证伪验收清单

| # | 可证伪命题 | 证据（单测名 / 命令 / 实测） | 状态 |
|---|---|---|---|
| A1 | 空台账时 `renderLine` 返回空串（调用方据此跳过注入） | `ledger.test.mjs`「空台账 renderLine 返回空串」 | ✔ 已实测 |
| A2 | 同会话 + 同小时 + 同内容只注入一次 | `inject.test.mjs` 去重用例 | ✔ 已实测 |
| A3 | 子代理会话（裸 uuid）不注入 | `inject.test.mjs` 样本集用例 | ✔ 已实测 |
| A4 | 读数内容变化 ⇒ 下次 pre-step 立刻带新读数 | `inject.test.mjs` 闭环用例 | ✔ 已实测 |
| A5 | `next` 为空 ⇒ 拒绝登记 | `ledger.test.mjs` 尸体样本① | ✔ 已实测 |
| A6 | 同标题未关闭 ⇒ 拒绝重复登记 | `ledger.test.mjs` 尸体样本② | ✔ 已实测 |
| A7 | 整库畸形 ⇒ `readStrict` 抛错，拒绝以空台账继续 | `store.test.mjs` 尸体样本⑥ | ✔ 已实测 |
| A8 | 写路径用严格读、只读面用宽松读（坏 JSON 下前者抛、后者空） | `store.test.mjs` 两条对照用例 | ✔ 已实测 |
| A9 | `not-admitted` + `kind=task` ⇒ 拒绝登记（工具层活体） | 2026-11-29 实调 `longhorizon_open`，返回「未登记：admission=not-admitted 不许建 task」 | ✔ 已实测 |
| A10 | `explicit` 而 `basis` 空 ⇒ 拒绝 | `ledger.test.mjs`「explicit 无 basis ⇒ 拒绝」 | ✔ 已实测 |
| A11 | `inferred` 而 `basis` 空 ⇒ 拒绝 | `ledger.test.mjs`「inferred 无 basis ⇒ 拒绝」 | ✔ 已实测 |
| A12 | update 把 `not-admitted` 的 issue 改成 task ⇒ 拒绝（绕过路径） | `ledger.test.mjs`「绕过路径」用例 | ✔ 已实测 |
| A13 | 缺 `admission` 的历史条目读成 `null` 且不丢弃 | `ledger.test.mjs`「老条目缺 admission」用例 | ✔ 已实测 |
| A14 | P3-1 正例活体：一件主人原话交办的事标 `explicit` 且 `basis` 引到原话 | 无（2026-11-29 收线时手上没有「主人原话交办且未完成」的事，跨会话原话检索也不可用） | ⚠ 待验收（缺合格样本，不是机制问题） |

## 8 · 与实现的关系

- 主实现：`src/ledger.ts`（纯逻辑）· `src/store.ts`（读写）· `src/inject.ts`（注入）· `src/index.ts`（工具面与接线）。
- 同语义副本：`inject.ts:isUserSession` 与 `dsh-life-core/src/target.ts` 同判据（有意复制，避免跨插件内部 import）。
- 未实现部分**显式标注**：本条没有「效果队列」层（决策落盘但副作用未执行的那一层）——2026-11-29 判过不做，理由与重开条件记在长时域台账 `lh-b22a2049`。

## 9 · 实践修订记录

- **2026-11-29 补写语义文档（v0.2）**
  - 语义**被补充**：新增来源档 `admission` + `basis` 与三条硬校验（`checkAdmission`）；工具层必填、纯函数层可选的分层理由（结构只能挂在必经动作上）。
  - 语义**被确认**：「读路径可退化、写路径绝不退化」在 P3 改动后仍成立（写工具仍走 `readStrict`）。
  - 语义**被修正**：原设计把来源档挂在 `dsh-agent-trigger` 上是错的——该插件九个工具全在事件层，实测四圈零调用；挂在必经动作之外的字段等于装饰。改挂 `longhorizon_open`。
  - 教训（同时回写技能 `semantic-doc-first`）：**「零语义」不等于「合适」**。选挂点时要问「这个动作我是不是每次必经」，不是问「这个对象干不干净」。
- **2026-10-15 首次实践（v0.1，无文档）**
  - 语义**被确认**：注入了执行路径的读数能改变「提前收工」行为——这条由论文与本地注入共同支持。
  - 教训：上线时只有 README、没写 `docs/semantic.md`，导致 D5（未注册）长期存在。**标准件不能因为「功能已经在跑」就跳过。**

## 10 · 未决问题

- **U1** 264 条历史条目 `admission=null`：要不要补标？倾向**不批量补**——补标需要逐条回溯来源，而多数来源已被压缩吃掉，批量填会把「不知道」伪装成「知道」。等某条被再次触及时顺手补。
- **U2** A14（P3-1 活体验收）何时能跑：需要一件「主人原话交办且未完成」的事。倾向**不造样本**——等真实交办发生时补，造一条假原话等于让机制第一次运行就建立在一句假话上。
- **U3** `longhorizon_update` 仍无 `title` 字段（记忆 `e95df06a` 记着）：改标题只能 close + 重开，会留下两条账。倾向下次动这个工具时一并加。
