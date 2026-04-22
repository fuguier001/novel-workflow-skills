# 共享机制

本文件定义跨阶段共享的机制和规则。

---

## 三大黄金法则

1. **展示而非讲述** - 用动作和对话表现，不要直接陈述
2. **冲突驱动剧情** - 每章必须有冲突或转折
3. **悬念承上启下** - 每章结尾必须留下钩子

---

## 资源路由系统

根据题材自动加载对应资源库。完整路由表见 [MODULES/01-resource-router.md](../../MODULES/01-resource-router.md)

### 女频题材

| 题材关键词 | 资源库 |
|-----------|--------|
| 甜宠/言情/玛丽苏 | `01-创作相关/爱情甜宠剧情库/` |
| 古言/女扮男装 | `ancient-romance-writing/` |
| 宫斗/宅斗/嫡庶 | `01-创作相关/古代历史剧情库/` |
| 重生/复仇 | `rebirth-novel-writing/` + `狗血小说专项/` |
| 女性成长/独立 | `rational-heroine-writing/` |
| 民国/知青/80年代 | `01-创作相关/年代剧情库/` |
| 脑洞/系统/快穿 | `01-创作相关/特殊流派/` |

### 男频题材

| 题材关键词 | 资源库 |
|-----------|--------|
| 玄幻/仙侠/修仙 | `02-古代中国知识/仙侠小说专家/` |
| 都市/职场/创业 | `01-创作相关/职场商战剧情库/` |
| 系统/无限流 | `01-创作相关/特殊流派/系统文设定.md` |

### 通用题材

| 题材关键词 | 资源库 |
|-----------|--------|
| 悬疑/推理/恐怖 | `01-创作相关/悬疑推理剧情库/` + `惊悚恐怖剧情库/` |
| 职场/商战 | `01-创作相关/职场商战剧情库/` |
| 校园/青春 | `01-创作相关/青春校园剧情库/` |
| 狗血/爽文/打脸 | `01-创作相关/狗血小说专项/` |

---

## 用户偏好系统

### 存储文件

`user-preferences.json`（项目根目录，首次使用后自动创建）

### 数据结构

```json
{
  "version": 2,
  "updatedAt": "2026-04-21",
  "preferences": {
    "favoriteGenres": [],
    "preferredProtagonist": "",
    "preferredPerspective": "",
    "preferredTone": "",
    "typicalChapterCount": null,
    "styleReferences": [],
    "dislikes": [],
    "creationHistory": [],
    "favoriteResources": [],
    "scoringThresholds": {
      "cdi_min": 0.65,
      "cas_min": 0.70,
      "gor_min": 0.75
    }
  }
}
```

### 偏好更新规则

| 时机 | 行为 |
|------|------|
| 每完成一层问答 | 静默将本层回答同步到偏好文件 |
| 用户说"记住我的偏好" | 保存当前所有配置到偏好 |
| 用户说"忘记XX偏好" | 清除指定维度的偏好 |
| 用户说"重置偏好" | 清空所有偏好数据 |
| 一部长篇创作完成 | 将作品信息追加到 `creationHistory` |

### 偏好如何影响交互

1. **启动欢迎语**：有偏好时显示"欢迎回来！"
2. **选项排序**：Q1 中将 `favoriteGenres` 匹配项排前面
3. **常用标记**：用星标标记"你的常用"
4. **需求报告**：结合偏好给个性化建议
5. **风格参考追问**：优先推荐 `styleReferences` 中的作者

### 错误恢复

- **回退修改**：用户随时可说"回到QX"、"修改XX"
- **中途暂存**：通过 `03-写作计划.json` 实现自动暂存
- **偏好文件损坏**：JSON 解析失败时忽略偏好，使用默认值

---

## 写作计划系统

### 存储文件

`03-写作计划.json`（项目文件夹内，Phase 2 创建）

### 作用

- **进度跟踪**：记录每章创作状态（pending/in_progress/completed/failed）
- **写作模式**：记录用户选择的写作模式
- **中断续写**：Phase 0 读取 JSON 检测未完成项目
- **校验依据**：Phase 4 基于 JSON 校验章节完成度和评分
- **并行协调**：多 Agent 并行写作时通过 JSON 状态避免冲突

### JSON 新增字段说明

| 字段 | 说明 |
|------|------|
| `novelDNA` | 小说DNA（基调/语言风格/视角/节奏/情感），Phase 2 确定后全程不变 |
| `styleReference` | 参考作者 |
| `resourceRoutes` | 已加载的资源库列表 |
| `volumes` | 分卷规划（volumeNumber/startChapter/endChapter） |
| `scoringThresholds` | 质量评分阈值（CDI/CAS/GOR） |

### 与大纲的关系

- `00-大纲.md`：章节规划 + 章节摘要（连贯性参考）
- `03-写作计划.json`：章节状态、字数、评分、写作模式（机器可读的进度跟踪）
- 两者严格对应：JSON 中的 `chapterNumber` 和 `title` 必须与大纲一致

### JSON 损坏处理

- JSON 解析失败时：提示用户，尝试从大纲的章节摘要区推断完成进度
- 章节状态丢失时：通过文件存在性和字数脚本重建状态

---

## 字数检查脚本

使用 `scripts/check_chapter_wordcount.py` 检查章节字数：

```bash
# 检查单个章节
python scripts/check_chapter_wordcount.py ./novel-projects/项目文件夹/第01章.md

# 检查所有章节
python scripts/check_chapter_wordcount.py --all ./novel-projects/项目文件夹/

# 自定义最小字数
python scripts/check_chapter_wordcount.py ./novel-projects/项目文件夹/第01章.md 3500
```

低于 3000 字的章节必须使用 [content-expansion.md](../guides/content-expansion.md) 的扩充技巧进行扩充。

---

## 量化评分工具

Phase 4 使用 CDI/CAS/GOR 评分系统。详见 [MODULES/05-auto-scoring.md](../../MODULES/05-auto-scoring.md)

## 快捷优化工具

Phase 3/4 可使用 8 种快捷优化操作。详见 [MODULES/04-quick-optimize.md](../../MODULES/04-quick-optimize.md)
