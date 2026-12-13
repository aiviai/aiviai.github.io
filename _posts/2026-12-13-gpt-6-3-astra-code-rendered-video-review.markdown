---
title: "GPT-6.3 Astra 纯代码动画实测：从《一念开天》到《梦之海》"
layout: single
sidebar:
  nav: docs
classes: wide
author_profile: true
toc: true
date: 2026-12-13 14:48:43 +0800
categories: [LLMs]
tags: [OpenAI, GPT-6.3 Astra, Codex, 3D 动画, AI 视频]
excerpt: "我在 Codex 里用 Ultra 推理，让 GPT-6.3 Astra 写代码并渲染 MP4：从国风人物的睁眼和微笑，到《梦之海》里巨冰升空、海水回涌和地球冰环。"
description: "我在 Codex 里用 Ultra 推理，让 GPT-6.3 Astra 写代码并渲染 MP4：从国风人物的睁眼和微笑，到《梦之海》里巨冰升空、海水回涌和地球冰环。"
cover_lines: ["GPT-6.3", "Astra"]
cover_subtitle: "纯代码渲染 · 三部动画实测"
cover_labels: ["GPT-6.3 Astra"]
cover_caption: ["纯代码渲染 · 三部动画实测"]
---

上一期我拿 GPT-6.3 Astra 测了 Unity、网页 3D 和编程。这一次，我想看看：不用专门的视频生成模型，单靠 Codex 写代码，最后能交出什么样的 MP4？

全程我都在 Codex 里选 **GPT-6.3 Astra**，推理级别调到 **Ultra**。三个重点案例里，最让我意外的是《梦之海》：一大块冰离开海面后，镜头没有急着切走，我还能看到海水回填空洞，再撞起一片浪。这个衔接比一张漂亮的冰山画面更能说明问题。

<div style="position: relative; width: 100%; height: 0; padding-bottom: 56.25%; overflow: hidden;">
  <iframe src="https://www.youtube-nocookie.com/embed/DcQQ8SqTUhc" title="GPT-6.3 Astra 在 Codex 纯代码制作三部动画短片实测" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

如果播放器无法加载，可以[前往 YouTube 观看完整视频](https://www.youtube.com/watch?v=DcQQ8SqTUhc)。

[▶ 观看对应测试：01:24](https://www.youtube.com/watch?v=DcQQ8SqTUhc&t=84s)

这里说的「纯代码做视频」，指的是让 Astra 在 Codex 里编写动画和渲染代码，最后产出 MP4。它不等于在模型接口里输入一句话、直接拿回视频文件。[OpenAI 的发布说明](https://openai.com/index/introducing-gpt-6-3-astra/)也把这类视频和动画创作的改善与视觉推理、编程能力联系起来。文中时间是我这几次从制作到渲染的耗时，不是单独的渲染用时。

---

## 《一念开天》：人物从闭眼到抬起手指

[▶ 观看对应测试：01:42](https://www.youtube.com/watch?v=DcQQ8SqTUhc&t=102s)

第一段我选的是东方玄幻，给了《沧元图》的美术参考，想做一支《一念开天》的国风 3D 动画。Codex 大约用了 **25 分钟**做完并渲染。视频里展示的文件约 56 MB，**30 秒、1280 × 720、24 fps，共 720 帧**，还带一句旁白。这个规格只对应这一支成片。

[▶ 观看对应测试：02:24](https://www.youtube.com/watch?v=DcQQ8SqTUhc&t=144s)

我最想让大家看的是睁眼和抬手指。拉远了看，场景和光影先给人一个整体印象；到了特写，眼睛何时睁开、手指怎么抬，才决定这个角色看起来像不像在主动做一个动作。这也是这次我觉得它比之前看过的 Claude Fable 5.2 代码动画更有说服力的地方。这个判断只限于我看过的作品，并非同提示词、同资源的对照实测。

---

## 《梦之海》：巨冰升空以后，海水怎么回来？

[▶ 观看对应测试：03:20](https://www.youtube.com/watch?v=DcQQ8SqTUhc&t=200s)

第二段来自刘慈欣的《梦之海》。我让它做的是外星人从海洋取冰、把冰运到太空的一段场景。**制作加渲染用了约 32 分钟**。这里难的不只是一块巨冰，还要从海面讲到近地轨道，让观众一眼明白冰从哪来、最后去了哪。

[▶ 观看对应测试：04:15](https://www.youtube.com/watch?v=DcQQ8SqTUhc&t=255s)

一开始能看到光打在冰面上。巨冰抬起后，下面留出一个大洞，周围的海水往中间合拢，几秒后撞出巨浪。片里还用一架飞机衬托冰块的尺度。我觉得这一段接近实拍的观感，一部分就来自这些前后连得上的细节。这里看的是镜头效果，没有对流体或轨道做物理精度验证。

[▶ 观看对应测试：05:09](https://www.youtube.com/watch?v=DcQQ8SqTUhc&t=309s)

到了轨道视角，许多冰块围成了像土星那样的冰环，下面的地球逐渐褪成枯黄色。再切回地面，有一艘倾倒的船；后来镜头又从海床往上抬，把地面的干涸和天上的冰连在一起。

[▶ 观看对应测试：05:57](https://www.youtube.com/watch?v=DcQQ8SqTUhc&t=357s)

回看的时候，我尤其留意了干涸海床上的白色沉积：它看起来像盐，和前面还有零星残水的画面接得上。地面上的船和这些沉积，比单看那圈冰环更容易让人感到海水真的不见了。

---

## 《沧海遗梦》：鱼绕过人物，最后留给她一个微笑

[▶ 观看对应测试：06:56](https://www.youtube.com/watch?v=DcQQ8SqTUhc&t=416s)

第三段是参考《眷思量》美术方向的东方幻想短片。故事被放进一座深海神话城市。我给它的重点是人物、发丝和服饰，以及这几个元素怎么在水下的光线里放到一起。Codex 大约用 **28 分钟**完成动画和渲染。

[▶ 观看对应测试：07:25](https://www.youtube.com/watch?v=DcQQ8SqTUhc&t=445s)

这段我会看最后几秒：女子先睁眼，再抬手，鱼绕着她游过去，最后她露出一点微笑。深海背景能撑起氛围，但这一笑如果太用力就很容易出戏。反而是这种幅度不大的表情，让我觉得这次生成的镜头值得多看一遍。

---

## 后面还有几段成片连播

[▶ 观看对应测试：08:33](https://www.youtube.com/watch?v=DcQQ8SqTUhc&t=513s)

后半段我直接放了几支有代表性的短片，没有逐个讲画风和耗时。视频里给的是大概区间：这些片段制作多在二十多分钟到三十分钟左右。这里保留连播入口，方便直接看画面，不从这段区间倒推每一支的时间。

---

## 我会拿它先做什么？

这三段里，如果只能选一段给别人看，我会选《梦之海》里海水回涌的镜头。巨冰上升、海水合拢、镜头最后切到冰环，几个动作串起来就是一个小故事。这比拿一张静帧问「像不像大片」更能看出这条工作流的上限和短处。

我会先把这套方法用到能拆成具体镜头的短片里：先说清楚要发生哪些动作、从哪个机位看，再判断最终渲染有没有把它们连起来。部分镜头给我的观感已经接近专用视频模型，但这期没有拿 Seedance 2.5 做同题对照，也没有验证所有场景都能复现类似质量。先把这一支片子看明白，比现在就给两条路线排座次更有用。
