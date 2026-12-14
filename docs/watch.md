# 协议④ · 定时轮询（优化需求 issue → 建卡）

**触发**：Cola 本机定时任务，每日 8、10、12、14、16、18、20 点（Asia/Shanghai）。定时会话没有历史上下文，本文件即全部依据。

**输入**：`alongor666/chexian-api` 的 open issue，label `优化需求`。拉取用本机 `gh`（已登录 alongor666），不走页面 `/api/feedback/queue`（要登录态）。

## 每轮步骤

1. **筛新**：`gh issue list --repo alongor666/chexian-api --label 优化需求 --state open --limit 30 --json number,title,body,createdAt,url`；剔除 state 文件 `~/.cache/flint-watch/state.json` 里已记编号、以及卡内已登记 `来源 issue` 的编号。**无新 → 静默结束，不推任何消息。**
2. **防重**：读 `REGISTRY.md` 全表 + grep 关键词。语义同源 → 不建新卡，在既有卡追加「补充录入」段（原话 + 日期），告知 owner 并到 NNN。
3. **建卡**：`cards/NNN-slug.md`（下一个三位号），照录入协议卡模板；卡头加 `- 来源 issue: #NNNN`；原文逐字保留；状态 `clarifying`；`REGISTRY.md` 加一行。worktree 内改、直推 main。
4. **先探后问**：原文、上下文、目标仓公开信息能定的字段（目标仓、类型）直接定并写依据；剩下的真分叉（目标仓归属、业务口径、范围边界）整理成 AUQ：≤4 题、每题 2–4 互斥选项、推荐置首。
5. **停在录入**：卡停 `clarifying`，把卡号、一句话归类、AUQ 问题推给 owner。更新 state（记编号 + 时间）。

## 停点（都要 owner 拍板，本轮不做下一步）

| 停点 | 触发 | 之后才做的事 |
|------|------|--------------|
| 录入 | 建卡后 | 推卡号 + AUQ 问题；owner 答 → 回填「澄清」段、转 `discussed` |
| 探索 | owner 说「确认 NNN」 | 只读目标仓，写到 PR 实施方案深度，追加「探索 #1」，结论贴回原 issue 评论，转 `scouted` |
| 开工 | owner 说「开工 NNN」 | 标准流程 9 步双闸，做到可合并就绪停手，合并权在 owner |

## 边界

- 只写 flint 仓（卡片、REGISTRY、协议文档）。不碰 chexian-api 任何文件、分支、标签。
- issue 上只在「探索」停点之后贴探索结论评论；建卡阶段不写评论。
- 缺陷型 issue 同样建卡，类型标缺陷，走同一流程。
- 同一 issue 只建一张卡：游标两处记（卡头 `来源 issue` + state 文件）。
- gh 不可用或鉴权失败：推一条简短报错，不重试，不改 state。
