---
layout: single
title: "Qwen4-35B-A3B 编程实测：六个项目跑下来，约 6 元做到了什么？"
sidebar:
  nav: docs
date: 2026-12-04 19:57:17 +0800
categories: [LLMs]
tags: [Qwen4-35B-A3B, Qwen, OpenCode, AI编程, macOS, Godot, Unity]
excerpt: "用 OpenCode 连测 Qwen4-35B-A3B 的六个开发案例：两套网页 3D、原生 macOS 播放器、Godot、Unity 和一段 MP4。逐项看哪些功能真的跑起来了，以及怎么理解视频里的约 6 元成本。"
description: "用 OpenCode 连测 Qwen4-35B-A3B 的六个开发案例：两套网页 3D、原生 macOS 播放器、Godot、Unity 和一段 MP4。逐项看哪些功能真的跑起来了，以及怎么理解视频里的约 6 元成本。"
cover_lines: ["Qwen4-35B-A3B"]
cover_subtitle: "六案实测 · 原生开发、游戏与动画"
cover_labels: ["Qwen4-35B-A3B"]
cover_caption: ["六案实测 · 原生开发、游戏与动画"]
classes: wide
author_profile: true
toc: true
---

跑完第一套双层住宅，我去试了楼梯。它确实能把我带到二楼，但走到阳台，问题也马上出来了：能走出去，面积却比平面图上的小了一截。这个细节比一张漂亮的俯视截图更能说明 **Qwen4-35B-A3B** 交出的东西处在什么水平。

这次没在本机跑模型。我把千问官方 API 接到 OpenCode，推理档位选 **Extra High**，一共交给它六道题。有的在浏览器里打开，有的得在 macOS 或游戏引擎里真正运行。下面按视频里的顺序，把顺利的地方和没做好的地方一起说清楚。

<div style="position: relative; width: 100%; height: 0; padding-bottom: 56.25%; overflow: hidden;">
  <iframe src="https://www.youtube-nocookie.com/embed/z0cLhZJDZ-k" title="AI超元域：Qwen4-35B-A3B 六项编程开发实测" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

