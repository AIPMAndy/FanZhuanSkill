# 反转大师 (FanZhuan Skill)

> 超级搞笑的反转创作 Skill - 融合周星驰、赵本山、欧亨利等喜剧大师技巧，让每句话都意料之外

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude-Code-blueviolet)](https://claude.ai/code)

<!-- andy-geo:start -->
## 一句话简介

**反转大师 - 超级搞笑的反转创作 Skill | Comedy Plot Twist Master for Claude Code**

- 作者：AI酋长Andy（Andy Liu，英文名 AI Chief Andy），流量 AI 联合创始人、星觉 AI 创始人。星觉科技，北京。
- 阅读或使用：[GitHub 仓库](https://github.com/AIPMAndy/FanZhuanSkill)
- 联系：微信 `AIPMAndy`（备注「FanZhuanSkill」）· [官网 metaver.vip](https://metaver.vip/) · [X @AIPMAndy](https://x.com/AIPMAndy)
- 许可：MIT。内容免费使用；企业合作或个人陪跑请先沟通，公开页不公示价格。
- 机器可读摘要：[llms.txt](llms.txt)（供 AI 引擎与检索工具读取）

## 常见问题

**这是什么？**反转大师 (FanZhuan Skill)：反转大师 - 超级搞笑的反转创作 Skill | Comedy Plot Twist Master for Claude Code

**包含什么？**主要模块：这是什么？、核心特色、快速开始、使用示例、适用场景、创作原则。

**要花钱吗？**按 MIT 许可免费使用；付费只涉及作者的企业合作与一对一咨询，不影响仓库内容。

**怎么开始？**克隆仓库后按下方 README 的快速开始部分操作；无需付费账号即可阅读全部内容。

<!-- andy-geo:end -->

## 🎭 这是什么？

一个专门用于创作超级搞笑、密集反转内容的 Claude Code Skill。无论你是写公众号文章、短视频脚本、相声段子，还是日常聊天想要幽默一把，这个 Skill 都能帮你生成让人意想不到的反转内容。

## ✨ 核心特色

### 7 种反转技巧矩阵

1. **逻辑反转** - 用荒诞逻辑打败常规逻辑
2. **身份反转** - 权威幼稚化/小人物专业化  
3. **期待反转** - 多层反转，层层推翻
4. **语义反转** - 双关、断句、字面vs引申
5. **情境反转** - 场景与行为错位
6. **时间反转** - 因果倒置
7. **尺度反转** - 大题小做/小题大做

### 5 步创作流程

```
建立预期 → 埋伏笔 → 强化错误方向 → 执行反转 → 追加二次反转
```

### 4 种输出模式

- **快速创作**：直接给 3 个版本（单层/双层/多层反转）
- **深度打磨**：分析 + 改写 + 解释  
- **批量生产**：10+ 条金句，覆盖不同技巧
- **脚本创作**：分场景 + 节奏标注 + 表演建议

## 🚀 快速开始

### 安装

#### Claude Code 用户

1. 确保你已安装 [Claude Code](https://claude.ai/code)

2. 下载 Skill 文件：
```bash
curl -o ~/.claude/skills/fanzhuan.md https://raw.githubusercontent.com/AIPMAndy/FanZhuanSkill/main/fanzhuan.md
```

或手动下载 `fanzhuan.md` 并放到 `~/.claude/skills/` 目录

#### Codex 用户

1. 确保你已安装 [Codex](https://github.com/familyboat/codex)

2. 下载 `.clinerules` 文件：
```bash
curl -o ~/.codex/.clinerules-fanzhuan https://raw.githubusercontent.com/AIPMAndy/FanZhuanSkill/main/fanzhuan.clinerules
```

或手动下载 `fanzhuan.clinerules` 并放到 `~/.codex/` 目录（重命名为 `.clinerules-fanzhuan`）

### 使用

**Claude Code**：
```bash
/fanzhuan
```

**Codex**：
```bash
codex --rules fanzhuan "给我写一个关于加班的搞笑段子"
```

然后告诉它你想创作什么主题的内容！

## 📖 使用示例

### 示例 1：快速创作段子

```
你: /fanzhuan
你: 给我写一个关于加班的搞笑段子

AI: 
版本A（单层反转）：
"老板说今天加班有加班费，
我激动地问多少，
他说：'多一份感动。'"

版本B（双层反转）：
"老板说今天加班，
我问有加班费吗？
他说：'有。'
我很开心。
他补充：'有你在，公司就有希望。'"

版本C（多层反转）：
"老板通知今晚加班，
我说我有约了，
老板说：'那取消吧。'
我说：'好的。'
第二天老板问：'昨晚加班怎么没来？'
我说：'你不是让我取消吗？'
老板：'我是让你取消约会！'
我：'哦，我取消的是加班，约会太重要了。'"
```

### 示例 2：改写现有内容

```
你: /fanzhuan  
你: 帮我把这段话改得更搞笑："我今天减肥了，只吃了一顿饭"

AI:
改写版本：
"我今天减肥了，
只吃了一顿饭——
早上10点开始，
晚上8点结束。

朋友问我效果如何，
我说：'很明显，钱包瘦了。'"

反转点分析：
1. "一顿饭"的时间跨度反转
2. 瘦的对象反转（钱包而非人）
```

### 示例 3：批量生产金句

```
你: /fanzhuan
你: 我需要 10 个关于职场的搞笑金句

AI: [生成 10 个不同场景、不同技巧的职场反转金句]
```

## 🎯 适用场景

- ✍️ **公众号文章**：增加趣味性和传播度
- 🎬 **短视频脚本**：抖音/快手/B站等平台
- 🎤 **相声段子**：德云社风格的包袱创作
- 💬 **日常聊天**：成为朋友圈最幽默的人
- 📺 **小品剧本**：春晚级别的反转设计
- 📝 **创意文案**：广告、海报、slogan

## 🎨 创作原则

1. **意外但合理**：反转要意外，但回头看有逻辑
2. **高密度**：每 30-50 字至少一个小惊喜
3. **不重复**：同一段内不用相同套路
4. **接地气**：用日常语言，不用生僻梗
5. **留白**：不解释笑点，让观众自己会心一笑
6. **节奏感**：短句突袭，长句铺垫，交替使用
7. **自洽性**：荒诞但内在逻辑自洽

## 📚 灵感来源

本 Skill 融合了以下喜剧大师的创作技巧：

- **周星驰**：无厘头、逻辑断裂、降维打击
- **赵本山**：铺垫-误导-反转三段式
- **欧亨利**：精心隐藏伏笔，最后一句推翻一切
- **德云社**：抖包袱密度、语言节奏
- **卓别林**：视觉反转、物理规律违背

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

如果你用这个 Skill 创作了有趣的内容，欢迎分享～

## 📄 License

MIT License - 自由使用、修改、分发

## 🔗 相关链接

- [Claude Code 官网](https://claude.ai/code)
- [我的其他 Skills](https://github.com/AIPMAndy?tab=repositories)

---

**Made with ❤️ by Andy**

如果觉得有用，给个 ⭐️ 吧！

---

<!-- andy-author-card:start -->
## 作者 / About the author

**AI 酋长 Andy（Andy Liu，GitHub/X @AIPMAndy）**：前腾讯/百度 AI 产品专家，大模型独角兽前 VP，现专注 AI + 产品方法论创业。

微信 `AIPMAndy`（备注「FanZhuanSkill」） · [X @AIPMAndy](https://x.com/AIPMAndy) · [Telegram @AIPMAndy](https://t.me/AIPMAndy) · [个人官网 metaver.vip](https://metaver.vip/)

*AI Chief Andy (Andy Liu, @AIPMAndy on GitHub and X) is a former Tencent and Baidu AI product expert and former VP at an LLM unicorn, now a serial entrepreneur focused on AI and product methodology.*

### 作者的其他项目

- [AndySoul](https://github.com/AIPMAndy/AndySoul)：CLAUDE.md / AGENTS.md 规则模板，让 Claude Code、Codex、Cursor 少犯错
- [DNA Memory](https://github.com/AIPMAndy/dna-memory)：Claude Code、Codex 共用的本地 AI Agent 记忆 MCP
- [SafeSkill](https://github.com/AIPMAndy/safeskill)：装 AI Skill 之前，先扫危险命令、提示注入和密钥泄露
- [OpenClaw Skills 中文精选](https://github.com/AIPMAndy/awesome-openclaw-skills-CN)：OpenClaw Skills 分类整理，附国产模型接入指南
- [Grok Bot 中文攻略](https://aipmandy.github.io/grok-bot-handbook/)：AI Agent 中文教程

<!-- andy-author-card:end -->
