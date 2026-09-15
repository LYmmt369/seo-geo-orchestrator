# SEO/GEO/AEO Universal Orchestrator - 架构设计文档

## 1. 系统概述

### 1.1 设计理念
- **平台无关**: 适配任何 AI 平台 (Claude/GPT/Gemini/其他)
- **行业无关**: 通过自然语言理解适配任何行业，无需预设
- **场景全覆盖**: SEO + GEO + AEO + 视频平台
- **自我进化**: 用户反馈驱动的迭代优化
- **TOKEN 高效**: 智能缓存 + 增量处理 + 分层调用

### 1.2 核心设计原则

**模板是示例，不是限制**

预设行业/内容模板仅作为参考起点。系统通过自然语言理解动态适配任何行业和场景：

```
用户描述 → 自然语言理解 → 行业/场景识别 → 策略生成
                ↓
           如果有匹配模板 → 直接应用 (节省 TOKEN)
           如果无匹配模板 → AI 动态生成适配策略
```

### 1.3 核心定义

| 类型 | 全称 | 目标 | 代表平台 |
|------|------|------|----------|
| SEO | Search Engine Optimization | 传统搜索引擎排名 | Google, 百度, Bing |
| GEO | Generative Engine Optimization | AI 生成引擎推荐 | ChatGPT, Claude, Perplexity |
| AEO | Answer Engine Optimization | 直接答案展示 | Wiki, 知识图谱, Featured Snippet |
| VSEO | Video SEO | 视频平台搜索 | YouTube, 抖音, B站 |

## 2. 架构设计

```
┌─────────────────────────────────────────────────────────────────────┐
│                         用户交互层                                   │
│  (Claude Code / ChatGPT / API / 其他接口)                           │
└─────────────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────────────┐
│                    主编排器 (Orchestrator)                           │
│  - 意图识别  - 任务分解  - Agent 调度  - 结果聚合                    │
└─────────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
┌───────────────┐   ┌───────────────┐   ┌───────────────┐
│  分析层 Agents │   │  内容层 Agents │   │  交付层 Agents │
├───────────────┤   ├───────────────┤   ├───────────────┤
│ Keyword       │   │ Writer        │   │ Publisher     │
│ Competitor    │   │ Optimizer     │   │ Analytics     │
│ GEO Scanner   │   │ Formatter     │   │              │
│ Platform      │   │               │   │              │
└───────────────┘   └───────────────┘   └───────────────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────────────┐
│                      知识与反馈层                                    │
│  - 用户画像 (user_profile.json)                                     │
│  - 行业模板 (industry_templates/)                                   │
│  - 效果追踪 (performance_metrics.json)                              │
│  - 优化日志 (optimization_log.json)                                 │
│  - TOKEN 缓存 (token_cache/)                                        │
└─────────────────────────────────────────────────────────────────────┘
```

## 3. Agent 模块设计

### 3.1 分析层 Agents (Analysis Layer)

#### Keyword Agent (关键词研究)
- 输入: 行业/主题/目标受众
- 输出: 关键词列表 + 搜索量 + 竞争度 + 机会评分
- TOKEN 节省: 使用本地关键词数据库优先

#### Competitor Agent (竞品分析)
- 输入: 目标关键词/竞品URL
- 输出: 竞品内容结构 + 差距分析 + 机会点
- TOKEN 节省: 增量分析，只处理变化

#### GEO Scanner (生成式引擎扫描)
- 输入: 主题/问题
- 输出: AI 引擎回答模式 + 内容缺口
- TOKEN 节省: 缓存常见问题模式

#### Platform Agent (平台规则)
- 输入: 目标平台
- 输出: 平台特定优化建议
- TOKEN 节省: 规则本地化

### 3.2 内容层 Agents (Content Layer)

#### Writer Agent (内容创作)
- 输入: 关键词 + 目标 + 平台规则
- 输出: 优化后的内容
- TOKEN 节省: 使用模板 + 只重写必要部分

#### Optimizer Agent (SEO/GEO/AEO 优化)
- 输入: 原始内容 + 优化目标
- 输出: 结构化优化内容
- TOKEN 节省: 增量优化指令

#### Formatter Agent (格式适配)
- 输入: 内容 + 目标平台
- 输出: 平台特定格式
- TOKEN 节省: 格式模板化

### 3.3 交付层 Agents (Delivery Layer)

#### Publisher Agent (多平台发布)
- 输入: 内容 + 发布配置
- 输出: 发布状态 + URL
- TOKEN 节省: 批处理 + 队列

#### Analytics Agent (效果追踪)
- 输入: 内容URL + 时间范围
- 输出: 流量/排名/转化数据
- TOKEN 节省: 数据本地聚合

## 4. 用户反馈循环设计

