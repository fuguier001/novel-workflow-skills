# 第三阶段：疯狂创作

**重要：全程无需再次向用户确认，必须逐章创作直到完成**

---

## 0. 启动检测与模式读取

1. 读取 `03-写作计划.json`
2. 读取 `writingMode` 字段，进入对应模式流程
3. 如果存在 `status: "in_progress"` 的章节 → 从该章节继续（中断续写）
4. 如果所有章节 `status: "pending"` → 从第 1 章开始
5. 如果存在 `status: "failed"` 的章节（Phase 4 回退）→ 从第一个 failed 章节开始

---

## 1. 逐章创作流程（通用，所有模式共用）

### 步骤 1: 写前分析（必须执行）

1. 读取 `03-写作计划.json` — 查看各章节状态，确定下一个待创作章节
2. **读取 `00-大纲.md`** — 找到当前章节的规划信息，提取：核心事件、承接上章、悬念钩子、出场人物、场景列表
3. **读取小提纲**（如果有）— 找到当前章节的节拍级小提纲，提取：节拍顺序、字数分配、关键细节。参考 [chapter-outline-guide.md](../guides/chapter-outline-guide.md)
4. 读取前文摘要 — 了解当前人物状态和待解决问题
5. 更新 `03-写作计划.json` — 将本章 `status` 设为 `"in_progress"`

### 步骤 2: 撰写

6. 创建章节文件 — 使用 [chapter-template.md](../guides/chapter-template.md) 模板
7. **基于小提纲或大纲创作**
   - **有小提纲**：严格按节拍顺序逐拍撰写。参考 [chapter-writing-guide.md](../guides/chapter-writing-guide.md)
   - **无小提纲**：基于大纲中本章的核心事件和场景列表撰写
8. 撰写正文 — **每章必须达到 3000-5000 字**
   - 前 20% 必须有即时冲突 → [chapter-guide.md](../guides/chapter-guide.md)
   - 应用中文文学技法（白描/留白/意象/草蛇灰线/蒙太奇）→ [chapter-guide.md](../guides/chapter-guide.md)
   - 对话规范 → [dialogue-writing.md](../guides/dialogue-writing.md)
   - 内容不足时使用扩充技巧 → [content-expansion.md](../guides/content-expansion.md)
9. 设置结尾钩子 — 按大纲中本章的悬念钩子设计 → [hook-techniques.md](../guides/hook-techniques.md)
10. **字数检查** — `python scripts/check_chapter_wordcount.py <章节文件路径>`

### 步骤 3: 润色与优化

11. **深度润色（去除AI味）** — 参考 [ai-trace-removal.md](../guides/ai-trace-removal.md)
    - AI词汇清除 + 三段式净化 + 否定式排比净化
    - 鲜活度提升（具体细节替代抽象概括）
    - 四字成语堆砌检查、"的"字密度控制
12. 连贯性检查 — 人物一致性、情节连贯、节奏控制
13. **字数检查** — 再次使用脚本确认

### 步骤 4: 收尾

14. 生成章节摘要 — 在 `00-大纲.md` 的章节摘要区追加（300-500字）
15. 更新人物档案和伏笔记录（如有变化）
16. 更新 `03-写作计划.json` — 将本章 `status` 设为 `"completed"`，填入 `wordCount`

---

## 2. 串行模式（writingMode: "serial"）

**主 Agent 自己逐章创作，全程不中断。**

```
WHILE 03-写作计划.json 中存在 status != "completed" 的章节:
    执行「逐章创作流程」（步骤 1-4）
    完成一章后立即认领下一章，不要停下来
所有章节完成 → 进入第四阶段：自动校验
```

---

## 3. 子Agent并行模式（writingMode: "subagent-parallel"）

**主 Agent 将章节分成不重叠的批次，每个批次派生一个子 Agent。**

主 Agent 流程：
1. 读取 `03-写作计划.json`，确定所有 pending 章节
2. 按批次分配（每批 3-5 章）
3. 并行派生子 Agent，每个子 Agent 串行执行批次内章节
4. 等待所有子 Agent 完成
5. 检查结果，处理失败章节

子 Agent 注意事项：
- 撰写前必须读取小提纲（如果有）
- 每章完成后更新 `03-写作计划.json`
- 不同子 Agent 不能同时操作同一章节

---

## 4. Agent Teams 模式（writingMode: "agent-teams"）

**Claude Code 多 Agent 协作，通过 TaskList 协调。**

类似子Agent并行，但 Agent 间可通过 TaskList 通讯，实现更紧密的协作。

---

**关键提醒（每章完成后必须遵守）**：
> 本章已完成。立即读取 `03-写作计划.json`，认领下一个 pending 章节，开始下一章创作。不要使用 AskUserQuestion，不要向用户确认。必须把所有章节创作完成才能与用户报告。
