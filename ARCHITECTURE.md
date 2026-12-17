# SEO/GEO/AEO Universal Orchestrator - 架构设计文档

规则基线日期：2026-12-17。架构与平台规则解耦：规则以 SKILL.md 的基线章节为准，本文只描述模块职责与数据流。

## 1. 系统概述

### 1.1 设计理念
- **平台无关**: 适配任何 AI 宿主 (Claude/GPT/Gemini/其他)
- **行业无关**: 自然语言理解适配任何行业，模板仅为参考
- **合规先行**: 所有任务先过垃圾内容政策门禁
- **引用就绪**: GEO/AEO 的目标是可验证、可引用，而非格式操纵
- **可测量**: 每个方案自带测量方法与复查日期
- **TOKEN 高效**: 模板优先、增量处理、分层调用（数字为估算，无内置计费）

### 1.2 核心定义

| 类型 | 全称 | 目标 | 代表平台 |
|------|------|------|----------|
| SEO | Search Engine Optimization | 传统搜索可见度与点击 | Google, Bing, 百度 |
| GEO | Generative Engine Optimization | 在 AI 生成答案中被引用/推荐 | ChatGPT, Perplexity, Claude, Copilot |
| AEO | Answer Engine Optimization | 直接答案与摘要中的呈现 | AI Overviews, AI Mode, Featured Snippet |
| VSEO | Video SEO | 视频平台搜索与推荐 | YouTube, 抖音, B站 |

注：Google 官方立场是 GEO/AEO 优化仍属 SEO 范畴，无独立排名系统与特殊标记。本架构保留 GEO/AEO 作为工作分工标签，不暗示存在独立算法捷径。

## 2. 架构设计

```
┌─────────────────────────────────────────────────────────────────────┐
│                         用户交互层                                   │
│  (Claude Code / ChatGPT / API / 其他接口)                           │
└─────────────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────────────┐
│                    主编排器 (Orchestrator)                           │
│  意图识别 · 合规门禁 · 任务分解 · Agent 调度 · 结果聚合              │
└─────────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  分析层 Agents │   │  内容层 Agents │   │  交付层 Agents │
├───────────────┤   ├───────────────┤   ├───────────────┤
│ Keyword/Intent│   │ Writer        │   │ VSEO          │
│ GEO Readiness │   │ Optimizer     │   │ Measurement   │
│ Crawler Policy│   │ Formatter     │   │ Feedback      │
│ Eligibility   │   │ Fact-check    │   │ Token         │
└───────────────┘   └───────────────┘   └───────────────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────────────┐
│                      知识与反馈层（仅本地）                            │
│  用户画像 · 行业模板 · 效果与引用抽样记录 · 规则基线版本               │
└─────────────────────────────────────────────────────────────────────┘
```

与旧版的差异：新增合规门禁、资格检查、AI 爬虫治理、事实核查与测量模块；删除「自动发布」「本地关键词数据库」「成功率打分」等无实现支撑的描述。

## 3. Agent 模块设计

说明：下表是逻辑职责划分。仓库中实际的提示词文件为 `agents/orchestrator.md`、`agents/keyword_agent.md`、`agents/geo_agent.md`、`agents/vseo_agent.md`、`agents/feedback_agent.md`、`agents/token_optimizer.md`；Crawler Policy、Eligibility、Fact-check、Measurement 等职责由 orchestrator 与 geo_agent 的清单承载，不是独立文件。

### 3.1 分析层

#### Keyword/Intent Agent
- 输入: 行业/主题/目标受众/目标平台
- 输出: 意图分类、核心问题集、长尾机会；无数据源时只给相对判断并标注未验证，不编造搜索量与难度分

#### GEO Readiness Agent
- 输入: 页面或草案
- 输出: 引用就绪度检查（直接回答、事实可查、实体一致、第一手信息、作者可查）、AI 可见度抽样方案

#### Crawler Policy Agent
- 输入: 用户对训练/搜索/用户触发三类抓取的意愿
- 输出: robots.txt 策略与服务器层建议，区分 GPTBot/OAI-SearchBot、ClaudeBot/Claude-SearchBot、PerplexityBot、Google-Extended 等 token 的真实语义

#### Eligibility Agent
- 输入: 站点/页面 URL 或描述
- 输出: 可抓取、已索引、可展示摘要、移动端与 Core Web Vitals（LCP/INP/CLS）基础检查清单

### 3.2 内容层

#### Writer / Optimizer Agent
- 只做有增量价值的创作与改写；拒绝规模化近似页面、洗稿拼接、为 fan-out 查询批量建页
- 结构化数据只推荐现行有效类型且与可见文本一致；不再推荐 FAQPage/HowTo 富结果打法

#### Fact-check Agent
- 逐条列出待核实事实、数字与引用；标题、meta、结构化数据、alt 文本同等审查
- 作者信息必须真实，禁止虚构资质与 AI 头像冒充真人

#### Formatter Agent
- 按平台格式适配，不改变事实与限定条件

### 3.3 交付层

#### VSEO Agent
- 视频标题/描述/标签/封面文案；平台规则标注核对日期

#### Measurement Agent
- Google：Search Console 效果与生成式 AI 表现报告
- Bing：Webmaster Tools AI Performance 报告、IndexNow 状态
- AI 平台：固定问题集定期抽样，记录日期、平台、问题原文、是否引用、引用页面
- 明确口径差异，不把第三方估算当官方数据

#### Feedback / Token Agents
- 偏好与成功模式仅本地记录，成功模式须有可核查依据
- TOKEN 数字为估算，不承诺节省百分比

## 4. 数据结构（本地）

### 4.1 用户画像
```json
{
  "industries": ["tech", "marketing"],
  "target_platforms": ["google", "chatgpt", "youtube"],
  "crawler_policy": { "training": "disallow", "ai_search": "allow" },
  "writing_style": "professional",
  "rules_baseline": "2026-12-17",
  "version": "1.2"
}
```

### 4.2 效果与引用抽样记录
```json
{
  "date": "2026-12-17",
  "platform": "google_ai_overviews",
  "query": "示例问题原文",
  "cited": true,
  "cited_url": "https://example.com/page",
  "source": "search_console | bing_ai_performance | manual_sample",
  "notes": "口径与限制"
}
```

不记录个人身份信息、密钥、客户原文。示例数据必须标注为合成示例。

### GEO 平台矩阵维护

GEO Readiness 与 Crawler Policy 模块共用 SKILL.md 的各主流 AI 平台 GEO 矩阵作为唯一事实源，逐平台记录爬虫 token、引用机制、发布者控制与证据分级。平台规则变更时先更新矩阵并标注核对日期，再同步 agents/geo_agent.md，禁止在各模块里维护互相矛盾的平台说法。无官方指南的平台（Grok、豆包、DeepSeek、通义千问、文心）必须显式标注，不得用第三方 UA 表填充。

## 5. 规则基线维护

- SKILL.md 中的规则基线带日期；平台规则变更时先更新基线与 CHANGELOG，再调整各 Agent 提示词。
- 优先引用官方文档：Google Search Central、Bing Webmaster 指南、OpenAI/Anthropic/Perplexity 爬虫文档、web.dev。
- 二手解读与官方原文冲突时以官方为准；无法核实时标注未验证。
- 已退役打法（FAQ/HowTo 富结果、llms.txt 排名论、AI 专用 schema、chunking 操纵、制造提及）保留在「不要做」清单中，防止旧模板复活。

## 6. 安全边界

- 本项目是提示词与文档型 Skill，不执行自动发布、不抓取未授权数据、不绕过平台访问控制。
- 凭据与敏感数据处理见 SECURITY.md。
