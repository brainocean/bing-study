---
title: "Furnas et al. (1987) 词汇问题研究：数据与结论"
domain: ontology
topic: 基础概念
source: "Furnas, G.W., Landauer, T.K., Gomez, L.M., Dumais, S.T. (1987). The Vocabulary Problem in Human-System Communication. *Communications of the ACM*, 30(11), 964–971."
page: "964-971"
doi: "10.1145/32206.32212"
prerequisites: []
related:
  - "[[vocabulary-problem-as-ontology]]"
  - "[[definition-of-ontology]]"
  - "[[ddd-vs-ontology-engineering]]"
last_review: "2026-10-26"
next_review: "2026-10-27"
interval_days: 1
ease_factor: 2.5
mastery: 0.0
correct_streak: 0
error_log: []
anki_cards:
  - anki_note_id: null
    type: basic
    front: "Furnas (1987) Table I 给出了哪六个应用领域？两人对同一对象自发选用同一术语的概率（repeat rate）范围是多少？"
    back: |
      六个数据集：
      - Editor-5（5条编辑命令）：7%
      - Editor-25（25条编辑命令）：11%
      - Decoder（消息解码器命令）：8%
      - Common Objects（50个常见物体）：12%
      - Classifieds（64条分类广告条目）：14%
      - Recipe Keywords（食谱关键词）：18%
      
      所有域均 < 0.20；即两人自发选用同一术语的概率最低 7%，最高 18%。
    tags: [furnas, vocabulary-problem, repeat-rate, empirical-data]
  - anki_note_id: null
    type: basic
    front: "Furnas (1987) 对比了哪五种命名/别名策略？各自的命中率大致是多少？"
    back: |
      1. Armchair naming（设计者凭直觉单词）：10–20% 命中率（失败率 80–90%）
      2. 最优单词（统计频率最高的词）：15–36%（高估值）
      3. 3个 armchair 别名：20–45%
      4. 3个最优别名（empirically selected）：38–67%
      5. Unlimited aliasing（前3次猜测）：50–100%，取决于领域和数据量
    tags: [furnas, vocabulary-problem, aliasing, hit-rate]
  - anki_note_id: null
    type: basic
    front: "Furnas (1987) 的核心设计建议是什么？为什么一个词永远不够？"
    back: |
      建议：Unlimited aliasing——为每个系统对象维护一张大型的、频率加权的术语映射表。
      原因：两人对同一对象自发选用同一词的概率在所有领域均 < 0.20，不存在"显而易见的名字"；
      即使统计最优的单词，失败率仍有 65–85%。唯一出路是允许海量别名。
    tags: [furnas, vocabulary-problem, unlimited-aliasing, design-implication]
  - anki_note_id: null
    type: cloze
    text: "Furnas 把两人对同一对象自发选用同一术语的概率称为 {{c1::repeat rate}}，六个数据集的值在 {{c2::0.07–0.18}} 之间，全部 {{c3::< 0.20}}。"
    tags: [furnas, repeat-rate, vocabulary-problem]
anki_mastery_boost: 0
created: "2026-10-26"
modified: "2026-10-26"
tags:
  - furnas
  - vocabulary-problem
  - empirical-data
  - repeat-rate
  - aliasing
  - hci
  - information-retrieval
---

# Furnas et al. (1987) 词汇问题研究：数据与结论

