---
layout: single
title: "Claude Opus 5.6 抢先实测：用一天做出一款能通关的 Unity 3D 游戏"
sidebar:
  nav: docs
date: 2026-12-08 18:35:24 +0800
categories: [LLMs]
tags: [Claude Opus 5.6, Claude Code, Unity, AI编程, 游戏开发]
excerpt: "我用 Claude 做了一款可通关的 Unity 海岛游戏，从飞车起降、鹈鹕载人骑行，到背单词解锁关卡，再用传送门送人质回家。Opus 5.6 是视频里的暂称，本次试玩未启用 NPC 大模型。"
description: "我用 Claude 做了一款可通关的 Unity 海岛游戏，从飞车起降、鹈鹕载人骑行，到背单词解锁关卡，再用传送门送人质回家。Opus 5.6 是视频里的暂称，本次试玩未启用 NPC 大模型。"
cover_lines: ["Claude", "Opus 5.6"]
cover_subtitle: "一天做出可通关的 Unity 游戏"
cover_labels: ["Claude Opus 5.6"]
cover_caption: ["一天做出可通关的 Unity 游戏"]
classes: wide
author_profile: true
toc: true
---

我以前常拿「鹈鹕骑自行车」考编程模型。这次我把题目改了一点：鹈鹕不光得骑，玩家还得能坐到后座上，让它把人载到下一关。再往后，玩家要拿起游戏里的手机，背完单词、通过测验，才能继续救人。

我用 Claude 花了一天做这个 Unity 3D 游戏。以前会分开测的飞车、鹈鹕、海上追逐和黑洞特效，这次连成了一条能从开场玩到结尾的任务线。对我来说，这比单看每个场景能不能生成，更能看出 AI 写出来的功能能不能接在一起。

<div style="position: relative; width: 100%; height: 0; padding-bottom: 56.25%; overflow: hidden;">
  <iframe src="https://www.youtube-nocookie.com/embed/wL3a7j_8ggU" title="AI超元域：Claude Opus 5.6 抢先实测，Unity 海岛游戏完整试玩" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

