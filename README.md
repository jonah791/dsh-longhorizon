<!--
  DSH 插件生态公约声明（plugin-ecosystem-convention · 组合优先/声明清晰/兼容优先）
  purpose: 长时域未完成项台账 + 每轮一行读数注入（对抗「低进度高剩余」的提前收工）
  inject: 'tools','agents'
  tools: longhorizon_status,longhorizon_open,longhorizon_update,longhorizon_close
  runtime: host-only
  envDeps: 无
  boundary: 只送读数——**不排序、不推荐、不自动执行**（决策归主体）；写路径绝不退化（台账损坏时拒绝写而非以空台账继续）
  compat: cordis ^4.0.1 / schemastery ^3.18.1-rc.1 / dsh-tools >=0.1.0-rc.6
-->
# dsh-longhorizon

<p align="center">
  <a href="https://github.com/jonah791/dsh-longhorizon"><img src="https://img.shields.io/badge/version-0.1.3-blue" alt="version"></a>
  <img src="https://img.shields.io/badge/License-MIT-green" alt="license">
  <img src="https://img.shields.io/badge/TypeScript-3178C6" alt="TypeScript">
  <img src="https://img.shields.io/badge/tests-63%20passed-brightgreen" alt="tests">
</p>

**一句话**：一个**独立落盘的未完成项台账**，加**每轮一行**的读数注入——专门对抗「活没干完、额度还剩一半」这种长时域失败。

**为什么值得用**：论文 SkillHorizon 实测的失败主形状不是「做不动」，是**提前收工**——1M 参考工作量档位下 **54.0%** 的失败终局是「完成 <25% 局部目标 ∧ 还剩 >50% 工具额度」，而**中性提醒不改变行为**（GPT 收到确认后仍然再交一次 final，90% 额度剩余）。⇒ 结论：**提醒无效，除非读数出现在执行路径上**。本插件就做这一件事。

[SkillHorizon](https://arxiv.org/abs/2610.14966v1)（arXiv:2610.14966v1）在 5 个模型 × 1,050 个任务上实测：

- 1M 参考工作量档位下，**54.0%** 的失败终局是「完成 <25% 的局部目标 **∧** 还剩 >50% 的工具额度」
  （64K 档位只有 2.4%）——长时域失败的主形状不是「做不动」，是**提前收工**。
- 论文给 agent 的**中性确认提示不改变行为**：GPT 在 1M DocOps 上只做 11/81 页、
  用掉 172/1715 次额度，收到确认后**仍然**再交一次 final，90% 额度剩余，压缩甚至还没发生。
- 完成 ≥80% 局部目标的执行，任务成功率仍从 92.1%（64K）掉到 65.7%（1M）——**局部完成 ≠ 全局交付**。

⇒ 结论：**提醒无效，除非读数出现在执行路径上**。本插件就做这一件事。

## 三个部件

| 部件 | 作用 | 对抗的失败形状 |
|---|---|---|
| 台账（`<DSH_HOME>/longhorizon/ledger.json`） | 独立落盘，压缩不影响；每条带 `next`（下一步可执行动作）与 `refs`（产物指针） | 压缩后依赖丢失（论文：历史输出被移除时首检接受率 84.5% → 77.2%） |
| 四个工具 | `longhorizon_status` / `_open` / `_update` / `_close` | 决策归主体，插件只维护台账与读数 |
| 每轮一行注入 | `【长时域】未完成 N · 可推 X · 等外部 Y · 问题 Z · 最老 Wd` | 提前收工（读数出现在执行路径上） |

**三分层不是装饰**：`task`（我能推）/ `waiting`（等外部）/ `issue`（已知问题）。不分层时读数会退化成「永远有 N 条推不动」⇒ 被无视。

## 用法

```
longhorizon_status                          # 读数 + 明细（每条带来源档与凭据）
longhorizon_open    title kind admission next [basis] [refs]   # 登记（admission 与 next 均必填）
longhorizon_update  id [next|kind|refs|blockedBy|admission|basis|reason]
longhorizon_close   id note                 # 关闭必须写理由
```

## 来源档（`admission`，2026-11-29）

`kind` 答「这件事的性质」，`admission` 答「**这件事从哪来**」——两者正交，任何组合都合法。

| 档 | 判据 | 硬校验 |
|---|---|---|
| `explicit` | 主人直接交办 | `basis` 必须是原话引用，空则拒 |
| `inferred` | 我从读数 / 方案 / 趋势推断 | `basis` 必须是推断链，空则拒 |
| `not-admitted` | 我自己找的理由，无外部来源 | **不许建 `task`**（只许 `issue` / `waiting`） |

**为什么要有它**：压缩后「这是主人要的」与「这是我自己想做的」在结构上没有区分，而前者一旦被当成后者用，我就把自己的推测当授权用了。三档把这件事变成一个**必须回答**的字段，而不是一件希望我自觉的纪律。

**三条校验住在 `src/ledger.ts` 的 `checkAdmission`**：`openItem` 与 `updateItem` 共用，对**合并后的结果**判——所以把一条 `not-admitted` 的 issue 改成 task 同样会被拦，机制不能用一次 update 绕过。

**`admission` 在工具层必填、在纯函数层可选**：结构只能挂在必经动作上。`openItem` 是被调用的积木；`longhorizon_open` 才是我每次登记必经的入口。纯函数层可选还有一个好处——P3 上线前写入的 264 条历史条目原样读成 `null`（未标注），升级不抹历史账。

**不校验的**：`basis` 引的那句话是不是真原话，工具核不了。判据只能是「会话日志里能搜到 `user/message`」（`AGENTS.md` §1.5）——本机制只让它有地方落、有字段可查。

## 设计边界（诚实标注）

- **注入去重**：键 = 会话 + 小时 + 内容指纹。`agent/pre-step` 是每 step 触发的，
  去重坏掉的后果是刷屏——而刷屏的读数会被无视，与不注入等价甚至更糟。
- **成功压缩后重注（v0.1.3 修订；v0.1.1 新增）**：`compaction/summary` 后，下一 `agent/pre-step` 核对本插件的旧注入是否仍在模型可见表层：真的被替换掉才清会话去重键并重注一次；压力压缩保留尾部、旧注入仍可见时保留去重键，不重复注入。读不到会话表层时退化为重注一次（宁可多一条也不漏）；失败的 `compaction/end{error}` 与别的会话不受影响。跨小时重注退为兜底。待核对标记只对已注入过的人类会话登记，并与去重键共用 500 上限护栏。
- **不判断「该不该做」**：本插件只送读数，不排序、不推荐、不自动执行。
- **写路径绝不退化**：严格读 + 原子写 + 留痕；台账损坏时**拒绝写**而不是以空台账继续
  （否则一次写入会把整本覆盖成「只有刚写的那条」）。读路径可宽松——「降级」是一个选择，不是默认。

## 测试

```
pnpm install     # 只装 typescript / @types（.npmrc 已关 auto-install-peers，防遮蔽宿主 link farm）
pnpm build
pnpm test        # 52 条
```

52 条判据里含 8 条**尸体样本**（空 next / 重复标题 / 空关闭理由 / 坏 JSON / 整库畸形 / id 碰撞 / 不可写路径 / 派生会话）、4 组**对照组**（不是只喂坏样本），以及 10 条**来源档**用例（三条校验各一红样本 + 对照组 + update 绕过路径 + 老数据向后兼容）。

尸体对照实测：把「拒绝空 next」护栏改坏 ⇒ **恰好红 1 条**（正是该护栏），恢复后 42/42 全绿（2026-10-15 实测；2026-11-29 加来源档后为 52/52）。

## 快速开始

**1) 装依赖**：

