<details name="lang">
<summary><kbd>English</kbd></summary>

# Siyuan (Soren) Hou

Master of Information Technology student, The University of Melbourne (graduating December 2027). Internship: available immediately until early March 2027, five days a week, full time on site in Shanghai.

Email: [hsy030629@outlook.com](mailto:hsy030629@outlook.com)

## Heavy AI Use and Workflow Design

| Token usage | Subscriptions | Daily hours | Parallel agents |
| --- | --- | --- | --- |
| Claude Code: **40.5B tokens in the past month, 1.31B a day on average** (including cache reads and writes) | Two Claude Ultra accounts (US$200 a month each), weekly limits used up every week | Past month, on average: over 6 hours a day talking with AI, and AI working over 10 hours a day | 3 agents at once on average while AI works |

<sub>Figures as of December 2026.</sub>

I assign work by difficulty: Fable plans and writes, Opus codes, Sonnet researches and Gemini polishes. Finished work gets a blind review from an agent with no prior context.

I designed rule files, hooks and skills for Claude Code to manage how AI works. A hook restates my 11 rules with every message I send ([rule files repository](https://github.com/MoonMere/claude-code-rules)).

## AI Agent and Automation Projects

### [Animated explainer videos](https://github.com/MoonMere/explainer-animations)

<p>
  <a href="https://github.com/MoonMere/explainer-animations"><img src="images/explainer-ai-and-jobs.gif" width="200" alt="Opening clip from 'Job Hunting Got Harder for Young People Before AI Took Off': orange metallic 3D letters reading AI drop onto a pile of resumes on a desk, scattering the sheets into neat stacks that form a monthly bar chart of youth unemployment in the UK, followed by the video title"></a>
  <a href="https://github.com/MoonMere/explainer-animations"><img src="images/explainer-hair-dryer.gif" width="200" alt="Clip from 'How Do Quiet Hair Dryers Work?': the outer shell of a hair dryer turns transparent and fades away to reveal the inside, then the small motor in the handle, the air duct and the heating coil in the head highlight in orange one by one with labels"></a>
</p>

- **190,000 views and 2,500 likes for the most watched video (WeChat Channels)**, with 8 videos published on three platforms.
- I designed a pipeline of multiple agents from topic and research to script and finished video. For 4 of the 8 videos, a scheduled task ran overnight from start to finish.
- An agent that took no part ran a blind review on each finished video before my final review, and 7 of the 8 were revised on my feedback.

### [LiveNerf: agent evaluation across versions](https://github.com/MoonMere/livenerf-across-versions)

- Same model and same 78 questions **across 39 versions of Claude Code**, testing how updates affect accuracy and the amount of thinking, run 3 times per question per version (9,126 prompts in total).
- I raised the question, decided to test all 39 versions and to add thinking as a measure, and built the evaluation program with Fable 5.2. The judging rules were published before the run to avoid hindsight bias.
- Preliminary finding: the latest 5 versions think noticeably less, with no significant change in accuracy.

### [Tutorial videos on agent development and FDE](https://github.com/MoonMere/agent-and-fde-course)

<p>
  <a href="https://github.com/MoonMere/agent-and-fde-course"><img src="images/course-ep1-frame.png" width="560" alt="Frame from an Episode 1 clip: the 42,381 characters first sent to the model are drawn as a bar in three parts, with a legend separating what Claude Code adds from what was typed, and an arrow pointing to a thin sliver labelled as the typed sentence, 0.03% of the total"></a>
</p>

- For newcomers, from building an agent prototype to delivering it on site for a client (FDE). First drafts of 6 episodes are done (3 hours).
- Topics draw on 100 research reports covering real job requirements, real interview questions and top university courses.
- An agent with no prior context plays a beginner, follows each script and flags stuck points for revision.

### [Web remake of a scene from Detroit: Become Human](https://github.com/MoonMere/detroit-become-human-kara-todd-house)

<p>
  <a href="https://github.com/MoonMere/detroit-become-human-kara-todd-house"><img src="images/detroit-walkthrough.gif" width="560" alt="Walkthrough in the browser across the ground floor kitchen, entry hall, dining area and living room"></a>
</p>

- AI wrote Blender scripts to model the whole house and bake the lighting, rendered in real time using three.js, with no manual modelling. You can walk around in the browser (playable prototype).
- Visuals are close to the original game, and a separate agent judged screenshots blind.
- In a single session, AI worked nonstop for nearly 48 hours, including nearly 15 hours with no human input.

### [AI Pianist](https://github.com/MoonMere/ai-pianist)

- Full recordings such as a Chopin nocturne and a Schubert impromptu are generated with the open source performance model PianoFlow, real piano samples and concert hall convolution reverb.
- While AI works nonstop, a separate agent checks every hour that it has not drifted from my original words. I listen and sign off on each version, across 20+ iterations.

### [Rule files, hooks and skills for Claude Code](https://github.com/MoonMere/claude-code-rules)

- Skills turn routine tasks, like choosing a search tool or handing work to Gemini, into set procedures.
- Many rules include a line naming the past mistake they prevent.

### Other work

- [Granny Loves Games](https://github.com/MoonMere/lianliankan-wechat-game) (外婆爱游戏, WeChat mini game, live). A tile matching game with no ads, made for my grandmother. I handled testing on real phones and submission for release. Search 外婆爱游戏 in WeChat to play.
- Study materials for three of my courses. Based on lecture slides and past exams, I had AI make 66 explainer videos (19.6 hours in total) and 91 explainer web pages.

## Photos

In my spare time, I like taking photos on my phone.

<p>
  <img src="images/photo-sandstone-courtyard.jpg" width="24%" alt="Sandstone courtyard with an arched walkway and a green lawn">
  <img src="images/photo-gallery-visitors.jpg" width="24%" alt="Two people looking at framed paintings in an art gallery">
  <img src="images/photo-trophy-cabinet.jpg" width="24%" alt="A wooden trophy cabinet above a row of red chairs">
  <img src="images/photo-glass-stairwell.jpg" width="24%" alt="Staircase seen through a glass wall with a timber frame and reflected trees">
</p>

More of my photos are in [Phone Photos](https://github.com/MoonMere/phone-photos).

</details>

<details name="lang" open>
<summary><kbd>中文</kbd></summary>

# 侯思源（Soren）

墨尔本大学信息技术硕士在读（2027 年 12 月毕业）。即日起至 2027 年 3 月初，每周五天在上海全职到岗实习。

邮箱：[hsy030629@outlook.com](mailto:hsy030629@outlook.com)

## AI 重度使用与工作流搭建

| Token 用量 | 订阅 | 每日时长 | 并行 Agent |
| --- | --- | --- | --- |
| Claude Code **近一月 405 亿 token，日均 13.1 亿**（含缓存读写） | 2 个 Claude Ultra 账号（各 200 美元/月），每周额度均用满 | 近一月平均每天与 AI 讨论 6 小时以上，AI 工作 10 小时以上 | AI 工作期间平均 3 个 Agent 并行运行 |

<sub>以上数据截至 2026 年 12 月。</sub>

我按难度分配模型：Fable 拟方案与撰稿，Opus 编码，Sonnet 检索资料，Gemini 润色，成品由无上下文 Agent 盲审。

我为 Claude Code 设计了规则文件、hook 与 skill 以规范 Agent 执行：hook 在我每次发送消息时自动重申 11 条自定义规则（[规则文件仓库](https://github.com/MoonMere/claude-code-rules)）。

## AI Agent 与自动化实践

### [科普动画短片](https://github.com/MoonMere/explainer-animations)

<p>
  <a href="https://github.com/MoonMere/explainer-animations"><img src="images/explainer-ai-and-jobs.gif" width="200" alt="《AI 还没火，年轻人找工作就已经难了》开头动图：橙色金属立体字 AI 从上方落下，砸进桌上的一堆简历，纸张被震飞后摞成一排排柱状图，呈现英国 16 到 24 岁年轻人逐月失业率，最后打出片名。"></a>
  <a href="https://github.com/MoonMere/explainer-animations"><img src="images/explainer-hair-dryer.gif" width="200" alt="《静音吹风机是什么原理？》正片动图：吹风机外壳变透明后移去，露出内部结构，手柄里的小电机、贯穿机身的风道和机头里的电热丝依次高亮标成橙色并出现标注。"></a>
</p>

- **视频号单条最高播放 19 万、点赞 2500**，共 8 条在视频号、小红书和 B 站同步发布。
- 我设计了从选题、检索资料、撰稿到出片的多 Agent 流水线，其中 4 条由定时任务一夜内全流程自动完成。
- 成片先由未参与制作的 Agent 盲审，再由我终审，8 条中 7 条按我的意见修改后发布。

### [LiveNerf 跨版本 Agent 评测](https://github.com/MoonMere/livenerf-across-versions)

- 同一模型、同样 78 道题，**横跨 39 个版本的 Claude Code**，评估更新对准确率与思考量的影响，每版每题 3 次，共 9126 次提问。
- 我提出问题，确定 39 个版本全测并加测思考量，借助 Fable 5.2 搭建评测程序。判定规则在测试前公开，防事后偏差。
- 初步结论：最新 5 个版本思考量明显下降，准确率无显著变化。

### [Agent 开发与 FDE 教学视频](https://github.com/MoonMere/agent-and-fde-course)

<p>
  <a href="https://github.com/MoonMere/agent-and-fde-course"><img src="images/course-ep1-frame.png" width="560" alt="第 1 集片段里的一帧：头一次发给模型的 42,381 个字符画成一根分成三段的长条，图例写着「Claude Code 加的」和「我打的」，箭头指着长条里细细一道，旁边写着「我那一句在这儿，占全部的 0.03%，不到千分之一」。"></a>
</p>

- 面向新人，从 Agent 原型搭建讲到客户现场交付（FDE），已完成 6 集初版，共 3 小时。
- 选题依据 100 份调研报告（真实招聘要求、面试真题、名校课程）。
- 每集由无上下文 Agent 模拟初学者按稿实操，按卡点反馈改稿。

### [网页版《底特律：变人》场景复刻](https://github.com/MoonMere/detroit-become-human-kara-todd-house)

<p>
  <a href="https://github.com/MoonMere/detroit-become-human-kara-todd-house"><img src="images/detroit-walkthrough.gif" width="560" alt="在浏览器中走过一楼厨房、门厅、用餐区和客厅"></a>
</p>

- AI 写 Blender 脚本完成整屋建模与光照烘焙，three.js 实时渲染，没有手工建模，浏览器里能走动（可玩原型）。
- 画面接近原作，另由独立 Agent 仅凭画面盲审。
- 单场对话 AI 连续工作近 48 小时，最长近 15 小时无人干预。

### [AI 钢琴家](https://github.com/MoonMere/ai-pianist)

- 用开源演奏模型 PianoFlow、真钢琴采样和音乐厅卷积混响，生成肖邦夜曲、舒伯特即兴曲等整首录音。
- AI 连续工作时，独立 Agent 每小时对照我的原话核查偏差。我试听验收，迭代 20 余版。

### [Claude Code 规则文件、hook 与 skill](https://github.com/MoonMere/claude-code-rules)

- skill 将搜索工具选择、向 Gemini 派发任务等高频操作固化为流程。
- 不少规则后面带着一句，写明它防的是哪件出过的错。

### 其他作品

- [外婆爱游戏](https://github.com/MoonMere/lianliankan-wechat-game)（微信小游戏，已上线）：为外婆做的无广告连连看，我负责真机验收和提审上线，微信搜游戏名即可玩。
- 三门课的自学材料：我结合课件与历年考题，借助 AI 生成 66 个讲解视频（共 19.6 小时）和 91 个讲解网页。

## 照片

业余时间，我喜欢用手机拍照。

<p>
  <img src="images/photo-sandstone-courtyard.jpg" width="24%" alt="有拱形走廊和绿色草坪的砂岩庭院">
  <img src="images/photo-gallery-visitors.jpg" width="24%" alt="两个人在美术馆里看带画框的画作">
  <img src="images/photo-trophy-cabinet.jpg" width="24%" alt="木制奖杯陈列柜和一排红色椅子">
  <img src="images/photo-glass-stairwell.jpg" width="24%" alt="透过带木框的玻璃墙看到的楼梯，玻璃上映着树">
</p>

我的更多照片放在[手机照片](https://github.com/MoonMere/phone-photos)里。

</details>
