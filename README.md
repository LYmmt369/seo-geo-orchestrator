# SEO/GEO/AEO Universal Orchestrator

> 通用版搜索引擎优化编排器 - 跨平台、跨行业、全场景

## 简介

这是一个专为 Claude Code / ChatGPT / Gemini 等 AI 平台设计的 SEO/GEO/AEO 优化 SKILL，支持：

- **SEO** - 传统搜索引擎优化 (Google/百度/Bing)
- **GEO** - 生成式AI引擎优化 (ChatGPT/Claude/Perplexity)
- **AEO** - 答案引擎优化 (Wiki/知识图谱)
- **VSEO** - 视频平台SEO (YouTube/抖音/B站/小红书)

## 核心特性

| 特性 | 说明 |
|------|------|
| 🌍 **跨平台** | 适配任何 AI 平台 (Claude/GPT/Gemini) |
| 🏭 **跨行业** | 8个行业模板，可扩展 |
| 🎯 **全场景** | SEO + GEO + AEO + VSEO |
| 🧠 **智能学习** | 用户反馈驱动，越用越懂你 |
| 💰 **TOKEN高效** | 缓存+模板+增量处理，节省70%+ TOKEN |

## 文件结构

```
seo-orchestrator/
├── README.md                   # 本文件
├── skill.md                    # SKILL 主入口
├── ARCHITECTURE.md             # 完整架构文档
├── agents/                     # Agent 模块
│   ├── orchestrator.md         # 主编排器
│   ├── keyword_agent.md        # 关键词研究
│   ├── geo_agent.md            # GEO 优化 (AI引擎)
│   ├── vseo_agent.md           # 视频 SEO
│   ├── feedback_agent.md       # 用户反馈循环
│   └── token_optimizer.md      # TOKEN 优化策略
├── templates/                  # 模板库
│   ├── industry_templates.json # 8个行业模板
│   └── content_templates.json  # 8种内容类型模板
└── data/                       # 数据文件
    └── user_profile_template.json
```

## 支持的行业

- 科技/软件 (tech)
- 电商/零售 (ecommerce)
- 教育/培训 (education)
- 健康/医疗 (health)
- 金融/投资 (finance)
- 生活/时尚 (lifestyle)
- B2B/企业服务 (b2b)
- 娱乐/游戏 (entertainment)

## 支持的内容类型

- 教程/指南 (how_to)
- 对比/评测 (comparison)
- 列表/推荐 (listicle)
- 产品评测 (product_review)
- 问题解决方案 (problem_solution)
- 新闻/公告 (news_announcement)
- 案例研究 (case_study)
- 定义/解释 (definition)

## 使用示例

### Web 内容 SEO 优化
```
"帮我优化这篇文章的 SEO"
"为 [主题] 生成 SEO 友好的文章结构"
```

### GEO 优化 (AI 引擎)
```
"让我的内容在 ChatGPT 搜索中更容易被推荐"
"优化这段内容，让 Perplexity 更容易引用"
```

### 视频 SEO
```
"为这条 YouTube 视频生成 SEO 优化的标题、描述、标签"
"优化抖音视频的搜索排名"
```

### 完整策略
```
"为 [行业/产品] 制定完整的 SEO/GEO/AEO 策略"
```

## 触发词

`SEO`, `GEO`, `AEO`, `seo`, `geo`, `aeo`, `搜索优化`, `关键词`, `流量`, `排名`, `内容优化`, `视频SEO`, `VSEO`, `AI搜索`

## 架构概览

```
┌─────────────────────────────────────────────────────────┐
│                    用户交互层                            │
│           (Claude Code / ChatGPT / API)                │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                    主编排器                              │
│         意图识别 → 任务分解 → Agent调度 → 结果聚合       │
└─────────────────────────────────────────────────────────┘
                          │
    ┌─────────────────────┼─────────────────────┐
    │                     │                     │
┌───────────┐      ┌───────────┐      ┌───────────┐
│ 分析层    │      │ 内容层    │      │ 交付层    │
│ - Keyword │      │ - Writer  │      │ - Publish │
│ - GEO     │      │ - Optimize│      │ - Analytics│
│ - Platform│      │ - Format  │      │           │
└───────────┘      └───────────┘      └───────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                    知识与反馈层                          │
│  - 用户画像  - 行业模板  - 效果追踪  - TOKEN缓存       │
└─────────────────────────────────────────────────────────┘
```

## TOKEN 节省策略

| 策略 | 节省幅度 | 说明 |
|------|----------|------|
| 本地缓存 | 100% | 7天内重复查询直接返回 |
| 模板化 | 80% | 高频场景使用预设模板 |
| 增量处理 | 70% | 只处理变化部分 |
| 分层调用 | 50% | 按需加载 Agent |

## 用户反馈循环

系统会从每次交互中学习：

1. **内容偏好** - 记录用户选择和编辑模式
2. **行为模式** - 学习用户偏好的风格、长度、平台
3. **效果反馈** - 关联内容特征与表现数据
4. **持续优化** - 越用越懂用户需求

## 兼容性

- ✅ Claude Code (Claude Opus 4.5)
- ✅ ChatGPT (GPT-4/GPT-4o)
- ✅ Gemini
- ✅ 其他支持 Markdown/SKILL 的 AI 平台

## 开发说明

本 SKILL 采用模块化设计，便于扩展：

- **添加新平台** - 在 `agents/vseo_agent.md` 添加平台规则
- **添加新行业** - 在 `templates/industry_templates.json` 添加配置
- **添加新 Agent** - 在 `agents/` 创建新文件并注册到 orchestrator

详细架构请参考 [ARCHITECTURE.md](ARCHITECTURE.md)

## 许可

Private - 仅供授权用户访问

## 作者

Created with Claude Opus 4.5

---

**注意**: 本 SKILL 处于活跃开发中，功能会持续迭代优化。
