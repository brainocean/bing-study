---
title: 倾向、力量与因果能力——亚里士多德"潜能"的现代替代方案
domain: ontology
topic: 现代形而上学与因果
source: >
  Bird (2007) Nature's Metaphysics; Ellis (2001) Scientific Essentialism;
  Mumford & Anjum (2011) Getting Causes from Powers; Vetter (2015) Potentiality;
  Cartwright (1989) Nature's Capacities and Their Measurement;
  Machamer, Darden & Craver (2000) Thinking about Mechanisms;
  Pearl (2000) Causality; Woodward (2003) Making Things Happen;
  Popper (1959) The Propensity Interpretation of Probability
prerequisites:
  - '[[hylomorphism]]'
  - '[[four-causes]]'
related:
  - '[[potentiality-and-actuality]]'
  - '[[being-qua-being]]'
  - '[[computational-irreducibility]]'
  - '[[ontology-philosophical-vs-engineering]]'
last_review: '2026-10-25'
next_review: '2026-10-26'
interval_days: 1
ease_factor: 2.5
mastery: 0.3
correct_streak: 0
error_log: []
anki_cards:
  - anki_note_id: null
    type: basic
    front: 亚里士多德的"潜能"（δύναμις）因何被批评为"拟人化"？
    back: |
      潜能在亚里士多德体系中与τέλος（目的因）绑定：石头"本性地"下落，橡果"努力"成为橡树——
      这暗示事物有内在目标或"渴望"。17世纪科学革命（Descartes/Newton）清除目的论，
      认为"物趋其目的"是把人类意图投射到自然界。批评核心：潜能预设了"朝向X的内在驱动"，
      而这个驱动本身需要解释，不能作为基本概念。
    tags: [ontology, aristotle, potentiality, anthropomorphism, teleology]
  - anki_note_id: null
    type: basic
    front: 当代形而上学用哪个概念家族替代"潜能"？各自的哲学立场是？
    back: |
      四个主要阵营：
      1. 力量/倾向（Powers/Dispositions）——反休谟实在论（Bird, Ellis, Mumford）
      2. 范畴性质+反事实条件句——休谟偏转论（Lewis）
      3. 因果能力（Causal Capacities）——科学哲学实在论（Cartwright）
      4. 倾向概率（Propensity）——单例概率的物理解释（Popper）
      机制主义（Mechanisms）和结构因果模型（SCM）是科学/工程领域的操作化替代。
    tags: [ontology, dispositions, powers, capacities, Humean, anti-Humean]
  - anki_note_id: null
    type: basic
    front: Bird的"倾向本质主义"（dispositional essentialism）是什么？它怎样避免拟人化？
    back: |
      Bird (2007)：自然界基本属性都具有倾向性本质（dispositional essence）——
      电荷"本质上"就是排斥同种电荷的倾向，这不是附加的目的，而是属性的同一性条件。
      避免拟人化：倾向是属性本身的内在规定性（intrinsic directedness），
      与"想要""努力"无关；不需要τέλος，也不需要"实现"（actualization）的意志。
      代价：批评者（Price, Menzies）指出"内在指向性"本身是否仍带有拟人味道，尚有争议。
    tags: [ontology, Bird, dispositional-essentialism, powers, anthropomorphism]
  - anki_note_id: null
    type: basic
    front: Lewis的休谟主义如何"偏转"对潜能的实在论承诺？
    back: |
      Lewis：世界基本事实是"休谟马赛克"——时空点上的范畴性质（categorical properties），
      没有任何内在因果力量。"可溶性"不是事物的内在倾向，而是：
      在所有与实际世界最相似的可能世界里，该事物在水中会溶解。
      倾向话语 = 关于可能世界模式的条件句，不承诺额外的本体（无"潜能实体"）。
      代价：条件句分析面临"消隐者"（finkish dispositions）反例，且可能世界本身需要本体承诺。
    tags: [ontology, Lewis, Humean, categorical-properties, counterfactuals, deflation]
  - anki_note_id: null
    type: basic
    front: Pearl的结构因果模型（SCM）如何在不用"潜能"的情况下表达因果能力？
    back: |
      Pearl：因果关系 = 干预下的不变性（invariance under intervention）。
      "X有使Y发生的能力"= do(X=x)操作后P(Y|do(X=x))改变。
      do演算（do-calculus）三条规则允许从观测分布中识别干预效果。
      不需要内在倾向概念：因果能力被操作化为"可以通过干预改变结果"。
      Woodward (2003) Making Things Happen：因果解释 = 说明如果干预X则Y会如何变化。
    tags: [ontology, Pearl, SCM, causal-models, interventionism, Woodward]
  - anki_note_id: null
    type: cloze
    text: "倾向/力量的四大立场：反休谟实在论代表是 {{c1::Bird/Ellis/Mumford}}；休谟偏转论代表是 {{c2::Lewis}}；科学哲学因果能力论代表是 {{c3::Cartwright}}；倾向概率论代表是 {{c4::Popper}}。"
    tags: [ontology, powers, dispositions, Humean, anti-Humean]
