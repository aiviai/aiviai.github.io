---
layout: single
title: "Qwen4-35B-A3B 本地部署实测：从 RTX 3060 到 RTX 5090，五套配置跑同一道题"
sidebar:
  nav: docs
date: 2026-12-05 21:46:47 +0800
categories: [LLMs]
tags: [Qwen4-35B-A3B, Qwen, 本地部署, RTX 3060, RTX 5090, llama.cpp, SGLang, DeepSeek Harness]
excerpt: "把 Qwen4-35B-A3B 跑在五套 NVIDIA 配置上，用同一套 DeepSeek Harness 测 Python 质数题和黑洞自行车 SVG。单张 RTX 3060 跑动画用了 77 分钟，RTX 5090 用了 9 分 46 秒，但快不代表交得完整。"
description: "把 Qwen4-35B-A3B 跑在五套 NVIDIA 配置上，用同一套 DeepSeek Harness 测 Python 质数题和黑洞自行车 SVG。单张 RTX 3060 跑动画用了 77 分钟，RTX 5090 用了 9 分 46 秒，但快不代表交得完整。"
cover_lines: ["Qwen4-35B-A3B"]
cover_subtitle: "本地部署 · 五套显卡配置"
cover_labels: ["Qwen4-35B-A3B"]
cover_caption: ["本地部署 · 五套显卡配置"]
classes: wide
author_profile: true
toc: true
---

上期[用官方 API 跑了六个编程案例](/llms/qwen4-35b-a3b-coding-review)。这次我把 Qwen4-35B-A3B 放到五套显卡配置上，想看看手上只有一张 RTX 3060，究竟能不能用它做点实际的开发。

我给每套配置出了同一道 SVG 题：让鹈鹕、渡渡鸟和几维鸟在黑洞吸积盘上骑自行车。单张 3060 跑了 **77 分钟**，鸟都画出来了，但脚踏倒转，腿也没跟着动。5060 Ti 大约 25 分钟就交了东西，打开一看，黑洞有了，骑车的鸟却一只也没出现。这种差别，单看每秒多少 Token 是看不出来的。

<div style="position: relative; width: 100%; height: 0; padding-bottom: 56.25%; overflow: hidden;">
  <iframe src="https://www.youtube-nocookie.com/embed/36ypaT9Q4Ac" title="AI超元域：Qwen4-35B-A3B 五套 NVIDIA 显卡配置本地部署实测" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

