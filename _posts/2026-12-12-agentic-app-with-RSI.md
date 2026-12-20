---
layout: post
title: 把越来越小的事情交给越来越强的 Agent
date: 2026-06-06
---

年初写了我的第一个 Skill，[化句成章](https://github.com/WenqinSHAO/skill-sentences-to-article)。平时记下来的想法，有时连一句完整的话都凑不齐。能不能让 Agent 帮我查查资料，把这些只言片语组织成一篇文章？没用几次，这个 Skill 就被我在 ChatGPT 项目里写的几句 prompt 替代了。

到了年底，又开始写一个码字的小工具，暂且叫 [Folio](https://github.com/WenqinSHAO/xiaochao)。这回想的是，怎么才能让我自己多写点东西，少让 Agent 写一点。

这一年断断续续写了几个 Agent 应用，反复琢磨的其实是同一个问题。照模型和通用 Agent 这么个进步速度，还有哪些事情值得自己写一个应用来做？

## 一、Harness 到底该有多厚？

五月份写过一篇[《几个没写完的 Agent 小项目》](https://github.com/WenqinSHAO/wenqinshao.github.io/blob/main/_posts/2026-05-12-some-unfinished-agent-projects.md)。写个人助理[师爷](https://github.com/WenqinSHAO/shiye)，想让它有记忆，能够自动组装和对话相关的context，使得和Agent的交互变得session-less。写 [Shredder](https://github.com/WenqinSHAO/shredder)，试着让模型根据已有的文献检索结果调整搜索策略。写 [tilusion](https://github.com/WenqinSHAO/tilusion)，折腾长文本的检索、概念和关系抽取。

当时直接调 LLM 的 API，得给模型搭不少脚手架。如今会话管理、记忆、上下文压缩，以及让模型反复调用工具、观察结果、调整策略的 agentic loop，都陆续成为了通用Agent Harness的标配， [Codex](https://openai.com/index/unrolling-the-codex-agent-loop/)、[Claude Code](https://code.claude.com/docs/en/how-claude-code-works) 。

一边是通用 Harness 接手了越来越多原先由应用实现的功能，另一边，随着模型变强，**Harness 的核心反倒有机会越做越薄。**

比如[Pi](https://pi.dev/) 把核心做得很小，连默认的上下文压缩策略都可以通过扩展替换。微软的 [Freehand](https://microsoft.github.io/FreeHand/) 干脆把对话历史做成模型可以编辑的文件，什么时候清理、保留哪些内容，交给模型自己决定。在 Terminal-Bench 4 上，Freehand 和各家官方 Harness 做了一组对照。能力相对弱的三个模型，用官方 Harness 得分更高。换成三个前沿模型，结果全部反了过来，在极简Harness Freehand下，模型能力越强，得分越高。

![Freehand 原文图 5]({{ site.baseurl }}/assets/images/freehand_5.png )
[Freehand 原文图 5 · 六个模型在两种 Harness 下的表现](https://arxiv.org/pdf/2612.02442#page=10)

归根到底，**Harness 要填的是模型能力和任务要求之间的空。** 流程规定得太细，限制模型发挥。少了专业工具和必要的指引，效率和成功率又打折扣。模型在变，任务也在变，**Harness 得有弹性。**

这个弹性靠什么来实现？

## 二、让 Agent 自己改 Harness

六月份写[《Harness 之后》](https://github.com/WenqinSHAO/wenqinshao.github.io/blob/main/_posts/2026-06-22-after-harness.md)时，我想知道，一次 agentic loop 跑完，除了交给我的那份报告，还能留下什么，如何让下一次的活儿干得好一些？（开放任务下太难，应该先从特定任务集开始）

[田渊栋](https://www.xiaoyuzhoufm.com/episode/6a7526d9008ed7314d24b7dc)去年就开始琢磨，能不能让 AI 自己做 AI 研究。今年五六月份，递归自我改进（Recursive Self-Improvement，RSI）一下子成了热门话题。5 月 28 日，TechCrunch 的文章标题已经是[《RSI is the new AGI》](https://techcrunch.com/2026/05/28/rsi-is-the-new-agi-and-its-just-as-hard-to-pin-down/)。6 月 4 日，Anthropic 发了篇长文[《When AI builds itself》](https://www.anthropic.com/institute/recursive-self-improvement)，盘点开发下一代 Claude 的活儿，有多少已经可以交给这一代 Claude 来做。又过了一个星期，田渊栋和同事[公布了第一批实验结果](https://recursive.com/updates)。给定算力预算，让 AI 自己提出想法、修改训练代码、跑实验，再根据结果决定下一轮试什么，看看能把一个小语言模型训练到什么水平。

按是否更新模型权重，RSI 的方法大致可以分为两类。**参数式（parametric）方法**通过监督微调或强化学习，将执行经验编码到模型权重中。**非参数式（non-parametric）方法**固定模型权重，根据执行反馈迭代优化模型外部的组件。本文先讨论后一类。Harness 的RSI有三个层次。**一是指令。** [GEPA](https://arxiv.org/abs/2507.19457) 根据执行反馈演进 prompt（理论上任何text类的都可以改），[SkillOpt](https://arxiv.org/abs/2605.23904) 对 Skill 文档做增删改，在留出的任务集上验证效果。**二是执行机制。** Agent 可以修改工具实现、上下文管理策略和任务执行流程。**三是优化策略本身。** [Harness²](https://arxiv.org/abs/2610.14224) 设计了两层递归。内层针对具体任务提出多种 Harness 修改方案，设计对照实验筛选方案。外层根据历次优化的记录，改进 Agent 诊断问题、设计实验和选择方案的策略。

那么，对 Harness RSI，可以实现的理想效果是什么？只是在几个特定任务集上取得更好的分数嘛？拿前面提到的 Shredder 做文献搜索分析来说。假如要从一万篇论文的摘要里，找出讨论某个问题的论文，按研究方法分个类，数一数每类有多少篇。我可以把摘要一股脑儿塞给模型，让它直接给我一张统计表。也可以写个循环，每次请模型读一篇摘要，判断是否相关、用了什么研究方法，最后由程序汇总。后一种办法有个好处。哪怕模型读到后面就忘了前面，数数也老出错，只要读懂一篇摘要、判断它用了什么方法这件事还做得不错，这个活儿就有希望干成。再来一万篇，程序多跑一万次循环就是了。

这两种做法的区别是LLM和Harness的不同**分工**。分工得当，模型和程序合在一起，可以完成原先**超出模型能力的任务。** 当然，一篇一篇地读也有麻烦。事先连有哪些研究方法都不知道，读到第五百篇才发现，前面分成两类的东西其实是一回事，怎么办？也许得先抽一批出来读，拟个分类标准，试着分一轮，看看哪些地方容易混淆，再回头改标准。每次读多少篇，什么时候该回头看，哪些步骤值得写成程序，又有了好几种做法。让 Agent 自己改 Harness，就有可能让Agent自主去探索这些分工组合和工作流，前提是我能给出bench的打分标准。

回到第一节的问题，Harness 得有弹性。弹性其实是指哪些得由Harness来做的分工问题，随任务变化的分工问题。在有限任务bench下RSI得到的Harness就真的学会了理想分工嘛？

在有限的任务集上做 RSI，**改出来的 Harness 有过拟合这批任务的风险。** [有篇论文](https://arxiv.org/html/2607.12227v4#S4.SS4)在 Terminal-Bench 2.1 上做了个实验。在 RSI 过程中没见过的 34 个任务上，三个模型的平均单次通过率，改之前是 63.2%，改完还是 63.2%。


## 三、模型怎么学会和程序分工？

LLM 和传统程序给了我们两种异质的算力。写 Shredder 的时候，我可以在程序里写个循环，每次调用 LLM 读一篇摘要。反过来，也可以让 LLM 先看几篇摘要，自己写出这个循环，跑上一阵，看看结果，再决定要不要改写它。连怎么分工这件事，也可以一部分由程序事先规定，一部分留给模型临场决定。

这里有两个问题。**一是 Harness 的表达能力（expressiveness）。** 模型可以用哪些方式把这两种计算组合起来？**二是对这些组合的学习。** 给定一个任务，模型怎么学会构造合适的组合，又怎么把学到的办法用到新的任务上去？

[《Harness as a Language》](https://arxiv.org/html/2609.26891v3)讨论的是前一个问题，也就是 Harness 的表达能力。作者从函数式编程出发，提出了一个操作 `invoke`。每次调用，LLM 根据传入的参数现写函数体，生成的程序还可以再调 `invoke`。

![JAZ 原文图 2]({{ site.baseurl }}/assets/images/jaz_2.png )
[JAZ 原文图 2 · 从一次函数调用到 Agent 循环](https://arxiv.org/pdf/2609.26891v3#page=3)

在作者实现的 JAZ 里，连 prompt 和执行历史都是程序可以直接操作的变量。拿上下文压缩来说，实验中 Harness 会在上下文快满时提醒模型把剩余工作委托出去。模型可以写一段程序，把原任务和进度摘要传给下一次 `invoke`，也可以从 `__history__` 里挑出几段记录原样带过去。下一轮上下文怎么组织，就由模型在这一轮写的程序决定了。

要让模型学会用好这些自由度或是expressiveness，就涉及 LLM 和 Harness 的协同设计（co-design）。Harness 决定了模型训练时能看到什么、能采取哪些动作。模型在这个环境里尝试解法，产生执行轨迹（agentic trajectory）。用示范轨迹做监督微调，或根据执行结果做[强化学习](https://openai.com/index/introducing-o3-and-o4-mini/)，都可以让模型学会什么时候自己推理、什么时候调用工具、什么时候写程序。

第二个问题，怎么自动探索LLM和Harness的分工。最近一篇[研究组合泛化的论文](https://arxiv.org/pdf/2611.28298)在 [Recursive Language Models](https://arxiv.org/abs/2512.24601)（RLM）环境里做了个实验。给模型一长串问题，问它，问地点的多，还是问人物的多？主模型可以写程序，也可以在程序里调用模型。每次拿多少个问题去问，怎么问，拿到回答以后怎么统计，都由主模型现写。最后答得对不对，用来给整次执行打分，强化学习的损失只算在主模型的执行轨迹上。作者做了两组测试。**1. 用分工学习把同一中任务做大。** 训练时输入只有 32K tokens，测试时加到 256K。看[论文里两次都答对了的执行记录](https://arxiv.org/pdf/2611.28298#page=56)，问题从 787 个增加到 6,374 个，主模型写的程序都是每批拿 20 个问题请模型逐个分类，再由程序计数、比较。子调用从 41 次增加到 321 次，主模型调用从 8 轮变成了 7 轮。**2.用分工学习实现任务迁移。** 仍然只拿 32K tokens 的问题分类统计任务做训练，测试时给的是四倍长的一批消息，但是要区分垃圾信息和正常消息，再做统计。[两组实验](https://arxiv.org/pdf/2611.28298#page=5)里，随着训练进行，RLM 在新任务上的得分也跟着涨。

换了规模，又换了领域，为什么学到harness依然有效？按作者的解释，主模型在短任务上学会了怎样分批、调用模型、汇总结果。输入变长，程序多循环几次就行。分类标准变了，只要每次子调用仍能胜任局部的判断，原来的程序结构就可以复用。**整体任务超出了训练分布，分解策略和局部任务却可以各自留在模型熟悉的分布内。** 反过来，若新任务需要另一种分解策略，或者分解后的小任务本身就超出了模型能力，原来的办法就未必管用了。

把 Harness 当成黑盒来优化，能找到一套得分更高的分工。**换个任务，连现成的打分标准都没有，Agent 怎么学会重新分工？** Google 的 [Harness²](https://arxiv.org/abs/2610.14224) 让 Agent 用几版 Harness 跑同一个任务，对照执行过程和结果，把哪项改动在什么条件下管用的经验留下来，指导下一次修改。[Harness Annealing](https://arxiv.org/abs/2610.01235) 则试着把原先由程序做的判断，比如证据够不够、要不要回头补查，教给模型。训练到一定阶段，撤掉这些干预，只保留工具，模型的得分也能接近训练前配上完整 Harness 的水平。


## 四、RSI之后，应用还要设计什么？

站在应用开发者的角度，RSI又带来一个问题。以前我会把对一类任务的理解写成工作流，这往往是应用里最花心思的部分。假如这套工作流可以由 Agent 根据用户的反馈不断改写，其中一部分还会被下一代模型学去，我该怎么定义这个应用？

Ink & Switch 研究的 [Malleable Software](https://www.inkandswitch.com/essay/malleable-software/)，让人可以在使用软件的过程中改造手里的工具。[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 把大大小小的功能做成可组合的插件，也给这种改造提供了一种工程上的实现方式。

有了RSI，应用/Harness理论上，给处足够的算力和实际，能够根据任务适配成最理想的状态，那么区别两个Agent应用的本质是什么呢？带着这个问题去重温年初[老罗和陈冕聊 Lovart 的那期播客](https://www.xiaoyuzhoufm.com/episode/69608f978f388c61e1fa0ad0)。最顶尖的Agent应用是怎么理解LLM和Harness的分工的呢？人与应用的交互可能是答案。交互方式决定了什么是比text prompting更有效且对用户更友好的任务/计算定义方式，某种意义上也决定了LLM和Harness的分工问题。

拿 Lovart 的画布来说。想把海报上的标题往左挪一点。挪多少？我也说不准，拿鼠标拖到看着顺眼的地方，松手就是了。这个动作把标题的新位置交代得清清楚楚，Harness 直接改掉坐标就行了，连 LLM 都不用调。再想给海报上的模特换个姿势，我可以点一下模特，跟 Agent 说一句「让她回过头来」。这回，点鼠标只交代了要改的是谁，至于她回过头来是什么样子，还得请模型去画。**设计画布上的这些交互，其实也就在设计，人动动手能把任务定义到哪一步，剩下的活儿怎么分给程序和模型。**

回到码字这件事。在 ChatGPT 里写文档，在 IDE 里写 Markdown，或者直接让 Codex 在一个文件夹里写文章，我用下来往往都变成了 Agent 写，我审稿。想想也很合理。请它帮一点小忙，得交代背景，指明改哪儿，再把结果搬回来。都费了这么大劲儿，索性这一节你替我写了吧。**请 Agent 帮个小忙，怎么反倒比请它帮个大忙还麻烦？**

这是我想写 [Folio](https://github.com/WenqinSHAO/xiaochao) 最主要的原因。写作软件本来就知道光标停在哪半句话上，这一段引用了哪篇论文，前面几段在讲什么。这些信息可以顺手交给 Agent，还缺什么材料，它自己去找。至于请它动笔改哪几个字，我想单独指定。

![folio]({{ site.baseurl }}/assets/images/writing-with-folio.svg )
<p align="center"><em>Own your writing</em></p>


**请它帮我斟酌一个词，也可能需要它读完整篇论文。** 比如上面写到 Harness Annealing，实验能支持「学会了独立判断」这个说法吗？还是只能说「撤掉干预后，任务得分仍然接近」？有时候它只要把相关的实验结果指给我看，一个字都不用替我改。

这也让我重新琢磨，应用该怎么收集用户反馈。假如每次请 Agent 核实一个说法，它都连带着把那句话重写了一遍。而我每次都点开它给的论文链接，读完原文，自己改了那句话。光看修改建议的采纳率，这个功能大概可以砍掉了。要是把这些操作也记录下来，Agent 能不能慢慢学会，下次我请它核实一个说法，直接把论文里的那段原文找给我看就好了？

这也是我想在 Folio 里试试的 RSI。底下尽量复用通用 Agent，至于哪些活儿交给模型，哪些写成程序，先从最简单的办法做起，留着让 Agent 根据我的使用习惯去改。

随着模型和 Harness 的进步，能交给 Agent 独立完成的事情越来越大。我倒觉得，应用设计上还有个挺值得花心思的方向，**怎么才能让人毫不费劲地把越来越小的事情交给越来越强的 Agent？**

年初写「化句成章」，想的是给 Agent 半句话，它能不能替我写完一篇文章。到了年底写 Folio，我希望自己写到半句话，碰到个拿不准的地方，能随口问它一句。看一眼它找来的原文，我自己接着把那半句话写完。
