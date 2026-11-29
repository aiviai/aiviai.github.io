---
layout: single
title: "Google Antigravity + Google Stitch 实测：从冥想 App 到球鞋发售站，先定设计再写 React"
sidebar:
  nav: docs
date: 2026-11-29 22:24:45 +0800
categories: [AIAgents]
tags: [Google Antigravity, Google Stitch, Stitch MCP, DESIGN.md, React, Remotion, AI编程]
excerpt: "把 Google Stitch 接进 Antigravity，实测用设计规范做冥想 App 和球鞋发售站，再渲染宣传片、同步 360 度视图、加上数字鞋柜。"
description: "把 Google Stitch 接进 Antigravity，实测用设计规范做冥想 App 和球鞋发售站，再渲染宣传片、同步 360 度视图、加上数字鞋柜。"
cover_lines: ["Google Antigravity", "Google Stitch"]
cover_subtitle: "从冥想 App 到球鞋发售站"
cover_labels: ["Stitch MCP", "DESIGN.md", "React"]
cover_caption: ["从冥想 App 到球鞋发售站"]
classes: wide
author_profile: true
toc: true
---

让 AI 写一个好看的页面不算难。难的是写到第三个、第四个页面，按钮、字体和留白还像同一款产品。直接把需求丢进 Google Antigravity，页面越多，越容易变成每一页各有一套风格。

这期我换了个顺序：先用 **Google Stitch** 做设计，把视觉规则写进 **`DESIGN.md`**，再交给 Antigravity 写 React、在浏览器里点一遍。先做一个有计时和环境音的冥想 App，再做限量球鞋发售站。第二个案例里，我还试了用设计稿制作宣传片，以及从 Stitch 网页端把新设计同步回代码。

<div style="position: relative; width: 100%; height: 0; padding-bottom: 56.25%; overflow: hidden;">
  <iframe src="https://www.youtube-nocookie.com/embed/YJNs1FGckpc" title="AI超元域：Google Antigravity 接入 Google Stitch 的 UI 设计与开发实测" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