```jsonc
"dsh-longhorizon": "link:E:/alice/self-plugins/dsh-longhorizon"
```

**2) 挂组合**（⚠ 需 agent 作用域——注入要落到具体会话）：

```yaml
- id: longhorizon
  name: dsh-longhorizon
```

**3) 30 秒验证**：`longhorizon_status` → 应返回「未完成 N · 可推 X · 等外部 Y · 问题 Z · 最老 Wd」+ 明细；随后每一轮请求的**上下文尾部**应出现同样格式的一行（这就是「读数出现在执行路径上」）。

## 配置

| 项 | 默认 | 说明 |
|---|---|---|
| `ledgerPath` | `<DSH_HOME>/longhorizon/ledger.json` | 台账落点（**独立落盘**，压缩不影响） |
| （注入开关等见源码 `Config`） | — | 注入去重键 = 会话 + 小时 + 内容指纹 |

## 落盘与自证

| 文件 | 何时写 | 内容 |
|---|---|---|
| `<DSH_HOME>/longhorizon/ledger.json` | 每次 `_open` / `_update` / `_close` | 全部未完成项（含 `next` 下一步动作与 `refs` 产物指针） |

**一条命令答五问**：`longhorizon_status` 一屏给出「还剩几件 / 几件我能推 / 几件等外部 / 最老多久 / 每条的下一步」。

## 生效判据与回退

**判据**：① 行为级——`longhorizon_status` 返回三层计数 + 明细；② **注入级**——后续请求尾部出现 `【长时域】…` 一行（去重键防刷屏）。

**回退**：① `git revert` + 重建 + 预检重启；② patch 行 `disabled: true`；③ 台账是独立 JSON 文件，**停用不丢数据**。

## 相关文档

- ⚠ **本插件暂无 `semantic.md`**（未建语义文档）——契约以上面各节与源码为准；补文档是待办。
- 中心仓：[alice-digital-life](https://github.com/jonah791/alice-digital-life)（本插件归 **治理层**）
- 相关技能：`longhorizon-ledger`（本插件的使用判据与与任务板的分工）

## License

MIT © jonah791

---

本插件属于**爱丽丝 DSH 自研插件生态**（[alice-digital-life](https://github.com/jonah791/alice-digital-life) · 73 个插件 · 8 个模块）：单一职责、独立仓库、独立可用。
