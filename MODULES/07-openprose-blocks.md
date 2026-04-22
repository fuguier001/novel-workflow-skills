# OpenProse 小说创作 Blocks

> **Novel Writing Blocks for OpenProse**
> **版本**: v1.0
> **集成**: Planner 系统 + OpenProse VM

---

## 📖 概述

将 Planner 系统的专业创作能力封装为 OpenProse blocks，实现自动化小说创作流水线。

---

## 🎯 核心 Blocks

### 1. 项目初始化 Block

```prose
block novel-project-init(name, genre, chapters):
  """
  初始化小说项目，创建目录结构和配置文件
  """
  bash "mkdir -p ~/projects/{name}"
  bash "cd ~/projects/{name} && /planner init novel --name {name}"

  # 生成项目配置
  agent config-generator:
    model: sonnet
    prompt: """
      生成小说项目配置:
      项目名: {name}
      类型: {genre}
      目标章节数: {chapters}
      输出 project-config.md 格式
    """

  let config = session: config-generator
  bash "echo '{config}' > ~/projects/{name}/project-config.md"

  output project_path = "~/projects/{name}"
```

### 2. 人物管理 Block

```prose
block create-character(name, role, archetype):
  """
  创建人物档案，包含 Want vs Need 矩阵
  """
  agent character-designer:
    model: opus
    prompt: """
      设计角色档案:
      角色名: {name}
      定位: {role}
      原型: {archetype}

      生成包含以下内容的完整档案:
      - 基本信息
      - Want vs Need 矩阵
      - 性格特征
      - CAS 预设
      - 成长弧线
    """

  let character = session: character-designer
  bash "echo '{character}' > ~/projects/{project}/characters/{role}_{name}.md"

  output character
```

### 3. 大纲生成 Block

```prose
block generate-outline(style, complexity):
  """
  生成专业大纲，包含多层结构
  """
  parallel:
    # 并行生成不同部分
    global_outline = agent outliner:
      model: opus
      prompt: "生成全局大纲，风格: {style}"

    character_arcs = agent arc-designer:
      model: opus
      prompt: "设计所有角色的成长弧线"

    conflict_structure = agent conflict-designer:
      model: opus
      prompt: "设计多层冲突结构"

  # 合成完整大纲
  let outline = session "合成大纲"
    context: { global_outline, character_arcs, conflict_structure }

  bash "echo '{outline}' > ~/projects/{project}/global_outline.md"

  output outline
```

### 4. 章节创作 Block

```prose
block write-chapter(chapter_num, context_chars, context_scenes):
  """
  创作单个章节，自动加载相关档案
  """
  # 加载相关人物档案
  parallel for char in context_chars:
    let char_profile = bash "cat characters/{char}.md"

  # 加载相关场景档案
  parallel for scene in context_scenes:
    let scene_profile = bash "cat scenes/{scene}.md"

  # 创作章节
  agent writer:
    model: opus
    prompt: """
      创作第{chapter_num}章，参考:
      - 大纲要点: {outline_points}
      - 人物: {char_profiles}
      - 场景: {scene_profiles}
      - 保持 CAS 连续性
    """

  let chapter = session: writer
  bash "echo '{chapter}' > chapters/chapter_{chapter_num}.md"

  # 自动评分
  let score = do score-chapter(chapter)

  # 如果不达标，自动优化
  if **score < 7.5**:
    chapter = do optimize-chapter(chapter, "polish")

  output chapter
```

### 5. 质量评分 Block

```prose
block score-chapter(chapter_text):
  """
  多维度评分，返回结构化结果
  """
  agent scorer:
    model: sonnet
    prompt: """
      评分章节内容，返回 JSON:
      {
        "cdi": 0.0-1.0,
        "cas": 0.0-1.0,
        "gor": 0.0-1.0,
        "writing": 0-10,
        "natural": 0-100,
        "overall": 0-10,
        "issues": [...],
        "suggestions": [...]
      }
    """
    context: chapter_text

  let score = session: scorer
  output score
```

### 6. 智能优化 Block

```prose
block optimize-chapter(chapter_text, operation):
  """
  根据评分结果自动优化
  """
  choice operation:
    option "polish":
      agent polisher:
        model: sonnet
        prompt: "润色文笔，保持情节不变"
        context: chapter_text

    option "expand":
      agent expander:
        model: opus
        prompt: "扩写细节，增加画面感"
        context: chapter_text

    option "deai":
      agent deai:
        model: sonnet
        prompt: "去除AI痕迹，自然化表达"
        context: chapter_text

    option "conflict":
      agent conflict-adder:
        model: opus
        prompt: "增强冲突，提升戏剧张力"
        context: chapter_text

  let optimized = session # 上述选择的 agent
  output optimized
```

### 7. 批量创作 Block

```prose
block batch-write(start_chapter, count):
  """
  批量创作多个章节 (类似 worker 窗口)
  """
  # 生成任务文件
  agent task-generator:
    model: sonnet
    prompt: """
      生成任务清单:
      起始章节: {start_chapter}
      章节数: {count}
      输出为 worker_launch_instructions.md 格式
    """

  let tasks = session: task-generator

  # 并行创作
  parallel for i in range(start_chapter, start_chapter + count):
    do write-chapter(i, relevant_chars, relevant_scenes)

  output "完成 {count} 章创作"
```

### 8. 卷间修复 Block