anki_mastery_boost: 0
created: '2026-10-25'
modified: '2026-10-25'
tags:
  - dispositions
  - powers
  - capacities
  - potentiality
  - causal-metaphysics
  - Humean
  - anti-Humean
  - SCM
  - mechanisms
---

# 倾向、力量与因果能力——亚里士多德"潜能"的现代替代方案

## 问题根源：为什么"潜能"令人不安

Aristotle 的 **δύναμις（dunamis，潜能）** 描述事物尚未实现但"可以"发生的状态：橡果"潜在地是"橡树，青铜"潜在地是"雕像。这个概念在他的体系里与 **τέλος（目的）** 深度绑定：事物有内在的目的，潜能就是朝向该目的的趋动力。

**拟人化批评的核心**：

> "潜能"默默预设了*方向感*——不只是"能发生X"，而是"倾向于/努力实现X"。这种方向感在生物或人工制品上尚可辩护（心脏"要"泵血、刀"要"切割），但用于石头、电子、化学键时，就把人类的意图结构投射到物理实在上。

17 世纪科学革命（Descartes、Newton）的回答：消除目的因，用 efficient cause（运动规律）一统自然。但这引出了新问题：*为什么玻璃在撞击时碎？为什么盐在水里溶解？* 纯粹的规律性描述（"每次如此"）似乎漏掉了什么。

---

## 现代替代方案地图

### 1. 力量与倾向（Powers / Dispositions）——反休谟实在论阵营

**代表人物**：C.B. Martin、Brian Ellis、Alexander Bird、Stephen Mumford、Barbara Vetter

**核心主张**：事物的属性*本质上*具有因果倾向，这是属性的同一性条件，不是外加的目的。

#### Bird (2007) *Nature's Metaphysics*

Bird 的 **倾向本质主义（dispositional essentialism）** 主张：自然界所有基本属性都具有倾向性本质。电荷不是"碰巧"排斥同种电荷的——"排斥同种"就是电荷属性的本质规定。定律不是独立的规律性，而是从属性的倾向性本质中*导出*的。

> 关键区分：属性的"内在指向性"（intrinsic directedness）≠ 有意识的"努力"。方向性是逻辑结构，不是心理结构。

- 来源：Bird, A. (2007). *Nature's Metaphysics: Laws and Properties*. Oxford: Clarendon Press. [PhilPapers](https://philpapers.org/rec/BIRNML-2)

#### Ellis (2001) *Scientific Essentialism*

Ellis 从自然种类（natural kinds）切入：化学元素、基本粒子等自然种类有真实的本质（essence），本质规定了它们的因果力量（causal powers）。自然规律因此是**形而上学必然的**，而非偶然的规律性。