如果播放器无法加载，可以[前往 YouTube 观看完整视频](https://www.youtube.com/watch?v=36ypaT9Q4Ac)。

---

## 同样的编程题，不同的部署配置

[▶ 观看对应测试：01:27](https://www.youtube.com/watch?v=36ypaT9Q4Ac&t=87s)

我用同一个 DeepSeek Harness 接入各台机器的模型，先出一道不准引入外部库的 Python 质数题，再让它做黑洞自行车动画。质数题容易对照解法；动画则一眼就能看出有没有漏掉角色、蹬踏或吸积盘的运动。

前四套用 **llama.cpp**，5090 用 **SGLang + NVFP4**。不同显存选用不同量化配置，所以这篇比较的是五套实际部署方案，不是把同一份权重原样搬到五套机器上测显卡。文中的 Token/s 是视频里各次任务显示的读数，不是重复跑出来的平均值。

[Qwen 官方模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B#model-overview)的口径是：**主体 350 亿参数，每步约 30 亿参数激活**，另有约 200 亿 n-gram 嵌入参数和 20 亿 MTP 参数。激活量不等于装载量。本地能开多长的上下文，还取决于量化、n-gram 表放在哪里，以及运行时要留多少内存给缓存。

---

## 单张 RTX 3060 12GB：能写代码，长任务得等

### Python 质数题

[▶ 观看对应测试：02:53](https://www.youtube.com/watch?v=36ypaT9Q4Ac&t=173s)

我用的是 Unsloth 的 3-bit GGUF。推理档位调到 High 后，模型用 **1 分 34 秒**给出了代码。对照另一套配置的代码时，ChatGPT 把两份都评为 93 分，认为使用了同样的算法。这是代码评审结果，不是独立运行和计时的成绩。

### 黑洞自行车动画

[▶ 观看对应测试：03:26](https://www.youtube.com/watch?v=36ypaT9Q4Ac&t=206s)

这次把上下文设成 128K，跑了 **77 分钟**，画面显示 **32 Token/s**。三只鸟能分辨，赛道也清楚，但脚踏倒着转，腿没有跟着蹬。单卡跑通了完整流程，离拿来高频迭代还有距离。

---

## RTX 5060 Ti 16GB：短题交得快，动画漏了主角

### Python 质数题

[▶ 观看对应测试：05:09](https://www.youtube.com/watch?v=36ypaT9Q4Ac&t=309s)

同一道题用了 **1 分 15 秒**，画面显示 **77 Token/s**。短题比单张 3060 早交，但 ChatGPT 对两份代码给的是同样的分数。

### 黑洞自行车动画

[▶ 观看对应测试：05:52](https://www.youtube.com/watch?v=36ypaT9Q4Ac&t=352s)

换成动画，约 **25 分钟**就结束了，显示 **64 Token/s**。浏览器里能看到一个黑洞，却看不到骑车的三只鸟。因此我把它记作交付不完整，而不是一次更快的动画成功。

---

## 双 RTX 3060：37 秒交短题，长题却跑了两个多小时

### Python 质数题

[▶ 观看对应测试：07:15](https://www.youtube.com/watch?v=36ypaT9Q4Ac&t=435s)

两张 12GB 卡用 **37 秒**交代码，显示 **63 Token/s**。虽然这次短题结束得早，ChatGPT 的评审却指出一处隐蔽问题。双卡总显存更大，不能据这次结果说它写出来的代码就更好。

### 黑洞自行车动画

[▶ 观看对应测试：07:46](https://www.youtube.com/watch?v=36ypaT9Q4Ac&t=466s)

动画跑了 **2 小时 25 分钟**，显示 **61 Token/s**。俯视画面里三只鸟都有自己的特征，脚踏终于转对了方向，但腿仍然没有真正做出蹬踏动作。这个配置的显示速率比单 3060 高，完成任务反而花了更久。

---

## RTX 3090 24GB：这次终于做出了骑车动作

### Python 质数题

[▶ 观看对应测试：09:15](https://www.youtube.com/watch?v=36ypaT9Q4Ac&t=555s)

3090 用的是 Unsloth 的 4-bit GGUF。质数题大约 **1 分 30 秒**，画面显示 **106 Token/s**。显示速率更高，整题却没有双 3060 那次结束得早。ChatGPT 给这份代码的分数是 82，也没有因为生成快就加分。

### 黑洞自行车动画

[▶ 观看对应测试：09:54](https://www.youtube.com/watch?v=36ypaT9Q4Ac&t=594s)

这次用了 **32 分钟**，显示 **105 Token/s**。三只鸟都容易认出来，腿有了骑车动作，吸积盘也会转。黑洞本身还不像真实的观测或模拟画面，但回到这道题的要求，3090 这次至少把最关键的动作做出来了。

---

## RTX 5090 32GB：用 SGLang，动画 9 分 46 秒交付

### Python 质数题

[▶ 观看对应测试：11:17](https://www.youtube.com/watch?v=36ypaT9Q4Ac&t=677s)

5090 这套用 **SGLang + NVFP4 权重**。质数题 **53 秒**出结果，画面显示 **162 Token/s**，ChatGPT 评了 88 分。这里的 162 是质数题的读数，不是下面动画的读数。

### 黑洞自行车动画

[▶ 观看对应测试：11:47](https://www.youtube.com/watch?v=36ypaT9Q4Ac&t=707s)

同一道 SVG 题跑了 **9 分 46 秒**，显示 **161 Token/s**。这次上下文设的是 **256K**。打开成片，腿部蹬踏和三只鸟的区别都能看清，连背景星点也做了不同亮度。黑洞依然是艺术化的表现，不算物理复现。

我还试过把这套配置的窗口设到 512K。但这次动画实际用的是 256K，能填进配置的数字，也不等于已经用同长度的输入做过稳定性验证。

---

## 选显卡时，我会先看任务有没有做完

| 部署配置 | SVG 用时 | 视频显示速率 | 结果 |
|:--|--:|--:|:--|
| RTX 3060 12GB | 77 分钟 | 32 Token/s | 三只鸟齐全；脚踏倒转，没有蹬腿 |
| RTX 5060 Ti 16GB | 约 25 分钟 | 64 Token/s | 有黑洞，没看到骑车的鸟 |
| 双 RTX 3060（2 × 12GB） | 145 分钟 | 61 Token/s | 脚踏方向正确，腿部动作仍缺失 |
| RTX 3090 24GB | 32 分钟 | 105 Token/s | 鸟能辨认，有蹬踏，吸积盘会转 |
| RTX 5090 32GB | 9 分 46 秒 | 161 Token/s | 蹬踏和角色细节更清楚；黑洞仍是艺术化表现 |

如果手上已经有一张 3060，可以先从短代码任务试起，没必要因为这条视频换卡。但如果一天要反复改几轮动画，我更在意打开浏览器能不能马上看出这一轮改对了什么。对这次任务来说，3090 那份已经值得继续迭代，5090 则把一轮等待压进了十分钟。双 3060 那次也提醒我：**输出快多少，和多久拿到可用结果，是两件事**。

想复现部署，可以从 [Unsloth 的 GGUF 权重和 llama.cpp 指南](https://unsloth.ai/docs/models/qwen4)或 [SGLang 的 Qwen4 部署文档](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B)起步。记录自己实际用的量化、上下文和主机内存，再拿同一个任务对照。表里的数字是这五套配置各自这一次的表现，不是显卡排行榜。
