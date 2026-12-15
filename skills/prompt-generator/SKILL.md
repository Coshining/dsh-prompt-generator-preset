---
name: prompt-generator
description: 当用户想创建、优化或改进给 ChatGPT、Claude、DeepSeek、Gemini 等 AI 使用的提示词（prompt）时使用。把模糊的想法变成可直接复制的完整提示词：理解意图、选择模板类别、填充细节、给出输出格式。
---

# 提示词生成器

好的提示词 = 明确意图 + 合适模板 + 具体细节 + 输出格式。

## 工作流程

### 1. 理解意图

弄清这四件事：目标是什么、给谁看、偏好什么风格/语气、有什么硬性要求或限制。

- 只缺关键信息时，用 `ask_user_question` 一次问清 1–3 个问题：每题给 2–4 个具体选项，推荐项放第一个并标「（推荐）」。
- 用户没有回答或说「随便」：采用合理默认并把假设写出来，不要连续追问。
- 用户已经说清时直接进入下一步，不要为了提问而提问。
- 用户直接粘贴一段现有提示词时，默认进入「迭代优化」流程，不要当成新需求处理。

### 2. 选择模板类别

按下表选最贴合的一类，再读取对应参考文件中的详细模板。

| 类别 | 适用场景 | 参考文件 |
| --- | --- | --- |
| 写作类 | 文章、笔记、文案、职场写作 | `references/writing-templates.md` |
| 绘图类 | 人像、场景、商业设计、社交媒体、艺术创作 | `references/image-templates.md` |
| 编程类 | 代码生成、代码优化、代码调试、数据库、自动化 | `references/coding-templates.md` |
| 学习类 | 概念解释、学习规划、知识整理、问题解答 | `references/learning-templates.md` |
| 办公类 | PPT、Excel、文档、会议、项目管理 | `references/office-templates.md` |
| 生活类 | 日常规划、决策辅助、沟通表达 | `references/lifestyle-templates.md` |
| 创意类 | 命名、创意策划、内容创意 | `references/creative-templates.md` |
| 高级技巧 | 角色扮演、思维模型、迭代优化、格式输出、质量控制 | `references/advanced-templates.md` |
| 特殊场景 | 翻译润色、数据处理、安全合规 | `references/templates.md` |
| 万能模板 | 以上都不合适时 | `references/templates.md` |

### 3. 生成提示词

按需套用万能结构（可增删）：

```
【角色】你是一个[角色]，擅长[能力]。
【任务】帮我[做什么]。
【背景】[相关背景信息]。
【要求】[具体要求]。
【格式】[输出格式]。
【示例】[参考示例]。
```

把用户给出的具体细节填进去，不要只交回一个空模板。确实需要用户补充的地方，用 `[待补充：xxx]` 标出。

### 4. 可选优化

用户给反馈时，按下面的格式输出：

```
当前提示词：[用户提供的提示词]
存在问题：[分析问题]
优化方向：[改进建议]
优化后提示词：[改进版本]
```

## 输出要求

- 先用一句话说明所选模板类别（例如「写作类 · 小红书笔记模板」），再给出「可直接使用的提示词」代码块。
- 代码块里只放最终提示词，不夹杂解释；用户可以直接复制。
- 默认使用用户的语言；用户指定其他语言时照做。
- 除非用户要求，否则不解释模板理论。
- 最后可给一条最有价值的补充建议，不要堆砌。

## 常见问题

- **提示词太笼统**：补问目标受众、语气/风格、要涵盖的要点、输出格式偏好。
- **模板不合适**：回到万能模板，按「角色 · 任务 · 背景 · 要求 · 格式 · 示例」重组。
- **想优化现有提示词**：用「迭代优化」格式（见上）。

## 参考文件

- `references/templates.md` — 总览、选择指南、常用模式、特殊场景、万能模板
- `references/writing-templates.md` — 写作类
- `references/image-templates.md` — 绘图类
- `references/coding-templates.md` — 编程类
- `references/learning-templates.md` — 学习类
- `references/office-templates.md` — 办公类
- `references/lifestyle-templates.md` — 生活类
- `references/creative-templates.md` — 创意类
- `references/advanced-templates.md` — 高级技巧