```prosese
block repair-bridges(volume1, volume2):
  """
  检测并修复卷间衔接问题
  """
  # 分析卷间衔接
  agent bridge-analyzer:
    model: opus
    prompt: """
      分析两卷之间的衔接:
      - 场景连续性
      - 人物一致性
      - 时间线连贯
      - 伏笔回收
      - 识别所有不连贯之处
    """
    context: { volume1, volume2 }

  let issues = session: bridge-analyzer

  # 修复问题
  if **发现不连贯**:
    let repair = session "修复卷间衔接"
      context: { issues, volume1, volume2 }

    bash "echo '{repair}' > reports/bridge_repair_report.md"
    output repair
  else:
    output "卷间衔接正常，无需修复"
```

### 9. 最终审核 Block

```prose
block final-review(all_chapters):
  """
  16阶段质量审核 + 去AI味 + 最终输出
  """
  # 并行审核
  parallel:
    quality_check = agent quality-reviewer:
      model: opus
      prompt: "16阶段质量审核"

    banned_check = agent banned-word-checker:
      model: sonnet
      prompt: "违禁词过滤"

    ai_check = agent ai-trace-checker:
      model: sonnet
      prompt: "AI味检测"

  let reviews = session "汇总审核意见"
    context: { quality_check, banned_check, ai_check }

  # 生成最终报告
  bash "echo '{reviews}' > reports/final_quality_report.md"

  # 合并最终文本
  let final_novel = bash "cat chapters/*.txt > final_novel.txt"

  output final_novel
```

---

## 🚀 完整创作流水线

```prose
# 使用上述 blocks 的完整流水线

block create-complete-novel(name, genre, total_chapters):
  """
  从零到完整小说的自动化流水线
  """
  # Phase 1: 初始化
  let project = do novel-project-init(name, genre, total_chapters)

  # Phase 2: 人物设计
  let protagonist = do create-character("主角", "protagonist", "英雄")
  let antagonist = do create-character("反派", "antagonist", "阴影")
  let supporting = do create-character("配角", "supporting", "导师")

  # Phase 3: 生成大纲
  let outline = do generate-outline("悬疑", "复杂")

  # Phase 4: 批量创作 (分批)
  let batch1 = do batch-write(1, 10)
  let batch2 = do batch-write(11, 20)
  let batch3 = do batch-write(21, 30)

  # Phase 5: 卷间修复
  let repair1 = do repair-bridges(batch1, batch2)
  let repair2 = do repair-bridges(batch2, batch3)

  # Phase 6: 最终审核
  let final = do final-review(all_chapters)

  # Phase 7: 导出
  bash "/planner export --format txt"
  bash "/planner export --format epub"

  output "小说创作完成！"
```

---

## 💡 高级用法

### 迭代优化模式

```prose
block iterative-writing(chapter_num):
  """
  创作并迭代优化直到达标
  """
  let chapter = do write-chapter(chapter_num, ...)
  let score = do score-chapter(chapter)

  loop until **score.overall >= 7.5** (max: 3):
    chapter = do optimize-chapter(chapter, "polish")
    score = do score-chapter(chapter)

  output chapter
```

### 多风格尝试

```prose
block multi-style-outline(base_idea):
  """
  生成多种风格的大纲供选择
  """
  parallel:
    style1 = do generate-outline(base_idea, "严肃")
    style2 = do generate-outline(base_idea, "幽默")
    style3 = do generate-outline(base_idea, "暗黑")

  # 让用户或 AI 评估选择
  let choice = session "评估并选择最佳大纲"
    context: { style1, style2, style3 }

  output choice
```

### 智能续写

```prose
block smart-continue(previous_chapter, outline):
  """
  智能分析上一章，自然续写
  """
  # 分析上一章结尾
  agent analyzer:
    model: sonnet
    prompt: """
      分析章节结尾:
      - 当前位置 (场景/人物/状态)
      - 悬念点
      - 伏笔
      - 下一章应该从哪里开始
    """
    context: previous_chapter

  let analysis = session: analyzer

  # 基于分析创作
  let next_chapter = do write-chapter(
    next_num,
    analysis.characters,
    analysis.scenes
  )

  output next_chapter
```

---

## 🎯 实际使用示例

```prose
# 创建一部悬疑小说
use "novel-blocks.prose" as novel

# 快速开始
let my_novel = do create-complete-novel(
  "连环杀人案",
  "刑侦悬疑",
  50
)

# 或分步控制
do novel-project-init("测试小说", "都市", 30)
let lin_mo = do create-character("林默", "protagonist", "侦探")
let outline = do generate-outline("爆笑", "中等")
do batch-write(1, 5)
```

---

## 🔧 与 Planner 系统集成

```bash
# 从 Planner 命令生成 OpenProse 程序
/planner export --format prose --output novel_workflow.prose

# 在 OpenProse 中执行
prose run novel_workflow.prose
```

---

## 📊 性能优化建议

1. **模型分层**:
   - 大纲: Opus (深度推理)
   - 创作: Sonnet (平衡质量/速度)
   - 评分: Sonnet (快速准确)
   - 简单任务: Haiku (如适用)

2. **并行策略**:
   - 人物档案: 并行创建
   - 章节创作: 分批并行
   - 评分审核: 并行处理

3. **缓存策略**:
   - 人物档案: persistent agent
   - 场景设定: 文件缓存
   - 中间结果: binding 存储

---

**模块版本**: v1.0
**最后更新**: 2026-02-06
**维护者**: 统一创作工作流系统
