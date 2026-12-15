---
title: "OpenAI Skydive 实测：在 Mac 上边说边操作，从画猫改稿到驾驶 3D 飞碟"
layout: single
sidebar:
  nav: docs
classes: wide
author_profile: true
toc: true
date: 2026-12-15 14:14:58 +0800
categories: [AIAgents]
tags: [OpenAI, Skydive, Computer Use, ChatGPT, macOS, Godot]
excerpt: "我在 Mac 上实测 OpenAI Skydive：画猫画到一半用语音改稿，识别屏幕里的手势，再让它用英文操作 Claude Duet、开着飞碟探索 Godot 游戏。"
description: "我在 Mac 上实测 OpenAI Skydive：画猫画到一半用语音改稿，识别屏幕里的手势，再让它用英文操作 Claude Duet、开着飞碟探索 Godot 游戏。"
cover_lines: ["OpenAI", "Skydive"]
cover_subtitle: "语音改画 · 操作 Mac · 3D 游戏"
cover_labels: ["Computer Use", "macOS"]
cover_caption: ["语音改画 · 操作 Mac · 3D 游戏"]
---

画到一半，我突然说：「停停停，先不要继续画。」Skydive 刚给猫画上眼睛和耳朵，我又让它把额头的花纹擦掉，换成一个「王」字。等这个字写完，我只说了一句「请继续」，它就接着画原来那只猫。

这是整期视频里我最想让大家看的一段。让 AI 点按钮并不新鲜，但你能看着它操作，在同一个任务里改口，甚至只改一小块、保留其他内容，这和把需求发出去等结果的感觉很不一样。除了绘画，我还试了软件更新、手势截图、跨应用对话，以及一款用 Godot 做的 3D 游戏。

<div style="position: relative; width: 100%; height: 0; padding-bottom: 56.25%; overflow: hidden;">
  <iframe src="https://www.youtube-nocookie.com/embed/xnoo6TJWm2Q" title="OpenAI Skydive Mac 实测：语音改画、手势截图和 Godot 游戏" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;" loading="lazy" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

