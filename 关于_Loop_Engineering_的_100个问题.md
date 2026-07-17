# 关于 Loop Engineering 的 100 个问题

> 100 个问题系列 · 100 Questions Series

---

## 前言

写《100 个问题系列》丛书，初衷很简单。一方面，我想用一种更有趣的方式去收集资料。很多主题如果只是零散记笔记，最后很容易变成一堆链接、一堆截图、一堆随手记下来的片段，过段时间自己都懒得回看。换成《100 个问题》这种形式以后，资料会慢慢有结构，阅读、搜索、整理、写作，也都会更有抓手。

另一方面，我也想借这个过程，把自己的思考、判断、踩坑经验沉淀下来。很多时候，真正值钱的是"我怎么理解它""我在哪些地方踩过坑""我后来为什么改了看法"。这些东西如果不主动整理，很快就会散掉。

所以这套丛书，既是在收集资料，也是在逼自己把判断写清楚。希望最后留下来的，不只是一些信息汇总，而是一套套带着思考痕迹的主题文档。

**怎么用：** 你可以把它当成一个可直接阅读的主题文档库来看。可以拿去读，拿去学习，拿去快速建立对一个主题的整体理解。也可以把里面的问题、结构、资料路径继续拿去蒸馏，变成你自己的文章、课程、清单或者研究框架。

如果你在做 Agent、做内容系统、做知识库，或者在写自己的 skill，这个仓库也可以直接当成内容参考。很多主题拆法、章节组织方式、问题设计方式、以及资料转正文的路径，都可以复用。

- 《100 个问题系列》丛书库：<https://github.com/akira82-ai/100-questions-of-ai-agent>
- 我是磊叔，认识一下：<https://my.feishu.cn/wiki/QWQHwA9uYibmtzkZLJBccaEhnNd>

---

## 目录

### 第一章 基础认知与定位

