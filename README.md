# SEO/GEO/AEO Universal Orchestrator

> AI 辅助工具 - 让你的内容更容易被发现、被引用

---

## 重要说明

**这是什么？**

这是一个可供 Claude Code、ChatGPT、Gemini 等宿主加载的 Skill，提供 SEO/GEO/AEO 内容优化的提示词框架与检查流程。规则基线更新至 **2026-12-17**，见下文「2026 规则基线」。

**它是什么：**
- ✅ AI 辅助工具，提升内容优化与审查效率
- ✅ 覆盖传统搜索、AI 答案引擎与视频平台的检查清单
- ✅ 内置合规门禁：先查垃圾内容政策红线，再谈优化

**它不是什么：**
- ❌ 不是一个独立的软件或应用程序
- ❌ 不保证排名、流量或 AI 引用
- ❌ 不能替代专业的 SEO 咨询服务
- ❌ 不提供任何操纵排名或操纵 AI 回答的手法

**使用前提：**
1. 需要使用 Claude Code / ChatGPT / Gemini 等 AI 平台
2. 所有 AI 生成内容发布前必须人工事实核查（Google 2026-10-01 指南明确要求，含标题、描述、结构化数据与图片 alt）
3. 涉及搜索量、竞品、平台规则的结论必须标注来源与日期；无实时工具时明确写「未验证」

**适合谁：** 内容创作者、运营人员、需要 SEO/GEO 优化的中小企业。
**不适合谁：** 寻求「保证排名第一」或批量生成低价值页面的用户。

---

## 2026 规则基线（摘要，详见 SKILL.md）

| 主题 | 当前规则 | 依据 |
|------|----------|------|
| GEO/AEO 本质 | Google 明确表示：为生成式 AI 搜索优化「仍然是 SEO」，无特殊标记、无专用 schema、无需 llms.txt | Google Search Central 生成式 AI 优化指南，2026-12-02 更新 |
| 垃圾内容政策 | 操纵 Google 搜索中的生成式 AI 回答已被纳入 spam 定义；规模化低价值内容、站点声誉滥用、过期域名滥用均为明确政策 | Google 垃圾内容政策，2026-05-15 澄清、2026-11-23 更新 |
| AI 内容 | 不因 AI 生成而处罚；以操纵排名为目的的规模化生成违规；发布前必须人工核查；虚构作者资料属于欺骗 | Google 生成式 AI 内容指南，2026-10-01 更新 |
| FAQ 富结果 | 2026-05-07 起对所有站点停显，文档已移除；FAQ 正文仍有价值，FAQPage 标记不再带来展示收益 | Google 文档变更日志，2026-05/06 |
| llms.txt | 非标准提案；Google Search 明确不使用、不奖不罚；OpenAI/Anthropic/Perplexity 均未声明爬虫会读取。开发者文档场景可保留 | Google 指南 2026-06 注记；各厂商爬虫文档，2026-12 核对 |
| AI 爬虫治理 | 训练、搜索索引、用户触发抓取已拆成不同 token，可分别放行/拦截；Google-Extended 是用途控制 token 而非爬虫，不影响 Search 收录 | OpenAI/Anthropic/Perplexity/Google 爬虫文档，2026-12 核对 |
| Bing/Copilot | 与 Bing 共用抓取、索引、排名基础；Bing Webmaster Tools 已有 AI Performance 报告看引用；IndexNow 帮助快速发现 | Microsoft/Bing 官方说明，2026-02 起公开预览 |
| Core Web Vitals | LCP ≤2.5s、INP ≤200ms、CLS ≤0.1，第 75 百分位，移动/桌面分开评 | web.dev / Search Console 帮助，2026-12 核对 |

> 以上为官方指南的转述摘要。执行前请核对官方原文，平台规则变化快，本基线只代表 2026-12-17 时点的公开信息。

---

## GEO 平台矩阵（v1.2.0 新增）

覆盖 Google AI Overviews/AI Mode、ChatGPT Search、Perplexity、Microsoft Copilot/Bing、Claude、Grok/X、Kimi、豆包/DeepSeek/通义千问/文心、腾讯混元，逐平台列明爬虫 token、引用机制（官方口径）、发布者控制、真正有帮助的做法与已被证伪的说法，并标注证据分级。完整矩阵见 SKILL.md 与 agents/geo_agent.md。要点：llms.txt 非标准且无引用效应证据；结构化数据助解析不独立产生引用；品牌第三方提及与事实一致性比刷提及重要；Grok 与多数国产 AI 无官方爬虫指南，网传 UA 不得当规则。

