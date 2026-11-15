---
title: Four Causes（四因说）
domain: ontology
topic: Aristotle 本体论
source: Aristotle, Physics II.3; Metaphysics V.2
page: 194b-195b; 1013a-1014a
prerequisites:
  - '[[hylomorphism]]'
  - '[[substance-and-accident]]'
related:
  - '[[being-qua-being]]'
  - '[[potentiality-and-actuality]]'
  - '[[ontology-philosophical-vs-engineering]]'
  - '[[ddd-vs-ontology-engineering]]'
last_review: '2026-11-15'
next_review: '2026-11-17'
interval_days: 2
ease_factor: 2.5
mastery: 0.4
correct_streak: 1
error_log:
- date: '2026-11-15'
  type: 概念混淆
  brief: "被现代汉语'原因'(高效机械因果)局限，困惑四因分类必要性。经aitia(完整解释的四个维度)与K8s/Redis架构映射后彻底打通"
anki_cards:
  - anki_note_id: null
    type: basic
    front: Aristotle 的四因分别是什么？用同一个例子说明（不用青铜雕像）。
    back: |
      以 K8s pod 为例：
      1. Material cause（质料因）：CPU、内存等计算资源——它由什么构成
      2. Formal cause（形式因）：YAML manifest + container image spec——使它成为"这个 pod"的组织原则
      3. Efficient cause（动力因）：k8s 调度器 + 开发团队——使它存在的行动者
      4. Final cause（目的因）：响应用户请求——它存在的目的
    tags: [ontology, aristotle, four-causes, causation]
  - anki_note_id: null
    type: basic
    front: 为什么 Aristotle 说 final cause 是四因中最重要的？
    back: |
      因为 telos 是 form 的原因和前提——form 是 telos 已经实现的样子。
      刀的 form（薄刃、硬度）之所以如此，是因为 telos 是切割；不知道 telos 就无法解释 form 为什么是这个而非其他。
      Material 和 efficient cause 是必要条件，但只有 final cause 给出充分解释。
      依赖链：final cause → 决定 formal cause → 约束 material + efficient cause。
    tags: [ontology, aristotle, four-causes, final-cause, telos]
  - anki_note_id: null
    type: basic
    front: αἰτία（四因）中的"因"和现代意义的"cause"有何不同？
    back: |
      αἰτία 准确译法是"解释的维度"，不是现代意义的"因果链"（单指 efficient cause）。
      现代科学的"原因"默认是 efficient cause（什么导致了它）。
      Aristotle 的 αἰτία 是：完整回答"为什么"需要的四个不同角度——不止时间先后序列，还有构成、结构、目的。
    tags: [ontology, aristotle, four-causes, aitia, causation]
  - anki_note_id: null
    type: basic
    front: Final cause 为什么在现代科学中被删除，又在哪里悄悄复活？
    back: |
      删除原因：17 世纪科学革命（Descartes/Newton）——目的是人类投射，不是物理实在；机械论只要 efficient cause。
      Darwin：用 efficient cause（自然选择）解释了表面上的 final cause（适应性）。
      复活：
      1. 生物学：心脏"为了"泵血——功能解释不可消除
      2. 工程：任何人工制品都有 design intent；没有 final cause 无法区分 bug 和 feature
    tags: [ontology, aristotle, four-causes, final-cause, teleology, engineering]
  - anki_note_id: null
    type: cloze
    text: "四因的 DDD 映射：Material cause = {{c1::数据层/raw data}}；Formal cause = {{c2::domain model + invariants}}；Efficient cause = {{c3::开发团队 + CI/CD}}；Final cause = {{c4::user story / business requirement / OKR}}"
    tags: [ontology, aristotle, four-causes, ddd, engineering]
anki_mastery_boost: 0
created: '2026-09-29'
modified: '2026-09-29'
tags:
  - aristotle
  - four-causes
  - causation
  - teleology
  - aitia
  - ddd
---

# Four Causes（四因说）

## 核心问题

Aristotle 问：**当你说"为什么"，你在问什么？**

现代人听到"原因"默认是 efficient cause（什么导致了它）。Aristotle 认为这只是四种解释之一——完整回答"为什么"需要四个维度。

