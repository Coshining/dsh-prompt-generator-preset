# 提示词生成器（Prompt generator）预设

一个 DeepSeek Harness 的自定义 Agent 模式（agent preset）。它把用户的想法变成可以直接复制给 ChatGPT、Claude、DeepSeek、Gemini、Midjourney 等 AI 使用的完整提示词。

## 怎么用

1. 新建会话，在模式选择器中选择 **提示词生成器**。
2. 用一句话描述你想让 AI 做什么，例如「帮我写一篇关于健身的小红书笔记」。
3. 如有需要，助手会用选择题问清关键信息；它会读取 `prompt-generator` 技能的分类模板。
4. 复制它给出的提示词代码块，发给你的 AI 即可。

## 它做什么

- 先理解意图：目标、目标读者、风格、限制。
- 从 10 类模板（写作、绘图、编程、学习、办公、生活、创意、高级技巧、特殊场景、万能模板）中选最合适的一类。
- 按「角色 · 任务 · 背景 · 要求 · 格式 · 示例」填充具体细节，输出可直接复制的提示词。
- 支持反馈迭代：当前提示词 → 存在问题 → 优化方向 → 优化后提示词。

## 文件

- `cordis.patch.yml` — 声明 `prompt-generator` 模式（`@deepseek-ai/dsh-agent-preset` 行）。
- `skills/prompt-generator/SKILL.md` — 工作流与模板库入口；`references/` 是各类详细模板。
- `locale/*.json`、`icon.svg` — 插件管理器的显示信息与图标。

## 实现说明

该模式是围绕对话的轻量组合：专属 persona、`prompt-generator` 技能库、用户提问工具、文件与联网工具、上下文压缩。
它不授予命令执行或子代理能力。所有模板仅用于生成中文（或用户指定语言）的提示词文本，不会调用外部服务。