- 来源：Ellis, B. (2001). *Scientific Essentialism*. Cambridge University Press. [ResearchGate](https://www.researchgate.net/publication/274497728_Scientific_Essentialism)

#### Mumford & Anjum (2011) *Getting Causes from Powers*

Mumford 和 Anjum 建立了一套以力量为基础的因果理论：因果关系 = 力量的**显现（manifestation）**，多个力量通过"伴侣力量（partner powers）"相互作用产生效果。他们引入**倾向模态（dispositional modality）**——比必然性弱、比可能性强的模态，是力量独有的特征。

- 来源：Mumford, S. & Anjum, R.L. (2011). *Getting Causes from Powers*. Oxford University Press. [PhilPapers](https://philpapers.org/rec/MUMGCF-2)

#### Vetter (2015) *Potentiality: From Dispositions to Modality*

Vetter 的"新现实主义（New Actualism）"：形而上学模态性（可能性/必然性）不依赖可能世界，而是**对象实际拥有的倾向（potentialities）**。"玻璃可能碎"= 玻璃实际上具有"碎裂倾向"。

- 来源：Vetter, B. (2015). *Potentiality: From Dispositions to Modality*. Oxford University Press. [PhilPapers](https://philpapers.org/rec/VETPFD-2)

**⚠️ 拟人化嫌疑**：反休谟阵营保留了属性的"内在指向性"（directedness），批评者（如 Price, Menzies）指出：没有τέλος的"指向性"是否依然是半隐蔽的拟人化？这是该阵营内部的开放争议。

---

### 2. 范畴性质 + 反事实条件句——休谟偏转论阵营

**代表人物**：David Lewis、Barry Loewer

**核心主张**：世界的基本本体是"休谟马赛克"——时空点上的**范畴性质（categorical properties）**，没有内在的因果必然性。所有"倾向话语"可以还原为反事实条件句（counterfactuals），后者又通过可能世界相似性来分析。

> "盐是可溶的" = "在所有与实际世界最相似的可能世界里，当盐置于水中时，它会溶解"

Lewis 的 **休谟随附性（Humean Supervenience）**：所有事实随附于时空点上的内在特征分布，不存在独立的因果力量或必然联系。

- 来源：Lewis, D. (1986). *On the Plurality of Worlds*. Blackwell. [Stanford Encyclopedia: David Lewis](https://plato.stanford.edu/entries/david-lewis)

**优点**：彻底消除拟人化——不存在任何"内在倾向"的实体，只有模式和条件句。

**代价**：
1. **消隐者反例（finkish dispositions）**：某些倾向在刚要显现时消失（如"在被检测时会断裂的导线"）——反事实分析失效。
2. 可能世界本身需要本体承诺（Lewis 的方案是模态实在论，代价极高）。
3. 无法解释为什么模式存在（"为什么世界规律如此"变成无法回答的问题）。

---

### 3. 因果能力（Causal Capacities）——科学哲学实在论

**代表人物**：Nancy Cartwright

Cartwright (1989) 在 *Nature's Capacities and Their Measurement* 中论证：科学的核心任务不是发现普遍规律，而是**测量自然实体的因果能力（capacities）**。Capacities 是真实的、模态上稳健的特征，在不同情境下以不同形式显现，但能力本身不变。

> "阿司匹林有缓解头痛的能力"——不是"每次服用阿司匹林都缓解头痛"（这是假的），而是阿司匹林具有一种真实的因果能力，在合适条件下显现。

- 来源：Cartwright, N. (1989). *Nature's Capacities and Their Measurement*. Oxford University Press. [LSE eprints](https://eprints.lse.ac.uk/51402); [PhilPapers](https://philpapers.org/rec/CARNCA-11)

**与亚里士多德潜能的关系**：Cartwright 的 capacities 保留实在论承诺（能力是真实的），但将其从目的论框架中剥离，重新置于实验科学的操作语境中。她明确反对把科学规律理解为普遍命题——规律"撒谎"，是 ceteris paribus 下的抽象；capacities 才是基础。

---

### 4. 倾向概率（Propensity）——物理概率的倾向解释

**代表人物**：Karl Popper，延伸：David Miller

Popper (1957, 1959) 提出**倾向解释（propensity interpretation）**：概率不是频率统计，也不是主观信念，而是**实验装置的客观物理倾向**，是单例事件的内在特性。

> "一枚均匀硬币正面朝上的概率是0.5" = 该硬币在该投掷装置下具有0.5的倾向去产生正面。

- 来源：Popper, K.R. (1959). The propensity interpretation of probability. *British Journal for the Philosophy of Science*. [PhilPapers](https://philpapers.org/rec/POPTPI); [Wikipedia: Propensity probability](https://en.wikipedia.org/wiki/Propensity_probability)

**非拟人化优势**：倾向是世界的客观特征，不依赖观察者，可直接用于量子力学（单次事件的概率）。不含目的论。

**局限**：倾向概率在本质上仍是一种形而上学承诺——某实验装置"趋向"产生某结果——这种"趋向"的本体地位仍有争议。

---

### 5. 机制主义（Mechanistic Philosophy）——生物学/神经科学

**代表人物**：Peter Machamer, Lindley Darden, Carl Craver (MDC)

Machamer, Darden & Craver (2000) "Thinking about Mechanisms"：机制 = **实体（entities）+ 活动（activities）+ 组织（organization）** → 产生规律性变化。活动（如ATP水解、神经元放电）是机制的基本成分，不可进一步还原为力量或倾向。

> 机制回答"这是怎么发生的"，而非"这有什么目的"。

- 来源：Machamer, P., Darden, L. & Craver, C.F. (2000). Thinking about mechanisms. *Philosophy of Science*, 67(1), 1–25. [PDF](https://mechanism.ucsd.edu/bill/teaching/w10/machamer.darden.craver.pdf); [PhilPapers](https://philpapers.org/rec/MACTAM)

**工程类比**：DDD 的 Domain Service = 执行某 mechanism 的实体；aggregate invariants = mechanism 的组织约束；不需要任何"潜能"概念——只需要实体、活动和组织。

---

### 6. 结构因果模型（Structural Causal Models, SCM）——计算/工程

**代表人物**：Judea Pearl, James Woodward

Pearl (2000) *Causality* 的 **do演算（do-calculus）**：

- 变量 X 对 Y 有因果力 = do(X=x) 操作下 P(Y | do(X=x)) 不同于 P(Y)
- 不需要"X有潜力影响Y"的形而上学主张；只需要干预下的不变性

Woodward (2003) *Making Things Happen* 的干预主义（interventionism）：

> 因果解释 = 说明"如果我们干预X，Y会如何变化"

这把因果能力操作化为**可操控性（manipulability）**，完全去除了亚里士多德式的内在目的论。

- 来源：Pearl, J. (2000). *Causality*. Cambridge University Press. [SEP: Causal Models](https://plato.stanford.edu/archives/fall2019/entries/causal-models/do-calculus.html); Woodward, J. (2003). *Making Things Happen*. [NDPR review](https://ndpr.nd.edu/reviews/making-things-happen-a-theory-of-causal-explanation); [PhilPapers](https://philpapers.org/rec/WOOMTH-7)

---

## 对比总览

| 概念 | 代表人 | 本体承诺 | 是否保留"方向性" | 拟人化风险 | 主要应用域 |
|---|---|---|---|---|---|
| 力量/倾向（Powers） | Bird, Ellis, Mumford, Vetter | **强实在论** | 是（内在指向性） | 低（无目的论），存争议 | 形而上学、自然哲学 |
| 范畴性质+反事实 | Lewis | **偏转**（还原到模式） | 否 | 极低 | 模态逻辑、语义学 |
| 因果能力（Capacities） | Cartwright | **中等实在论** | 间接是 | 低 | 科学哲学、计量经济学 |
| 倾向概率（Propensity） | Popper | **实在论** | 是（趋向） | 低 | 概率解释、量子力学 |
| 机制主义 | MDC | **实在论（活动）** | 否（只有活动） | 极低 | 生物学、神经科学 |
| SCM/干预主义 | Pearl, Woodward | **工具主义可兼容** | 否 | 无 | 计算、统计、工程 |

---

## 谁真正解决了拟人化问题？

**完全规避**（不保留任何"倾向"）：Lewis 的休谟阵营、Pearl 的 SCM。代价是无法解释"为什么模式存在"或放弃了形而上学解释的抱负。

**部分规避**（保留倾向但去除τέλος）：Bird、Ellis、Mumford、Cartwright。风险：批评者认为"内在指向性"仍是一种去目的论化的拟人投射，只是更隐蔽（Heil, Price）。

**转移问题**：机制主义以"活动"为基本概念——活动（如"静电吸引"）是否本身也是一种倾向？MDC 承认活动不可进一步还原，但这意味着承诺了新一层的实在，而非消除了问题。

> **底线判断**：没有一个方案在逻辑上完全干净地消除了Aristotle 批评者所担心的"世界内在驱动力"。分歧在于：这个驱动力到底是（a）世界的真实特征（反休谟派）、（b）语言方便的简写（Lewis）、还是（c）可操作化的操控关系（Pearl）。选择哪个取决于你对形而上学解释的期望值。

---

## 关联知识点

- [[potentiality-and-actuality]]：Aristotle 原版框架——本笔记是其现代批判性对应
- [[four-causes]]：目的因的命运，与此处"去目的论化"互补
- [[hylomorphism]]：潜能所嵌入的质料形式论框架
- [[computational-irreducibility]]：Wolfram 的不可约计算性——是否是 powers 概念的计算版本？
- [[ontology-philosophical-vs-engineering]]：SCM/干预主义如何进入工程 ontology