> αἰτία 准确的翻译不是"cause"（因果），而是**"解释的维度"**——四种说清楚"为什么"的方式。

## 四因的现代疑问代词映射（消解词汇问题）

“四因”一词受近代力学“因果（Cause）”的语义渗透污染，本质上是 **Furnas 1987 词汇问题** 在思想史上的典型案例——古代完整的说明维度被狭隘压缩为“物理碰撞推动”。

用现代架构与分析语言的最精简疑问代词对照：

| 因 | 希腊语 | 现代核心疑问词 | 问的是什么 | 软件工程实例（以 Redis 为例） |
|---|---|---|---|---|
| **Material cause**（质料因） | ὕλη | **What (of)** | 它是由**什么基础材料**构成的？ | DRAM 物理内存条、硅晶片、裸字节 |
| **Formal cause**（形式因） | εἶδος | **How (structured)** | 它是**怎么组织的，结构与规约**是什么？ | Hash Slot 分片、SkipList、RESP 协议规范 |
| **Efficient cause**（动力因） | κινοῦν | **Who / Which trigger** | 是**谁/什么触发机制**将其运行起来的？ | Linux 进程调度器、`helm install`、运维团队 |
| **Final cause**（目的因） | τέλος | **Why / For what** | 它是**为了什么价值/目标**而存在的？ | 降低主库压力、实现 <5ms 的高并发读响应 |
## Final Cause 是最重要的——为什么

**Form 是 telos 已经实现的样子。** Telos 是 form 的原因和前提：

- 刀的 form（薄刃、角度、硬度）之所以如此 → 因为 telos 是切割
- 心脏的 form（四腔、瓣膜、肌肉）之所以如此 → 因为 telos 是泵血
- Pod 的 YAML spec 之所以如此 → 因为 telos 是响应用户请求

不知道 final cause，就无法解释为什么 formal cause 是这样而不是那样。Material 和 efficient cause 是必要条件，但只有 final cause 给出**充分解释**。

四因的依赖链：

```
final cause（telos）
    ↓ 决定
formal cause（form）
    ↓ 约束
material cause + efficient cause（实现手段）
```

## DDD / 工程的完整映射

```
一个 Order aggregate：

Material cause  → PostgreSQL rows / bytes in memory
Formal cause    → Order domain model + invariants
                  （"已取消的订单不能修改"）
Efficient cause → 开发团队 + CI/CD pipeline
Final cause     → "让用户能追踪购买" / Jira ticket / OKR
```

**Final cause 在工程里从未消失**——它化身为：
- User story（为了什么）
- PRD 的 problem statement
- 产品经理问"这个功能做来干嘛的"

**没有 final cause 你无法区分 bug 和 feature**——两者都是事实，只有 telos 告诉你哪个是错的。

## Final Cause 的命运

```
Aristotle：四因齐用于自然物 + 人工制品
    ↓
Aquinas：final cause = 上帝的意图（自然目的论）
    ↓
Descartes / Newton：清除 final cause——目的是人类投射，不是物理实在
                    机械论：只要 efficient cause（运动规律）
    ↓
Darwin：用 efficient cause（自然选择）解释表面上的 final cause（适应性）
        → 生物学仍用"功能"语言，但不承诺目的论
    ↓
现代工程 ontology：final cause 以 "functional role" 形式回归
                   任何人工制品都有 design intent
```

是否保留 final cause 的争议：
- **自然物**（石头、行星）：有争议——现代物理学不需要它
- **生物体**：有争议——Darwin 给了 efficient cause 的替代解释，但功能语言仍不可消除
- **人工制品**：无争议——design intent 是工程的核心

## 关联知识点

- [[hylomorphism]]：matter/form → material/formal cause 的来源
- [[potentiality-and-actuality]]：efficient cause 如何"激活"潜能——Aristotle 对因果机制的深化
- [[ddd-vs-ontology-engineering]]：四因在 DDD 中的完整对应
- [[being-qua-being]]：四因是对"为什么"问题的完整回答，属于 first philosophy 的问题域
