---
title: Potentiality and Actuality（潜能与现实：δύναμις 与 ἐνέργεια/ἐντελέχεια）
domain: ontology
topic: Aristotle 本体论
source: Aristotle, Metaphysics IX (Theta); Physics III.1-3, VIII.4-5; De Anima II.1
page: Metaphysics 1045b-1052a; Physics 200b-202b
prerequisites:
  - '[[substance-and-accident]]'
  - '[[hylomorphism]]'
  - '[[four-causes]]'
related:
  - '[[being-qua-being]]'
  - '[[categories]]'
  - '[[dispositions-powers-capacities]]'
  - '[[computational-irreducibility]]'
last_review: '2026-11-14'
next_review: '2026-11-15'
interval_days: 1
ease_factor: 2.5
mastery: 0.3
correct_streak: 0
error_log:
  - date: 2026-11-14
    type: 语义渗透与概念混淆
    brief: "混淆了物理具体存在与形而上学现实性：认为 implementation 优先于 spec，实则 Aristotle 的 Actuality 即 Form/Telos，Spec 在逻辑与种系本体论上优先"
anki_cards:
  - anki_note_id: null
    type: basic
    front: Aristotle 提出"潜能"（δύναμις）的根本哲学动机是什么？它如何破解巴门尼德悖论？
    back: |
      巴门尼德认为变化不可能：存在不能从存在中产生（已然存在），也不能从非存在中产生（无中不能生有）。
      Aristotle 引入"潜能"作为存在与绝对非存在之间的第三个中介本体范畴：
      变化不是无中生有，而是事物所固有的"潜能（dynamis）向现实（actuality）的转化"。
      偷换之处：巴门尼德混淆了"偶性的缺乏（privation）"与"绝对虚无（nothingness）"。
    tags: [ontology, aristotle, potentiality, actuality, parmenides, change]
  - anki_note_id: null
    type: basic
    front: 区分 Aristotle 体系中的 δύναμις (dynamis)、ἐνέργεια (energeia) 与 ἐντελέχεια (entelecheia)。
    back: |
      1. δύναμις (dynamis, 潜能/capacity)：事物成为某种样态或做某行动的内在能力/倾向（如未运行的可执行文件）。
      2. ἐνέργεια (energeia, 现实/活动)："处于工作中"（en-ergon），正处于运作、展开过程中的状态（如正在 CPU 上运行的进程）。
      3. ἐντελέχεια (entelecheia, 完成态/完全现实)："持有目的于自身"（en-telos-echein），潜能完全实现、达到自身内在目的（telos）的终极稳态（如满足 spec 的稳定系统状态）。
    tags: [ontology, aristotle, dynamis, energeia, entelecheia]
  - anki_note_id: null
    type: basic
    front: 简述 Potentiality/Actuality 与 Hylomorphism（质料形式论）以及 Four Causes 的映射关系。
    back: |
      1. Hylomorphism 映射：
         - Matter（质料）= Potentiality（潜能）：未定型的基础基底，可接收不同形式。
         - Form（形式）= Actuality（现实）：赋予质料以确定结构、功能和本质规定的实现态。
      2. Four Causes 映射：
         - 质料因 = 潜能的基底；
         - 形式因 = 现实性的蓝图与结构；
         - 动力因 = 触发潜能向现实转化的行动者/事件；
         - 目的因（Telos）= 终极完成态（entelecheia），在因果链中支配其他三因。
    tags: [ontology, aristotle, hylomorphism, four-causes, potentiality, actuality]
  - anki_note_id: null
    type: basic
    front: Aristotle 的"现实性优先性原理"（Priority of Actuality）包含哪三个维度？
    back: |
      Aristotle 在 Metaphysics IX.8 证明 Actuality 优先于 Potentiality：
      1. 逻辑/认知优先（Formula/Knowledge）：必须先认识现实的行动（如"看"），才能定义相关的潜能（如"视力"）。
      2. 时间/种系优先（Time/Generation）：单一个体看似潜能先于现实（橡果先于橡树），但在种系繁衍上，必然是已经完全实现的现实实体（成熟橡树/母鸡）产生了具有潜能的后代（橡果/鸡蛋）。
      3. 本体论优先（Substance/Being）：永恒的第一实体（如第一推动者）是纯现实（actus purus），无任何可能毁灭或变化的潜能。
    tags: [ontology, aristotle, priority-of-actuality, metaphysics]
  - anki_note_id: null
    type: basic
    front: 现代软件工程中的 Spec 与 Implementation，在 Aristotle 视角与唯名论/经验论视角下何者优先？
    back: |
      - Aristotle 视角：Spec 优先。Spec 是 Form（形式因）和 Telos（目的），提供使内存质料获得结构与意义的 Actuality（现实性）；没有 Spec 的现实性，具体运行不过是无意义的机器指令。
      - 唯名论/经验论视角：Implementation/Prototype 优先。人类认识遵循由下而上的有损压缩——先通过实践原型与物理世界交互碰撞，再事后提炼、沉淀出 Spec。
    tags: [ontology, aristotle, spec-vs-implementation, nominalism]
---

# Potentiality and Actuality（潜能与现实：δύναμις 与 ἐνέργεια/ἐντελέχεια）

## 核心定义与主张

