---
layout: single
title: "Google Antigravity 进阶实战：用一款海战游戏讲清 Rules、/plan、/grill-me、Boost、Teamwork 和 /goal"
sidebar:
  nav: docs
date: 2026-11-27 22:05:43 +0800
categories: [AIAgents]
tags: [Antigravity, AI编程, 海战游戏, 多Agent]
excerpt: "用海战游戏演示 Google Antigravity 的六个进阶用法：把项目约定拆成三种 Rules，用七个问题澄清检查点恢复，再启动重复扣血排查、战斗复盘协作和目标执行。视频展示了计划与任务进展，没有等到最终验收。"
description: "用海战游戏演示 Google Antigravity 的六个进阶用法：把项目约定拆成三种 Rules，用七个问题澄清检查点恢复，再启动重复扣血排查、战斗复盘协作和目标执行。视频展示了计划与任务进展，没有等到最终验收。"
cover_lines: ["Google", "Antigravity"]
cover_subtitle: "海战实战 · 从规则到验收"
cover_labels: ["Rules", "计划", "多 Agent"]
cover_caption: ["海战实战 · 从规则到验收"]
classes: wide
author_profile: true
toc: true
---

给海战游戏加一个「从检查点重试」，听起来像是多放一个按钮。真要做，第一件事是决定玩家沉船后恢复多少血。然后还得问：已经击沉的敌舰要不要回来？增援计时怎么算？Boss 打到一半，重试后从哪个阶段开始？

这期我拿之前做过的海战游戏，试了 Google Antigravity 的六种用法。从怎么写项目规则，到怎么让它提问、排查故障和分工。最值得保留的是那轮七个问题的需求澄清：恢复逻辑写错了，代码即使能跑，也可能不是我要的玩法。

<div style="position: relative; width: 100%; height: 0; padding-bottom: 56.25%; overflow: hidden;">
  <iframe src="https://www.youtube-nocookie.com/embed/mXH0yF5bZtw" title="AI超元域：Google Antigravity 六个高级用法实战" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