## 核心功能

| 功能 | 说明 | 局限 |
|------|------|------|
| SEO 优化 | 可抓取、可索引、意图匹配、E-E-A-T 与页面体验检查 | 效果由内容质量与竞争度决定 |
| GEO/AEO 优化 | 引用就绪度：直接回答、可验证事实、实体一致、来源可查 | AI 是否引用无法保证，操纵引用违规 |
| 合规门禁 | 规模化内容、寄生 SEO、过期域名、虚构作者等红线筛查 | 只能提示风险，不能替代平台判定 |
| AI 爬虫治理 | 按训练/搜索/用户触发三类 token 给出 robots.txt 策略 | robots.txt 是请求而非访问控制 |
| VSEO 优化 | 视频标题/描述/标签与结构建议 | 平台算法变化快，需及时更新 |
| 效果测量 | Search Console 生成式 AI 报告、Bing AI Performance、引用抽样方法 | AI 可见度无统一口径，勿轻信第三方「内幕数据」 |
| 行业适配 | 任意行业自然语言描述，模板仅作参考 | 需要用户提供准确的行业描述 |

---

## 文件结构

```
seo-geo-orchestrator/
├── README.md                   # 本文件
├── SKILL.md                    # SKILL 主入口（供 AI 读取，含规则基线）
├── ARCHITECTURE.md             # 架构设计文档
├── CHANGELOG.md                # 版本变更记录
├── SECURITY.md                 # 安全政策
├── LICENSE                     # MIT 许可证
├── .gitignore                  # 本地数据与缓存忽略规则
├── agents/                     # Agent 提示词模块（orchestrator/keyword/geo/vseo/feedback/token）
├── templates/                  # 预设模板（供参考）
├── examples/                   # 示例
└── data/                       # 数据文件模板
```

---

## 使用方法

```
1. 在支持自定义 Skill 的宿主中加载 SKILL.md
2. 用自然语言描述需求，并给出目标平台、读者与目标
   - "帮我检查这篇文章的 SEO 与引用就绪度，目标 Google + AI Overviews"
   - "为杭州的宠物美容店写一篇小红书笔记，并做合规检查"
   - "优化这个 YouTube 视频的标题和描述"
3. 要求输出标注：事实来源与日期、未验证项、合规风险
4. 人工核查全部事实后再发布
```

---

## 数据与隐私

- 偏好与反馈记录仅应保存在用户本地，默认不上传、不写入仓库
- 不收集个人身份信息、密码、密钥
- 模板案例应标注来源或明确写成合成示例（见 SECURITY.md）

---

## 常见问题 FAQ

**Q: 能保证排名或被 AI 引用吗？**
A: 不能。Google 与 Microsoft 均明确表示遵循指南不保证收录、排名、grounding 或引用。

**Q: 还需要 llms.txt 和 FAQ schema 吗？**
A: 对 Google Search 不需要。llms.txt 不被 Search 使用；FAQ 富结果已停显。FAQ 正文仍值得写，llms.txt 在开发者文档场景可保留，但不要把它当排名手段。

**Q: AI 写的内容会被处罚吗？**
A: 不因 AI 生成而处罚。违规的是以操纵排名或 AI 回答为目的、规模化生产无增量价值的页面。发布前人工核查是硬要求。

**Q: 如何知道优化效果？**
A: Google Search Console（含生成式 AI 表现报告）、Bing Webmaster Tools AI Performance、站点分析与服务器日志；AI 引用用固定问题集定期抽样，并记录日期与平台。

**Q: 如何获取最新版本？**
A: `git pull`，仓库：https://github.com/LYmmt369/seo-geo-orchestrator

---

## 版本信息

- **当前版本**: v1.2.0
- **最后更新**: 2026-12-17
- **状态**: 活跃开发中

变更记录见 [CHANGELOG.md](CHANGELOG.md)。

---

## 许可证

MIT License - 详见 [LICENSE](LICENSE)

---

## 免责声明

本工具按「现状」提供，不保证任何特定结果，包括搜索排名、流量、收入与 AI 引擎引用。平台规则以各官方文档为准，使用者应自行核对并承担使用后果。