```
┌──────────────────────────────────────────────────────────────┐
│                    用户反馈循环                                │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│   用户操作 → 记录行为 → 更新画像 → 预测偏好 → 优化输出        │
│      ↓                                                        │
│   内容选择 → 学习主题偏好 → 调整关键词权重                    │
│      ↓                                                        │
│   编辑修改 → 记录修改模式 → 更新写作风格                      │
│      ↓                                                        │
│   效果反馈 → 关联内容特征 → 强化成功模式                      │
│      ↓                                                        │
│   平台选择 → 记录平台效果 → 优化平台策略                      │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### 4.1 用户画像结构
```json
{
  "user_id": "unique_id",
  "industries": ["tech", "marketing"],
  "preferred_topics": ["AI", "automation"],
  "writing_style": "professional",
  "target_platforms": ["web", "youtube"],
  "keyword_preferences": {
    "high_volume": false,
    "long_tail": true,
    "geo_focused": true
  },
  "successful_patterns": [
    {
      "pattern": "问题引入 + 解决方案",
      "success_rate": 0.85
    }
  ],
  "token_saving_settings": {
    "use_templates": true,
    "incremental_mode": true,
    "cache_priority": "high"
  }
}
```

### 4.2 效果追踪结构
```json
{
  "content_id": "unique_id",
  "platform": "google",
  "keywords": ["AI", "automation"],
  "metrics": {
    "impressions": 1000,
    "clicks": 50,
    "ctr": 0.05,
    "position": 12.5
  },
  "features": {
    "length": 1500,
    "has_schema": true,
    "geo_optimized": true
  },
  "timestamp": "2025-01-15"
}
```

## 5. TOKEN 节省策略

### 5.1 分层调用机制
```
Level 1: 本地规则 (0 TOKEN)
  → 模板匹配 / 规则查询 / 缓存命中

Level 2: 轻量 AI (~500 TOKEN)
  → 简单分类 / 关键词提取 / 格式检查

Level 3: 标准 AI (~2000 TOKEN)
  → 内容优化 / 标准分析

Level 4: 深度 AI (~5000 TOKEN)
  → 创意生成 / 复杂策略 (仅在必要时)
```

### 5.2 缓存策略
```json
{
  "keyword_cache": {
    "ttl": 7,
    "hits_before_refresh": 10
  },
  "competitor_cache": {
    "ttl": 3,
    "incremental_only": true
  },
  "geo_pattern_cache": {
    "ttl": 30,
    "pattern_based": true
  }
}
```

### 5.3 增量处理
- 只处理变化部分
- 复用已有结构
- 差异化更新指令

### 5.4 模板化
- 行业模板: tech/health/finance/...
- 内容类型模板: blog/product/news/...
- 平台格式模板: web/youtube/social/...

## 6. 跨平台适配

### 6.1 AI 平台适配层
```javascript
// 平台能力检测
const platformCapabilities = {
  claude: { context: 200000, tools: true, streaming: true },
  gpt4: { context: 128000, tools: true, streaming: true },
  gemini: { context: 1000000, tools: true, streaming: false }
}

// 动态 Prompt 适配
function adaptPrompt(basePrompt, platform) {
  const caps = platformCapabilities[platform]
  if (caps.context < 100000) {
    return compressPrompt(basePrompt)
  }
  return basePrompt
}
```

### 6.2 行业适配

系统通过自然语言理解实现真正的行业无关性：

**1. 行业识别层**
```python
def identify_industry(user_input):
    # 用户直接描述
    if "我是做" in user_input or "我的业务" in user_input:
        return extract_industry_from_description(user_input)

    # 从内容推断
    elif has_content_samples(user_input):
        return infer_industry_from_content(user_input)

    # 询问确认
    else:
        return ask_for_industry_confirmation()
```

**2. 模板匹配层**
```python
def select_strategy(industry, content_type):
    # 检查预设模板
    if has_template(industry, content_type):
        return apply_template()  # ~500 TOKEN

    # 寻找相似行业
    elif has_similar_industry(industry):
        return adapt_from_similar()  # ~1000 TOKEN

    # 全新行业 - 纯 AI 生成
    else:
        return generate_adaptive_strategy()  # ~2000 TOKEN
```

**3. 学习层**
```python
def learn_industry_characteristics(industry, interactions):
    # 记录行业特征
    extract_industry_keywords(industry)

    # 记录内容偏好
    learn_content_patterns(industry)

    # 生成个性化模板 (可选优化)
    if interactions > threshold:
        save_industry_template(industry)
```

## 7. 可扩展性

### 7.1 添加新平台 (可选优化)
1. 在 `agents/vseo_agent.md` 添加平台规则
2. 在 `templates/` 添加平台格式模板
3. 更新平台能力配置

### 7.2 添加预设模板 (可选优化，非必需)

**注意**: 系统已支持任何行业通过自然语言自动适配，以下步骤仅为优化高频场景时使用。

1. 在 `templates/industry_templates.json` 添加行业配置
2. 在 `templates/content_templates.json` 添加内容模板
3. 更新行业关键词词典

### 7.3 添加新 Agent (可选)
1. 在 `agents/` 创建新 Agent `.md` 文件
2. 在 `SKILL.md` 的 Agent 调度部分注册新 Agent
3. 定义调用条件和 TOKEN 成本
