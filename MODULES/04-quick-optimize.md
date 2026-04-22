# 快捷优化命令模块

> **Quick Optimization Module**
> **版本**: v1.0
> **集成到**: 统一创作工作流

---

## 📖 模块概述

提供快速文本优化功能，类似 GitHub 项目的右键菜单，通过命令行实现一键优化。

---

## 🎯 优化命令

### 基本语法

```bash
/optimize [文件路径] [操作类型] [选项]
```

### 操作类型

#### 1. 润色文笔 (polish)

```bash
/optimize chapters/chapter_01.md polish

效果:
  - 优化表达方式
  - 增强画面感
  - 提升文字流畅度
  - 保持原有情节不变
```

#### 2. 扩写细节 (expand)

```bash
/optimize chapters/chapter_01.md expand --target [段落/场景/对话]

选项:
  --target all           # 扩写所有细节
  --target scene         # 扩写场景描写
  --target dialogue      # 扩写对话内容
  --target psychology    # 扩写心理活动
  --factor 1.5           # 扩写倍数 (默认1.3)

示例:
  /optimize chapter_01.md expand --target scene --factor 2.0
```

#### 3. 去除AI味 (deai)

```bash
/optimize chapters/chapter_01.md deai

效果:
  - 减少"AI写作痕迹"
  - 增加人类化表达
  - 调整句式多样性
  - 添加口语化表达
  - 打破规律性结构

检测指标:
  - 句长变化率 ≥ 60%
  - 自然度评分 ≥ 80%
  - 重复表达 ≤ 5%

新增检测项 (融合 Humanizer-zh):
  - AI词汇警示词 ≤ 3次/1000字
  - 三段式法则 ≤ 2处/1000字
  - 否定式排比 ≤ 1处/1000字
  - 鲜活度(具体细节) ≥ 70%
```

**高级选项**:

```bash
# 检测AI词汇使用
/optimize chapter_01.md deai --check-ai-vocab

# 检测三段式法则
/optimize chapter_01.md deai --check-three-part

# 检测否定式排比
/optimize chapter_01.md deai --check-negative-parallel

# 增强鲜活度
/optimize chapter_01.md deai --enhance-vivid

# 全部检测
/optimize chapter_01.md deai --full-check
```

**AI词汇警示列表** (来自 Humanizer-zh):

高频AI词汇(小说中应避免):
- 此外、至关重要、深入探讨、强调
- 持久的、增强、培养、获得
- 突出、相互作用、复杂/复杂性
- 格局(抽象名词)、关键性的、展示
- 织锦(抽象名词)、证明、强调
- 宝贵的、充满活力的

**三段式法则检测**:
- 模式: "形容词+、+形容词+和+形容词"
- 示例: "快速、高效、便捷"
- 修改: 打散为具体描写

**否定式排比检测**:
- 模式: "不仅仅是...而是..."、"不只是...更是..."
- 修改: 直接陈述或用具体场景

**鲜活原则** (来自 Humanizer-zh):
- ✅ 用具体细节替代抽象概括
- ✅ 表达观点而非仅报告事实
- ✅ 承认角色感受的复杂性
- ✅ 允许适度的混乱感

#### 4. 深化冲突 (conflict)

```bash
/optimize chapters/chapter_01.md conflict --type [类型]

类型:
  --type internal        # 内心冲突
  --type external        # 外部冲突
  --type social          # 社会冲突
  --type all             # 所有冲突

效果:
  - 增强矛盾张力
  - 深化对立关系
  - 提升戏剧性
```

#### 5. 强化情感 (emotion)

```bash
/optimize chapters/chapter_01.md emotion --target [角色]

效果:
  - 增强情感表达
  - 深化心理描写
  - 提升感染力

示例:
  /optimize chapter_05.md emotion --target 林默
```

#### 6. 对话优化 (dialogue)

```bash
/optimize chapters/chapter_01.md dialogue

效果:
  - 优化对白风格
  - 增强个性化
  - 提升口语感
  - 减少说明性对话
```

#### 7. 节奏调整 (pacing)

```bash
/optimize chapters/chapter_01.md pacing --mode [模式]

模式:
  --mode fast            # 加快节奏
  --mode slow            # 放慢节奏
  --mode varied          # 节奏变化 (默认)

效果:
  - 调整叙述速度
  - 优化信息密度
  - 改善阅读体验
```