如果播放器无法加载，可以[前往 YouTube 观看完整视频](https://www.youtube.com/watch?v=mXH0yF5bZtw)。

---

## Rules：把项目约定拆成三份

[▶ 观看对应测试：01:08](https://www.youtube.com/watch?v=mXH0yF5bZtw&t=68s)

我先让 Antigravity 列出这个项目的三份规则。第一份始终启用，约定改代码前先读项目说明，确认实际引擎版本和运行入口；有多个 Agent 时，要说清楚各自改哪些文件。以前的讨论只拿来找线索，不能替代当前代码。

[▶ 观看对应测试：02:20](https://www.youtube.com/watch?v=mXH0yF5bZtw&t=140s)

第二份是战斗与恢复规则，由模型根据任务决定是否加载。碰到炮弹伤害、敌舰增援或检查点恢复，就先理清开火、命中、扣血、奖励和状态恢复的调用关系。第三份用文件匹配触发，接触引擎脚本、场景或资源时才加载，提醒它先查实际引用，再改资源，尽量保留已有标识。

[Google 的 Rules 文档](https://antigravity.google/docs/rules-workflows/)把这三种触发写成 `always_on`、`model_decision` 和 `glob`。我会把每次都必须遵守的要求放进第一份，细节留给后两份。规则能让后续任务有共同依据，但不能代替检查代码和测试。

---

## /plan：先审检查点方案，再决定是否开工

[▶ 观看对应测试：03:09](https://www.youtube.com/watch?v=mXH0yF5bZtw&t=189s)

我让它为海战游戏设计死亡重试和检查点恢复。这个改动会牵涉多个模块，我先用 `/plan` 看它打算怎么做。视频里，Antigravity 产出了一份可以点开审查的计划，也可以切换模型来复核。看完觉得没问题，再让它执行。

计划阶段值得问的一件事是：哪些状态要恢复到检查点，哪些要继续保留？如果计划没说清这点，先别急着审批。它列出的步骤再详细，也不能替你决定游戏规则。

---

## /grill-me：让它逐个问清七个玩法决定

[▶ 观看对应测试：04:07](https://www.youtube.com/watch?v=mXH0yF5bZtw&t=247s)

我把 `/plan` 和 `/grill-me` 一起用，要求它先读代码和文档，能确定的自己查，真正要我做决定的再问。每次问一个问题，给推荐选项，也说明选了之后会改变什么。[Google 的用法指南](https://antigravity.google/docs/learn/prompting/)也给出了 `/plan /grill-me` 的组合。

[▶ 观看对应测试：05:06](https://www.youtube.com/watch?v=mXH0yF5bZtw&t=306s)

第一个问题就是沉船或手动重试时，船体血量按什么规则恢复。我看到三个可选答案，也可以手动输入。接着又过了敌人重生、增援计时、Boss 阶段、奖励等细节。一共回答了七个问题，Antigravity 再据此整理开发计划。我希望它把结论写成一张状态恢复表，这样写代码和验收时看的是同一套规则。

---

## Boost：排查「一次命中可能扣两次血」

[▶ 观看对应测试：06:07](https://www.youtube.com/watch?v=mXH0yF5bZtw&t=367s)

这个问题我不想直接扔一句「修好它」。我让 Boost 先判断能不能复现，再分别检查碰撞回调和命中事件。如果无法复现，就给一套最小诊断方案，别看到两处相似代码就认定找到了原因。

录制中，我从界面点开了正在分析代码的子 Agent；视频没有展示故障已复现或修复通过。[Boost 官方说明](https://antigravity.google/docs/boost/)把它定位在需要多轮推敲的难题上。对这种现象明确、原因还不清楚的 Bug，我会用它找证据，不把它当成日常改代码的默认入口。

---

## Teamwork：让事件采集、复盘页面和验收按阶段交接

[▶ 观看对应测试：07:00](https://www.youtube.com/watch?v=mXH0yF5bZtw&t=420s)

这次我给它的是战斗记录与复盘子系统。要先定义开火和命中记录，再接入真实游戏事件，接着做本地复盘页面和主题切换，最后用游戏运行实际产生的数据走通一次端到端验收。页面能显示示例数据，不代表它已经接上游戏。

[▶ 观看对应测试：08:08](https://www.youtube.com/watch?v=mXH0yF5bZtw&t=488s)

Teamwork 先让我确认用途等细节，再把工作派给不同的子 Agent。我展开看了主 Agent 发过去的任务说明和正在改的文件，也看到一个子任务完成。这里展示的是分工和进展，没看到整个系统跑通。[官方文档](https://antigravity.google/docs/teamwork/)强调的是按里程碑推进、有独立审查的项目。像复盘系统这样有明确交接关系的功能，比一个小补丁更适合用它。

---

## /goal：把「做到哪儿算完成」写进任务

[▶ 观看对应测试：08:46](https://www.youtube.com/watch?v=mXH0yF5bZtw&t=526s)

最后我回到检查点重试，把验收条件直接交给 `/goal`：按状态恢复表实现；连续重试不能重复生成敌人，也不能叠加计时器；没有验证的项目不许标成通过。

[Google 的命令说明](https://antigravity.google/docs/slash-commands/)把 `/goal` 的用途定义为围绕目标持续执行并验证。视频里我发出了任务，没有等它跑完。这个片段能说明怎么交代目标，不能证明检查点问题已经解决。

---

## 我会怎么选

平时开发，我会先把反复出现的约束写成 Rules。改动跨模块，先走 `/plan`；需求里夹着血量、敌人重生这类需要人拿主意的问题，就先加 `/grill-me`。遇到原因不明的故障用 Boost 找证据；有多个阶段和明确交接的功能再上 Teamwork。等验收条件写得够具体了，才适合把任务交给 `/goal` 往下跑。

这期没有做同任务的耗时、Token 或成本对照，也不是 Antigravity 与 Codex、Claude Code 的胜负赛。对我最有用的一步，并不是再起几个 Agent，而是在开始写代码之前，把「重试之后到底应该发生什么」问清楚。