**潜能与现实**是 Aristotle 用以解决运动、变化（κίνησις, kinesis）与生成问题并奠定其形而上学大厦的核心本体论范畴对。

- **潜能（δύναμις, dynamis / potentiality）**：事物内部具备的、朝向某种特定现实样态展开的能力或倾向。潜能不是无限制的任意性，而是受其本性（physis）严格约束的确定定向（橡果具有成为橡树的潜能，但不具有成为马的潜能）。
- **现实/活动（ἐνέργεια, energeia / actuality）**：潜能的激活与行使，处于操作和功能发挥之中的动态存在。
- **完成态（ἐντελέχεια, entelecheia / complete actuality）**：潜能完全实现、形式与目的彻底达成时的圆满稳态。

> "运动就是潜在之物作为潜在之物的现实化。"
> — Aristotle, *Physics* III.1, 201a10

---

## 论证与理由：破解巴门尼德难题

巴门尼德与爱利亚学派提出了著名的二难推理：
1. 存在者不能从存在者产生（因为已经存在，无需产生）；
2. 存在者更不可能从非存在者产生（无中不能生有，*ex nihilo nihil fit*）；
3. 因此，生成、变化与运动在逻辑上是不可能的，世界是静止、不可分的单一存在。

Aristotle 的反驳指出巴门尼德犯了**范畴二元化的偷换**：
- 否定了“非存在”只有绝对虚无（absolute non-being）这一种可能。
- 提出了“偶性的非存在 / 缺乏（privation, στέρησις）”与“潜能（dynamis）”：
  - 一块冷的石头或冷水，在现实上“缺乏”热（非热），但它并不等于绝对的虚无；
  - 它作为具体的质料基底，内部承载着“变热的潜能”；
  - 当外部具有现实热度的动力因（火）施加作用时，原本潜在的热被现实化（actualized）。
- 因此，**变化既非无中生有，亦非恒常不变，而是潜能向现实的跃迁**。

---

## 核心区分

### 1. 第一现实 vs 第二现实（First Actuality vs Second Actuality）
Aristotle 在 *De Anima* II.1 中对潜能与现实作了精密的二级划分：

| 层级 | 哲学概念 | 心灵/生理实例 | 软件工程类比 |
|---|---|---|---|
| **原始潜能** (Raw potentiality) | 具备学习该能力的生理/硬件基础 | 一个刚出生、尚未学过几何学的婴儿 | 具备算力的未格式化裸机服务器 |
| **第一现实 / 第二潜能** (First actuality / Second potentiality) | 拥有知识或能力，但当前未在行使 | 一个精通几何学、但此刻正处于熟睡中的学者 | 已编译部署完毕、等待接收流量的守护进程（Daemon） |
| **第二现实** (Second actuality) | 正在行使该知识与功能的主动运作 | 该学者正在凝神证明一条几何公理 | 正在处理用户 HTTP 请求的执行线程 |

> **重要本体论定位**：灵魂（Soul / Psyche）被 Aristotle 定义为**“潜在地具有生命的自然身体的第一现实（first actuality of a natural body that has life potentially）”**。

### 2. 现实性优先性原理（Priority of Actuality, *Metaphysics* IX.8）
Aristotle 论证 Actuality 在一切关键维度上均严格优先于 Potentiality：
1. **认知与公式优先（In account / formula）**：界定潜能必须依赖现实概念（“能建造”必须用“实际建造”来定义）。
2. **时间与繁衍优先（In time / generation）**：虽对单例而言种子先于果实，但种系上必须先有一颗现实的成树生成种子（先有成熟的实体，后有带有潜能的后代）。
3. **实体性与本体论优先（In substance / perfection）**：潜能带有“可实现亦可毁灭”的不确定性；终极的第一推动者（Unmoved Mover）是纯形式、纯现实（*actus purus*），彻底杜绝虚无与退化的可能。

---

## 现代视角与张力

### 1. 唯名论与认知压缩的挑战（与 Learner Profile 洞察咬合）
- **Aristotle 的古典视角**：自上而下。Spec / Form 具有客观现实性与目的先在性，是统摄一切质料实现的基准。
- **唯名论/经验论的倒置（Prototype 优先）**：
  - 人类认知是自下而上的有损压缩（Lossy Compression）。
  - 先有 Prototype、工程试验与物理环境泥泞的同构耦合（千丝万缕的实践联系）；
  - 事后提炼、抽象、压缩出的 Spec / RFC 只是事后的规律沉淀，而非本体论上先在的客观实体。
  - **区别在于**：Aristotle 将认识论上的目的（Telos）本体化为自然界客观固有的驱动力；现代唯名论与系统论则认为 Telos 是观察者在有损压缩模型中施加的损失函数（loss function）。

### 2. 当代因果哲学中的复兴
- 参见笔记 `[[dispositions-powers-capacities]]`：现代反休谟科学哲学（Bird, Ellis, Cartwright）将 δύναμις 去除拟人化目的论后，重构为物体的“倾向（disposition）”与“因果能力（causal power）”，用以解释量子力学测量问题与自然定律的客观必然性。

---

## 关联知识点

- 前置：`[[substance-and-accident]]`、`[[hylomorphism]]`、`[[four-causes]]`
- 延伸：`[[dispositions-powers-capacities]]`、`[[computational-irreducibility]]`
- 跨领域：`[[ontology-philosophical-vs-engineering]]`