#### 8. 伏笔设置 (foreshadowing)

```bash
/optimize chapters/chapter_01.md foreshadow --chapter [当前章节号]

效果:
  - 识别后续情节节点
  - 添加巧妙伏笔
  - 增强连贯性
  - 提升回味的满足感

示例:
  /optimize chapter_10.md foreshadow --chapter 10
  # 会查看后续章节，在当前章添加伏笔
```

---

## 🔧 高级选项

### 批量优化

```bash
# 批量优化多个文件
/optimize chapters/*.md polish

# 批量优化指定范围
/optimize chapters/chapter_{01..10}.md expand
```

### 组合优化

```bash
# 组合多个优化操作
/optimize chapter_01.md polish+deai+expand

# 效果: 润色 → 去AI味 → 扩写
```

### 条件优化

```bash
# 只优化低于阈值的章节
/optimize chapters/*.md polish --if-score-below 7.0

# 只优化特定长度
/optimize chapters/*.md expand --if-length-less 2000
```

---

## 📊 优化前后对比

### 润色示例

**优化前**:
```
林默走进了房间，看到桌子上有一封信。他拿起来看了看，发现是匿名信。
```

**优化后**:
```
林默推开沉重的木门，屋内的霉味扑面而来。借着窗外的月光，他看见桌子上静静地躺着一封信，信封上没有署名。他的手指颤抖着展开信纸，几行潦草的字迹映入眼帘。
```

### 去AI味示例

#### 示例1: 基础去AI味

**优化前 (AI特征明显)**:
```
他感到非常高兴，因为这件事情发生得很顺利，而且结果也相当令人满意。
此外，他同时也认为这是一个非常重要的决定。
```

**优化后 (自然表达)**:
```
他心花怒放。一切顺利得让人不敢相信。这步棋走对了。

这决定，改变了一切。
```

#### 示例2: AI词汇警示 (融合 Humanizer-zh)

**优化前 (AI词汇过多)**:
```
这不仅仅是一个至关重要的决定，更是影响整个格局的关键转折点。
此外，这也充分展示了彼此之间复杂的相互作用，以及培养出的宝贵信任。
```

**优化后 (去除AI词汇)**:
```
这决定，改变了一切。

信任？那是拿命换来的。
```

**检测到的AI词汇**:
- 不仅仅 (否定式排比)
- 至关重要 (AI高频词)
- 格局 (抽象名词)
- 此外 (AI连接词)
- 充分 (AI修饰词)
- 复杂的 (AI形容词)
- 相互作用 (AI抽象名词)
- 培养 (AI动词)
- 宝贵的 (AI形容词)

#### 示例3: 三段式法则 (融合 Humanizer-zh)

**优化前 (三段式排比)**:
```
他感到无比的悲伤、痛苦和绝望。
这个房间温馨、舒适且安全。
系统快速、高效、便捷地解决了问题。
```

**优化后 (打散三段式)**:
```
悲伤如潮水般涌来。痛。绝望让他喘不过气。

房间不大，但很暖和。角落里还有只猫在打盹。

系统咔嗒一声。好了。
```

**检测到的三段式**:
- "悲伤、痛苦和绝望" → 用具体感受替代
- "温馨、舒适且安全" → 用细节描写替代
- "快速、高效、便捷" → 用动作展示替代

#### 示例4: 鲜活原则 (融合 Humanizer-zh)

**优化前 (抽象概括)**:
```
他感到悲伤和痛苦。气氛非常紧张。大家都很担心。
```

**优化后 (具体细节)**:
```
悲伤像潮水般涌来，但他咬着牙，没让眼泪掉下来。

没人说话。连呼吸声都能听见。

林雨紧紧攥着衣角，指节发白。"还能见到明天的太阳吗？"
```

**改进点**:
- ✅ 具体细节: "咬着牙"、"眼泪"
- ✅ 复杂感受: 悲伤+克制
- ✅ 感官描写: "呼吸声都能听见"
- ✅ 个性化表达: 林雨的攥衣角动作

---

## 🎯 优化策略

### 按章节类型优化

