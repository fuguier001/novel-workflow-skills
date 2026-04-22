---
name: novel-workflow
description: |
  统一小说创作系统，融合交互式问答驱动与模板化快速启动。支持多题材（20+资源路由）、多卷制（300章+）、三种写作模式（串行/子Agent并行/Agent Teams）、节拍级小提纲控制、CDI/CAS/GOR量化评分、自动校验修复。
  当用户要求：写小说、创作故事、分章节写作、长篇小说、自动创作小说时使用。
metadata:
  trigger: 创作中文小说、分章节故事、长篇小说创作、自动化小说创作
  source: 融合 chinese-novelist + novel-workflow-skills
---

# 统一小说创作系统

## 两种启动路径

### 路径一：交互式问答（推荐首次使用）

用户说"帮我写一部小说"等触发词时，进入 Phase 0-1 的递进式问答，逐步收集创作需求。

### 路径二：模板快速启动

用户填写 [通用自动化创作系统.md](通用自动化创作系统.md) 的模板后直接启动，跳过 Phase 0-1，直接进入 Phase 2 规划。

---

## 核心流程

进入每个阶段时，先阅读对应的流程文档以获取详细执行指令。

### Phase 0: 初始化与偏好加载

读取用户偏好，检测未完成项目（中断续写），展示个性化欢迎。
→ [phase0-initialization.md](references/flows/phase0-initialization.md)

### Phase 1: 三层递进式问答

通过递进式问答收集创作需求，确定小说定位。Q1完成后自动触发题材资源路由。
→ [phase1-layer1-core.md](references/flows/phase1-layer1-core.md) + [phase1-layer2-customize.md](references/flows/phase1-layer2-customize.md)

### Phase 2: 规划 + 确认

生成小说DNA + 大纲 + 人物档案（含 Want vs Need 矩阵）+ 节拍级小提纲 + 写作计划JSON，用户确认后选择写作模式。
→ [phase2-planning.md](references/flows/phase2-planning.md)

### Phase 3: 疯狂创作（无需用户确认）

根据选择的写作模式逐章执行创作。按节拍级小提纲撰写，自动润色去AI味。
→ [phase3-writing.md](references/flows/phase3-writing.md)

### Phase 4: 自动校验与修复

第一轮：文件存在性 + 字数检查。第二轮：CDI/CAS/GOR 量化评分。不达标自动修复（最多3轮）。
→ [phase4-validation.md](references/flows/phase4-validation.md)

---

## 三大黄金法则

1. **展示而非讲述** - 用动作和对话表现，不要直接陈述
2. **冲突驱动剧情** - 每章必须有冲突或转折
3. **悬念承上启下** - 每章结尾必须留下钩子

---

## 特性

| 特性 | 说明 |
|------|------|
| 题材资源路由 | 20+题材自动加载对应资源库 |
| 小说DNA | 基调/语言风格/视角/节奏/情感基调，全书不变 |
| 大神风格分析 | 辰东/猫腻/顾漫等风格拆解与融合 |
| 节拍级小提纲 | 具体到动作/对话/字数的精确控制 |
| 多卷制 | 支持多卷多章节（10卷x30章=300章） |
| 三种写作模式 | 串行/子Agent并行/Agent Teams |
| 中断续写 | 自动检测未完成项目，从断点继续 |
| 偏好记忆 | 跨会话学习用户创作习惯 |
| 量化评分 | CDI/CAS/GOR + 自然度自动评分 |
| 快捷优化 | polish/deai/conflict/expand等8种操作 |
| 自动修复 | 字数不足/评分不达标自动重写（最多3轮） |

---

## 文件结构

```
novel-workflow-skills/
├── SKILL.md                          # 本文件（统一入口）
├── 通用自动化创作系统.md               # 模板式快速启动入口
├── references/flows/                 # 核心流程文档
├── references/guides/                # 写作指南（按需加载）
├── MODULES/                          # 高级功能模块
├── phrases/                          # 词条库
├── scripts/                          # 工具脚本
└── examples/                         # 使用示例
```

→ 完整共享机制见 [shared-infrastructure.md](references/flows/shared-infrastructure.md)
