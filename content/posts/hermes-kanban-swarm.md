---
title: "Hermes Agent 的 kanban swarm：一条命令拉起多智能体任务图"
date: 2026-12-16T21:00:00+08:00
tags: ["hermes-agent", "kanban", "multi-agent"]
author: "ixiaobai00"
---

假设你要让几个 agent 并行查资料、写方案、做验收，再合成一份稿子。常见做法是自己写个循环去派活、等结果、判失败重试，最后得到一个只有你读得懂的调度器。Hermes Agent 的 `hermes kanban swarm` 换了条路：不新增调度器，只往既有的 Kanban 内核里写一张任务图，派发、重试、依赖门控和审计日志全部复用现成机制。源码 `hermes_cli/kanban_swarm.py` 的 docstring 写得很直白：Deliberately no second scheduler。

## 先把版本对齐

这条命令在 v0.15.0（tag `v2026.5.28`，2026-05-28 发布）引入，发布说明原话是 "`hermes kanban swarm` creates a full Swarm v1 graph in one command — root, parallel workers, gated verifier, gated synthesizer, shared blackboard"。v0.16.0 的 GitHub Release 标题是 `Hermes Agent v0.16.0 (2026.6.5) — The Surface Release`，对应 tag `v2026.6.5`，发布时间戳为 2026-06-06 UTC。它的正文里 swarm 一次都没出现，Kanban 部分只提了 goal_mode 卡片、default_assignee、per-profile 并发上限这类更新。

所以选题里写的「v0.16 的 kanban swarm」版本对不上。v0.16 及以上版本当然能用它，但它属于 v0.15；从 v0.15 到 v0.16，和 swarm 沾边的提交只有一条，内容还是换 skill 名称。

引入提交是 `3ee7a55`，2026-05-19 合入，3 个文件 +451 行。原始 PR #26791 来自 @Niraven，由 maintainer 经 PR #28443 salvage 合入。截至 2026-12-16，最新稳定版是 v1.0.4（2026-12-14 发布），最新 canary 为 canary.20261216T064443Z-v1.0.4。本文用到的参数与输出格式，按本机 v0.23.3 的 `hermes kanban swarm --help` 与源码核对。

## 拓扑长什么样

```
planning root（立即 done，当黑板用）
 ├─ worker 1  (ready)
 ├─ worker 2  (ready)
 ├─ worker N  ...
 └─ verifier   (todo，等所有 worker done)
      └─ synthesizer (todo，等 verifier done)
```

root 卡标题默认是 `Swarm: <goal 首行前 80 字符>`，创建时先是 blocked，同一个写事务里用 CAS 翻成 done，summary 固定为 "Swarm topology planned; root remains the shared blackboard."。每个 worker 以 root 为 parent，状态直接 ready，可以并行被 dispatcher 领取。verifier 的 parents 是全部 worker id，synthesizer 的 parent 是 verifier。worker 没全完，verifier 就一直是 todo；verifier 没过门，synthesizer 不会动。

整张图在单个 `kb.write_txn` 里写完再提交，提交之后才 `recompute_ready`。dispatcher 和 dashboard 读到的要么没有这个 swarm，要么是完整的图。

verifier 卡默认标题 `Verify swarm outputs`，硬编码加载 `requesting-code-review` skill，body 要求证据充分时以 `metadata {"gate": "pass"}` 收尾，证据不够就带着缺什么去 block。synthesizer 卡默认标题 `Synthesize swarm outputs`，硬编码加载 `humanizer`。这个 skill 初版写的是 `avoid-ai-writing`，PR #34337 在 2026-05-29 换成了自带的 humanizer。

为什么重要：门控靠的是 Kanban 的父子依赖边，不是调度器里的状态字段。重启、超时重排、block 之后再 unblock，走的都是看板原有路径，你不用给 swarm 另写一套恢复逻辑。

## 黑板就是 root 卡上的评论

swarm 之间共享状态没有新表。约定是在 root 卡下发 JSON 评论，前缀固定 `[swarm:blackboard] `，payload 形如 `{"key": ..., "value": ...}`。`latest_blackboard()` 合并所有带前缀的评论，同一个 key 后写覆盖先写，同时把胜出值的作者记进 `_authors`。建图时会自动写一条 `key="topology"`，内容是 root、workers、verifier、synthesizer 的 id 以及 goal。

为什么重要：worker 之间不需要点对点消息，复盘时翻 root 卡评论就能看出某个结论是谁在什么时候覆盖的。`--idempotency-key` 同样靠这条 topology 记录恢复：key 命中已有 root，直接取回各卡 id，不再重复建图。

## 跑一遍

```bash
hermes kanban swarm "为支付服务写一份多区域容灾方案" \
  --worker researcher:资料与版本核验 \
  --worker architect:方案设计 \
  --worker sre:上线步骤 \
  --verifier reviewer \
  --synthesizer writer \
  --idempotency-key payment-dr-v1 \
  --json
```

`--worker` 的格式是 `PROFILE:TITLE[:SKILL,SKILL]`，按冒号最多切三段，第三段按逗号拆 skill，参数可重复。`--verifier` 和 `--synthesizer` 必填，其余可选参数为 `--tenant`、`--priority`、`--created-by`、`--idempotency-key`、`--json`。带 `--json` 输出 root_id、worker_ids、verifier_id、synthesizer_id 四个字段，方便脚本接着处理；不带就打印四行摘要。

运行前先确认这几个 profile 已经存在，swarm 只负责建卡，不会替你建 profile。建完之后 dispatcher 定时扫 ready 列，按 profile 的空闲并发度领卡。每次 claim 起一个独立子进程 `python -m hermes_cli.kanban_worker_client`，把这个 claim 交给该 assignee 的本地 profile owner（gateway）跑这一轮，子进程自己不起 agent，只等回执；`HERMES_KANBAN_TASK` 这类环境变量随客户端环境传进这一轮。早期版本起的是 `hermes -p <assignee> chat -q`，v0.23.3 已经换掉。worker 拿到的就是普通 Kanban 任务，必须以 `kanban_complete`、`kanban_request_review` 或 `kanban_block` 收尾，否则会被记成 crashed / protocol violation。Kanban 本身是单主机设计，SQLite 在本地，多机共享看板不在支持范围内。

## 四个坑

1. 官方文档示例写的是 `--workers researcher,architect,sre`，但 `kanban_parser.py` 里只有可重复的 `--worker`，v0.23.3 的 `hermes kanban swarm --help` 也找不到 `--workers`。照文档抄会直接报参数错误。
2. issue #34273（2026-05-29 开，至今 Open，P3/comp/cli）指出 verifier 和 synthesizer 的 body 与 skills 是硬编码的，没法换成别的验收方式。想自定义只能绕开命令，用 `kb.create_task()` 自己拼图。
3. 版本漂移快，语法以本地 `hermes kanban swarm --help` 为准，本文基于 v0.23.3。
4. 别拿它当 `delegate_task` 用。后者是单会话里的子代理，结果回到父上下文；swarm 的卡是持久的，能跨重启，能 block 后再 unblock 重跑。

## 题外话

这套东西舒服的地方在于它没有发明新概念。任务图、依赖边、评论、重试看板里全都有，swarm 只是把「一主多副加验收」这种常见排法拉进一个事务里写下去。下次要给几个 agent 分工，先想清楚你要的是一张能审计的卡，还是一段只活在这个会话里的回调。