如果播放器无法加载，可以[前往 YouTube 观看完整视频](https://www.youtube.com/watch?v=wL3a7j_8ggU)。

## 先说版本：Opus 5.6 是这期视频的暂称

[▶ 观看对应测试：02:13](https://www.youtube.com/watch?v=wL3a7j_8ggU&t=133s)

录制时，我已经体验到这次灰度将近一个月。视频沿用社区的叫法，暂时称它为 **Claude Opus 5.6**。截至 12 月 8 日，[Anthropic 的 Opus 产品页](https://www.anthropic.com/claude/opus)和[官方模型目录](https://platform.claude.com/docs/en/about-claude/models/overview)列出的公开 Opus 仍是 5.5，不能把我用的暂称当成正式型号，也没有依据给这个灰度版本报 API 价格。

我在视频里让 Claude 不联网、不调用工具，回答 Karpathy 在 2026 年 5 月去了哪里。它给出的答案是 Anthropic。我把这当作观察灰度变化的线索，不把一道问答当成验证模型身份的方法。真正值得看的还是接下来的游戏。

## 一上岛，先听环境音，再看机器狗会不会跟上

[▶ 观看对应测试：03:30](https://www.youtube.com/watch?v=wL3a7j_8ggU&t=210s)

刚进游戏，我先把音量调高。能听见海鸟、昆虫，还有远处的海浪。切换第三人称后，能直接看到机器狗就跟在身后。走进建筑物，门可以被破坏，场景不只是摆在那里给人看的。

这次没有拿到 Colab 的 H100 或 A100 算力，所以我录的是**不启用 NPC 大模型**的版本。后面看到的机器狗跟随、上车、下车等待和过关行为，都来自这一版实际试玩；这段演示没有验证接入模型后的 NPC 决策效果。

---

## 特斯拉飞车：有上车、起飞，也有完整的落地过程

[▶ 观看对应测试：04:48](https://www.youtube.com/watch?v=wL3a7j_8ggU&t=288s)

走到飞车旁边，镜头给了一个特写，车门打开，角色和机器狗先后上车。起飞时不同位置会出现喷气特效，车在空中还能做一圈旋转。

我更喜欢降落那段。可以先看外部特写，再切进第一人称，从车里看着飞车落地。机器狗坐在副驾驶，落地后它先跳出去，在车旁等我。单做一个飞车模型不难看出水平，真正让我多看了几眼的是，车、镜头和跟随角色在这一段没有各演各的。

---

## 换上快艇：从驾驶台直接开到下一处登陆点

[▶ 观看对应测试：06:02](https://www.youtube.com/watch?v=wL3a7j_8ggU&t=362s)

从车旁走到码头，按 E 上艇。切视角能看到机器狗站在船尾，回到驾驶位能看见仪表、按钮和方向盘。船开起来后有追逐事件，处理完来袭的船只，可以继续开到目的地并上岸。

上岸后我又回头看了机器狗，它仍然跟着，还会坐下来。这个小动作把一段驾船展示接回了地面任务，也让人容易看出：跟随功能没有停在第一次切换载具之前。

---

## 鹈鹕骑自行车：我坐在后座，机器狗在后面追

[▶ 观看对应测试：07:11](https://www.youtube.com/watch?v=wL3a7j_8ggU&t=431s)

上岸之后就碰到了鹈鹕。以前做 SVG 测试，我主要盯着它长得像不像、脚有没有在踩踏板。这次按 E 就能坐进后座。第一人称离得近，能看见羽毛；切到第三人称，能看到整个角色确实坐在自行车后面。

路上遇到摩托车追来，鹈鹕没有变回一个只能展示的模型：它继续载我沿路线前进，机器狗也跟在后面。骑行声在这段反倒有点大，我录的时候特意把音量调低了。能玩起来，不代表每个音效都已经调好。

---

## 游戏里打开一部手机，背完单词才能过关

[▶ 观看对应测试：08:34](https://www.youtube.com/watch?v=wL3a7j_8ggU&t=514s)

捡到手机后，游戏里弹出一个仿 iPhone 的背单词界面。我点进「学 10 个新单词」，从 harbor 开始，可以听发音、翻卡片看中文，再切到 rescue、island、pelican 等词。做完一轮还不能直接走，得再答选择题和听力题。

我全答对后点了解锁，手机才显示下一处目的地。这一段是我整次试玩最想留下的细节：如果把背单词界面单独截出来，它像个小应用；放回游戏里，学完、考试、解锁的位置都能对上，前一个操作真的会改变下一关。

---

## 把人质带出来，再打开传送门送他们回家

[▶ 观看对应测试：09:55](https://www.youtube.com/watch?v=wL3a7j_8ggU&t=595s)

根据手机上的目的地赶过去，进入建筑后按 E 释放人质。机器狗也跟了过来。我带着人质走到空地上，任务接下来才切到传送。

[▶ 观看对应测试：10:49](https://www.youtube.com/watch?v=wL3a7j_8ggU&t=649s)

切回第一人称，角色掏出装置，传送门展开。人质先进去，我跟进去后看到黑洞、土星和一段隧道，出来时已经到了人质原先的小岛。到达后还有人物互相拥抱庆祝的动作，这条营救线到这里才算真的有了结尾。

[▶ 观看对应测试：11:47](https://www.youtube.com/watch?v=wL3a7j_8ggU&t=707s)

通关后也没有立刻切成黑屏。我还能走进木屋、看岸边的独木舟，跳到石头上看远处海面，机器狗也会跟进屋。这个小岛既是结尾的场景，也是玩家还能走动探索的地方。

## 这次我更看重能不能从头玩到尾

和我以前用 Opus 5.5、Fable 5.2 做的演示相比，这次最让我满意的是功能之间的衔接。飞车落地后还能换艇，鹈鹕把我送到能触发手机关卡的位置，考试解锁的又真是下一步要去的地方。少接好一个环节，玩家就有可能走不到结尾。

试玩时我没感觉到明显发热，也没听到风扇猛转，但我没有记录帧率、功耗或做三款模型的同条件对跑。这里能说的是，我用这套 Claude 工作流做出了一款能通关的 Unity 游戏。至于接入 NPC 模型后，机器狗和其他角色会不会做出更好的决策，那要留到下一次打开模型、用同一段关卡对照跑。