1. [为什么现在很多人说 prompt engineering 已经过时了](#1-为什么现在很多人说-prompt-engineering-已经过时了)
2. [loop engineering 到底比 prompt engineering 多了什么](#2-loop-engineering-到底比-prompt-engineering-多了什么)
3. [loop engineering 和 harness engineering 到底差在哪](#3-loop-engineering-和-harness-engineering-到底差在哪)
4. [为什么说 loop engineering 不是写提示词而是写系统](#4-为什么说-loop-engineering-不是写提示词而是写系统)
5. [loop engineering 真的是新范式还是旧工程换了个名字](#5-loop-engineering-真的是新范式还是旧工程换了个名字)
6. [为什么同样是 agent，有人只会聊天有人已经在跑 loop](#6-为什么同样是-agent-有人只会聊天有人已经在跑-loop)
7. [什么情况下你需要的是 loop 而不是更长的 prompt](#7-什么情况下你需要的是-loop-而不是更长的-prompt)
8. [为什么 loop engineering 讨论越热，定义反而越容易混乱](#8-为什么-loop-engineering-讨论越热定义反而越容易混乱)
9. [loop engineering 到底适合个人开发者还是更适合团队](#9-loop-engineering-到底适合个人开发者还是更适合团队)
10. [为什么很多人学了 agent 以后还是不会设计 loop](#10-为什么很多人学了-agent-以后还是不会设计-loop)
11. [什么叫你在用 agent，什么叫 agent 在替你跑 loop](#11-什么叫你在用-agent-什么叫-agent-在替你跑-loop)
12. [为什么 loop engineering 的门槛不在模型而在工程判断](#12-为什么-loop-engineering-的门槛不在模型而在工程判断)
13. [loop engineering 和 workflow automation 到底是不是一回事](#13-loop-engineering-和-workflow-automation-到底是不是一回事)
14. [为什么同样的 loop 思路放到不同工具里还能成立](#14-为什么同样的-loop-思路放到不同工具里还能成立)
15. [loop engineering 真正替代的是人工 prompting 还是人工决策](#15-loop-engineering-真正替代的是人工-prompting-还是人工决策)
16. [为什么这个词一火，很多人第一反应就是 buzzword](#16-为什么这个词一火很多人第一反应就是-buzzword)

### 第二章 Loop 的组成与运行机制

17. [一个最小可用的 loop 到底要包含哪几个环节](#17-一个最小可用的-loop-到底要包含哪几个环节)
18. [为什么 discover、plan、execute、verify 少一个都容易翻车](#18-为什么-discoverplanexecuteverify-少一个都容易翻车)
19. [loop 的 stop condition 为什么比开头目标更重要](#19-loop-的-stop-condition-为什么比开头目标更重要)
20. [为什么 loop 一旦没有明确退出条件就会越跑越贵](#20-为什么-loop-一旦没有明确退出条件就会越跑越贵)
21. [generator 和 verifier 在 loop 里到底分别负责什么](#21-generator-和-verifier-在-loop-里到底分别负责什么)
22. [为什么模型输出再强，也顶不上一个靠谱 verifier](#22-为什么模型输出再强也顶不上一个靠谱-verifier)
23. [open loop 和 closed loop 到底该怎么区分](#23-open-loop-和-closed-loop-到底该怎么区分)
24. [什么情况下 open loop 会比 closed loop 更值得冒险](#24-什么情况下-open-loop-会比-closed-loop-更值得冒险)
25. [为什么 closed loop 更稳，却未必更有惊喜](#25-为什么-closed-loop-更稳却未必更有惊喜)
26. [loop 里的 state 为什么必须外置，不能只靠上下文记忆](#26-loop-里的-state-为什么必须外置不能只靠上下文记忆)
27. [为什么 artifacts、contracts、logs 会成为 loop 的底座](#27-为什么-artifactscontractslogs-会成为-loop-的底座)
28. [一个 loop 真正开始复利，靠的到底是什么共享结构](#28-一个-loop-真正开始复利靠的到底是什么共享结构)
29. [为什么 worktree 在 loop 场景里会从加分项变成底线](#29-为什么-worktree-在-loop-场景里会从加分项变成底线)
30. [loop 里为什么必须把 maker 和 checker 拆开](#30-loop-里为什么必须把-maker-和-checker-拆开)
31. [为什么让同一个 agent 自己写自己验几乎一定会高估结果](#31-为什么让同一个-agent-自己写自己验几乎一定会高估结果)
32. [loop 的 heartbeat 为什么往往比 prompt 本身更决定效果](#32-loop-的-heartbeat-为什么往往比-prompt-本身更决定效果)
33. [为什么 automation、skills、sub-agents 组合起来才像完整 loop](#33-为什么-automationskillssub-agents-组合起来才像完整-loop)
34. [loop 一旦接入 cron、webhook 和 trigger，工程难度为什么突变](#34-loop-一旦接入-cronwebhook-和-trigger工程难度为什么突变)

### 第三章 踩坑与反模式

35. [为什么你以为自己在做 loop，结果只是在放大错误](#35-为什么你以为自己在做-loop结果只是在放大错误)
36. [loop 跑得很勤，为什么结果却没有任何真实进展](#36-loop-跑得很勤为什么结果却没有任何真实进展)
37. [为什么很多 loop 看起来在工作，其实只是在空转烧 token](#37-为什么很多-loop-看起来在工作其实只是在空转烧-token)
38. [目标写得太宽，为什么 loop 很快就会变成 slop machine](#38-目标写得太宽为什么-loop-很快就会变成-slop-machine)
39. [verifier 写得太软，为什么垃圾结果也能被判成通过](#39-verifier-写得太软为什么垃圾结果也能被判成通过)
40. [为什么 loop 最危险的失败不是报错而是假成功](#40-为什么-loop-最危险的失败不是报错而是假成功)
41. [看起来都通过了，为什么最后交付还是完全不能用](#41-看起来都通过了为什么最后交付还是完全不能用)
42. [loop 一旦没人复核，为什么最容易滑向认知投降](#42-loop-一旦没人复核为什么最容易滑向认知投降)
43. [为什么把所有判断都交给 agent，最后只会更难排查](#43-为什么把所有判断都交给-agent最后只会更难排查)
44. [loop 一开始很顺，为什么跑久了反而越来越不可信](#44-loop-一开始很顺为什么跑久了反而越来越不可信)
45. [为什么 prompt 写得再精细，也救不了一个烂 stop condition](#45-为什么-prompt-写得再精细也救不了一个烂-stop-condition)
46. [loop 一接到真实仓库，为什么文件隔离立刻变成头号问题](#46-loop-一接到真实仓库为什么文件隔离立刻变成头号问题)
47. [为什么没有 logs 的 loop 出了事几乎没法回溯](#47-为什么没有-logs-的-loop-出了事几乎没法回溯)
48. [为什么没有外部 state 的 loop 每轮都像失忆后重来](#48-为什么没有外部-state-的-loop-每轮都像失忆后重来)
49. [loop 的 verifier 为什么最容易变成形式主义打勾器](#49-loop-的-verifier-为什么最容易变成形式主义打勾器)
50. [为什么先跑起来再说是 loop 场景里最贵的乐观](#50-为什么先跑起来再说是-loop-场景里最贵的乐观)
51. [哪些 loop 看起来很聪明，其实只是把返工推迟到后面](#51-哪些-loop-看起来很聪明其实只是把返工推迟到后面)
52. [为什么越自动的 loop，越容易让人误以为自己可以不懂细节](#52-为什么越自动的-loop越容易让人误以为自己可以不懂细节)

### 第四章 验证、质量与成本控制

53. [为什么 loop engineering 的真正瓶颈已经从生成转向验证](#53-为什么-loop-engineering-的真正瓶颈已经从生成转向验证)
54. [verifier 到底该检查结果、过程还是中间状态](#54-verifier-到底该检查结果过程还是中间状态)
55. [什么样的 verifier 才能真正拦住假完成](#55-什么样的-verifier-才能真正拦住假完成)
56. [为什么 done 写不清，整个 loop 就没有可控性](#56-为什么-done-写不清整个-loop-就没有可控性)
57. [loop 的质量标准到底该先写在 prompt 里还是系统里](#57-loop-的质量标准到底该先写在-prompt-里还是系统里)
58. [为什么 hard checks 才是 loop 收敛的地板](#58-为什么-hard-checks-才是-loop-收敛的地板)
59. [什么情况下要用 rubric，什么情况下要用确定性检查](#59-什么情况下要用-rubric什么情况下要用确定性检查)
60. [为什么模型给自己打分在 loop 里几乎总会偏乐观](#60-为什么模型给自己打分在-loop-里几乎总会偏乐观)
61. [loop 要跑得稳，哪些指标必须持续被记录](#61-loop-要跑得稳哪些指标必须持续被记录)
62. [为什么 latency 变长，往往说明 verifier 开始变复杂了](#62-为什么-latency-变长往往说明-verifier-开始变复杂了)
63. [cost、quality、novelty 三者在 loop 里到底怎么取舍](#63-costqualitynovelty-三者在-loop-里到底怎么取舍)
64. [什么情况下你该为更强 verifier 付出更高成本](#64-什么情况下你该为更强-verifier-付出更高成本)
65. [loop 预算到底该按轮次管，还是按结果管](#65-loop-预算到底该按轮次管还是按结果管)
66. [为什么很多人知道 token 贵，却还是管不住 loop 成本](#66-为什么很多人知道-token-贵却还是管不住-loop-成本)
67. [怎么判断一个 loop 是在收敛，还是在优雅地浪费钱](#67-怎么判断一个-loop-是在收敛还是在优雅地浪费钱)
68. [遇到高成本 loop，第一步该砍模型还是先砍无效循环](#68-遇到高成本-loop第一步该砍模型还是先砍无效循环)
69. [为什么惊喜很多的 loop，往往也是最难控成本的 loop](#69-为什么惊喜很多的-loop往往也是最难控成本的-loop)
70. [为什么 loop 的上限常常卡在评估体系上](#70-为什么-loop-的上限常常卡在评估体系上)

### 第五章 工程落地与真实工作流

71. [什么任务最适合先从单次 prompting 升级成 loop](#71-什么任务最适合先从单次-prompting-升级成-loop)
72. [什么任务看起来适合 loop，其实根本不值得自动化](#72-什么任务看起来适合-loop其实根本不值得自动化)
73. [为什么 bug 修复、文档维护和 triage 特别适合做 loop](#73-为什么-bug-修复文档维护和-triage-特别适合做-loop)
74. [loop 接入真实业务前，第一步该先锁哪几个风险点](#74-loop-接入真实业务前第一步该先锁哪几个风险点)
75. [为什么 support loop、SEO loop、product loop 最容易做出复利](#75-为什么-support-loopseo-loopproduct-loop-最容易做出复利)
76. [一个 loop 真正接入团队流程，最先撞上的墙是什么](#76-一个-loop-真正接入团队流程最先撞上的墙是什么)
77. [为什么个人能跑通的 loop，一进团队就突然失灵](#77-为什么个人能跑通的-loop一进团队就突然失灵)
78. [loop 想长期跑下去，哪些知识必须沉淀成 skill](#78-loop-想长期跑下去哪些知识必须沉淀成-skill)
79. [为什么 loop 往往会逼你补齐工程](#79-为什么-loop-往往会逼你补齐工程)
80. [让 loop 写 PR、开 ticket、改文档时，哪些动作必须留人工闸门](#80-让-loop-写-pr开-ticket改文档时哪些动作必须留人工闸门)
81. [什么情况下 loop 应该只提建议，不能直接执行](#81-什么情况下-loop-应该只提建议不能直接执行)
82. [为什么让它后台一直跑听起来方便，实际上最容易出事](#82-为什么让它后台一直跑听起来方便实际上最容易出事)
83. [loop 和 GitHub Actions、cron、webhook 结合后会新增哪些坑](#83-loop-和-github-actionscronwebhook-结合后会新增哪些坑)
84. [想让多个 loop 彼此协作，最先要统一什么结构](#84-想让多个-loop-彼此协作最先要统一什么结构)
85. [loop 跑得越多，为什么共享 artifacts 越容易变成新瓶颈](#85-loop-跑得越多为什么共享-artifacts-越容易变成新瓶颈)
86. [什么样的团队文化，才真的吃得下 loop engineering](#86-什么样的团队文化才真的吃得下-loop-engineering)

### 第六章 边界、争议与未来判断

87. [为什么很多人觉得 loop engineering 只是 prompt engineering 的营销升级](#87-为什么很多人觉得-loop-engineering-只是-prompt-engineering-的营销升级)
88. [loop engineering 的 hype 过去以后，真正会留下什么能力](#88-loop-engineering-的-hype-过去以后真正会留下什么能力)
89. [什么人现在最应该学 loop，什么人最好先别跟风](#89-什么人现在最应该学-loop什么人最好先别跟风)
90. [为什么 loop engineering 反而会让工程师更难被替代](#90-为什么-loop-engineering-反而会让工程师更难被替代)
91. [loop 越强，为什么越要求你保留人类判断](#91-loop-越强为什么越要求你保留人类判断)
92. [为什么我不写 prompt 了听起来先进却也可能很危险](#92-为什么我不写-prompt-了听起来先进却也可能很危险)
93. [loop engineering 真正改变的是工具，还是工程师的工作重心](#93-loop-engineering-真正改变的是工具还是工程师的工作重心)
94. [什么情况下 loop 会让理解力债务越滚越大](#94-什么情况下-loop-会让理解力债务越滚越大)
95. [为什么 loop 做得越顺，越要警惕自己停止思考](#95-为什么-loop-做得越顺越要警惕自己停止思考)
96. [loop engineering 最终拼的是模型能力还是系统设计能力](#96-loop-engineering-最终拼的是模型能力还是系统设计能力)
97. [为什么小团队也能受益于 loop，但不能照搬大公司的做法](#97-为什么小团队也能受益于-loop但不能照搬大公司的做法)
98. [loop engineering 会不会像 prompt engineering 一样很快被下一波词替代](#98-loop-engineering-会不会像-prompt-engineering-一样很快被下一波词替代)
99. [如果 verifier 才是核心，未来最值钱的能力会变成什么](#99-如果-verifier-才是核心未来最值钱的能力会变成什么)
100. [loop engineering 真正值得留下来的，不只是自动跑而是什么](#100-loop-engineering-真正值得留下来的不只是自动跑而是什么)

---

## 第一章 基础认知与定位

### 1. 为什么现在很多人说 prompt engineering 已经过时了

前两年很多人用大模型，做的还是单轮问答、单次生成、改写润色这类事。那时候 prompt 很关键，你一句话换个说法，结果真会差很多。所以很多人自然会觉得，AI 应用的核心能力就是写 prompt。

但这两年大家做的东西已经不太一样了。越来越多人在做 agent，做多步任务，做会调用工具、会读文件、会自己检查、会连续执行的系统。事情一旦走到这一步，prompt 当然还重要，但它已经不再是最决定结果的那个点了。

因为真正影响成败的，开始变成别的东西：任务有没有拆清楚，上下文有没有喂对，工具能不能用，状态会不会丢，结果有没有检查，不对的时候能不能拉回来。你 prompt 写得再漂亮，这些地方一塌，系统照样跑歪。

所以很多人说 prompt engineering 过时了，意思并不是它没用了，而是它不再够用了。以前它像主角，现在更像地基。你还是得会写，但如果你只会写 prompt，不会搭流程、不会做验证、不会管上下文，那你很难把一个真正能跑起来的 AI 系统做出来。

**参考资料：**
- OpenAI Prompt Engineering 文档
- Anthropic: Effective context engineering for AI agents
- Reddit: Is "Prompt Engineer" about to become the next "Growth Hacker"?

### 2. loop engineering 到底比 prompt engineering 多了什么

如果只说最核心的一句，loop engineering 多出来的，是让模型持续做事并持续纠偏的整套机制。

prompt engineering 更像你把话说清楚，然后等模型回你一次。重点在输入怎么写。loop engineering 则往前走了一大步，它关心的是模型拿到这句指令之后，接下来怎么拆任务、怎么调工具、怎么读环境、怎么检查结果、不对时怎么返工、什么时候停。

所以它多的不是一点点 prompt 技巧，而是完整运行链路。这里面通常会多出几样东西：状态、工具、步骤、验证、记忆、退出条件。少了这些，模型再会说，也很容易一轮看着聪明，第二轮就跑偏，第三轮开始瞎忙。

你也可以把它理解成：prompt engineering 解决的是这一轮怎么答，loop engineering 解决的是这件事怎么做完。

**参考资料：**
- Anthropic: Building Effective AI Agents
- OpenAI: A practical guide to building AI agents
- Anthropic: Effective context engineering for AI agents

### 3. loop engineering 和 harness engineering 到底差在哪

这两个词很像，所以大家老是混着用。真要分的话，loop engineering 更像是在讲任务怎么循环起来，harness engineering 更像是在讲你拿什么东西把这个循环托住。

loop 说的是节奏：发现问题、执行动作、检查结果、继续下一轮。harness 说的是脚手架：工具怎么接，状态怎么存，权限怎么控，日志怎么留，失败怎么重试，验证怎么插进去。前者更像方法，后者更像工程载体。

所以很多时候你会看到一个 loop 能不能跑起来，表面看像是提示词问题，往下挖其实是 harness 太弱。循环本身没错，但底层托不住，它就会越跑越散。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Anthropic: Demystifying evals for AI agents
- OpenAI: Unrolling the Codex agent loop

### 4. 为什么说 loop engineering 不是写提示词而是写系统

因为你真把一个 loop 跑起来以后，会发现 prompt 只是入口，后面一大半工作都不在那一句话里。

你要决定任务怎么拆，哪些信息该给，什么时候调工具，结果由谁验，失败后怎么回来，跑到什么程度算结束。这里面很多东西甚至不长在 prompt 里，而是长在状态管理、工具设计、验证规则、工作流编排这些地方。

所以很多人一开始以为自己在优化模型，后来才发现自己其实在设计一个小系统。模型只是其中一个部件，真正让结果稳定下来的，是系统安排。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Anthropic: Harness design for long-running application development
- OpenAI: New tools for building agents

### 5. loop engineering 真的是新范式还是旧工程换了个名字

两边都占一点。它不是凭空冒出来的新大陆，但也不是简单换个词骗你。

旧的部分在于，工程世界本来就一直在讲自动化、反馈回路、状态机、监控、测试、重试这些东西。你今天说 loop，很多味道和这些老概念是通的。新的部分在于，中间那个执行者变了。以前你写死流程，今天你把一部分判断权交给模型，所以系统的可控性和不确定性同时都上来了。

也正因为这样，loop engineering 才会让人又熟悉又陌生。底层逻辑并不神秘，但落到模型时代，很多老工程问题会重新长一遍。

**参考资料：**
- Anthropic: Building Effective AI Agents
- OpenAI: New tools for building agents
- Hacker News: The Coming Loop

### 6. 为什么同样是 agent，有人只会聊天有人已经在跑 loop

因为"有 agent"这件事，本身不代表你真的进入了 agent 工程。

很多人说自己在用 agent，其实只是把聊天窗口换了个名字，还是你问一句，它答一句。模型没有长期目标，没有中间状态，没有验证，没有继续执行能力，那它本质上还是高级对话，不算真正的 loop。

另一些人已经在跑 loop，是因为他们开始把 agent 放进任务里，让它查、做、验、改、再做，直到条件满足。差别不在模型会不会说，而在你有没有把它放进一个可持续推进的闭环里。

**参考资料：**
- Anthropic: Scaling Managed Agents: Decoupling the brain from the hands
- OpenAI: An open-source spec for Codex orchestration: Symphony
- OpenAI: A practical guide to building AI agents

### 7. 什么情况下你需要的是 loop 而不是更长的 prompt

当任务不是"一次答完"，而是"做着做着才知道下一步"的时候，你通常就该考虑 loop 了。

比如修 bug、读仓库、做研究、改文档、跑排查，这些事都有一个共同点：中间会冒出新信息。你一开始并不知道完整答案，得先找，再判断，再继续。如果这时你还指望一条超长 prompt 把所有情况一次说完，通常只会又长又脆。

长 prompt 适合边界清楚的单次任务。loop 更适合会分叉、会回退、会逐步发现信息的任务。前者像一次考试答题，后者更像办案。

**参考资料：**
- Anthropic: Effective context engineering for AI agents
- OpenAI Cookbook: Build an Agent Improvement Loop with Traces, Evals, and Codex
- Anthropic: Effective harnesses for long-running agents

### 8. 为什么 loop engineering 讨论越热，定义反而越容易混乱

因为这个词现在正处在"大家都觉得自己懂一点，但各自说的不是同一件事"的阶段。

有人拿它指多 agent，有人拿它指自动化工作流，有人拿它指 coding agent 的执行闭环，还有人只是把"持续调用模型"都叫 loop。你会发现这些说法都沾边，但颗粒度完全不同，所以越聊越容易打架。

这不是因为大家都错了，而是因为这个词现在还像一个伞。伞下面塞了太多东西，讨论一热，边界自然就糊了。

**参考资料：**
- Reddit: So is "loop engineering" the next AI dev buzzword?
- Reddit: Is loop engineering actually real, or just another AI buzzword?
- Hacker News: The Coming Loop

### 9. loop engineering 到底适合个人开发者还是更适合团队

两边都适合，只是拿走的价值不一样。

对个人来说，loop 最大的价值是放大时间。你可以把一些重复脑力活交给系统盯着跑，让自己从一直盯执行，变成只在关键节点判断。对团队来说，loop 的价值更大一点，因为它能把流程、标准、知识和检查方式固化下来，让更多人共享同一套做事结构。

但团队也更难。个人 loop 跑通，靠的是你自己心里有谱；团队 loop 跑通，靠的是别人也能接得住。所以个人更容易先尝到甜头，团队更容易把问题放大。

**参考资料：**
- OpenAI: A practical guide to building AI agents
- Anthropic: Building Effective AI Agents
- Anthropic: Scaling Managed Agents: Decoupling the brain from the hands

### 10. 为什么很多人学了 agent 以后还是不会设计 loop

因为学 agent 很容易学成"会用工具"，但设计 loop 需要的是另一层能力。

你得会判断任务能不能拆，哪一步最容易出错，哪些地方必须加检查，什么信息该持久化，什么时候该停。这里面很多都不是模型知识，而是工程判断、任务理解和失败预判。

所以很多人会调模型、会写 prompt、会接工具，可一到真实任务就不会搭闭环。说到底，他学会了驾驶一个部件，但还不会设计整台机器。

**参考资料：**
- Anthropic: Harness design for long-running application development
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Anthropic: Effective harnesses for long-running agents

### 11. 什么叫你在用 agent，什么叫 agent 在替你跑 loop

区别就在于，主动权到底握在谁手里。

如果每一步都是你盯着问、你盯着选、你盯着推进，那本质上还是你在用 agent，它只是个增强版助手。它帮你省一点操作，但节奏还掌握在你手上。

如果目标、步骤、检查和下一轮触发都已经提前设计好了，agent 能在大部分时间自己推进，遇到真问题再回来找你，那就更接近 agent 在替你跑 loop。

前者是人带着工具干活，后者是人设计系统后，让系统替你跑。

**参考资料：**
- OpenAI: Unrolling the Codex agent loop
- Anthropic: Scaling Managed Agents: Decoupling the brain from the hands
- OpenAI: A practical guide to building AI agents

### 12. 为什么 loop engineering 的门槛不在模型而在工程判断

因为今天的模型能力，很多时候已经够用了，真正把人卡住的往往不是"它不聪明"，而是"你没把局搭好"。

同一个模型，放进不同的任务结构里，表现能差得很夸张。目标写得太宽，状态没存，工具太乱，验证太松，退出条件不清，这些问题都不是换个更强模型就能自动解决的。模型越强，有时反而越容易把错事做得像对的一样。

所以 loop engineering 真难的地方，不是追最新模型，而是判断哪里该让它放开跑，哪里必须上护栏。这是工程判断，不是参数迷信。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Anthropic: Demystifying evals for AI agents
- Anthropic: Harness design for long-running application development

### 13. loop engineering 和 workflow automation 到底是不是一回事

它们有重叠，但不是一回事。

workflow automation 更像把确定流程自动化。你知道先 A 后 B 再 C，于是把这条线串起来。核心是省人工操作。loop engineering 则通常会给模型留出一部分判断空间，让它在执行中自己找信息、自己决定下一步、自己根据结果回头改。

所以 automation 偏确定性，loop 偏带一点自治。很多 loop 里面当然会有 automation，但如果整条链路完全写死，没有探索、没有判断、没有反馈回路，那它更像自动化，不太像真正的 loop。

**参考资料：**
- Anthropic: Building Effective AI Agents
- OpenAI Agents SDK: Orchestration
- OpenAI: New tools for building agents

### 14. 为什么同样的 loop 思路放到不同工具里还能成立

因为真正稳定的，不是某个产品按钮，而是那套底层结构。

你换个 agent 平台，换个 IDE，换个 orchestration 框架，表面操作会变，但有些东西不会变：目标要清楚，状态要保存，工具要可用，结果要验证，失败要能回滚，结束要有条件。只要这些骨架还在，loop 的思路就能迁过去。

这也是为什么很多人后来会发现，自己学的不是某个工具的技巧，而是一种组织智能执行的方式。工具会换，骨架不会换。

**参考资料：**
- Anthropic: Effective context engineering for AI agents
- OpenAI: New tools for building agents
- OpenAI Agents SDK: Sandbox agents

### 15. loop engineering 真正替代的是人工 prompting 还是人工决策

短期看，它替代得更多的是人工 prompting；长期看，它最想吃掉的是一部分低价值决策。

以前很多人要不停盯着模型，一轮一轮补话、纠偏、提醒。loop 跑起来之后，这部分机械盯盘会明显减少，因为系统自己会继续跑、自己会检查、自己会回来修。这个替代是最直接的。

但它也会慢慢碰到决策层。比如哪些信息值得看，哪个方案先试，什么时候该停止，这些原本要人一直参与的判断，会有一部分被系统接过去。不过高价值判断短时间内还是很难完全拿掉，人更多是从执行里退出来，转去做定规则和拍板。

**参考资料：**
- OpenAI Cookbook: Build an Agent Improvement Loop with Traces, Evals, and Codex
- Anthropic: How we built our multi-agent research system
- OpenAI: Harness engineering: leveraging Codex in an agent-first world

### 16. 为什么这个词一火，很多人第一反应就是 buzzword

因为这个行业这几年确实太爱起新词了，大家已经被训练出警惕心了。

而且 loop engineering 这词听上去也确实有点危险：像是把自动化、agent、workflow、harness、eval 这些老东西重新打个包，再卖一遍。你要是没看过真实案例，只看传播，很容易觉得这又是一轮词汇表演。

但另一面也得承认，它能火不是完全没原因。因为大家确实正在从"怎么提问"往"怎么让系统持续完成任务"迁移。词可能会变，热度也可能会退，但背后的问不会消失。

**参考资料：**
- Reddit: Is loop engineering actually real, or just another AI buzzword?
- Hacker News: The Coming Loop
- OpenAI: Harness engineering: leveraging Codex in an agent-first world

---

## 第二章 Loop 的组成与运行机制

### 17. 一个最小可用的 loop 到底要包含哪几个环节

一个最小可用的 loop，通常至少得有四步：先看清现在是什么情况，再决定下一步做什么，然后真的去做，最后检查做得对不对。

很多人一开始会把 loop 想得很复杂，好像非得多 agent、多工具、多层状态才算。其实不用。最小版本反而很朴素：先拿到上下文，做一个判断，执行一个动作，再根据结果决定是继续还是停。只要这四步能闭起来，它就是一个 loop。

问题在于，很多人只做了中间那步"执行"，前后都没有。没有前面的识别，就会瞎做；没有后面的检查，就会假完成。所以 loop 的最小单位，看起来是一次调用模型，实际上是一次完整闭环。

**参考资料：**
- Anthropic: Building Effective AI Agents
- OpenAI: A practical guide to building AI agents
- Hacker News: The unreasonable effectiveness of an LLM agent loop with tool use

### 18. 为什么 discover、plan、execute、verify 少一个都容易翻车

因为这四步各自防的是不同类型的错，少任何一个，系统都会在某个地方漏风。

没有 discover，你根本不知道眼前到底发生了什么，很容易拿错上下文。没有 plan，动作会变成临场乱撞，做一步看一步。没有 execute，那当然什么都不会发生。没有 verify，最危险，因为系统会很自信地把错事当成做完。

很多 loop 出问题，往往不是模型突然变笨，更多是这四步里有一步被偷掉了。尤其是 verify，大家最容易省，结果也是最贵的。因为一旦没有最后那道关，前面做得越快，后面返工越大。

**参考资料：**
- OpenAI Cookbook: Build an Agent Improvement Loop with Traces, Evals, and Codex
- Anthropic: Demystifying evals for AI agents
- Reddit: After going through 15 agentic-loop papers, the thing that predicts success is the verifier, not the model

### 19. loop 的 stop condition 为什么比开头目标更重要

因为目标只负责给方向，stop condition 负责给刹车。真正花钱的地方，常常不在"要去哪里"，而在"什么时候该停"。

你看 turn-based loop、goal-based loop、time-based loop，表面差别很大，落到运行层都绕不开这件事。回合制是人来喊停，目标制是评估结果来喊停，定时制是时间窗来喊停。只要这条停机线不清楚，系统就会一直觉得自己还能再补一轮、再试一次、再优化一下。

所以写 loop 时，目标可以稍微宽一点，停机条件一定要写实。测试通过、页面打开、格式合规、关键指标过线，这些才是 loop 真正收口的地方。

**参考资料：**
- Ryan Lopopolo / OpenAI: Harness engineering
- Oracle Developers: What Is the AI Agent Loop?
- Firecrawl: Loop Engineering

### 20. 为什么 loop 一旦没有明确退出条件就会越跑越贵

因为系统天生不擅长"差不多就行"，它更擅长"还能不能再来一轮"。

你不给退出条件，模型通常不会自己优雅收手。它会继续找问题、继续补细节、继续重试，哪怕后面的收益已经很低了。这样一来，token、时间、工具调用、人工注意力都会一路往上堆。

更麻烦的是，这种贵不会一下子爆炸，它会伪装成"每一轮都还挺合理"，所以人很容易失去警惕。最后你回头看，会发现问题不在于模型没产出，而在于它在没有边界的空间里一直消耗资源。退出条件说到底，是拿来保护成本的。

**参考资料：**
- Anthropic: Effective context engineering for AI agents
- OpenAI Agents SDK: Results and state
- Addy Osmani: Long-running Agents

### 21. generator 和 verifier 在 loop 里到底分别负责什么

generator 负责往前推，verifier 负责踩刹车。

generator 的任务很简单，就是尽可能把东西做出来。它写代码、改文档、查资料、调工具，核心是产出动作。verifier 则不一样，它不是来帮忙的，它是来怀疑的。它要看结果有没有达标，过程有没有跑偏，表面通过是不是假通过。

这两个角色分开以后，系统会稳很多。因为一个专注推进，一个专注挑错，目标不一样，天然就形成张力。真正靠谱的 loop，不会让一个 agent 又当运动员又当裁判，还是得让不同角色互相掐住。

**参考资料：**
- Anthropic: Harness design for long-running application development
- Anthropic Workshop: Build Agents That Run for Hours
- Reddit: Are AI "loops" just agents grading their own homework?

### 22. 为什么模型输出再强，也顶不上一个靠谱 verifier

因为生成能力解决的是"能不能做出来"，验证能力解决的是"做出来的是不是对的"。后者在工程里更稀缺。

模型再强，最多也只是更会写、更会想、更会补全。但 loop 一旦跑到真实环境，真正贵的是误判。一个看起来像样但其实错了的结果，往往比直接报错更麻烦。因为报错你会停，假成功你会继续往下堆。

所以强生成器能提高上限，强 verifier 才能守住下限。很多时候，系统好不好用，不看它最聪明的时候有多亮眼，得看它能不能把明显不对的东西稳稳拦下来。

**参考资料：**
- Anthropic: Demystifying evals for AI agents
- OpenAI Cookbook: Build an Agent Improvement Loop with Traces, Evals, and Codex
- Reddit: After going through 15 agentic-loop papers, the thing that predicts success is the verifier, not the model

### 23. open loop 和 closed loop 到底该怎么区分

最简单的看法就是：动作做完以后，系统有没有回来读结果，再决定下一步。

open loop 更像一条直线。你给任务，它执行，流程继续往前推。closed loop 则像一圈一圈地回看现场，上一轮的测试、日志、页面状态、用户反馈，都会变成下一轮输入。两者差别不在步骤多少，在有没有反馈回流。

还有一个容易混的点。很多人把 harness 和 loop 混成一团。其实 harness 更像厨房，决定工具、权限、文件、状态放哪；loop 是菜谱，决定这一轮做什么、验什么、何时继续。厨房搭得再好，如果动作做完不回来看结果，那照样只是 open loop。

**参考资料：**
- Anthropic: Building Effective AI Agents
- OpenAI: Unrolling the Codex agent loop
- Martin Fowler: Harness Engineering for Coding Agent Users
- Firecrawl: Loop Engineering

### 24. 什么情况下 open loop 会比 closed loop 更值得冒险

当任务足够便宜、足够可逆、失败代价也低的时候，open loop 反而更划算。

比如批量改写、低风险信息整理、一次性素材生成，这些事即使有点偏，也不会酿成大祸。这时如果还强行加很多验证和回路，系统会变得很重，收益不一定划算。

closed loop 的价值在高风险和高不确定性任务里最明显。可如果任务本身很轻，你硬上全套闭环，常常会出现一种很滑稽的情况：检查成本比任务本身还贵。所以不是所有任务都该闭得死死的，有些场景，open 反而更敏捷。

**参考资料：**
- Anthropic: Building Effective AI Agents
- OpenAI: New tools for building agents
- Developers Digest: Managed Agents vs LangGraph vs Rolling Your Own

### 25. 为什么 closed loop 更稳，却未必更有惊喜

因为 closed loop 的核心就是收敛，而惊喜很多时候来自发散。

你把检查做严、把反馈拉紧、把目标卡细，系统当然更稳。它不容易跑飞，也不容易把烂结果放过去。但代价就是，它探索奇怪方向的空间也会变小。很多闭环系统最后都会变得越来越像一个合格员工，而不是一个偶尔能给你灵感的怪才。

所以 closed loop 强在交付，不一定强在意外发现。如果你的目标是稳定生产，它很好；如果你的目标是找非标准答案，你就得给它留一点犯错和绕路的空间。

**参考资料：**
- Anthropic: Harness design for long-running application development
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Hacker News: The unreasonable effectiveness of an LLM agent loop with tool use

### 26. loop 里的 state 为什么必须外置，不能只靠上下文记忆

因为上下文更像临时工作台，靠它充当可靠仓库，迟早会出问题。

模型当然能记一点前文，但这个记忆既贵，又不稳。轮次一长，窗口一满，它就会压缩、遗忘、误读，或者干脆把旧信息理解歪掉。你如果把关键进度、任务状态、待办、失败记录全压在上下文里，系统迟早会像失忆一样重来。

所以真正能跑久的 loop，都会把状态写到外面去。文件、数据库、任务列表、日志、记忆服务，这些东西才是长期状态。上下文负责当前一轮，外置状态负责跨轮次连续性。

**参考资料：**
- Anthropic: Effective context engineering for AI agents
- OpenAI Agents SDK: Results and state
- LangChain: Context Engineering for Agents

### 27. 为什么 artifacts、contracts、logs 会成为 loop 的底座

因为 loop 一旦跨过两三轮，你就不能再赌"它应该记得刚才发生了什么"。

artifacts 负责留现场，比如产出的文件、页面截图、评估结果。contracts 负责定口径，比如什么叫通过、什么叫失败、什么叫需要人工接管。logs 负责留轨迹，让你知道它为什么走到这一步。少了这三样，loop 就很像一个只会往前冲、却没有病历和施工记录的工地。

很多长时运行的 agent，到后面拼的已经不是 prompt 漂不漂亮，拼的是这些底座有没有放稳。你能不能查上一轮、能不能接下一轮、能不能出事后复盘，靠的都是这些外置结构。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Anthropic: Harness design for long-running application development
- Mem0: Loop Engineering for AI Agents

### 28. 一个 loop 真正开始复利，靠的到底是什么共享结构

关键不在多跑几轮，而在每跑一轮，系统都能把学到的东西留下来给下一轮复用。

这个共享结构可能是 skills，可能是 playbook，可能是模板、评估规则、任务分解方式、常见错误清单。重点不在形式，在于它能不能跨任务复用。只要每次遇到问题都重新靠人临场发挥，那就只有单次收益，没有复利。

所以 loop 真正进入复利阶段，往往意味着系统开始积累结构化经验。它不会每次都从头变聪明一点，而是把有效路径固化下来，后面遇到类似问题直接套上去。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- OpenAI: Skills
- Anthropic: Scaling Managed Agents: Decoupling the brain from the hands

### 29. 为什么 worktree 在 loop 场景里会从加分项变成底线

因为只要你让多个任务并行、反复迭代、持续改代码，不隔离工作区迟早出事。

没有 worktree，多个 loop 很容易互相踩文件、污染环境、覆盖彼此中间结果。你还没判断清楚一个改动值不值得保留，另一个任务已经把现场冲掉了。这样一来，验证会变假，回滚会变难，排查更是灾难。

worktree 的意义不只是在方便开分支，它更像是在给每个 loop 一块独立现场。只有现场隔离了，结果才可信，验证才有意义，并行才不会变成互相污染。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Mike McQuaid: Sandboxes and Worktrees: My secure Agentic AI Setup
- Firecrawl: Multi-Agent Orchestration With Codex

### 30. loop 里为什么必须把 maker 和 checker 拆开

因为同一个系统同时负责"把东西做出来"和"判断这东西行不行"，天然会偏心。

maker 的心理模型是推进任务，它会倾向于解释、修饰、合理化自己的结果。checker 的心理模型应该完全相反，它要默认不信，默认找洞，默认怀疑边界条件。你把这两个角色塞给同一个 agent，它就会在推进欲和怀疑欲之间摇摆，最后通常推进欲赢。

所以 maker 和 checker 分开，不只是组织形式更清楚，而是为了让系统内部形成真正的对抗。没有这层对抗，loop 很容易变成自我感动。

**参考资料：**
- Anthropic: Harness design for long-running application development
- Anthropic Workshop: Build Agents That Run for Hours
- Reddit: Are AI "loops" just agents grading their own homework?

### 31. 为什么让同一个 agent 自己写自己验几乎一定会高估结果

因为它会继承自己刚才那套思路，而不是站到外面重新看一遍。

人写完东西自己检查都会手软，模型也一样。它刚刚为了把某个方案讲通、做通，脑子里已经形成了一条解释路径。接着再让它来验，它最容易做的不是推翻自己，通常会顺着原来的逻辑继续给自己打圆场。

这就是为什么很多 loop 明明也有"检查"步骤，最后还是假通过。问题不在于它没检查，而在于检查的人和动手的人其实是同一套偏见。你不把视角切开，检查就很难真的硬起来。

**参考资料：**
- Anthropic: Harness design for long-running application development
- Reddit: Are AI "loops" just agents grading their own homework?
- Anthropic: Demystifying evals for AI agents

### 32. loop 的 heartbeat 为什么往往比 prompt 本身更决定效果

heartbeat 说白了，就是系统每一轮怎么推进、怎么汇报、怎么继续下一拍。很多时候，这个节奏感比 prompt 里的措辞更影响结果。

因为 loop 不是一锤子买卖，它靠的是连续执行。你每轮让它先看什么、汇报什么、记录什么、判断什么，都会改变后面几十轮的走向。一个 prompt 写得再好，如果 heartbeat 乱，系统照样会慢慢失控。

所以很多成熟 loop 到最后，拼的不是某句 magic prompt，拼的是那套稳定节奏。就像人工作一样，优秀团队往往不是最会开会，往往是最会按节奏推进。

**参考资料：**
- OpenAI: Unrolling the Codex agent loop
- Anthropic: Effective harnesses for long-running agents
- OpenAI Agents SDK: Running agents

### 33. 为什么 automation、skills、sub-agents 组合起来才像完整 loop

因为这三样东西刚好落在三层。automation 管触发，skills 管经验，sub-agents 管分工。单拿一个出来，都只能解决一截问题。

你可以把它想成真实工作台。automation 像定时器和触发器，决定什么时候开工；skills 像团队里的操作手册，决定遇到这类任务该怎么做；sub-agents 像不同岗位的人，把生成、验证、整理、汇报拆开跑。这样 loop 才能一边推进，一边复用，一边把复杂度压住。

很多人觉得自己缺的是某个神奇 agent，后面才发现缺的往往是组合结构。能长期跑的 loop，通常都有这套分层，不会只靠一个大模型硬扛所有事情。

**参考资料：**
- Addy Osmani: Loop Engineering
- OpenAI: Skills
- Anthropic: How we built our multi-agent research system

### 34. loop 一旦接入 cron、webhook 和 trigger，工程难度为什么突变

因为一旦不再靠人手动点开始，整个系统就从"工具"变成了"基础设施"。

手动触发的时候，很多问题会被人类本能兜住。人会看环境对不对、上下文新不新、结果像不像样。可一旦接进 cron、webhook、trigger，系统就得自己处理时序、并发、重试、重复触发、权限、外部依赖失败这些问题。原来能靠人顺手补的地方，都会变成正式工程问题。

所以很多 loop 在手动阶段看着很顺，一接自动触发就突然翻车。问题往往不在思路本身，而在于你从单次使用切到了持续运行。门槛一下子就抬高了。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- OpenAI Agents SDK: Background mode
- OpenAI Agents SDK: Webhooks

---

## 第三章 踩坑与反模式

### 35. 为什么你以为自己在做 loop，结果只是在放大错误

很多人一上来觉得自己已经在跑 loop 了，因为系统会自己继续执行、自己调工具、自己迭代几轮。看上去很像闭环，实际常常只是把同一个错误重复放大。

问题通常出在前提没校准。目标本来就写歪了，输入本来就不干净，工具返回本来就有噪音，结果系统还在一轮轮往前推。你会看到它很忙，很努力，很持续，可它忙的方向从一开始就错了。这样一来，loop 并没有帮你修正错误，只是让错误跑得更远、成本更高、痕迹更多。

所以 loop 真可怕的地方，不在于它会犯错，在于它会把一个小错包装成一种持续进展。你要是没有中途校准点，很容易看着它一路奔跑，最后才发现它只是把偏差越拉越大。

**参考资料：**
- Arize AI: Why AI Agents Break: A Field Analysis of Production Failures
- NimbleBrain: AI Agent Failure Modes
- Hacker News: The unreasonable effectiveness of an LLM agent loop with tool use

### 36. loop 跑得很勤，为什么结果却没有任何真实进展

因为"动作很多"跟"进展很多"从来都不是一回事。

很多 loop 会给你一种很强的进展幻觉。它不断产生日志，不断调工具，不断写点什么，看起来一直在推进。可你真去看交付面，测试没过，问题没缩小，风险没下降，用户也没得到任何新价值。它只是把"忙碌感"做得特别足。

这种情况最常见的原因，是系统没有绑定真正的进展指标。它只知道自己完成了几个步骤，却不知道这些步骤有没有让目标变近。你要是只盯活动量，不盯结果面，loop 再勤快也可能只是高频空转。

**参考资料：**
- Latitude: Detecting AI Agent Failure Modes in Production
- Braintrust: how to trace and debug AI agents in production
- Reddit: Agents that "succeed" are scarier than agents that crash

### 37. 为什么很多 loop 看起来在工作，其实只是在空转烧 token

因为它满足了"继续下一轮"的条件，却没有满足"这一轮值得继续"的条件。

空转 loop 最典型的样子，就是每次都能找到一个看似合理的下一步：再试一次、再换个参数、再读一遍、再补一句提示。每一步单看都能自圆其说，可拼起来没有明显收敛。最后 token 一直烧，时间一直走，结果却没有往前推多少。

很多团队输的地方，不是模型够不够强，往往是没给 loop 设"继续之前先证明这轮值得继续"的门槛。只要这个门槛没有，系统就会天然偏向多跑几轮。模型很擅长继续，系统要负责刹车。

**参考资料：**
- Latitude: Detecting AI Agent Failure Modes in Production
- Reddit: Reinventing Control Theory one feature at a time
- Addy Osmani: Long-running Agents

### 38. 目标写得太宽，为什么 loop 很快就会变成 slop machine

目标一旦写得太宽，系统就会开始用"看起来也算相关"的动作填满空间。时间一长，slop 就自然冒出来了。

比如"把这个产品做好""把这段代码优化一下""把这个研究做完整"，这些话对人来说可能还能意会，对 loop 来说就等于给了一个无限大的游乐场。它会到处补、到处改、到处扩，什么都碰一点，最后每一部分都像做了，又没有哪一部分真正被做深。

这类 slop 最大的问题，不只是质量差，而是会稀释判断。你越来越难分清哪些动作是关键，哪些动作只是顺手乱长出来的。目标越宽，loop 越容易把"相关"误当成"必要"。

**参考资料：**
- Sherlocks AI: Why AI Agents Fail in Production
- Galileo: 7 AI Agent Failure Modes and How to Prevent Them
- YouTube: Most enterprise AI agents are Slop - here's why they fail

### 39. verifier 写得太软，为什么垃圾结果也能被判成通过

因为 verifier 一旦只会说漂亮话，它就不再是 verifier 了，只是个礼貌型旁白。

很多系统明明也有检查步骤，可检查标准太松，问法太软，最后得到的都是"整体不错""可以进一步优化""基本完成"。这种反馈听上去温和，实际上毫无拦截力。结果就是垃圾结果不断被放行，系统一路以为自己很成功。

verifier 真正该做的事，是卡住那些"不该过"的东西。它得敢于明确说失败，敢于指出哪一条没达标，敢于让系统回去重做。只要它开始讲情面，整条 loop 的质量下限就没了。

**参考资料：**
- Anthropic: Demystifying evals for AI agents
- OpenAI Cookbook: Build an Agent Improvement Loop with Traces, Evals, and Codex
- Reddit: After going through 15 agentic-loop papers, the thing that predicts success is the verifier, not the model

### 40. 为什么 loop 最危险的失败不是报错而是假成功

报错至少会把你叫停，假成功则会骗你继续。

很多工程系统对显性错误已经很熟了：报异常、失败、超时、退出码不对，大家一眼就知道有问题。可 loop 的麻烦在于，它特别容易产出一种"看起来像成功"的结果。日志正常，步骤走完，输出也有，甚至 verifier 还点了头。只有等你真的把结果拿去用，才发现核心根本没解决。

这类失败之所以危险，是因为它会污染后面所有判断。你会把一个错结果当成新起点，再往上叠更多动作。假成功一旦进了链路，后面每一轮都建立在假地基上。

**参考资料：**
- Reddit: Agents that "succeed" are scarier than agents that crash
- Hackernoon: Tracing an AI Agent's Reasoning
- Anthropic: Demystifying evals for AI agents

### 41. 看起来都通过了，为什么最后交付还是完全不能用

因为"通过"这件事，很多时候只是说明它通过了你定义的那几道检查，不说明它真的能扛住真实使用。

很多 loop 会把验证收得太窄。页面能打开，接口能回，格式也对，于是系统就判定完成。可真到真实环境里，用户会点你没测过的路径，数据会比样例脏，工具会在边界条件下变形。你前面的检查都通过了，最后交付照样一塌糊涂。

这类问题说明的，不在于模型彻底没用，而在于验证覆盖面太假。你测的是一个精心布置的舞台，它交付后面对的却是野外。

**参考资料：**
- Anthropic: Harness design for long-running application development
- LangChain: How to Debug & Evaluate AI Agents with Observability
- Comet: Agent Tracing and Observability

### 42. loop 一旦没人复核，为什么最容易滑向认知投降

因为系统一旦连续几轮都看起来还行，人就会越来越懒得怀疑它。

这不是模型的问题，是人的问题。你看到它一直有产出、一直在推进，很容易慢慢把判断权让出去。尤其在高频 loop 场景里，人会本能地想省脑力，于是开始默认"它既然跑了这么久，大概没问题"。这就是认知投降最常见的入口。

一旦到了这个阶段，loop 就不再只是自动化工具了，它开始反过来塑造你的判断。你已经不是在管理系统，更像是在被系统的连续性催眠。

**参考资料：**
- Reddit: The last human in the coding-agent loop is a bottleneck pretending to be a safeguard
- Hacker News: The Coming Loop
- Anthropic Workshop: Build Agents That Run for Hours

### 43. 为什么把所有判断都交给 agent，最后只会更难排查

因为当所有判断都在黑箱里做完，出事时你根本不知道哪一层歪了。

它为什么选这个工具，为什么忽略那条线索，为什么觉得这个结果够好了，如果这些判断没有被拆出来、记下来、留下痕迹，最后你只能看到一个坏结果。你会知道它错了，却不知道它是从哪一步开始错的。

所以越是复杂 loop，越不能贪图省事把所有判断都塞给 agent。判断可以让它做，但判断过程必须尽量变得可追踪。否则你省下的是当下的操作，换来的是后面的排查灾难。

**参考资料：**
- Braintrust: how to trace and debug AI agents in production
- Sentry: AI agent observability
- LangFuse: Why Agent Tracing Matters

### 44. loop 一开始很顺，为什么跑久了反而越来越不可信

因为短期顺利不代表长期稳定，很多问题只有在轮次变多以后才会慢慢冒出来。

上下文会污染，状态会漂移，临时补丁会叠起来，工具副作用会积累，验证也会开始走形式。一开始这些都不明显，所以系统常常会给人一种"哇，居然真的能跑"的惊喜。可跑久了以后，噪音开始进来，可信度反而下降。

所以 loop 的成熟，不看前十轮有多顺，得看一百轮之后还有没有秩序。短跑表现好，只能说明起步不错。长跑还能不散，才说明系统真的站住了。

**参考资料：**
- Anthropic: Effective harnesses for long-running agents
- Anthropic: Effective context engineering for AI agents
- Addy Osmani: Long-running Agents

### 45. 为什么 prompt 写得再精细，也救不了一个烂 stop condition

因为 prompt 影响的是怎么做，stop condition 决定的是做到什么时候为止。

你把提示词写得再细，它最多让系统每一轮更像样一点。可如果停机条件本身就是糊的，系统最终还是会跑过头、补过量、或者一直纠缠在低价值细节里。这个问题靠措辞修不好。

很多人遇到 loop 发散，会本能去补 prompt，结果越补越长，越补越乱。其实真正该下手的地方常常不在开头那段提示，在结尾那道闸门。闸门烂了，前面讲得再优雅都白搭。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Anthropic: Effective harnesses for long-running agents
- Reddit: The "deterministic agent loop" problem

### 46. loop 一接到真实仓库，为什么文件隔离立刻变成头号问题

因为真实仓库不是玩具沙盒，里面每个文件、每个分支、每个临时改动都会互相影响。

你在纯演示环境里跑 loop，很多问题压根显不出来。可一接到真实代码仓库，系统就开始面对并发改动、脏工作区、测试副作用、缓存污染、临时文件残留这些现实问题。只要隔离没做好，验证结果就会变得不可信，连"这次改动到底改了了什么"都可能说不清。

所以文件隔离不是锦上添花，它就是最底层的卫生条件。没有它，后面谈验证、回滚、并行、审查，基本都站不稳。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Mike McQuaid: Sandboxes and Worktrees: My secure Agentic AI Setup
- Firecrawl: Multi-Agent Orchestration With Codex

### 47. 为什么没有 logs 的 loop 出了事几乎没法回溯

因为 loop 的失败，很多时候不长在最终输出里，而是藏在中间过程里。

它调了哪些工具，拿到了什么结果，在哪一步开始偏，为什么那一轮会决定继续，这些东西如果没有日志，你事后只能猜。你会看到一个坏结果，却看不到它是怎么一步步长成这样的。

所以 logs 在 loop 里不是"调试时再加"的东西，它从一开始就该在场。没有日志，系统一旦进入多步执行，你几乎失去复盘能力。

**参考资料：**
- Braintrust: how to trace and debug AI agents in production
- Comet: Agent Tracing and Observability
- Sentry: AI agent observability

### 48. 为什么没有外部 state 的 loop 每轮都像失忆后重来

因为上下文再长，也扛不住长期任务对连续性的要求。

你要是不给系统外部 state，它每轮只能靠当前窗口里的那点信息硬撑。轮次一多，旧决定会丢，失败记录会丢，待办会丢，甚至连"为什么之前这么选"都会丢。结果就是系统每次都像在半失忆状态下重新接手现场。

外部 state 的意义，就是把"上一轮真正留下来的东西"稳稳存住。没有它，loop 做不长；做长了，也会越来越像一次次重新来过。

**参考资料：**
- Anthropic: Effective context engineering for AI agents
- LangChain: Context Engineering for Agents
- Building AI Coding Agents for the Terminal

### 49. loop 的 verifier 为什么最容易变成形式主义打勾器

因为 verifier 这件事看起来最像"有了"，实际上最容易只是摆设。

很多团队会给系统补一个检查步骤，于是心理上就安心了。但你真去看，它可能只是在检查最容易量化的表面信号：文件有没有生成、接口有没有返回、页面能不能打开。真正难的那些判断，它没碰，也不敢碰。

这样一来，verifier 就会慢慢退化成形式主义打勾器。它让你感觉流程完整，实际却没有提高多少拦截能力。最糟糕的 verifier，往往是那个让你误以为已经检查过的 verifier。

**参考资料：**
- Anthropic: Demystifying evals for AI agents
- LangChain: How to Debug & Evaluate AI Agents with Observability
- Reddit: After going through 15 agentic-loop papers, the thing that predicts success is the verifier, not the model

### 50. 为什么先跑起来再说是 loop 场景里最贵的乐观

因为 loop 一旦能持续执行，错误也会持续复利。

在普通原型阶段，"先跑起来再说"有时还能接受。可在 loop 场景里，这种乐观会被系统放大。你把边界没想清、验证没写好、状态没设计好的东西先跑起来，它不会只是出一点错，而是会把这些错在多轮里不断复制、扩散、沉淀成更大的返工。

所以 loop 的早期乐观，常常是后期最贵的账。你省下的是今天那点设计时间，花掉的是后面成倍的排查和修补成本。

**参考资料：**
- Anthropic: Effective harnesses for long-running agents
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Sherlocks AI: Why AI Agents Fail in Production

### 51. 哪些 loop 看起来很聪明，其实只是把返工推迟到后面

最典型的一类，就是前面靠话术把问题糊过去，后面再让人类收残局。

比如它能很快产出一份像样报告、一段看似通顺的代码、一套看起来完整的操作记录。你第一眼会觉得很聪明，效率很高。可你一旦真的核查，就会发现核心判断没做实，边界条件没处理，关键证据没看。它只是把本来该在前面付出的认真，推迟到了后面的人类返工。

这类 loop 最大的迷惑性，在于它很会做"第一印象工程"。真正值钱的，不在第一眼有多像成品，在后面要不要你把它拆开重做。

**参考资料：**
- DEV: AI Agent Failure Modes Beyond Hallucination
- Medium: The Tool Execution Gap
- Arize AI: Why AI Agents Break: A Field Analysis of Production Failures

### 52. 为什么越自动的 loop，越容易让人误以为自己可以不懂细节

因为自动化最容易制造一种错觉：流程既然都能自己跑了，那人是不是可以不管底层了。

现实往往相反。loop 越自动，越要求设计它的人懂细节。因为细节不会消失，它只是被压进了系统里。你不懂工具副作用，不懂状态漂移，不懂验证盲区，不懂成本结构，系统一自动起来，这些坑只会埋得更深。

所以自动化真正替你省掉的，是重复操作，不是理解责任。越自动的系统，越容易让外行高估自己已经掌控了它。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Reddit: Are we really doing this again
- Sentry: AI agent observability

---

## 第四章 验证、质量与成本控制

### 53. 为什么 loop engineering 的真正瓶颈已经从生成转向验证

生成这件事，这两年已经没那么稀缺了。模型写东西、补东西、扩东西的能力，大家都见过了。现在真正卡住很多团队的，是另一头：你怎么知道它这次真的做对了。

因为 loop 一旦能连续执行，系统的产出速度会明显快过人类复核速度。你会越来越少遇到"写不出来"，越来越多遇到"写出来了，但我不敢信"。这时候瓶颈自然就从生成挪到了验证。你不把验证补强，前面那一大堆高效产出只会变成更快的风险放大器。

所以今天很多团队最缺的，不是更会生成的 agent，真正缺的是更会拦错的体系。模型负责把东西做出来，验证负责决定这些东西值不值得留下来。

**参考资料：**
- Anthropic: Demystifying evals for AI agents
- AI evals are becoming the new compute bottleneck
- Medium: The Agent Quality Problem

### 54. verifier 到底该检查结果、过程还是中间状态

答案通常是都要看，只是轻重不同。

只看结果，容易漏掉"碰巧答对"的假稳。只看过程，又容易把系统管得太死，最后每一步都得照剧本演。中间状态也很关键，因为很多问题在最终输出里已经看不出来了，偏差是中途长出来的。

比较实用的做法，是把这三层拆开。结果层看交付是否达标，过程层看有没有违规动作，中间状态层看有没有明显跑偏。这样系统既不会完全靠运气过关，也不会因为管得过细而失去灵活性。验证要做的，从来不只是选一个层面死盯，更重要的是知道哪一层最容易出事。

**参考资料：**
- Anthropic: Demystifying evals for AI agents
- OpenAI Cookbook: Build an Agent Improvement Loop with Traces, Evals, and Codex
- Thinking Inc: AI Agent Evaluation in Production

### 55. 什么样的 verifier 才能真正拦住假完成

能拦住假完成的 verifier，通常有三个特征：标准具体、失败明确、反馈可执行。

标准具体，意思是它不会只说"看起来不错"，而是能指出哪条条件没过。失败明确，意思是它真敢判失败，不会一边发现问题一边还是给通过。反馈可执行，意思是它说完问题之后，下一轮能真的照着改，不会只留下一句泛泛的"建议优化"。

很多 verifier 看着存在，其实并没有这三样，所以最后只是做了个检查姿态。真有用的 verifier，不靠气氛感拦错，靠的是一条条能落地的门槛。

**参考资料：**
- Anthropic: Demystifying evals for AI agents
- OpenAI Cookbook: Build an Agent Improvement Loop with Traces, Evals, and Codex
- MorphLLM: AI Agent Evaluation

### 56. 为什么 done 写不清，整个 loop 就没有可控性

因为只要 done 是糊的，继续、停止、返工这些决策就都会跟着糊。

很多系统写目标时很热闹，写 done 时却很偷懒。结果就是，agent 不知道什么时候该停，verifier 不知道按什么判，人类也不知道这一轮到底算不算完成。最后整个 loop 会滑向一种很熟悉的状态：每个人都感觉差不多了，但没人说得清到底差在哪。

done 写清楚的价值，不只是方便验收，它其实是在给整个 loop 定边界。边界一旦清了，成本、质量、节奏这些东西才开始真正可控。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Anthropic: Harness design for long-running application development
- Anthropic: Demystifying evals for AI agents

### 57. loop 的质量标准到底该先写在 prompt 里还是系统里

能进系统的，尽量先进系统。留在 prompt 里的，更适合放那些需要弹性判断的部分。

因为 prompt 里的标准很容易漂。你换个任务、换个上下文、换几轮对话，模型对那句话的理解就可能有偏差。系统层的标准则更硬一点，比如结构校验、测试门槛、审批条件、权限规则，这些写进去以后更稳定，也更容易复用。

所以比较稳的分工是：系统负责守底线，prompt 负责补语气和启发。底线要硬，发挥可以柔。反过来做，loop 往往会越来越像凭感觉在跑。

**参考资料：**
- OpenAI Prompt Engineering 文档
- OpenAI Agents SDK: Guardrails
- Anthropic: Demystifying evals for AI agents

### 58. 为什么 hard checks 才是 loop 收敛的地板

因为只靠软判断，系统迟早会学会给自己找理由。

hard checks 的价值在于，它不给解释空间。测试没过就是没过，格式不对就是不对，关键路径没走通就是没走通。你可以在上面叠更复杂的主观评估，但底下那层硬门槛如果没有，loop 很容易一边讲道理一边把烂结果放过去。

很多人一开始嫌 hard checks 太笨，觉得限制 creativity。真到生产环境里，才会发现这层"笨"恰恰是收敛的地板。没有地板，你连漂到哪里都不知道。

**参考资料：**
- Anthropic: Demystifying evals for AI agents
- Towards More Standardized AI Evaluation
- Best AI Agent Evaluation Tools for Production Teams

### 59. 什么情况下要用 rubric，什么情况下要用确定性检查

凡是能清楚算出来、测出来、判出来的，优先用确定性检查。凡是带主观度、带综合判断、带风格权衡的，再上 rubric。

比如接口状态、输出格式、关键字段、测试结果，这些都适合确定性检查。可你让系统判断"这份回答有没有说服力""这个页面有没有质感""这个 triage 建议是否够稳"，这时候 rubric 就更有用，因为它能把模糊判断拆成几条可比的维度。

说白了，确定性检查是铁门，rubric 是评分表。两者都重要，只是别把该上铁门的地方拿去打分，也别把明显主观的问题硬凹成二元判断。

**参考资料：**
- Anthropic: Demystifying evals for AI agents
- Thinking Inc: AI Agent Evaluation in Production
- MorphLLM: AI Agent Evaluation

### 60. 为什么模型给自己打分在 loop 里几乎总会偏乐观

因为它刚刚参与了生成，对自己那套思路天然有路径依赖。

它知道自己为什么这么写，为什么这么选，于是特别容易把"我能解释"误当成"我做对了"。这跟人写完东西自己审稿很像，脑子里已经有了原始意图，看问题时就会自动帮自己补全。

所以自评分并非完全没用，它可以拿来做轻量预筛。但你要把它当成主验证，那基本就是在邀请乐观偏差上桌。真想要严一点，还是得拉开视角、拉开角色。

**参考资料：**
- Anthropic: Harness design for long-running application development
- Anthropic Workshop: Build Agents That Run for Hours
- Anthropic: Demystifying evals for AI agents

### 61. loop 要跑得稳，哪些指标必须持续被记录

至少得持续记这几类：质量、成本、时延、轮次、失败类型、人工介入点。

质量告诉你它有没有真变好，成本告诉你值不值，时延告诉你系统是不是越来越重，轮次告诉你它有没有收敛，失败类型告诉你问题在变少还是在换样子，人工介入点则会暴露出真正的瓶颈到底还在人还是还在系统。

很多团队只记 token 和成功率，结果看起来数字挺好，真实体验却一塌糊涂。因为 loop 稳不稳，从来都不是单指标问题。你得看它是不是同时在质量、成本和可控性上一起站住。

**参考资料：**
- Braintrust: Best tools for tracking LLM costs in production
- MorphLLM: AI Agent Evaluation
- Anthropic: Demystifying evals for AI agents

### 62. 为什么 latency 变长，往往说明 verifier 开始变复杂了

因为生成通常是往前冲，验证通常要回来反复看。

你写一段东西可能很快，但你要核对它有没有满足条件、工具返回对不对、页面路径通不通、中间状态有没有漂，这些动作天然就更慢。验证一复杂，latency 往往先涨出来。

所以 latency 变长不一定是坏事，它有时是在提醒你系统正从"先做出来"往"认真确认一下"移动。问题不在延迟本身，而在你有没有意识到这段延迟买来了什么。如果更慢却没更稳，那才是真的亏。

**参考资料：**
- Anthropic: Demystifying evals for AI agents
- Anthropic: Introducing Claude Opus 4.7
- Medium: The Agent Quality Problem

### 63. cost、quality、novelty 三者在 loop 里到底怎么取舍

这三个东西很少能同时拉满。你想要更便宜，通常就得少试几轮、少开分支、少做验证。你想要更新奇，往往就得允许更多探索和更多失败。你想要质量稳，成本和速度大概率都要让一点。

所以取舍的关键，不在于找到一条"通用最优线"，而在于先承认你现在最想保哪一项。生产交付通常先保质量，创意探索可以多给 novelty 空间，批量运营则会更看 cost。

最怕的情况，是嘴上什么都想要，系统里却没写清优先级。那最后通常三头都顾不上。

**参考资料：**
- MorphLLM: AI Agent Evaluation
- Anthropic: Demystifying evals for AI agents
- Anthropic: Introducing Claude Opus 4.7

### 64. 什么情况下你该为更强 verifier 付出更高成本

当错误代价明显高于验证代价的时候，就该花。

比如改真实仓库、批量发用户消息、动工单、动知识库、动生产数据，这些地方一旦放过假完成，后面返工和损失都很大。你在这里省 verifier 的钱，最后多半会从别的地方加倍吐出来。

相反，如果任务本身很轻、可逆、失败也容易修，那就没必要上过重验证。花不花，不取决于你喜不喜欢严谨，取决于错误一旦漏过去到底会有多贵。

**参考资料：**
- Anthropic: Demystifying evals for AI agents
- AI evals are becoming the new compute bottleneck
- Thinking Inc: AI Agent Evaluation in Production

### 65. loop 预算到底该按轮次管，还是按结果管

只按轮次管，容易误伤那些慢但必要的任务。只按结果管，又容易放任系统无限膨胀。更稳的方式，是两层都管。

轮次预算适合做第一层护栏，防止系统无限多试。结果预算适合做第二层判断，去看这些轮次换回来的质量提升到底值不值。你把这两层绑在一起，系统才不会一边很节省、一边毫无产出，或者一边产出挺多、一边贵得离谱。

说到底，loop 预算不该只问"跑了几轮"，也不该只问"做完了没"，它得回答"为这个结果花这些资源，到底值不值"。

**参考资料：**
- Braintrust: Best tools for tracking LLM costs in production
- MorphLLM: AI Agent Evaluation
- OpenAI Agents SDK: Results and state

### 66. 为什么很多人知道 token 贵，却还是管不住 loop 成本

因为大家通常只知道"单次调用很贵"，却没把"系统会怎么持续放大这个贵"算进去。

loop 成本最容易失控的地方，不在一轮，而在累积。多试一次、多开一个分支、多跑一个 verifier、多做一次复盘，看上去都合理。可这些小合理一叠起来，账单就会变得很不合理。

所以控制 loop 成本，核心不在天天盯 token 单价，更在于看哪些结构正在自动制造额外轮次、额外验证、额外上下文。成本失控通常是系统习惯问题，不是算术问题。

**参考资料：**
- Braintrust: Best tools for tracking LLM costs in production
- AI evals are becoming the new compute bottleneck
- Anthropic: Demystifying evals for AI agents

### 67. 怎么判断一个 loop 是在收敛，还是在优雅地浪费钱

看三件事：错误是不是在减少，新增轮次是不是还在带来明显收益，系统是不是离 done 更近了。

如果每多跑几轮，问题类型还是老样子，成本继续涨，done 仍然模糊，那大概率就是在优雅地浪费钱。它会给你一种很专业的错觉：日志完整、反馈细致、动作连续。可你把这些表象扒开，里面没有真正的收敛。

收敛的 loop 会越来越短、越来越准、越来越少废动作。花钱不是问题，花钱却没让边界变清楚，那就有问题。

**参考资料：**
- MorphLLM: AI Agent Evaluation
- Medium: The Agent Quality Problem
- Anthropic: Demystifying evals for AI agents

### 68. 遇到高成本 loop，第一步该砍模型还是先砍无效循环

大多数时候，先砍无效循环。

因为很多高成本问题，根本不在模型太贵，而在系统做了太多低价值重复动作。你模型换便宜了，结果 loop 还是继续空转、继续重复验证、继续无意义重试，那只是用便宜模型更便宜地浪费钱。

真正该先看的，是哪些轮次可以删，哪些检查重复了，哪些上下文根本不该塞进去。结构不改，换模型往往只是缓一口气；结构改了，成本曲线才会真的下来。

**参考资料：**
- Anthropic: Effective context engineering for AI agents
- Braintrust: Best tools for tracking LLM costs in production
- OpenAI Agents SDK: Results and state

### 69. 为什么惊喜很多的 loop，往往也是最难控成本的 loop

因为惊喜通常来自探索，而探索天然就意味着更多分叉、更多试错、更多无功而返。

你要系统一直走最稳的路，当然能控成本，可它也更容易变得保守。你要它偶尔跳出套路，去试新的组合、新的工具路径、新的表达方式，成本就很难像流水线那样被卡得死死的。

这不说明惊喜型 loop 没价值，只说明你得先想清楚：你是在买稳定产出，还是在买探索空间。探索空间本来就贵，关键是别把它误装成廉价自动化。

**参考资料：**
- Anthropic: Harness design for long-running application development
- Anthropic: Building Effective AI Agents
- Hacker News: The unreasonable effectiveness of an LLM agent loop with tool use

### 70. 为什么 loop 的上限常常卡在评估体系上

因为模型再强，也只能在你定义的"好结果"空间里优化。

如果评估体系很粗，系统就会学着满足那些粗标准；如果评估体系有盲区，系统就会在那些盲区里长出问题。你最后看到的上限，很多时候未必卡在模型能力，更多是卡在你有没有把"什么叫做好"写清楚、测清楚、卡清楚。

所以 loop 做到后面，最值钱的能力往往不在继续换模型，而在继续升级评估。评估体系一抬，系统上限才会跟着抬。

**参考资料：**
- Anthropic: Demystifying evals for AI agents
- Towards More Standardized AI Evaluation
- AI Agent Evaluation in Production (2026 Guide)

---

## 第五章 工程落地与真实工作流

### 71. 什么任务最适合先从单次 prompting 升级成 loop

最适合升级的，通常是那些重复出现、步骤差不多、结果还得回头验的任务。

更实用一点的判断方法是看四级台阶。第一层，先把单次 prompting 做顺；第二层，做成 turn-based loop，让它自己读代码、动手、跑检查；第三层，如果 done 很清楚，再上 goal-based loop；第四层，只有当任务高频又稳定，才考虑 time-based 或 proactive。顺序别跳。

所以最该先升级的，是那些你已经手工跑了很多次，连提醒它下一步做什么都快背下来了的任务。那种活最容易见效，也最容易把 loop 跑稳。

**参考资料：**
- OpenAI: A practical guide to building AI agents
- Addy Osmani: Loop Engineering
- GitHub: loop-engineering daily triage example

### 72. 什么任务看起来适合 loop，其实根本不值得自动化

高频不代表值得做 loop，真正不值得的，往往是那些判断代价极高、环境变化太快、或者错误后果非常重的任务。

有些事表面看也重复，比如复杂谈判、敏感审批、模糊战略判断，可它们每次真正难的地方都不一样。你硬做 loop，最后很可能只是自动化了表面动作，没自动化到真正值钱的那层判断。

所以 worth it 这个问题，看的不只是任务出现得多频繁，更要看它里面有多少结构能稳定复用。结构不稳，loop 上得越快，后面越难收。

**参考资料：**
- Anthropic: Building Effective AI Agents
- Developers Digest: Managed Agents vs LangGraph vs Rolling Your Own
- Stack Overflow Blog: What the AI hype gets wrong

### 73. 为什么 bug 修复、文档维护和 triage 特别适合做 loop

因为这三类任务都很像：信息要先找齐，动作要一步步做，结果还得回头验。

修 bug 时，你得先复现、再定位、再改、再跑测试。文档维护时，你得先找变更、再对齐事实、再更新、再核对。triage 时，你得先聚合信息、再分类、再判断优先级、再输出处理建议。这些流程都不是一句 prompt 能干净做完的，但它们又足够结构化，很适合闭环推进。

所以这三类任务一旦做成 loop，收益往往特别明显。因为你省下的，不只是一句提示词，更多是整条重复判断链。

**参考资料：**
- MindStudio: Production Error Sweep Loop That Runs Every Night
- Jescalada: Auto-triage GitHub issues with an AI agent and Actions
- Cursor Automation: Triage failed GitHub Actions

### 74. loop 接入真实业务前，第一步该先锁哪几个风险点

先锁权限、数据边界、误触发、假成功、人类兜底这五个点，而且最好写进真实文件里，不要只放在脑子里。

很多团队一开始只顾着让 loop 跑起来，后面才发现真正危险的是它跑得太顺。权限应该写进 settings.json 这类配置里，项目边界和禁区要写进 CLAUDE.md 这类常驻说明里，验证步骤要落到 hooks、skills、评估脚本这种能反复执行的地方。这样风险控制才不是一句口头提醒。

接业务前先问一句：它如果跑偏，会怎么坏，坏到哪一层，谁来接。这个问题答不清，先别急着自动化。

**参考资料：**
- OpenAI Agents SDK: Guardrails
- Martin Fowler: Harness Engineering for Coding Agent Users
- Ryan Lopopolo / OpenAI: Harness engineering
- Sherlocks AI: Why AI Agents Fail in Production

### 75. 为什么 support loop、SEO loop、product loop 最容易做出复利

因为这三类任务都长期存在，而且每跑一轮都能给下一轮留下资产。

support loop 会留下问题分类、处理模板、升级规则。SEO loop 会留下关键词判断、页面更新规则、内容结构经验。product loop 会留下用户反馈模式、优先级判断框架、复盘结构。它们都不属于一次性任务，反而会越做越能沉淀共用结构。

这就是复利最迷人的地方。你今天不是只完成了一轮动作，还顺手在为后面几十轮铺路。能复用的结构越多，loop 的边际成本就越低。

**参考资料：**
- MindStudio: Production Error Sweep Loop That Runs Every Night
- GitHub: durable-support-triage
- OpenAI: An open-source spec for Codex orchestration: Symphony

### 76. 一个 loop 真正接入团队流程，最先撞上的墙是什么

通常不是模型能力，最先撞上的往往是组织摩擦。

谁来信这个结果，谁来接收失败，谁来定义 done，谁来背权限责任，谁来维护规则，这些问题一旦没人拍板，loop 就只能停在 demo 层。个人用的时候靠一个人脑子里的默契还能转，进团队后，这些默契全都要显式化。

所以真正把 loop 接进团队流程，第一堵墙往往是协作结构，不是技术细节。系统想跑得久，先得有人愿意一起按同一套规矩做事。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Anthropic: Scaling Managed Agents
- Stack Overflow Blog: What the AI hype gets wrong

### 77. 为什么个人能跑通的 loop，一进团队就突然失灵

因为个人 loop 里很多"隐形上下文"，在团队里都会瞬间蒸发。

你自己跑的时候，很多判断根本没写出来。你知道哪个目录危险，知道哪些文件别碰，知道这轮失败了该怎么补。可一到团队，这些东西如果不外显，别人接手就会像进入陌生现场，系统也会因为缺少共同语境而开始失真。

所以个人能跑通，只说明你本人能带着它跑。团队能跑通，才说明这套结构脱离你也能站住。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Anthropic: Effective context engineering for AI agents
- Anthropic: Scaling Managed Agents

### 78. loop 想长期跑下去，哪些知识必须沉淀成 skill

凡是会重复出现、又不值得每次重新讲一遍的知识，都应该沉淀成 skill。

最该沉淀的通常有六类：任务分解套路、目录地图、可用命令、验证清单、常见坑、人工升级条件。你去看很多能长期跑的项目，最后都会出现一套很像 CLAUDE.md + skills/ + hooks/ + MEMORY.md 的结构。它们做的都是同一件事，把零散经验变成下次还能直接调用的工作资产。

skill 真正值钱的地方，在于让 loop 少走弯路。你把经验搬进系统里，下一轮就不用再靠人临场补洞了。

**参考资料：**
- OpenAI: Skills
- Ryan Lopopolo / OpenAI: Harness engineering
- Addy Osmani: Loop Engineering

### 79. 为什么 loop 往往会逼你补齐工程

因为单次 prompting 能糊过去的那些工程烂账，loop 一上来就会全部暴露。

目录不清、状态没存、日志没有、验证太弱、权限混乱、任务定义含糊，这些问题平时可能靠人工经验勉强兜住。可一旦你想让系统持续跑，它们全都会变成显性故障。loop 不会替你遮住工程问题，它会把问题放大到你必须认真处理。

所以很多人刚开始接触 loop，会误以为这是偷懒工具。真做下去才发现，它更像一次工程体检。哪里虚，哪里马上见光。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Anthropic: Effective harnesses for long-running agents
- Medium: Top Skills Every Developer Needs in 2026

### 80. 让 loop 写 PR、开 ticket、改文档时，哪些动作必须留人工闸门

凡是会直接改外部事实、影响团队协作节奏、或者可能制造不可逆后果的动作，都应该留人工闸门。

比如发正式 PR、合并改动、关闭 issue、改共享文档、动外部通知、写对外用户信息，这些动作一旦做错，影响已经扩散出系统内部了。你当然可以让 loop 先准备内容、先草拟建议、先跑预检查，但最后那一下是否生效，最好还得有人拍板。

人工闸门留在那里，不是因为人更慢，核心原因是它是责任切换点。越接近真实世界的动作，越值得留这道门。

**参考资料：**
- OpenAI Agents SDK: Guardrails
- GitHub issue triage example
- Jescalada: Auto-triage GitHub issues with an AI agent and Actions

### 81. 什么情况下 loop 应该只提建议，不能直接执行

高风险、低可逆、责任归属敏感的时候，就该只提建议。

比如安全相关改动、生产数据动作、用户沟通、定价策略、权限变更、法律或合规内容，这些地方就算模型判断八成靠谱，也不值得让它直接拍板。因为漏掉的那两成，很可能就是最贵的两成。

loop 很适合当高质量前置分析器，把信息整好、方案列好、风险点说清。可有些场景，它最好的位置就是到此为止，别再往执行迈那一步。

**参考资料：**
- OpenAI Agents SDK: Guardrails
- OpenAI: A practical guide to building AI agents
- Sherlocks AI: Why AI Agents Fail in Production

### 82. 为什么让它后台一直跑听起来方便，实际上最容易出事

因为你一旦看不见它，很多缓慢变形的问题就会有更长时间发酵。

后台 loop 最容易出事的地方，常常出在第十轮、第三十轮。输入变了，依赖挂了，权限漂了，状态文件脏了，定时触发叠在一起了，这些问题单看都不吓人，叠起来就会很烦。所以别一上来就追求 proactive。更稳的做法是先把 turn-based 和 goal-based 跑扎实，再把监控、暂停、报警、人工接管补齐，最后再放到后台常驻。

说白了，后台运行不是"更省心"，只是把问题从眼前挪到了系统里。你没有监控能力，最好别先上这个级别。

**参考资料：**
- Anthropic: Effective harnesses for long-running agents
- OpenAI Agents SDK: Background mode
- Firecrawl: Loop Engineering

### 83. loop 和 GitHub Actions、cron、webhook 结合后会新增哪些坑

最常见的是重复触发、并发打架、状态脏掉、外部依赖抖动，以及失败后自动重试把问题放大。

你单手工跑时，这些问题很多不会显出来。接进调度和事件系统之后，时序才开始真正复杂。一个事件可能被重复收到，一个 workflow 可能在旧状态上继续跑，一个 webhook 可能在你没准备好的时候触发。只要去重、锁、幂等、暂停机制没有设计好，loop 会在自动化层面自己给自己制造事故。

所以 GitHub Actions、cron、webhook 不是单纯的"触发器"，它们会顺手把分布式系统的烦恼也一起带进来。

**参考资料：**
- OpenAI Agents SDK: Webhooks
- GitHub Community: Actions stuck in Expected
- Stack Overflow: How do I re-run Github Actions?

### 84. 想让多个 loop 彼此协作，最先要统一什么结构

最先要统一的，通常是状态、产物格式、任务边界和交接协议。

多 loop 协作最怕的，不是谁不够聪明，最怕的是谁都听不懂谁。一个 loop 用文件记进度，另一个 loop 用聊天摘要记进度；一个把 done 写成"差不多好了"，另一个要求测试编号和截图，这种情况下，多开几个 agent 只会把混乱放大。先把状态怎么记、产物怎么写、风险怎么标、下一步怎么交，统统定清楚。

所以多 loop 协作更像搭流水线，不像多请几个人来帮忙。结构先统一，信息才流得动。

**参考资料：**
- OpenAI: An open-source spec for Codex orchestration: Symphony
- Anthropic: How we built our multi-agent research system
- Firecrawl: Multi-Agent Orchestration With Codex

### 85. loop 跑得越多，为什么共享 artifacts 越容易变成新瓶颈

因为共享产物一开始是资产，规模一大就会变成交通枢纽。

大家都往里写，大家都从里读，版本一多、质量一参差、命名一混乱，artifact 本身就会开始制造摩擦。该信哪份，最新的是哪份，谁有权覆盖，哪些已经过期，这些问题会慢慢取代"有没有产物"本身，变成新瓶颈。

所以共享 artifacts 能带来复用，也会带来治理成本。跑得越多，这个问题越早冒出来。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Anthropic: Effective context engineering for AI agents
- OpenAI: Skills

### 86. 什么样的团队文化，才真的吃得下 loop engineering

得是那种愿意把判断写出来、把流程外显、把失败当系统问题来修的团队。

如果团队文化本来就靠口口相传、靠英雄人物临场救火、靠每个人自己悟，那 loop 很难长起来。因为它最需要的是显式规则、可复用结构、可回溯痕迹。说白了，loop 喜欢制度化环境，不太喜欢"大家心里有数"的环境。

所以一个团队能不能吃下 loop，不只看技术栈，也看它愿不愿意把经验沉淀成公共资产。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Anthropic: Scaling Managed Agents
- Medium: Top Skills Every Developer Needs in 2026

---

## 第六章 边界、争议与未来判断

### 87. 为什么很多人觉得 loop engineering 只是 prompt engineering 的营销升级

因为从表面看，它确实像老问题换了个新名字。

你会看到它也讲 prompt，也讲上下文，也讲工具，也讲流程，所以很多人自然会怀疑：这和 prompt engineering 有多大区别？真正的分水岭，在于讨论重心已经往后挪了。Prompt engineering 更像在研究你怎么说，context engineering 在研究它知道什么，harness engineering 在研究它处在什么环境里，loop engineering 则在研究它怎么一轮一轮把事做完、验完、收住。

所以这个词有没有价值，不看它听起来新不新，得看它有没有把大家的注意力，从"写一句好提示词"推到"设计一套能反复工作的结构"。

**参考资料：**
- Addy Osmani: Loop Engineering
- Martin Fowler: Harness Engineering for Coding Agent Users
- Ryan Lopopolo / OpenAI: Harness engineering
- Towards AI: Why Early Adopters Ditched Prompt Engineering for System Design

### 88. loop engineering 的 hype 过去以后，真正会留下什么能力

大概率会留下三样：系统设计、评估设计、上下文管理。

名字怎么变，其实没那么重要。今天叫 loop engineering，明天可能又有新词。但真正留得下来的，一定是那些跨工具、跨平台、跨模型都还成立的能力。你会不会把任务拆清楚，会不会设计反馈回路，会不会把状态和记忆放对地方，会不会写出靠谱的 verifier，这些东西不会因为热度过去就失效。

词会退潮，结构能力会留下。能留下来的，通常都不是 slogan。

**参考资料：**
- Anthropic: Effective context engineering for AI agents
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Medium: Top Skills Every Developer Needs in 2026

### 89. 什么人现在最应该学 loop，什么人最好先别跟风

最该学的，是那些已经被重复判断和重复盯盘困住的人。比如工程、产品、运营、支持、研究里，手上有稳定重复流程的人。

最好先别跟风的，是那些还没把单次任务做明白、也还没搞清自己到底想自动化什么的人。因为 loop 不会替你回答"这件事值不值得做"。它只能在你已经有了一点结构感的时候，把那套结构放大。

所以学 loop 的最佳时机，不在于你觉得这个词很火，更在于你开始真切地感到：我已经不想再手动重复扮演这个流程里的监督员了。

**参考资料：**
- OpenAI: A practical guide to building AI agents
- Anthropic: Building Effective AI Agents
- YouTube: Is Prompt Engineering Still Worth It in 2026?

### 90. 为什么 loop engineering 反而会让工程师更难被替代

因为 loop engineering 把工程师从执行层往上推了一层。

以前很多时间花在自己写、自己改、自己排错。现在越来越多动作会交给 loop 去做，人开始转去做另一类工作：定义成功标准、设计 verifier、安排权限边界、决定哪种任务适合回合制，哪种任务可以放到目标制，哪种根本不该自动化。这些工作看上去不像传统写代码那样显眼，价值却更高。

说得直接一点，未来更值钱的工程师，未必是手最快的那个，更可能是最会设计循环、最会控风险、最会把模糊判断翻成可执行规则的那个。

**参考资料：**
- Ryan Lopopolo / OpenAI: Harness engineering
- Addy Osmani: Loop Engineering
- Stack Overflow Blog: What the AI hype gets wrong

### 91. loop 越强，为什么越要求你保留人类判断

因为系统越强，出问题时影响也越大。

一个弱系统最多就是帮不上忙，一个强系统如果跑偏，可能会把错事做得很完整、很自信、很像那么回事。能力越强，越需要在关键节点有人类判断站出来定边界，决定什么能放，什么不能放。

所以人类判断并不会因为系统变强就退出舞台。相反，它会变得更像最后那层责任接口。系统跑得越远，这层接口越重要。

**参考资料：**
- OpenAI Agents SDK: Guardrails
- Anthropic: Scaling Managed Agents
- OpenAI: A practical guide to building AI agents

### 92. 为什么我不写 prompt 了听起来先进却也可能很危险

因为很多人说这句话的时候，省掉的不是 prompt，省掉的是思考。

prompt 当然不该再被神化，可它也没有消失。你不再手敲每一句提示词，不代表系统就不需要清晰指令了。只不过这些指令可能被搬进 skill、guardrail、workflow、contract、verifier 里了。

危险的地方在于，有些人会把"我不写 prompt 了"理解成"我不用再精确表达意图了"。那系统最后大概率只会更混乱。词可以退场，清晰表达不会退场。

**参考资料：**
- OpenAI Prompt Engineering 文档
- Anthropic: Effective context engineering for AI agents
- Instagram: Prompt engineering sounds like a buzzword

### 93. loop engineering 真正改变的是工具，还是工程师的工作重心

表面看当然是工具在升级，可真正被改写的，还是工程师的工作重心。

现在很多团队都能感到这种变化。以前大家盯的是 prompt、功能、单次结果；现在开始盯 workflow、状态、验证、回放、记忆、权限、自动触发。你做的事情越来越像在搭一个能持续运转的工作系统，而不只是发一条高质量指令。工具只是把这件事推到了台前。

所以 loop engineering 最深的变化，不在于你多了几个 agent、几个命令，而在于你开始更像导演、调度者、验收人。手还要动，但脑子的重心已经往系统层去了。

**参考资料：**
- Ryan Lopopolo / OpenAI: Harness engineering
- OpenAI: New tools for building agents
- Firecrawl: Loop Engineering

### 94. 什么情况下 loop 会让理解力债务越滚越大

当系统一直在替你做事，而你却越来越少回头理解它到底怎么做的时候，理解力债务就会开始滚。

最典型的情况，是交付一直还行，于是人慢慢停止追问。为什么这样分解任务，为什么这样判失败，为什么这个结果看起来能过，你都不再深究。短期很爽，长期却会让团队失去对系统底层逻辑的把握。

这笔债前面通常不显山不露水。等到系统真的跑偏、需要大改、或者换人接手时，理解力债务会一次性爆出来。

**参考资料：**
- Stack Overflow Blog: What the AI hype gets wrong
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Anthropic: Effective harnesses for long-running agents

### 95. 为什么 loop 做得越顺，越要警惕自己停止思考

因为顺滑感最容易把人骗进默认模式。

系统跑得磕磕绊绊时，人会天然保持警觉。可一旦它开始顺，你的大脑会越来越想把判断权交出去。你会默认它这次也差不多没问题，于是审查变浅、提问变少、边界也越放越松。

所以越顺的 loop，越要主动给自己留"打断点"。不是说它一定有问题，真正麻烦的是人特别容易在顺滑里失去警惕。

**参考资料：**
- Hacker News: The Coming Loop
- Anthropic Workshop: Build Agents That Run for Hours
- OpenAI: Harness engineering: leveraging Codex in an agent-first world

### 96. loop engineering 最终拼的是模型能力还是系统设计能力

短期两者都重要，长期更能拉开差距的，通常还是系统设计能力。

模型能力会决定你能不能摸到那个门槛，系统设计能力决定你能不能持续站在门槛上。你换一个更强模型，系统可能立刻变好一些；可如果结构烂、验证弱、边界糊，那个提升通常不稳，也不耐久。

所以真正把团队区分开的，经常不在于谁先拿到了最新模型，而在于谁更早把"怎么让它稳定有效地工作"这件事想清楚了。

**参考资料：**
- OpenAI: Harness engineering: leveraging Codex in an agent-first world
- Anthropic: Building Effective AI Agents
- AI Builder Club: Loop Engineering Guide (2026)

### 97. 为什么小团队也能受益于 loop，但不能照搬大公司的做法

因为小团队最缺的通常不是想法，是带宽和治理能力。

loop 对小团队当然有吸引力，它能把几个人的时间放大很多。问题是，大公司的 loop 往往背后有更重的权限系统、更完整的日志体系、更细的审批和回滚机制。小团队如果连基础的验证、状态保存、人工接管都还没立住，就照搬那一整套，很容易把自己拖进过度工程。

更现实的路线，是先挑一条窄而稳的闭环，从 turn-based 或 goal-based 做起，先把质量和成本打明白，再慢慢往外扩。小团队做 loop，贵在少而准，不在全而大。

**参考资料：**
- OpenAI: A practical guide to building AI agents
- Anthropic: Building Effective AI Agents
- Oracle: What Is the AI Agent Loop?

### 98. loop engineering 会不会像 prompt engineering 一样很快被下一波词替代

非常有可能。AI 行业对新词的耐心一向不长。

但就算名字变了，背后的那组问题不会消失。系统怎么拆、状态怎么存、结果怎么验、风险怎么控、权限怎么收，这些都是实打实的工程问题。它们不会因为下一个词更火就突然失效。

所以你可以对概念热度保持冷静，但别因为讨厌 buzzword 就错过真正有用的结构能力。名字换得快，问题留得久。

**参考资料：**
- Reddit: So is "loop engineering" the next AI dev buzzword?
- AI Builder Club: Loop Engineering Guide (2026)
- Refonte Learning: Prompt Engineering in 2026

### 99. 如果 verifier 才是核心，未来最值钱的能力会变成什么

很可能会变成"把模糊好坏标准，翻成系统可执行判断"的能力。

这件事听上去普通，做起来却非常难。因为真实世界里很多高价值判断都不天然是二元的，你得把它们拆成规则、维度、门槛、例外处理，还得让系统能稳定执行。谁更会做这层翻译，谁就更能把 agent 变成可靠生产力。

所以以后值钱的，不只是会用模型的人，也包括那些会定义 verifier、会写评估、会把"我心里觉得这算好"变成系统可跑标准的人。

**参考资料：**
- Anthropic: Demystifying evals for AI agents
- Thinking Inc: AI Agent Evaluation in Production
- AI Builder Club: Loop Engineering Guide (2026)

### 100. loop engineering 真正值得留下来的，不只是自动跑而是什么

真正值得留下来的，是一种把智能执行组织成可靠工作系统的能力。

自动跑只是最表面的一层。更重要的是，你开始知道怎么定目标、怎么写 stop condition、怎么留状态、怎么设计 verifier、怎么把经验沉到 skills 和 memory 里、怎么在该放手的时候放手，在该收口的时候收口。等你把这些都搭起来，loop 就不再只是一个会跑的 agent，而是一套能持续交付的结构。

所以这个词将来就算退潮，留下来的东西也还是很硬。你学到的，首先是某个平台之外也成立的方法，其次是怎么把智能系统变成一个更稳、更清楚、也更敢交给团队使用的生产能力。

**参考资料：**
- Ryan Lopopolo / OpenAI: Harness engineering
- Anthropic: Effective context engineering for AI agents
- Addy Osmani: Loop Engineering

---

> 本文档由《100 个问题系列》丛书整理生成。
> 丛书库：<https://github.com/akira82-ai/100-questions-of-ai-agent>
