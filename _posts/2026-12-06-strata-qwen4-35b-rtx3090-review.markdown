---
layout: single
title: "Strata + Qwen4-35B-A3B 实测：RTX 3090 跑到 116 tokens/s，能写出什么？"
sidebar:
  nav: docs
date: 2026-12-06 22:04:49 +0800
categories: [LLMs]
tags: [Strata, Qwen4-35B-A3B, Qwen, RTX 3090, 本地部署, MoE, DeepSeek Harness]
excerpt: "用 RTX 3090 24GB、Strata Balanced 和 DeepSeek Harness 跑 Qwen4-35B-A3B。短问候约 116 tokens/s，长任务交出了带音乐的艺术动画和能播放测试曲目的原生 macOS 播放器。"
description: "用 RTX 3090 24GB、Strata Balanced 和 DeepSeek Harness 跑 Qwen4-35B-A3B。短问候约 116 tokens/s，长任务交出了带音乐的艺术动画和能播放测试曲目的原生 macOS 播放器。"
cover_lines: ["Strata", "Qwen4-35B-A3B"]
cover_subtitle: "RTX 3090 · 本地编程实测"
cover_labels: ["Strata", "Qwen4-35B-A3B"]
cover_caption: ["RTX 3090 · 本地编程实测"]
classes: wide
author_profile: true
toc: true
---

[上期视频](/llms/qwen4-35b-a3b-local-gpu-review)里，我用 llama.cpp 和 SGLang 把 Qwen4-35B-A3B 跑在五套显卡配置上。这次我只留一张 **RTX 3090 24GB**，换上专门给 MoE 模型做了适配的 Strata，再接进 DeepSeek Harness，看看它能不能接手更长的开发任务。

短问候的输出阶段跑到了 **116 tokens/s**。但我更想看的是后面两个结果：让它做一段艺术风格演变动画，最后交来了一份带音乐的 MP4，还多给了一个 GIF；让它写 macOS 音乐播放器，打开后真的能点播它准备的合成样曲。两项分别等了大约 55 分钟和 1 小时，出字快不等于项目很快交付。

<div style="position: relative; width: 100%; height: 0; padding-bottom: 56.25%; overflow: hidden;">
  <iframe src="https://www.youtube-nocookie.com/embed/lm7lVl6AHts" title="AI超元域：RTX 3090 用 Strata 本地运行 Qwen4-35B-A3B 编程实测" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