如果播放器无法加载，可以[前往 YouTube 观看完整视频](https://www.youtube.com/watch?v=xnoo6TJWm2Q)。

[▶ 观看对应测试：00:02](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=2s)

开头先放了游戏片段：摸机器狗、骑上星鳐飞行，然后用语音切换第一和第三人称。我特意保留了连续发指令的过程；单看一张飞行画面，你看不出来这些操作是怎么接上的。

---

## Skydive 为什么能边听边操作？

[▶ 观看对应测试：00:34](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=34s)

Skydive 是 ChatGPT 在 Mac 上的实时电脑操作功能；[OpenAI 系统卡](https://deploymentsafety.openai.com/gpt-6-1-terra/skydive#101-introducing-skydive)确认，它用的是 **GPT-6.1 Terra**。拿早期按需截图式 Computer Use 做对照：旧流程通常是截图、判断、点击，再请求下一张截图。Skydive 则持续接收桌面画面，语音模式下也持续接收麦克风音频，模型不必等你说完一句才开始操作。菜单刚弹出来，新的画面就能进入下一步判断。

[OpenAI 公告](https://openai.com/index/meet-skydive/#a-new-era-of-computing)里有两组容易混在一起的数字：**17×（Default）和 26×（Fastest）**，测的是同一个 Terra 模型相对旧版 ChatGPT Computer Use，从看到新信息到点击的反应速度；**约 2 分钟对 11 分钟**是官方在 OSWorld 2.1 上报告的任务用时。它们都不是我这期测出来的数，也不能用来计算语音改口要等多久。我在画板上确实觉得它比我之前用 GPT-6.3 Astra 做类似操作时更顺，但这不是同条件的模型对测。

---

## 浏览器画猫：真正有意思的是改稿

[▶ 观看对应测试：01:58](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=118s)

我从新版客户端左下角的 Skydive 图标进入，在浏览器里打开画图网站，先问它能不能看到画板，再让它画一只素描风格的猫。它打开画板、选笔，陆续画出身体、耳朵和眼睛，过程中还调整线条颜色。这段是它通过画板工具落笔，不是先生成一张图片再贴上去。我说的是语音，收到的解释则显示在屏幕上；这次演示不是双向语音聊天。

[▶ 观看对应测试：03:31](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=211s)

真正的测试从这一句「先不要继续画」开始。它擦掉额头上原有的几根线，写了一个「王」字。我说「请继续」之后，才接着往下画。这里演示的是**靠语音改变当前任务**，不是点界面里的 Stop，也不是暂停后把整只猫重画一遍。字幕能定位我在哪里改口，但不能据此精确测出第一次纠偏动作的延迟。

[▶ 观看对应测试：04:00](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=240s)

接下来我又让它把鼻子改成类似特斯拉标志的形状、给猫换上狮子尾巴并加鬃毛。小改动比重画容易看出成败：原先的身体和构图还在，变的是我点名的部位。

[▶ 观看对应测试：04:42](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=282s)

最后一项比较夸张：给这只猫戴上图坦卡蒙风格的法老面具。这个要求和前面的零碎改动不同，我想看它能不能围绕现有猫脸接着画，而不是换到另一个画布。

[▶ 观看对应测试：05:03](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=303s)

我让它把这张图保存为 PNG，再从桌面找到并打开。我更喜欢用这一小步结束绘画测试：实际把交付文件点开，比看助手说一句「已保存」更有说服力。

---

## 更新 Grok Bot：有时我只想让它点对那一个按钮

[▶ 观看对应测试：05:18](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=318s)

我明确说点左下角的蓝色更新按钮，不要从顶部菜单操作。更新过程中，我追问下载进度和版本号，还让它把回复文字放大、移到屏幕中央，最后最小化应用。这里的重点不是替我选一个更新方案，而是让它接受我指定的路径，并在操作过程中读回界面状态。我不把这段当成对某个具体版本号或安装过程的完整验证。

---

## 手势截图：它看的是窗口里已经显示出来的画面

[▶ 观看对应测试：05:53](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=353s)

我让它盯着屏幕右下角的摄像头预览：看到我比 OK 手势就截屏。接着，我让它只截出摄像头区域，把图打开给我看。比起普通的「帮我截个图」，这里多了两步：先等一个视觉信号，再从整屏里找出我指的那一块。

[▶ 观看对应测试：06:26](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=386s)

我又问它能不能读出镜像画面里的手机壳文字，认出我比的数字和手机上的时间。在这次录制里，我对几个回答都做了口头确认。这里不能推出它直接读取了手机或摄像头设备的数据；它看到的是 Mac 桌面上已经显示的预览，也不是对所有角度、光线和文字的识别准确率测试。

---

## 打开 Claude Duet：输入英文，回给我中文

[▶ 观看对应测试：06:52](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=412s)

这一段我让 Skydive 打开 Claude Duet，在它的输入框里用英文讨论 AI 资讯，然后把看到的内容用中文总结给我。可以看到两个界面分别承担什么：Claude Duet 输出资讯，Skydive 操作桌面、阅读结果，最后把中文总结显示在屏幕上。我还让它把总结挪到中间，改白底黑字并加宽显示框。

这类跨应用任务有实际用途：一个应用里的结果，能用另一个更好读的方式呈现。但这里是桌面上的交互演示，不能当成两个 Agent 通过 API 组成了一个系统，也不代表转述的每条新闻都经过独立核验。

---

## Godot 3D 游戏：从驾驶飞碟到水面换快艇

[▶ 观看对应测试：08:12](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=492s)

游戏是我前几天用 **GPT-6.3 Astra** 和 **Godot** 做的；这一期让 **Skydive** 操作它，别把开发游戏和玩游戏混为一谈。我先让它进入地球轨道驾驶飞碟，再切第一人称、切回第三人称和加速。画画时界面基本不动，飞行时视角一直在变，我要看的是它能不能跟上实时画面。

[▶ 观看对应测试：09:33](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=573s)

到了星球表面，我让它摸机器狗的头，这句说了不止一次。后来画面中出现了摸头动作，我又让它跳、加速前进、爬到前面的大树上。把多次重复指令也留在视频里，比把它剪成好像每句都一次成功更接近实际体验。

[▶ 观看对应测试：10:41](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=641s)

接着我让它切到云鲸号、展开滑翔翼，再加速、切视角、往左转、绕山盘旋。与一次性的「按某个键」相比，这里有好几条连续指令，操作者还得跟着飞行中的画面变化往下做。

[▶ 观看对应测试：11:43](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=703s)

到了海底遗迹，我让它调整视角和游泳高度，先下潜，再跃出水面。这个场景里，向前推进之外还要控制升降；我在看到游得太低时也补了一句，让它把高度抬起来。

[▶ 观看对应测试：12:26](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=746s)

出水后我要求召唤飞行汽车，最后出现的却是快艇。画面段落里给出的解释是飞行汽车需要陆地；随后我顺势让它驾驶快艇、加速、切第一人称，再上岸。我能确认的是这段实测出现了快艇，并接着操作下去；单凭这段不能确认是游戏规则自动替换，还是 Skydive 另选了载具。

[▶ 观看对应测试：12:53](https://www.youtube.com/watch?v=xnoo6TJWm2Q&t=773s)

最后我指定降雨城，让它自己探索一段。画面里先是驾驶和转弯，随后走上码头。到 **13:41** 左右我又开口让它摸狗头、切视角，所以这一段能说明它接到明确的探索任务后可以短时间接着操作，不代表全程没人指导，更不能从停顿里判断模型在想什么。

---

## 这次实测之后，我会怎么用它？

最适合交给 Skydive 的，是我本来就坐在 Mac 前、愿意随时纠正、但不想把每个按钮都自己点一遍的事。画板上的「王」字是我觉得最有代表性的例子：原任务保留，局部要求变了，改完又能继续做。这比让它独自完成一张好看的图更能说明实时协作有什么用。

至于怎么开，视频里展示的是我当时看到的入口；OpenAI [当前的 Mac 使用指南](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac)写的是更新 **ChatGPT Mac 桌面版**后检查侧栏。看屏幕、操作桌面和使用麦克风涉及不同权限；功能也在分批开放。只想试打字控制，不必先开麦克风。实测涉及下载、应用和屏幕内容，第一次用我建议先开一个测试窗口，别把客户资料、聊天通知和密码管理器放在同一个桌面上。

这期最值得区分的还有一点：语音改口、手动接管和界面里的 **Stop** 是三件事。Stop 能结束当前任务，不会撤回已经发生的操作。需要绝对信任的步骤，例如发消息、改生产配置或发布内容，我不会只靠一声「等一下」当保险。对我来说，Skydive 的价值已经很清楚：它让很多桌面操作终于可以**边做边商量**，但我仍然要看着它做到了哪一步。
