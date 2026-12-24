# 协议④ · 定时轮询（优化需求 issue → 建卡）

**触发**：Cola 本机定时任务，每日 8、10、12、14、16、18、20 点（Asia/Shanghai）。定时会话没有历史上下文，执行前同步读取 [`AGENTS.md`](../AGENTS.md)（会话隔离与公开仓红线）与 [`intake.md`](intake.md)（查重、建卡、卡模板与澄清方式）；任一协议文件缺失或不可读时报错停机，不凭记忆写入。

**输入**：私有仓 `alongor666/chexian-api` 的 open issue，label `优化需求`。拉取用本机 `gh`（已登录 alongor666），不走页面 `/api/feedback/queue`（要登录态）。**本仓公开、来源仓私有**，issue 标题、正文与元信息写入本仓前必须先过 [`AGENTS.md`](../AGENTS.md)「公开仓红线」脱敏边界。

## 每轮步骤

1. **筛新**：`gh issue list --repo alongor666/chexian-api --label 优化需求 --state open --limit 30 --json number,title,body,createdAt,url`；剔除 state 文件 `~/.cache/flint-watch/state.json` 里已记编号、以及既有卡中已登记 `来源 issue` 的编号。**无新 → 静默结束，不推任何消息。**
2. **查重与零成本先探**：按 [`intake.md`](intake.md) 检索 `REGISTRY.md` 判语义同源，并利用原文与目标仓公开信息先定可确定字段（目标仓、类型等）。
3. **并卡或建卡**（按 [`AGENTS.md`](../AGENTS.md) 会话隔离铁律在独立 worktree 修改，只提交点名文件；写入前须过公开仓脱敏边界——**仅已符合公开仓红线的内容可逐字保留**，含真实敏感记录、PII/提交人实名账号、生产地址、凭据/token、真实保单/赔案号或 >10 行代码原文时禁止拷入公开卡，只留脱敏要点与 `来源 issue: #NNNN` 指针）：
   - 语义同源 → 不建新卡，在既有卡追加「补充录入」段（符合脱敏边界的原话或脱敏要点 + 日期）并补记该 `来源 issue: #NNNN`，告知 owner 已并入 NNN；
   - 非同源 → 照 [`intake.md`](intake.md) 卡模板建 `cards/NNN-slug.md`，卡头加 `- 来源 issue: #NNNN`，正文写入经脱敏边界核验后的原文（已脱敏才逐字保留，否则写脱敏要点并注明原始细节留私有来源 issue），状态 `clarifying`，`REGISTRY.md` 加一行。
4. **整理待决项并停在录入**：仅针对探不明的真分叉整理待确认问题（方式见 [`intake.md`](intake.md)），不硬凑多余选项；卡停 `clarifying`，把卡号、一句话归类与待确认问题（或并卡结果）推给 owner。确认写入与推送完成后更新 state（记编号 + 时间）。

## 停点（都要 owner 拍板，本轮不做下一步）

| 停点 | 推进前提（本轮止于录入，不自动越过） | 后续入口 |
|------|--------------------------------------|----------|
| 录入 | 建卡/并卡后推给 owner 澄清；未回复停 `clarifying` | [`intake.md`](intake.md) |
| 探索 | owner 明确确认探索该卡后执行（探索结论回贴原 issue 评论） | [`scout.md`](scout.md) |
| 开工 | owner 明确授权开工该卡后执行（复用原 issue 不另建；至可合并就绪停手） | [`build.md`](build.md) |

## 边界

- **最小写权限**：定时轮询只写 flint 仓的 `cards/` 与 `REGISTRY.md`（及本机 `~/.cache/flint-watch/state.json`）；**不得修改协议文档**，不碰 `chexian-api` 任何文件、分支、标签。
- **私有源 → 公开卡脱敏硬边界**：绝不把私有仓 issue 中的真实敏感记录（保单/赔案明细、PII/提交人实名账号、生产地址、凭据/token、附件原文或 >10 行代码原文）原样拷入公开卡；仅已符合公开仓红线的需求表述可逐字保留，其余只留 `来源 issue` 指针或脱敏要点。
- issue 上只在「探索」停点之后且具备外部写入授权时贴探索结论评论；建卡阶段不写评论。
- 缺陷型 issue 同样建卡，类型标缺陷，走同一流程。
- 同一 issue 只处理一次（新建或并卡均需两处记游标：卡内 `来源 issue` + state 文件）。
- `gh` 不可用/鉴权失败、state 文件读写或解析失败、或所需协议文件缺失时：推一条简短报错，不重试、不写卡、不改 state。