如果播放器无法加载，可以[前往 YouTube 观看完整视频](https://www.youtube.com/watch?v=YJNs1FGckpc)。

---

## 把 Stitch MCP 和设计 Skills 接进 Antigravity

[▶ 观看对应测试：00:49](https://www.youtube.com/watch?v=YJNs1FGckpc&t=49s)

我的分工是让 Stitch 先确定布局、配色和视觉方向，Antigravity 再负责把它变成可运行的代码。两边靠 Stitch MCP 和一组设计 Skills 接起来。[Google Labs 的 Stitch 介绍](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-ai-ui-design/)也提到了这条路：Stitch 提供设计画布，以及供其他工具调用的 MCP 和 SDK。

[▶ 观看对应测试：01:59](https://www.youtube.com/watch?v=YJNs1FGckpc&t=119s)

安装时，我把 [Google Labs 的 Stitch Skills 仓库](https://github.com/google-labs-code/stitch-skills)交给 Antigravity，让它按仓库说明配置。在 Stitch 网页的头像菜单里进入 **Stitch Settings** 创建 API Key，再填入本机 MCP 配置的占位处。自己操作时，别把真实 Key 放进仓库、聊天或录屏。保存后，我在 Antigravity 里看到 Stitch MCP 已生效，本次界面列了 **18 个工具**。

[▶ 观看对应测试：02:56](https://www.youtube.com/watch?v=YJNs1FGckpc&t=176s)

这次安装的 **16 个 Skills**，我让 Antigravity 按用途理成三组：设计生成和双向同步、设计转代码和产出，以及设计规范、提示词与迭代辅助。数量是本次演示的配置，不代表所有版本都一样。刚开始没必要全记，先弄清哪个负责出设计、哪个保留规则、哪个把设计转成代码。

---

## 冥想 App：13 分钟搭起能点的原型

[▶ 观看对应测试：03:23](https://www.youtube.com/watch?v=YJNs1FGckpc&t=203s)

第一个案例，我让它做极简呼吸冥想与专注计时的移动端原型，需要三个入口：专注呼吸、节律统计和自定义场景。先用 **Enhance Prompt** 把「极简、有氛围」这样的想法翻译成更具体的页面和交互描述，再用 **Design MD** 从已有设计资产里提炼一份可供后续页面复用的规范。

`DESIGN.md` 最有用的地方，是让下一页知道为什么用这套颜色、字号和组件，而不是把第一页截图扔过去让它猜。[Google 公开的 DESIGN.md 说明](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-design-md/)里，这份文件可以在不同项目和工具间导入、导出。

[▶ 观看对应测试：04:05](https://www.youtube.com/watch?v=YJNs1FGckpc&t=245s)

设计稿生成后，Antigravity 用 React 搭了界面。视频里报出的这轮构建耗时约 **13 分钟**。随后我让它打开内置浏览器，点功能、切主题；我也手动试了明暗切换、调整计时、开始、暂停，以及清晨山谷、暴雨、深夜和森林几种环境音。节律统计也有独立入口。这是能跑起来的浏览器原型，没有做原生 App 上架或长期数据验证。

[▶ 观看对应测试：05:23](https://www.youtube.com/watch?v=YJNs1FGckpc&t=323s)

我又回 Stitch 网页打开同一个项目，能看到生成的页面，也能运行预览。以后要改视觉，不用先到 React 项目里猜某个按钮是从哪张稿来的。

---

## 球鞋发售站：把风格延续到抽签页

[▶ 观看对应测试：05:50](https://www.youtube.com/watch?v=YJNs1FGckpc&t=350s)

第二个案例是限量球鞋发售页。我让它按 **Taste Design → Manage Design System → Generate Design → React Components** 的顺序做：先决定视觉方向，创建并绑定 `DESIGN.md`，再生成页面，最后落实到前端组件。

设计过程中我能直接在 Stitch 网页上看生成进度。之后 Antigravity 又打开浏览器自动测试，我也进去看了发售页和抽签页，点了参与抽签。对我来说，这组页面比直接让模型从零写 UI 更有自己的风格，切到抽签页也没有明显换一套视觉。这里展示的是前端交互，不代表测试了真实抽签后台。

---

## Remotion：把发售站做成一段 MP4

[▶ 观看对应测试：07:07](https://www.youtube.com/watch?v=YJNs1FGckpc&t=427s)

做完网页，我让 Antigravity 通过 **Remotion** 技能，把 Stitch 项目的设计页编排成发售宣传片。提示词里的目标是 **18–22 秒、1920×1080、60 FPS**。视频里实际展示了渲染完成的 MP4，也播放了页面特写和动效。时长、分辨率和帧率是我下的要求，不是读文件元数据得出的实测值。

这个案例让我觉得实用的一点，是先做好页面，再拿已有画面编排一段演示。它走的是 Remotion 渲染流程，不是 Stitch 原生用文字直接生成视频。

---

## 双向迭代：360 度球鞋视图和数字鞋柜

[▶ 观看对应测试：07:55](https://www.youtube.com/watch?v=YJNs1FGckpc&t=475s)

我先在 **Stitch 网页端**让它给球鞋加一个 360 度旋转视图，运行预览确认能转。然后回 Antigravity，用 React Components 技能把新增设计同步回来，提示词明确写了「仅做轻量 UI 同步」。这种局部改动，我不会让它从头生成整个项目，免得为了加一个视图又改掉其它页面。

[▶ 观看对应测试：08:52](https://www.youtube.com/watch?v=YJNs1FGckpc&t=532s)

换个方向，我又在 **Antigravity** 里加了个人数字鞋柜抽屉：中签后，按需求把鞋款配色、尺码和限量编号收进鞋柜。视频里这轮约 **4 分钟**完成，随后打开浏览器看了新增功能。这段展示的是原型与测试过程，没有检查生产数据持久化，也没有单独展示鞋柜代码反向上传后的 Stitch 页面。

---

## 我会保留的做法

如果只是临时做一个页面，我不一定会先建一整套设计系统。但当一个项目要做很多页，还要让 Agent 接着改，我会先留一份 `DESIGN.md`。先确定哪些东西要一直沿用，再让它生成下一页，比每次都重写一遍「好看、现代、有高级感」更容易验收。

这次更值得复制的是流程：**Stitch 定视觉，Antigravity 实现，浏览器验证交互**。13 分钟和 4 分钟都是这次的演示耗时；球鞋页面好不好看也有主观成分。本次没有做 Figma 或其他工具的同题对照。下次自己试，我建议先建一个主页和一个子页，看看第二页是不是还像同一个产品，再决定要不要用在更大的项目里。