> Furnas, G.W., Landauer, T.K., Gomez, L.M., Dumais, S.T. (1987). The Vocabulary Problem in Human-System Communication. *Communications of the ACM*, 30(11), 964–971. DOI: [10.1145/32206.32212](https://doi.org/10.1145/32206.32212)
>
> 原文 PDF 存档于 `sources/furnas-1987-vocabulary-problem.pdf`

## 研究背景与问题

几乎所有计算机应用都要求用户输入正确的词来访问对象或执行操作。当用户不熟悉系统时，他们只能凭直觉猜测词语。问题是：**设计者预设的词和用户自发选择的词，重合度有多低？**

## 研究设计

### 五个应用领域、六个数据集

| 数据集 | 内容 | 参与者 |
|---|---|---|
| Editor-5 | 5条文本编辑命令的命名 | 打字员 |
| Editor-25 | 25条文本编辑命令的命名 | 打字员 |
| Decoder | 消息解码器命令的命名 | 专家用户 |
| Common Objects | 50个常见物体（"love"、"motorcycle"、"Newsweek"等）的第一个替代词 | 337名大学生 |
| Classifieds | 64条"Swap 'n Sale"分类广告条目的上位范畴 | 30名新泽西家庭主妇 |
| Recipe Keywords | 食谱的关键词 | 普通用户和专家厨师各若干 |

### 核心测量指标：Repeat Rate

对每个对象，统计任意两名参与者**自发选用同一术语**的概率，即 repeat rate（重复率）。这是用无偏统计估计量计算的，代表"两个陌生人能否不约而同选到相同的词"。

## 核心数值结果

### Table I：两人对同一对象选用同一术语的概率（repeat rate）

| 数据集 | Editor-5 | Editor-25 | Decoder | Common Objects | Classifieds | Recipe Keywords |
|---|---|---|---|---|---|---|
| Repeat rate | **0.07** | 0.11 | 0.08 | 0.12 | **0.14** | **0.18** |

**所有域均 < 0.20。** 最低 7%（Editor-5），最高 18%（Recipe Keywords）。
**一句话总结：**跨六个数据集，两名用户为同一目标自发选到同一个词的平均概率仅 **11.7%**（范围 7%–18%）；因此系统不应押注一个 canonical label，而应支持数据驱动的多别名访问与消歧。


> "两名打字员在描述同一编辑操作时选用同一主动词的概率不到 1/14；两名厨师对同一食谱选用同一关键词的概率不到 1/5。"

### Table II：单个最优词（empirically best single term）的命中率

| 数据集 | Editor-5 | Editor-25 | Decoder | Common Objects | Classifieds | Recipe Keywords |
|---|---|---|---|---|---|---|
| 低估值 | 0.15 | 0.19 | 0.22 | 0.26 | 0.26 | 0.31 |
| 高估值 | 0.16 | 0.22 | 0.21 | 0.28 | 0.34 | 0.36 |

即使是统计最优的单个词，**失败率仍有 65–85%**。

### Table III（论文中）：3 个 Armchair 别名的命中率

| 数据集 | Editor-5 | Editor-25 | Decoder | Common Objects | Classifieds | Recipe Keywords |
|---|---|---|---|---|---|---|
| 命中率 | 0.21 | 0.30 | 0.20 | 0.26 | 0.34 | 0.45 |

3个 armchair 别名的效果，**不优于一个统计最优词**。

### Table IV（论文中）：3 个最优别名（empirically selected）的命中率

| 数据集 | Editor-5 | Editor-25 | Decoder | Common Objects | Classifieds | Recipe Keywords |
|---|---|---|---|---|---|---|
| 低估值 | 0.37 | 0.42 | 0.38 | 0.42 | 0.45 | 0.58 |
| 高估值 | 0.38 | 0.49 | 0.41 | 0.48 | 0.59 | 0.67 |

### Unlimited Aliasing 的性能

以系统按频率排序后的前3次猜测为例：**命中率可达 50–100%**，取决于领域和已收集的数据量。

### Table V（论文中）：精确性——两人使用同一词指向同一对象的概率

| 数据集 | Editor-5 | Editor-25 | Decoder | Common Objects | Classifieds | Recipe Keywords |
|---|---|---|---|---|---|---|
| 精确率 | 0.41 | 0.45 | 0.73 | 0.52 | 0.62 | 0.13 |

食谱领域最低（同一关键词约 1/8 的情况指向同一食谱）；解码器命令最高（0.73）。

## 五种策略对比总结

| 策略 | 命中率 | 说明 |
|---|---|---|
| Armchair naming（设计者直觉单词） | 10–20% | 失败率 80–90%；专家命名效果无显著优势 |
| 统计最优单词 | 15–36% | 比 armchair 提升约 2 倍，但仍失败 65–85% |
| 3个 armchair 别名 | 20–45% | 等效于统计最优单词，无系统性改进 |
| 3个最优别名（频率加权） | 38–67% | 提升明显，但边际收益递减 |
| Unlimited aliasing（前3次猜测） | 50–100% | 可实现 3–5 倍整体改进 |

## 论文结论（§4 Summary and Discussion）

论文总结为三个递进要点：

1. **单词无效**：任何单个设计者选定的词，命中率仅 10–20%；即使统计最优的单词，失败率仍 65–85%。不存在"显而易见的名字"。

2. **少量别名不够**：2–3个 armchair 别名的效果仅等同于一个统计最优词；边际收益递减，15个最优别名仍无法覆盖所有用户。

3. **无限别名是出路**：建立大型、频率加权的词—对象映射表（unlimited aliasing），系统以最高频率对象作为对用户词的最佳猜测。前3次猜测的命中率可达 50–100%。歧义（精确性问题）可通过交互式消歧对话解决，且歧义程度通常可接受。

> **核心口号**（论文末尾）：
> "Many, many alternative access words are needed for users to get what they want from large and complex systems."

## 适用范围与局限

| 限制 | 说明 |
|---|---|
| 实验室数据集 | 六个数据集规模有限（域大小5–64个对象，参与者数十至数百人） |
| 数据稀疏性 | 数据量减半时，命中率在部分域下降约1/3；Decoder 域即使100名参与者后，新用户仍有28%概率提出全新术语 |
| 单语种 | 所有数据均为英语；跨语言/跨文化适用性未被验证（论文未讨论） |
| 命令式交互场景 | 主要针对关键词访问和命令命名场景；图形界面或自然语言理解系统的外推需谨慎 |
| 精确性权衡 | Unlimited aliasing 会引入歧义，精确率因域差异显著（0.13–0.73）；具体系统需评估消歧成本 |
| 域结构差异 | Repeat rate 和最优策略性能在不同领域差距较大（见各表数据范围），无单一普适数值 |

## 关于"7–18%"这一数字的来源

**已验证**：7%–18% 是论文 **Table I 的 repeat rate**（两人自发选用同一术语的概率），对应六个数据集的具体值（Editor-5: 7%，最高 Recipe Keywords: 18%），全部 < 20%，原文直接引用此数据描述词汇变异性。这一数字**不是**"最优单词命中率"（那是 Table II 的 15–36%），也不是"armchair 命名命中率"（那是 10–20%）。

## 关联知识点

- [[vocabulary-problem-as-ontology]]：本数据集的哲学/本体论含义分析
- [[definition-of-ontology]]：Studer 的 "shared conceptualization" 受此数据挑战
- [[ddd-vs-ontology-engineering]]：领域建模中的术语协调问题与此研究直接相关