如果播放器无法加载，可以[前往 YouTube 观看完整视频](https://www.youtube.com/watch?v=lm7lVl6AHts)。

---

## 为什么 24GB 显存能跑 35B 模型？

[▶ 观看对应测试：01:12](https://www.youtube.com/watch?v=lm7lVl6AHts&t=72s)

[Strata](https://github.com/niko1221/strata)是开源的本地推理项目。它不仅有自己的推理引擎，还为 Qwen4-35B-A3B 做了三档[模型包](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata)。项目文档标注的主包大小和建议显存档位如下：

| 模型包 | 文档标注大小 | 建议显存档位 |
| --- | ---: | ---: |
| Compact | 11.49 GB | 12 GiB |
| Balanced | 22.64 GB | 24 GiB |
| Ultra | 28.08 GB | 32 GiB |

这些不是简单的「2 位、4 位、6 位」三选一，表里的主包大小也不是总下载量，更不是实际显存占用。以这次的 Balanced 为例，22.64 GB 主包还要加上 11.52 GB 的 Q4 PLE 查找表；如果启用配套 MTP，还要算上可选的 0.38 GB 文件。运行时也要给缓存和其他开销留空间。

[▶ 观看对应测试：02:35](https://www.youtube.com/watch?v=lm7lVl6AHts&t=155s)

[Qwen 官方模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B#model-overview)把参数分开列：**模型主体 35B，每个 Token 约激活 3B**，另外还有 20B 的 n-gram 嵌入和 2B 的 MTP 模块。MoE 的关键是每步只选部分专家计算，但下一步可能选到别的专家，因此完整权重还是得存下来。

Strata 的做法是尽可能把常用的专家留在 GPU 显存里，其他数据放在系统内存，必要时再从 SSD 读取。这样有机会用较小的显存跑起模型，代价是如果经常需要往回搬数据，速度就会受内存和磁盘影响。本期实际跑的是 **3090 + Balanced**，没有在 12GB 卡上测 Compact；能启动和能不能顺畅跑完长任务，是两回事。

---

## 我的配置：RTX 3090、Balanced 和 512K 窗口

[▶ 观看对应测试：03:47](https://www.youtube.com/watch?v=lm7lVl6AHts&t=227s)

用 3090，是因为它的 24GB 显存正好对上 Balanced 的建议档位，不必为了这次测试换成 32GB 以上的卡。环境还配了 **64GB 系统内存**和 **100GB NVMe SSD 空间**。我让 AI Agent 帮忙部署，视频里没有逐条演示安装命令。

[▶ 观看对应测试：04:47](https://www.youtube.com/watch?v=lm7lVl6AHts&t=287s)

我把总上下文窗口设为 **512K**，最大输出额度 32K、输入预算 480K，Harness 设在约 464K 时提前压缩历史。选用 Q4 PLE，搭配 MTP，推理强度设为 High。这里的 **512K 是配置值**，不是说实测把窗口跑满了，也不是 24GB 卡在任何任务上都能以同样的速度处理这么长的输入。

---

## 短问候与质数题：116 和 114 tokens/s 怎么看？

[▶ 观看对应测试：05:38](https://www.youtube.com/watch?v=lm7lVl6AHts&t=338s)

接进 DeepSeek Harness 后，我先发了句问候。这次约 4 秒响应，界面显示输出阶段平均 **116 tokens/s**，上下文占用只有 2%。这个数字适合说明短请求的生成速度，不代表下面两个长任务的速度。

[▶ 观看对应测试：06:07](https://www.youtube.com/watch?v=lm7lVl6AHts&t=367s)

然后拿上期那道 Python 题热身：不用第三方库，写程序找出 **179,424,673 是第几个质数**。这次 **1 分 41 秒**给出了代码，界面显示输出阶段平均 **114 tokens/s**。

我把代码交给 ChatGPT 审阅，它给了 **94 分**，在这几份解法的模型评分中排第一。这是对代码的审阅结果，和运行代码计时、验证边界条件是两回事，也不能用来证明 Strata 比 llama.cpp 或 SGLang 更准确。

---

## 艺术风格演变动画：等了 55 分钟，交来 MP4 和 GIF

[▶ 观看对应测试：06:52](https://www.youtube.com/watch?v=lm7lVl6AHts&t=412s)

第二项是我在[官方 API 实测](/llms/qwen4-35b-a3b-coding-review)里用过的题：做一段目标时长 **15 秒**的艺术风格演变动画。这次我新开会话，让模型通过 Harness 配环境、做动画并渲染成片，没把它当原生视频模型直接出片。

[▶ 观看对应测试：07:38](https://www.youtube.com/watch?v=lm7lVl6AHts&t=458s)

大约 **55 分钟**后，打开 MP4 不仅能看画面，还能听到配乐。画风变了，猫这个主体仍然认得出来。它还额外给了一份我没要求的 GIF，打开就能看动效，但没有声音。

完成时界面显示 **107 tokens/s**、约 **340 万累计 Token**，当时的上下文占用是 **27%**。累计量是任务过程中多轮交互的统计，不能把它读成模型一次生成了 340 万 Token，也不能拿它推算单轮上下文或实际生成时长。

---

## 原生 macOS 音乐播放器：自己准备样曲，也能真的播放

[▶ 观看对应测试：09:19](https://www.youtube.com/watch?v=lm7lVl6AHts&t=559s)

第三项也是以前用官方 API 做过的题：开发一款原生 macOS 音乐播放器。模型仍然通过 3090 上的 Strata 推理，等了约 **1 小时**。完成时界面显示平均 **106 tokens/s**、累计约 **1,000 万 Token**，当时的上下文占用为 **32%**。

[▶ 观看对应测试：09:50](https://www.youtube.com/watch?v=lm7lVl6AHts&t=590s)

打开应用后，我先点进歌曲列表，选了几首模型自己准备的合成曲目，确实能听到声音。然后切到专辑、歌手和播放列表，各个页面都能打开。应用也提供了导入音乐和新建播放列表的入口；这次主要验证的是打开、浏览和播放样曲，没有逐项跑完导入和播放列表的验收。

我更喜欢这次交付的完成度。最实用的细节就是那些**合成样曲**：拿到应用后不用先找音乐文件，点开就能测播放。这是我对这两次交付的观感，不是同条件下的 API 与本地方案对照测试。

---

## 这次实测说明了什么？

我原本想弄清楚的是，一张 3090 跑 35B 级别的 MoE 模型，到底只是能开个聊天窗口，还是能在代码 Agent 里做完一个项目。这次跑出来的动画和播放器，让我看到了后者。选机器时，我会先看能不能稳定完成自己的任务，再看每秒输出多少 Token；长任务还有环境配置、工具调用和渲染，光看解码速度不够。

这期实测的是 **RTX 3090 + Strata Balanced + DeepSeek Harness** 这一整套组合。上期的量化、推理后端和部分题目与这次不同，所以这些结果不能直接换算成 Strata 的加速倍数。如果也有 24GB 显卡，Balanced 是值得试的一档。可以先用短任务确认能稳定出结果，再用一个带多轮工具调用的真实开发任务，看看等待时间和交付质量是否合适。