如果播放器无法加载，可以[前往 YouTube 观看完整视频](https://www.youtube.com/watch?v=z0cLhZJDZ-k)。

---

## 先说模型和这次怎么测

[Qwen 官方模型卡](https://huggingface.co/Qwen/Qwen4-35B-A3B)列出的规格是 **主体 35B 参数、约 3B 激活参数**，另有约 20B 的 n-gram 嵌入表和 2B 的 MTP 模块；模型支持文本、图像和视频输入，原生上下文为 1,048,576 tokens，权重以 Apache 2.0 发布。激活参数少不代表本地只要装下 3B 权重；真要部署，还得看量化方式、显存和实际要开的上下文长度。

托管 API 的口径另算。[QwenCloud 文档](https://docs.qwencloud.com/models/qwen4-35b-a3b)列的是 100 万 tokens 上下文，视频里提到的 991K 输入和 128K 输出是**非思考模式**的单项上限，不能在同一个请求里同时用满。按 2026 年 12 月 4 日核对的[阿里云百炼定价](https://help.aliyun.com/en/model-studio/qwen4-35b-a3b)，中国（北京）常规输入为 **0.4 元/百万 tokens**，输出为 **2.4 元/百万 tokens**，命中的输入缓存是 **0.02 元/百万 tokens**。不同地区和计费项不能混着算。

---

## 双层住宅：楼梯走通了，阳台缩小了

[▶ 观看对应测试：01:46](https://www.youtube.com/watch?v=z0cLhZJDZ-k&t=106s)

我给它一张上下两层的平面图，让它做成可以自由探索的 3D 室内空间。大约 **21 分钟**后，浏览器里既能俯视两层布局，也能切到第一人称，从正门走进客厅，穿过餐厅、厨房，再从楼梯上二楼。

房间大体能认出来，书房和阳台的比例却没跟上。尤其是阳台，切回俯视角看，和原图的差别更明显。要的是一个能走进去讨论布局的原型，这个结果已经有用；要按图还原，就得逐个核对房间尺寸，而不能只确认每个房间都出现了。

---

## 瓶中海洋：从白天切到风暴，船真的跟着晃

[▶ 观看对应测试：03:39](https://www.youtube.com/watch?v=z0cLhZJDZ-k&t=219s)

这道题花了 **26 分钟**。打开网页，先看到一只带木塞的横放玻璃瓶，里面有帆船、瀑布和灯塔。比起摆出玻璃瓶的样子，我更在意这些东西点起来有没有反馈。

切成夜晚，画面跟着变；点微风，船上的旗帜开始飘；切到风暴，船的摆动明显加大。还可以叫出海豚，绕着瓶子从别的角度看。六道题里，这个网页原型的互动细节是比较让我惊喜的。

---

## macOS 音乐播放器：导入以后，连迷你播放器也能用

[▶ 观看对应测试：05:09](https://www.youtube.com/watch?v=z0cLhZJDZ-k&t=309s)

我让它做一个 Apple Music 风格的原生 macOS 播放器，**20 多分钟**后把应用打开了。第一次打开曲库是空的，我手动导入几首歌，才开始试播放、切歌和音量。

导入的曲目出现在歌曲列表里，也能搜到。迷你播放器不是一个只能看的小窗，里面也可以播放和快进。对我来说，能把这些常用操作串起来，比界面像不像 Apple Music 更能说明这次原型做到了哪一步。

---

## Godot 侏罗纪原型：场景朴素，操控能跑通

[▶ 观看对应测试：06:30](https://www.youtube.com/watch?v=z0cLhZJDZ-k&t=390s)

这次我要求在 Godot 编辑器里直接跑一个 3D 侏罗纪游戏原型，模型用了 **19 分钟**。进场后可以驾驶坦克前进、后退，炮塔能跟随鼠标，开火也有命中反馈。天上还能看到参与交互的飞碟。

场景看起来还比较简陋，但从移动、瞄准到看到反馈，这条基本玩法是连着的。对引擎类的测试，我会先看这一步：生成的工程能不能跑，运行起来以后又能不能按预期操作。

---

## Unity 童话世界：房子复刻出来了，喷泉没有动

[▶ 观看对应测试：07:41](https://www.youtube.com/watch?v=z0cLhZJDZ-k&t=461s)

我给它一张童话场景图，要它用 Unity 做成可以进去探索的 3D 场景。大约 **42 分钟**后，我能在场景里前后移动，靠近房子看墙上的植物和窗边花朵，也能找到摆着水果的小车、远处的风车和城堡。

大体认得出图里的主要物件，近看也有取舍：树木和花朵有些粗糙，喷泉做出来了，却没有流水动画。实际走动时我没感觉电脑明显发热，不过没测帧率或资源占用，不能只凭这一点判断它把性能优化得有多好。

---

## 艺术风格演变：交付的是带音乐的 MP4

[▶ 观看对应测试：09:52](https://www.youtube.com/watch?v=z0cLhZJDZ-k&t=592s)

最后一道题是我以前用来测过 Claude 的动画题：目标是 **15 秒**，构图保持固定，在同一个场景里演示不同艺术风格的变化。大约 **34 分钟**后，OpenCode 交出了一份可以直接播放的 MP4。

播放时能听到背景乐，画面里能辨认出各阶段的风格变化，猫和窗外的景色也保留下来了。这里展示的是模型借助编程和渲染流程完成成片的能力；模型 API 本身输出的是文本，并不直接返回视频。

---

## 约 7800 万 tokens、约 6 元，应该怎么读？

[▶ 观看对应测试：10:57](https://www.youtube.com/watch?v=z0cLhZJDZ-k&t=657s)

视频里我报的是累计 **约 7800 万 tokens、6.34 元**。开头口播说可用额度是 30 元，结尾读到 23.75 元，两者相减是 6.25 元，和口播的费用差 0.09 元。没有逐请求明细对账，这里把费用写成**约 6 元**，不把 6.34 元当成复算过的精确账单。

同样，7800 万是多轮开发累计的用量，不是一次上下文装了这么多，也不能全部套用未缓存输入价。官方把普通输入、缓存命中和输出分开计费；这期没有拆出各项用量，所以也不能拿这组总数给别的项目估价。

这六道题让我比较愿意用它做原型：能快速拿到一个可点击、可运行的版本，再决定哪里值得精修。最明显的短板也恰好出现在细节上：阳台比例、喷泉动画，还有只凭体感无法判断的性能。这期是单一工具和设置下的实测，没有做与 Qwen3.8-27B 的同条件对跑；能看出它在这六道题里跑到了哪一步，还不能据此排模型名次。
