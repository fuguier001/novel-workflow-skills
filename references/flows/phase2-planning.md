# 第二阶段：规划 + 确认

执行以下步骤：

## 1. 创建项目文件夹

`./novel-projects/{YYYYMMDD-HHmmss}-{小说名称}/`（相对当前工作目录）

## 2. 生成小说DNA

确定全书的"灵魂"，Phase 2 确定后全程不变。参考 [MODULES/02-novel-dna.md](../../MODULES/02-novel-dna.md)

```yaml
小说DNA:
  基调: [严肃/轻松/暗黑/幽默/悲壮...]
  语言风格: [古典风/现代风/网文风...]
  叙述视角: [第三人称限制/第三人称全知/第一人称...]
  节奏控制: [紧凑型/张弛交替/慢热型...]
  情感基调: [热血/温情/压抑/爽快...]
```

如果用户指定了参考作者，生成大神风格分析（风格拆解 + 融合策略）。

## 3. 触发资源路由

根据题材自动加载对应资源库。参考 [MODULES/01-resource-router.md](../../MODULES/01-resource-router.md)

| 题材 | 资源库 |
|------|--------|
| 玄幻/仙侠/修仙 | `02-古代中国知识/仙侠小说专家/` |
| 甜宠/言情 | `01-创作相关/爱情甜宠剧情库/` |
| 重生/复仇 | `rebirth-novel-writing/` + `狗血小说专项/` |
| 悬疑/推理 | `01-创作相关/悬疑推理剧情库/` |
| 都市/职场 | `01-创作相关/职场商战剧情库/` |
| 系统/无限流 | `01-创作相关/特殊流派/系统文设定.md` |

完整路由表见 [MODULES/01-resource-router.md](../../MODULES/01-resource-router.md)

## 4. 生成大纲

创建 `00-大纲.md`，使用 [outline-template.md](../guides/outline-template.md) 模板，参考 [plot-structures.md](../guides/plot-structures.md)。

大纲头部包含小说DNA区块和分卷规划。章节规划使用7列章节表：

| 章节 | 标题 | 核心事件 | 承接上章 | 悬念钩子 | 出场人物 | 场景列表 |

支持多卷制（如10卷x30章=300章）。

## 5. 生成人物档案

创建 `01-人物档案.md`，使用 [character-template.md](../guides/character-template.md) 模板。

每个角色包含 Want vs Need 矩阵：
```yaml
Want: "当前欲望（角色自以为想要的东西）"
Need: "深层需求（角色真正需要的东西）"
冲突点: "Want 和 Need 的矛盾"
成长方向: "从 Want 走向 Need 的变化轨迹"
```

## 6. 为首批章节生成小提纲

为前 3-5 章生成节拍级小提纲。参考 [chapter-outline-guide.md](../guides/chapter-outline-guide.md)

第一章必须满足专项约束：
- 设定暴露量 <= 3 个核心概念
- 出场人物 <= 4 人（主角 + 核心对手 + 最多 2 个配角）
- 主角目标必须在第一章结尾显性揭示

## 7. 生成写作计划

创建 `03-写作计划.json`，结构如下：
```json
{
  "version": 2,
  "novelName": "[小说名称]",
  "projectPath": "./novel-projects/{timestamp}-[小说名称]",
  "totalChapters": [章节数],
  "minWordsPerChapter": 3000,
  "novelDNA": { "tone": "", "languageStyle": "", "perspective": "", "pacing": "", "emotionalTone": "" },
  "styleReference": "",
  "resourceRoutes": [],
  "volumes": [{ "volumeNumber": 1, "startChapter": 1, "endChapter": 30 }],
  "scoringThresholds": { "cdi_min": 0.65, "cas_min": 0.70, "gor_min": 0.75 },
  "createdAt": "[ISO时间]",
  "updatedAt": "[ISO时间]",
  "status": "planning",
  "writingMode": "[serial|subagent-parallel|agent-teams]",
  "chapters": [
    {
      "chapterNumber": 1,
      "title": "[章节标题]",
      "filePath": "第01章.md",
      "status": "pending",
      "wordCount": null,
      "wordCountPass": null,
      "retryCount": 0
    }
  ]
}
```

## 8. 展示规划摘要并请求确认

向用户展示规划摘要（小说名称、总章数、目标字数、小说DNA、主要人物）并请求确认。

## 9. 写作模式选择

用户确认规划后，选择写作模式：

- **逐章串行**（serial）：主 Agent 自己逐章写，全程无中断，适合短中篇
- **子Agent并行**（subagent-parallel）：分批派生子 Agent 并行写作，适合中长篇
- **Agent Teams**（agent-teams）：Claude Code 多 Agent 协作模式，Agent 间可通讯

用户选择后：
- 更新 `03-写作计划.json` 的 `writingMode` 字段
- 更新 `status` 为 `"in_progress"`
- 进入第三阶段 → [phase3-writing.md](phase3-writing.md)