```bash
# 开篇章节 - 强化吸引力
/optimize chapter_01.md polish+conflict --optimize-for hook

# 高潮章节 - 强化张力
/optimize chapter_25.md emotion+pacing --mode fast

# 结局章节 - 强化回味
/optimize chapter_50.md polish+foreshadow --optimize-for closure
```

### 按问题类型优化

```bash
# 对话过多
/optimize chapter_03.md dialogue --reduce-talk-ratio

# 描写不足
/optimize chapter_07.md expand --target scene

# 情感平淡
/optimize chapter_12.md emotion --intensify

# 节奏拖沓
/optimize chapter_18.md pacing --mode fast
```

---

## 💡 使用技巧

### 1. 渐进式优化

```bash
# 第一轮: 基础润色
/optimize chapter_01.md polish

# 第二轮: 去除AI味
/optimize chapter_01.md deai

# 第三轮: 深化细节
/optimize chapter_01.md expand

# 第四轮: 最终润色
/optimize chapter_01.md polish --final
```

### 2. 对比优化

```bash
# 优化前先备份
/optimize chapter_01.md backup

# 执行优化
/optimize chapter_01.md polish

# 对比查看
/optimize chapter_01.md diff --with-backup
```

### 3. 评分优化

```bash
# 先评分
/optimize chapter_01.md score

# 根据评分结果针对性优化
/optimize chapter_01.md polish --improve-score [具体指标]
```

---

## 🚫 避免过度优化

```bash
# 限制优化次数
/optimize chapter_01.md polish --max-passes 3

# 设置优化阈值
/optimize chapter_01.md polish --stop-when-score 8.5

# 保守模式 (最小改动)
/optimize chapter_01.md polish --conservative
```

---

## 📋 质量检查清单

优化后自动检查:

```markdown
□ 逻辑一致性
□ 人物性格一致性
□ 情节连贯性
□ 伏笔呼应
□ 对话个性化
□ 描写生动性
□ 情感真实性
□ 节奏合理性
□ 字数范围 (2000-3000)
□ 无违禁内容
```

---

## 🔄 与工作流集成

### 在主窗口中

```bash
# 大纲生成后,优化大纲
/optimize global_outline.md polish+conflict

# 章节目录生成后,优化目录
/optimize chapter_directory.md --improve-flow
```

### 在工作窗口中

```bash
# 每章生成后自动优化
/optimize {current_chapter}.md polish+deai

# 批量创作时批量优化
for chapter in chapters/*.md; do
  /optimize $chapter polish
done
```

### 在审核窗口中

```bash
# 16阶段审核后的优化
/optimize final_novel.txt deai --whole-book

# 最终润色
/optimize final_novel.txt polish --final-pass
```

---

## ⚙️ 配置选项

```bash
# 查看优化配置
/optimize config

# 设置默认优化级别
/optimize config set level standard

级别:
  - minimal: 最小改动
  - standard: 标准优化 (默认)
  - aggressive: 深度优化
  - experimental: 实验性功能

# 设置优化偏好
/optimize config set preference [选项]

选项:
  - prioritize-flow     # 优先流畅度
  - prioritize-impact   # 优先感染力
  - prioritize-realism  # 优先真实感
  - balance-all         # 平衡所有 (默认)
```

---

## 📊 优化报告

每次优化后生成报告:

```markdown
=== 优化报告 ===

文件: chapter_01.md
操作: polish
时间: 2026-02-06 15:30

【改动统计】
- 修改段落数: 15
- 新增字数: +234
- 删除字数: -89
- 净增字数: +145

【质量提升】
- 文笔评分: 6.5 → 7.8 (+1.3)
- 流畅度: 7.0 → 8.5 (+1.5)
- 画面感: 6.2 → 7.9 (+1.7)
- 去AI味度: 65% → 88% (+23%)

【主要改动】
1. 增强了开篇场景的画面感
2. 优化了对话的自然度
3. 深化了主角心理描写
4. 改进了动作描写的细节

【注意事项】
- 第3段对话建议人工审核
- 第7段描写略显冗长,可考虑精简
```

---

## 🎯 快捷命令别名

```bash
# 简化命令
alias o=/optimize

o chapter_01.md polish          # 快捷润色
o chapter_01.md de              # 快捷去AI味
o chapter_01.md exp             # 快捷扩写
```

---

**模块版本**: v1.0
**最后更新**: 2026-02-06
**维护者**: 统一创作工作流系统
