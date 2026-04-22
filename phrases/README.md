# 快捷词条库系统

> **Quick Phrase Library System**
> **版本**: v1.0
> **功能**: 快速插入常用描写片段

---

## 📖 系统概述

类似 GitHub 项目的 Shift+L 功能，提供快捷词条库，快速插入常用描写、对话、场景等片段。

---

## 🎁 词条库目录

```
phrases/
├── README.md              # 本文件
├── fighting.md            # 打斗描写
├── romantic.md            # 情感描写
├── suspense.md            # 悬疑氛围
├── dialogue.md            # 对话技巧
├── environment.md         # 环境描写
├── psychology.md          # 心理活动
├── action.md              # 动作描写
└── transition.md          # 过渡衔接
```

---

## 🚀 使用方法

### 基本命令

```bash
# 查看可用词条
/phrase list

# 查看特定分类词条
/phrase list [category]

# 插入词条
/phrase insert [category] [keyword]

# 搜索词条
/phrase search [keyword]

# 添加新词条
/phrase add [category] [keyword] [content]
```

### 使用示例

```bash
# 插入打斗描写
/phrase insert fighting "激烈对攻"

# 插入浪漫场景
/phrase insert romantic "初遇"

# 搜索包含"紧张"的词条
/phrase search 紧张

# 添加自定义词条
/phrase add custom "审讯开场" "林默推开门，审讯室的冷气扑面而来..."
```

---

## 💡 在 OpenProse 中使用

```prose
# 定义词条库常量
const PHRASES = {
  "fighting": read("phrases/fighting.md"),
  "romantic": read("phrases/romantic.md"),
  "suspense": read("phrases/suspense.md")
}

# 在创作时引用
agent writer:
  model: sonnet
  prompt: """
    创作章节时，可以参考以下常用描写:
    ${PHRASES.fighting}
    ${PHRASES.romantic}
  """

session "创作打斗场景"
  prompt: "参考 {PHRASES.fighting} 创作精彩打斗"
```

---

## 📝 词条格式规范

每个词条文件格式:

```markdown
# [分类名称] 词条库

## 词条1: [关键词]

**适用场景**: [何时使用]

**内容**:
```
[具体的描写内容]
```

**示例用法**:
- [示例1]
- [示例2]

---

## 词条2: [关键词]
...
```

---

## 🎯 内置词条分类

### 1. fighting.md - 打斗描写

包含:
- 冷兵器对决
- 热兵器战斗
- 格斗技击
- 群战混战
- 特殊能力战斗
- 受伤反应

### 2. romantic.md - 情感描写

包含:
- 初遇心动
- 暧昧升温
- 告白场景
- 亲密互动
- 离别不舍
- 重逢激动

### 3. suspense.md - 悬疑氛围

包含:
- 诡谲环境
- 未知恐惧
- 紧张追逃
- 惊悚发现
- 反转揭示
- 悬疑收尾

### 4. dialogue.md - 对话技巧

包含:
- 审讯对白
- 争吵对质
- 幽默调侃
- 暗示双关
- 情感表达
- 信息传递

### 5. environment.md - 环境描写

包含:
- 室内场景
- 室外场景
- 特殊地点
- 气候天气
- 光影效果
- 声音气味

### 6. psychology.md - 心理活动

包含:
- 内心挣扎
- 恐惧焦虑
- 愤怒仇恨
- 喜悦幸福
- 失望绝望
- 顿悟觉醒

### 7. action.md - 动作描写

包含:
- 细微动作
- 大幅动作
- 连续动作
- 反应力
- 习惯动作
- 情绪动作

### 8. transition.md - 过渡衔接

包含:
- 时间过渡
- 场景切换
- 视角转换
- 情节转折
- 伏笔呼应
- 节奏调节

---

## 🔧 高级功能

### 词条组合

```bash
# 组合多个词条
/phrase insert fighting "开场" + action "反应" + psychology "紧张"

# 自动组装成连贯段落
```

### 词条变体

```bash
# 同一词条的不同变体
/phrase insert romantic "告白" --variant 1  # 热烈型
/phrase insert romantic "告白" --variant 2  # 含蓄型
/phrase insert romantic "告白" --variant 3  # 幽默型
```

### 词条定制

```bash
# 基于词条模板定制
/phrase insert fighting "对攻" --customize "使用古剑"

# 在原词条基础上替换武器、场景等元素
```

---

## 📊 词条统计

```bash
# 查看词条使用统计
/phrase stats

输出:
  === 词条使用统计 ===

  最常用分类:
  1. dialogue (45次)
  2. action (38次)
  3. psychology (32次)

  最常用词条:
  1. "审讯开场" (12次)
  2. "激烈对攻" (10次)
  3. "暧昧对视" (9次)

  使用建议:
  - 建议增加"环境描写"类词条
  - "transition" 使用较少，可考虑优化
```

---

## 🎯 快捷键映射

如需实现类似 Shift+L 的快捷键，可在编辑器中配置:

```json
{
  "key": "shift+l",
  "command": "phrase.insert",
  "args": {
    "prompt": "输入词条关键词"
  }
}
```

---

## 💾 词条库管理

```bash
# 导出词条库
/phrase export --output my_phrases.json

# 导入词条库
/phrase import --input shared_phrases.json

# 同步云端词条库
/phrase sync --cloud

# 备份词条库
/phrase backup
```

---

## 🌟 最佳实践

1. **按需扩展**: 根据自己的写作风格添加常用词条
2. **定期整理**: 删除不常用的词条，优化词条质量
3. **分类清晰**: 合理分类，方便快速查找
4. **标注场景**: 明确词条的适用场景
5. **提供示例**: 每个词条附带使用示例

---

**系统版本**: v1.0
**最后更新**: 2026-02-06
**维护者**: 统一创作工作流系统
