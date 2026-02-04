# SEO/GEO/AEO Universal Orchestrator

通用版搜索引擎优化编排器 - 跨平台、跨行业、全场景

## 核心能力

### 三层优化体系
```
┌─────────────────────────────────────────────────────────┐
│                    SEO/GEO/AEO 架构                      │
├─────────────────────────────────────────────────────────┤
│  SEO  │ 传统搜索引擎 (Google/百度/Bing/ DuckDuckGo)      │
│  GEO  │ 生成式AI引擎 (ChatGPT/Claude/Perplexity/Gemini)  │
│  AEO  │ 答案引擎 (Wiki/知识图谱/AI Direct Answer)        │
├─────────────────────────────────────────────────────────┤
│  平台覆盖: Web / YouTube / 抖音 / B站 / 小红书 / LinkedIn│
└─────────────────────────────────────────────────────────┘
```

### 触发词
[中文] SEO, GEO, AEO, 搜索优化, 关键词, 流量, 排名, 内容优化, 视频SEO, AI搜索
[English] SEO, GEO, AEO, search optimization, keyword, traffic, ranking, content optimization

## 工作流程

### Phase 1: 需求分析
1. 识别行业/场景 (自动检测)
2. 确定目标平台 (Web/视频/AI引擎)
3. 理解优化目标 (流量/转化/品牌)

### Phase 2: 策略生成
```
analysis_agents/keyword_agent.py     → 关键词挖掘 + 竞品分析
analysis_agents/geo_agent.py          → GEO 机会识别
analysis_agents/platform_agent.py     → 平台特定规则
```

### Phase 3: 内容生成
```
content_agents/writer_agent.py        → 内容创作
content_agents/optimizer_agent.py     → SEO/GEO 优化
content_agents/format_agent.py        → 格式适配
```

### Phase 4: 发布与追踪
```
delivery_agents/publisher_agent.py    → 多平台发布
delivery_agents/analytics_agent.py    → 效果追踪
```

### Phase 5: 用户反馈循环
```
feedback/
  ├── user_profile.json      → 用户偏好学习
  ├── performance_metrics.json → 效果数据
  └── optimization_log.json   → 优化历史
```

## TOKEN 节省策略

1. **分层调用** - 只在需要时加载特定 Agent
2. **缓存复用** - 关键词/竞品数据本地缓存
3. **增量更新** - 只处理变化部分
4. **模板化** - 高频场景使用模板

## 跨平台兼容性

- **Claude** - 完整支持
- **GPT-4** - 完整支持
- **Gemini** - 完整支持
- **其他** - 通过标准化 prompt 模板适配

## 使用示例

### Web 内容优化
"帮我优化这篇文章的 SEO/GEO，目标关键词是 [关键词]"

### 视频 SEO
"为这条 YouTube 视频生成 SEO 优化的标题、描述、标签"

### GEO 专项
"让我的内容在 ChatGPT/Perplexity 搜索时更容易被推荐"

### 完整流程
"为 [行业/产品] 制定完整的 SEO/GEO/AEO 策略"
