# 思维导图导出功能

> **Mindmap Export Module**
> **版本**: v1.0
> **功能**: 生成多种格式的思维导图

---

## 📖 功能概述

将小说大纲、人物关系、场景结构等导出为可视化思维导图，类似 GitHub 项目的思维导图功能。

---

## 🎯 导出命令

### 基本语法

```bash
/export mindmap [类型] [选项]
```

---

## 📊 支持的思维导图类型

### 1. 大纲思维导图

```bash
/export mindmap outline --source global_outline.md

输出格式:
  --format mermaid     # Mermaid图表代码
  --format json        # JSON数据格式
  --format markdown    # Markdown嵌套列表
  --format dot         # Graphviz DOT格式
```

**Mermaid 示例**:
```mermaid
mindmap
  root((小说标题))
    第一卷
      第1章: 开端
      第2章: 发展
      第3章: 转折
    第二卷
      第4章: 承接
      ...
```

### 2. 人物关系图

```bash
/export mindmap characters --source characters/

输出人物关系网络:
  主角 → 配角
  主角 ↔ 反派
  配角 -[导师]-> 主角
```

**Mermaid 示例**:
```mermaid
graph LR
  林默 --> 苏晴
  林默 --> 王明
  林默 -.冲突.-> 张三
  苏晴 --> 李四
```

### 3. 场景结构图

```bash
/export mindmap scenes --source scenes/

输出场景层次结构:
  警局
    审讯室
    走廊
    办公室
  案发现场
    ...
```

### 4. 剧情流程图

```bash
/export mindmap plot --source global_outline.md

输出时间线/因果关系:
  开端 → 诱发事件 → 冲突升级 → 高潮 → 结局
```

---

## 🎨 输出格式详解

### Mermaid 格式

**优势**: Markdown原生支持，可渲染
```bash
/export mindmap outline --format mermaid > mindmap.md
```

**在 Markdown 中使用**:
```markdown
```mermaid
mindmap
  root((连环杀人案))
    角色
      林默
      苏晴
    剧情
      第一卷
        案发
        调查
      第二卷
        线索
        真相
```
```

### JSON 格式

**优势**: 程序化处理，前端可视化
```bash
/export mindmap outline --format json > outline.json
```

**输出结构**:
```json
{
  "name": "小说标题",
  "children": [
    {
      "name": "第一卷",
      "children": [
        {"name": "第1章", "children": [...]}
      ]
    }
  ]
}
```

### Markdown 列表

**优势**: 纯文本，兼容性好
```bash
/export mindmap outline --format markdown > outline_tree.md
```

**输出示例**:
```markdown
# 小说标题
- 第一卷
  - 第1章
    - 场景1
    - 场景2
  - 第2章
- 第二卷
  ...
```

### Graphviz DOT

**优势**: 强大的图形渲染
```bash
/export mindmap characters --format dot > characters.dot
```

**渲染为图片**:
```bash
dot -Tpng characters.dot -o characters.png
```

---

## 🔧 高级功能

### 交互式思维导图

```bash
# 生成交互式HTML
/export mindmap outline --format html --interactive

功能:
  - 可折叠/展开节点
  - 高亮路径
  - 搜索节点
  - 导出子图
```

### 带元数据的思维导图

```bash
# 包含章节信息、字数、评分等
/export mindmap outline --format json --metadata

输出:
{
  "name": "第1章",
  "metadata": {
    "words": 2845,
    "cdi": 0.72,
    "cas": 0.68,
    "status": "completed"
  }
}
```

### 时间轴视图

```bash
/export mindmap plot --type timeline

输出时间线形式的思维导图:
  Day 1: 案发 → Day 2: 调查 → Day 3: 线索 → ...
```

---

## 🎯 使用场景

### 1. 规划阶段

```bash
# 生成初始大纲的思维导图
/export mindmap outline --source global_outline.md --format mermaid

# 可视化检查结构合理性
# 调整分支平衡度
# 识别遗漏的情节点
```

### 2. 创作阶段

```bash
# 查看当前章节在整体中的位置
/export mindmap outline --focus chapter_10

# 查看人物关系网络
/export mindmap characters --focus 林默
```

### 3. 审核阶段

```bash
# 检查剧情连贯性
/export mindmap plot --check-continuity

# 识别伏笔未回收
/export mindmap outline --find-unresolved
```

---

## 📋 思维导图模板

### 标准大纲模板

```bash
/export mindmap template --type standard

生成:
  - 三幕式结构
  - 英雄之旅
  - 救猫(catSAVE)结构
  - 丹·哈蒙故事圈
```

### 类型小说模板

```bash
/export mindmap template --type [类型]

类型:
  - xianxia: 修仙小说模板
  - urban: 都市小说模板
  - mystery: 悬疑小说模板
  - romance: 言情小说模板
  - scifi: 科幻小说模板
```

---

## 🔄 与 OpenProse 集成

```prose
# 生成思维导图的 block
block generate-mindmap(source):
  agent mindmap-generator:
    model: opus
    prompt: """
      将 {source} 转换为 Mermaid 思维导图格式。
      保持层次结构，确保逻辑清晰。
    """

  output mindmap = session: mindmap-generator
    context: source

# 使用
let outline_mindmap = do generate-mindmap("global_outline.md")
```

---

## 💡 可视化工具推荐

### 在线工具
- Mermaid Live Editor: https://mermaid.live
- Graphviz Online: https://dreampuf.github.io/GraphvizOnline/
- Draw.io: https://app.diagrams.net/

### 本地工具
```bash
# 安装 Graphviz
brew install graphviz  # macOS
apt install graphviz  # Linux

# 渲染思维导图
dot -Tpng mindmap.dot -o mindmap.png

# 使用 Mermaid CLI
npm install -g @mermaid-js/mermaid-cli
mmdc -i mindmap.mmd -o mindmap.png
```

### VS Code 插件
- Markdown Preview Mermaid Support
- Graphviz Preview

---

## 📊 思维导图分析功能

### 结构分析

```bash
/export mindmap outline --analyze

输出:
  === 思维导图结构分析 ===

  【节点统计】
  - 总节点数: 156
  - 最大深度: 5层
  - 平均分支数: 3.2

  【结构问题】
  ⚠️ 第一卷节点过多 (45个)
  ⚠️ 第3卷深度不足 (仅2层)
  ✅ 整体结构平衡

  【优化建议】
  - 将第一卷拆分为2个子卷
  - 增加第3卷的细节分支
```

### 路径分析

```bash
/export mindmap plot --path "开端到结局"

输出从开端到结局的所有可能路径
用于检查情节连贯性
```

---

## 🎯 快捷命令

```bash
# 快速生成并预览
/export mindmap outline --preview

# 自动在浏览器中打开
/export mindmap outline --open

# 导出为图片
/export mindmap outline --image --resolution 2x
```

---

**模块版本**: v1.0
**最后更新**: 2026-02-06
**维护者**: 统一创作工作流系统
