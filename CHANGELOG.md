# Changelog

## v1.2.0 (2026-12-17) - GEO 平台矩阵与仓库更名

### 新增
- 各主流 AI 平台 GEO 矩阵：Google AI Overviews/AI Mode、ChatGPT Search、Perplexity、Microsoft Copilot/Bing、Claude、Grok/X、Kimi、豆包/DeepSeek/通义千问/文心、腾讯混元，逐平台列明爬虫 token、引用机制、发布者控制、有效做法与证伪说法，标注证据分级与核对日期
- 跨平台结论：llms.txt 非标准、结构化数据价值边界、品牌提及与事实一致性、引用新鲜度衰减、AI 可见度测量工具与局限

### 变更
- 仓库更名为 seo-geo-orchestrator，文档内名称与仓库 URL 同步更新

## v1.1.0 (2026-12-17) - 全仓库一致性排查与子模块升级

### 新增
- LICENSE（MIT）
- agents/ 六个模块全部升级到 2026 规则基线：合规门禁、引用就绪度、AI 爬虫三分类、事实核查与测量口径
- templates/ 与 data/ 模板加入合规与来源标注要求；用户画像模板升级为 v1.2，增加爬虫策略与引用抽样字段

### 修正
- keyword_agent 删除无数据源的机会分公式与编造搜索量输出格式
- geo_agent 删除星级评分与引用概率预测，纠正 GEO 独立算法定位
- token_optimizer 删除过时定价表与节省百分比承诺
- feedback_agent 删除编造的成功率/满意度指标，明确本地存储与同意边界
- vseo_agent 删除标题党与通用发布时间表，加入版权、AI 标注与广告披露检查
- 模板中过时年份、虚假紧迫感话术与无依据案例数据要求已修正
- ARCHITECTURE 乱码与逻辑模块/实际文件对应关系已澄清；README 文件结构与版本同步

## v1.0.0 (2026-12-17) - 2026 规则基线全面升级

### 新增
- 合规门禁：规模化内容滥用、站点声誉滥用、过期域名滥用、虚构作者、伪造提及等红线筛查，置于所有优化之前
- 2026 规则基线章节（带日期）：Google 生成式 AI 优化指南、垃圾内容政策、AI 内容事实核查要求
- AI 爬虫治理：训练/搜索索引/用户触发三类 token 分开决策，含 Google-Extended 的正确语义
- 引用就绪度清单与 AI 可见度测量方案（Search Console 生成式 AI 报告、Bing AI Performance、固定问题集抽样）
- Bing/Copilot 专项：IndexNow、grounding 偏好信号迁移提醒

### 修正
- GEO/AEO 定位与 Google 官方立场对齐：仍是 SEO，无特殊标记捷径
- FAQ 富结果已于 2026-05-07 停显，移除相关打法；FAQ 正文价值保留
- llms.txt 降级为非标准提案：Google Search 不使用，不再作为优化手段推荐
- Core Web Vitals 更新为 LCP/INP/CLS 及现行阈值，FID 作废
- 仓库地址修正为 github.com/LYmmt369/seo-geo-orchestrator
- 删除无依据的 TOKEN 节省百分比承诺，数字统一标注为估算

### 删除
- 自动发布、本地关键词数据库、成功率打分等无实现支撑的架构描述
- 编造搜索量/机会分的输出格式，改为标注来源与未验证项

## v0.2.0 (2026-09-15) - 文档与安全基线更新
- 明确宿主能力、数据边界和效果限制
- 补充安全报告与贡献规范

## v0.1.0 (历史版本) - 初始版本
- 基础 SEO/GEO/VSEO 优化、多行业适配、预设模板与用户偏好记录
