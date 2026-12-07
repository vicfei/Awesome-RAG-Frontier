<div align="center">

# Awesome RAG Frontier

**追踪检索增强生成（RAG）的前沿——真正在交付的论文、项目与技术。机器保证每周刷新，人工负责筛选。**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![refreshed](https://img.shields.io/badge/refreshed-2026--12--07-2ea44f)](.github/workflows/refresh.yml)
[![tracked](https://img.shields.io/badge/projects--tracked-49-blue)](data/projects.json)

[English](README.md) · [简体中文](README.zh-CN.md)

</div>

---

## 为什么再做一个 RAG 清单？

市面上多数 "Awesome RAG" 清单是会慢慢过期的论文目录——一个 3 万 star 的 RAG 平台周二刚发大版本，一年后仍然不在任何一份清单里。本仓库押注三件它们没做的事：

1. **工程与研究并重。** 产品、框架、解析、评测、GraphRAG 与论文享有同等地位——因为前沿现在以仓库的形式交付，而不只是 PDF。
2. **新鲜度由机器保证。** star 数、活跃日期、每周 arXiv 摘要以及新仓库扫描由 [GitHub Action](.github/workflows/refresh.yml) 每周一自动重生成。表格过期是 bug，不是常态。
3. **同时覆盖两个生态。** 中英文 RAG 社区互相借鉴却很少互读。每个条目都带双语一句话点评。

收录靠规则，不靠感觉：见 **[criteria.md](criteria.md)**。

## 目录

[为什么再做一个 RAG 清单？](#为什么再做一个-rag-清单) · [本月 RAG 动态](#news) · [项目](#项目) · [雷达](#radar) · [论文](#论文人工精选) · [基准](#值得了解的基准) · [企业落地实践](#practices) · [知识路由](#routing) · [知识形态](#forms) · [参与贡献](#参与贡献) · [许可证](#许可证)

<a id="news"></a>

## 🔥 本月 RAG 动态

短小、带日期、带出处的更新日志——从 [news/2026-09.md](news/2026-09.md) 开始。

## 项目

<!-- frontier:projects:start -->

### 知识库平台与产品

| 项目 | 一句话点评 | Stars | 最近推送 |
| --- | --- | :--: | :--: |
| [ragflow](https://github.com/infiniflow/ragflow) | 深度文档理解 RAG 引擎，解析能力同类最强，引用可解释。 | 95,269 | 2026-12-07 |
| [WeKnora](https://github.com/Tencent/WeKnora) | 腾讯开源的大模型知识库平台：混合检索+重排、父子分块、GraphRAG、沙箱内 Agent 技能、自维护 Wiki。Go 实现，MIT 协议。 | 39,041 | 2026-12-07 |
| [onyx](https://github.com/onyx-dot-app/onyx) | 企业搜索助手（原 Danswer）：40+ 数据源连接器 + 之上的 RAG 问答。 | 33,704 | 2026-12-07 |
| [kotaemon](https://github.com/Cinnamon/kotaemon) | 简洁的文档问答 Web UI，支持 RAG/GraphRAG 工作流，适合演示与内部工具。 | 25,945 | 2026-07-14 |
| [rags](https://github.com/run-llama/rags) ⚠️ | 用自然语言定义『你的数据上的 ChatGPT』，基于 LlamaIndex。 | 6,545 | 2024-04-05 |
| [code-graph-rag](https://github.com/vitali87/code-graph-rag) | 面向 monorepo 的代码图 RAG：查询、理解、编辑多语言代码库。 | 5,471 | 2026-12-07 |
| [ragapp](https://github.com/ragapp/ragapp) ⚠️ | 面向企业的 Agentic RAG 应用，Docker 一键部署。 | 4,435 | 2025-01-22 |

### 框架与引擎

| 项目 | 一句话点评 | Stars | 最近推送 |
| --- | --- | :--: | :--: |
| [langchain](https://github.com/langchain-ai/langchain) | LangChain：通用 LLM 工具链，集成生态最大，RAG 链齐备。 | 150,467 | 2026-12-07 |
| [llama_index](https://github.com/run-llama/llama_index) | LlamaIndex：LLM 应用数据框架，多数 RAG 技术栈的摄取/索引/检索基座。 | 53,177 | 2026-12-06 |
| [haystack](https://github.com/deepset-ai/haystack) | Haystack：类型严格、组件显式的生产级 RAG 管线，检索血统纯正。 | 27,176 | 2026-12-07 |
| [R2R](https://github.com/SciPhi-AI/R2R) ⚠️ | R2R：生产级 RAG 引擎，自带 API、看板与 Agentic 检索。 | 8,126 | 2025-11-07 |
| [AutoRAG](https://github.com/Marker-Inc-Korea/AutoRAG) | AutoRAG：用你自己的评测数据自动搜索最优 RAG 模块与参数。 | 6,731 | 2026-12-07 |
| [UltraRAG](https://github.com/OpenBMB/UltraRAG) | UltraRAG：低代码、基于 MCP 组合复杂 RAG 管线的框架。 | 5,761 | 2026-12-07 |

### 决策层（过滤 · 重排 · 路由）

| 项目 | 一句话点评 | Stars | 最近推送 |
| --- | --- | :--: | :--: |
| [laya](https://github.com/NandhaKishorM/laya) | 开源的 System-1 决策引擎：对任意文本做类型化的选择/打分/是非判断——决策专用模型的开源答案，三周 31k★。 | 36,225 | 2026-12-05 |
| [kev](https://github.com/jaredpalmer/kev) | 基于 Qwen 3.5/3.8 的开源 Jev 类决策模型，可自训练自托管——重排/过滤/路由不锁 API。 | 10,408 | 2026-12-03 |
| [SemIf-OpenJev](https://github.com/TheoLeeCJ/SemIf-OpenJev) | 单张 3090 跑开源模型的语义判断——家里就能跑的决策原语，独立于 Jev。 | 5,018 | 2026-09-23 |
| [AnyJev](https://github.com/nokia-applied-research/AnyJev) | 诺基亚研究院：把任意 LLM 变成 Jev 式决策模型——类型化决策、真实概率、免训练，Apache-2.0。 | 1,708 | 2026-10-21 |

### GraphRAG 与知识图谱

| 项目 | 一句话点评 | Stars | 最近推送 |
| --- | --- | :--: | :--: |
| [LightRAG](https://github.com/HKUDS/LightRAG) | LightRAG（EMNLP 2025）：简单快速的 GraphRAG，图+向量双层检索。 | 41,062 | 2026-12-07 |
| [graphrag](https://github.com/microsoft/graphrag) | Microsoft GraphRAG：命名词汇的原始实现，LLM 构建知识图谱回答语料级问题。 | 36,941 | 2026-12-07 |
| [cognee](https://github.com/topoteretes/cognee) | Cognee：把数据变成知识图谱、服务检索增强 Agent 的记忆引擎。 | 33,879 | 2026-12-07 |
| [graphiti](https://github.com/getzep/graphiti) | Graphiti（Zep）：面向 Agent 记忆的时序知识图谱，边带双时间轴有效性。 | 33,370 | 2026-12-07 |
| [nano-graphrag](https://github.com/gusye1234/nano-graphrag) ⚠️ | nano-graphrag：极简可改的 GraphRAG 参考实现，读懂模式看它。 | 4,016 | 2026-01-27 |

### 文档解析与多模态摄取

| 项目 | 一句话点评 | Stars | 最近推送 |
| --- | --- | :--: | :--: |
| [markitdown](https://github.com/microsoft/markitdown) | 微软的多面手转换器：Office / PDF / 音频 / 图片 → Markdown，无数 LLM 摄取脚本的默认胶水。 | 200,195 | 2026-12-03 |
| [MinerU](https://github.com/opendatalab/MinerU) | MinerU：把 PDF/扫描件转成 Markdown/JSON，再丑的版式也能啃，很多 RAG 栈的解析层默认选择。 | 84,831 | 2026-12-07 |
| [docling](https://github.com/DS4SD/docling) | Docling（IBM）：文档解析库，结构/表格/版面理解能力强。 | 71,570 | 2026-12-07 |
| [anydoc](https://github.com/firecrawl/anydoc) | Firecrawl 的高保真文档转换引擎（Word / PPT / Excel / EPUB / PDF → 干净输出），也是 WeKnora 内置的解析器。 | 23,887 | 2026-11-18 |
| [unstructured](https://github.com/Unstructured-IO/unstructured) | Unstructured：摄取层事实标准，任意文档格式 → 干净的类型化元素。 | 15,823 | 2026-12-06 |
| [PixelRAG](https://github.com/StarTrail-org/PixelRAG) | PixelRAG（arXiv:2606.28344）：像素级 RAG，直接在渲染像素上检索，跳过文本解析。 | 11,443 | 2026-12-03 |

### 评测与可观测性

| 项目 | 一句话点评 | Stars | 最近推送 |
| --- | --- | :--: | :--: |
| [langfuse](https://github.com/langfuse/langfuse) | Langfuse：开源 LLM 可观测性，端到端追踪 RAG 管线并对轨迹做评测。 | 38,309 | 2026-12-07 |
| [deepeval](https://github.com/confident-ai/deepeval) | DeepEval：LLM 评测框架，含 RAG 指标，pytest 风格，自带 LLM 裁判。 | 19,944 | 2026-12-04 |
| [ragas](https://github.com/vibrantlabsai/ragas) | Ragas：事实标准的 RAG 评测库：忠实度、答案相关性、上下文精确率/召回率。 | 16,560 | 2026-11-14 |
| [phoenix](https://github.com/Arize-ai/phoenix) | Phoenix：LLM/Agent 应用的追踪与评测，含检索 span 分析。 | 12,571 | 2026-12-07 |

### 研究沙盒与课程

| 项目 | 一句话点评 | Stars | 最近推送 |
| --- | --- | :--: | :--: |
| [ai-engineering-hub](https://github.com/patchy631/ai-engineering-hub) | 以 notebook 为主的教程库（LLM / RAG / Agent），RAG 是头牌主线之一而非点缀。 | 42,312 | 2026-11-01 |
| [RAG_Techniques](https://github.com/NirDiamant/RAG_Techniques) | 60+ 种 RAG 技术的可运行 notebook 合集，技术食谱书。 | 30,675 | 2026-11-02 |
| [llm-universe](https://github.com/datawhalechina/llm-universe) | Datawhale 面向小白的中文大模型应用开发教程，压轴项目是完整的 RAG 知识库助手。 | 14,380 | 2026-11-25 |
| [all-in-rag](https://github.com/datawhalechina/all-in-rag) | Datawhale 出品的 RAG 全栈教程书（中文，在线可读）。 | 13,566 | 2026-11-16 |
| [production-agentic-rag-course](https://github.com/jamwithai/production-agentic-rag-course) ⚠️ | 实战课程：能在生产环境活下来的 Agentic RAG 模式。 | 10,481 | 2026-06-05 |
| [rag-from-scratch](https://github.com/langchain-ai/rag-from-scratch) ⚠️ | LangChain 官方『RAG 从零实现』系列代码。 | 10,230 | 2025-06-26 |
| [llm-zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp) | 免费实战课程，向量检索、RAG 与 RAG 评测构成核心模块。 | 7,850 | 2026-12-07 |
| [FlashRAG](https://github.com/RUC-NLPIR/FlashRAG) | FlashRAG（人大）：模块化 RAG 研究工具箱，40+ 方法，可复现基准。 | 3,627 | 2026-11-27 |

### 值得信任的同侪清单

| 项目 | 一句话点评 | Stars | 最近推送 |
| --- | --- | :--: | :--: |
| [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | 100+ 可运行的 AI Agent 与 RAG 应用模板，该领域最大的 awesome 仓库。 | 147,126 | 2026-12-05 |
| [awesome-LLM-resources](https://github.com/WangRongsheng/awesome-LLM-resources) | 双语 LLM 全栈资源库，RAG 是其中一个高质量章节。 | 9,160 | 2026-11-29 |
| [Awesome-Context-Engineering](https://github.com/Meirtz/Awesome-Context-Engineering) ⚠️ | 上下文工程综述清单，RAG 正在走向的邻近前沿。 | 3,344 | 2026-05-28 |
| [Awesome-GraphRAG](https://github.com/DEEP-PolyU/Awesome-GraphRAG) ⚠️ | 有综述论文背书的 GraphRAG 论文清单，该方向维护最认真的学术追踪。 | 2,687 | 2026-06-02 |
| [Awesome-LLM-Long-Context-Modeling](https://github.com/Xnhyacinth/Awesome-LLM-Long-Context-Modeling) | 长上下文建模清单：『长上下文 vs RAG』之争的另一半。 | 2,194 | 2026-11-27 |
| [RAG-Survey](https://github.com/hymie122/RAG-Survey) ⚠️ | RAG 论文分类清单（基础/增强/任务），配套综述论文。 | 1,785 | 2024-08-20 |
| [Awesome-LLM-RAG-Application](https://github.com/lizhe2004/Awesome-LLM-RAG-Application) | 中文 RAG 清单，业界案例（QCon/AICon 分享）部分最扎实。 | 1,664 | 2026-11-27 |
| [Awesome-RAG](https://github.com/Danielskry/Awesome-RAG) | 工程视角的 RAG 资源地图：模式、工具、生产注意事项。 | 1,439 | 2026-11-23 |
| [Awesome-LLM-RAG](https://github.com/jxzhangjhu/Awesome-LLM-RAG) | 按研究主题组织的 RAG 论文清单。 | 1,376 | 2026-11-26 |

_每周自动刷新，最近一次：2026-12-07。⚠️ = 已归档或沉寂超过 6 个月。原始数据见 [data/stats.json](data/stats.json)。_

<!-- frontier:projects:end -->

<a id="radar"></a>

## 📡 雷达 — 未达门槛观察线

有前景但尚未达到收录门槛的条目——通常是搭乘可见浪潮的早期或单人项目（当前：**RAG × Agent Skills**，见[动态](news/2026-09.md)）。与其他部分一样自动刷新。

<!-- frontier:radar:start -->

| 项目 | 为何值得关注 | Stars | 最近推送 |
| --- | --- | :--: | :--: |
| [InkDoc](https://github.com/AbdoslamB/InkDoc) | 本地桌面应用，基于 MarkItDown 与 Docling 把文档一键转成 AI 可用的 Markdown。 | 63 | 2026-12-01 |
| [rag-skill](https://github.com/ConardLi/rag-skill) ⚠️ | RAG-as-skill 浪潮的起点：层级索引文件 + grep + 渐进披露做本地知识检索，无向量无嵌入。已归档，后继为 garden-skills。 | 728 | 2026-04-25 |
| [rag-to-skill](https://github.com/Jia-Hong-Peng/rag-to-skill) ⚠️ | 把 JSONL RAG 语料转成可安装、可审计的 Claude Code skill——用带来源锚点的精选知识包替代运行时检索。 | 69 | 2026-05-10 |
| [jev-doc-search](https://github.com/VectifyAI/jev-doc-search) | 用 Jev 决策 + PageIndex 检索做长文档搜索——决策层浪潮蔓延到文档检索。 | 171 | 2026-10-03 |
| [jev-rag](https://github.com/aifabrice/jev-rag) | 本地知识搜索：BM25 + Jev 重排 + 带引用回答，零向量依赖。 | 24 | 2026-11-15 |
| [enowx-rag](https://github.com/enowdev/enowx-rag) | Go 实现的 MCP 服务器，为编码 Agent 提供按项目持久化的 RAG 记忆：Qdrant/pgvector/Chroma、混合检索、重排、内嵌看板。 | 43 | 2026-10-30 |
| [IHMT-MEMORY](https://github.com/gonzaroman/IHMT-MEMORY) | 把编码 Agent 的长期记忆存成纯文件树（支持 Claude Code/Codex/opencode）——纯文件知识浪潮落到 Agent 记忆上。 | 39 | 2026-11-10 |
| [jev-reranker](https://github.com/hotchpotch/jev-reranker) | 用 Jev 做 RAG 相关性过滤与重排的 Python 库——决策层浪潮的 RAG 专用工具正在成形。 | 60 | 2026-11-15 |
| [RAG-Data-Curator-Agent-Skill](https://github.com/leichu0612-byte/RAG-Data-Curator-Agent-Skill) | 结构感知分块（节 → 标题 → 段落 → 句子）打包成 Agent skill + CLI，带溯源元数据和质量报告。 | 84 | 2026-09-11 |
| [Skill-First-Hybrid-RAG](https://github.com/lyxhnu/Skill-First-Hybrid-RAG) ⚠️ | Skill 优先的 Agent 工作台，skill 证据不足时回退到向量 + BM25 混合检索，自带 Ragas 评测与可编辑的 Markdown 记忆，研究级。 | 95 | 2026-03-24 |
| [docflare-ai](https://github.com/p10node/docflare-ai) | 一行 <script> 嵌入的文档问答与站内搜索，全部跑在 Cloudflare 免费额度上（Workers AI + Vectorize + D1）。 | 45 | 2026-11-10 |
| [jev-rag-zh-benchmark](https://github.com/vicfei/jev-rag-zh-benchmark) | 首个可复现的 Jev 中文重排基准（C-MTEB/T2Reranking 难负例）：比 BM25 高 13.3 个 nDCG@5 点（含置信区间），协议冻结、逐调用日志全公开。维护者本人项目——按规则披露。 | 0 | 2026-11-13 |

_未达门槛观察线 — 自动刷新于 2026-12-07。达到完整收录标准后自动毕业进入主表（见 criteria.md）。_

<!-- frontier:radar:end -->

## 论文（人工精选）

由人工维护，每周 arXiv 候选草稿（[`news/_drafts/`](news/_drafts)）供稿，是否收录由人决定。

### 综述与奠基

| 论文 | 年份 | 一句话点评 |
| --- | --- | --- |
| [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) | 2020 | 给这个模式命名的原初论文。 |
| [Retrieval-Augmented Generation for Large Language Models: A Survey](https://arxiv.org/abs/2312.10997) | 2023 | 至今最清晰的 RAG 分类学地图。 |
| [Agentic Retrieval-Augmented Generation: A Survey](https://arxiv.org/abs/2501.09136) | 2025 | 把 RAG 重新表述为一系列 Agent 决策。 |
| [A Survey of Graph RAG](https://arxiv.org/abs/2501.13958) | 2025 | 图原生分支的综述，分类学齐全。 |

### 范式论文（人们仍在用的词汇）

| 论文 | 年份 | 核心思想 |
| --- | --- | --- |
| [HyDE](https://arxiv.org/abs/2212.10496) | 2022 | 用假设性答案的向量代替查询向量。 |
| [FLARE](https://arxiv.org/abs/2305.06983) | 2023 | 生成中途按低置信度 token 主动触发检索。 |
| [Self-RAG](https://arxiv.org/abs/2310.11511) | 2023 | 模型自我评判检索质量与引用。 |
| [CRAG](https://arxiv.org/abs/2401.15884) | 2024 | 生成前先纠正糟糕的检索结果。 |
| [RAPTOR](https://arxiv.org/abs/2401.18059) | 2024 | 递归树状摘要作为索引结构。 |
| [HippoRAG](https://arxiv.org/abs/2405.14831) | 2024 | 知识图谱 + 个性化 PageRank，仿海马体记忆。 |
| [LightRAG](https://arxiv.org/abs/2410.05779) | 2024 | 图+向量双层检索，EMNLP 2025。 |

### 2026 前沿

| 论文 | 为什么值得关注 |
| --- | --- |
| [SPARK](https://arxiv.org/abs/2606.27786) | 不去编辑参数知识，而是用约 0.01% 额外参数的策略在每个解码步调节各 FFN 子层的参与度，冻结主干也能忠于检索证据——上下文与记忆的冲突从『编辑』变成『调控』。 |
| [PixelRAG](https://arxiv.org/abs/2606.28344) | 在渲染像素上检索——『解析可选』的 RAG。仓库已破 1 万 star。 |
| [The Fellowship of the Query: Learning Retrieval Actions](https://arxiv.org/abs/2609.28653) | 用轨迹微调让小模型充当 RAG 的下一步动作控制器——分解、检索、改写、验证、停止。把 agentic RAG 命题端到端学出来。 |
| [Return or Revise? Learning When Revision Helps QA](https://arxiv.org/abs/2609.30087) | 学习检索证据是否值得触发一次修订——返回还是修订的决策由训练习得，而非拍脑袋规则。 |
| [VeriSpeak](https://arxiv.org/abs/2609.30227) | 面向语音事实核查的探针基准——RAG 的多模态前沿正走出纯文本。 |
| [Stale-Document Poisoning](https://arxiv.org/abs/2609.31342) | 过期检索证据覆盖模型本来正确的答案——路由的时效轴，被命名并测量。 |
| [Reasoning-Language Alignment](https://arxiv.org/abs/2610.03136) | 推理语言与提示语言的交互影响 RAG 准确率——双语部署现实必读。 |
| [DBRAG](https://arxiv.org/abs/2610.07622) | 面向复杂数据库查询的多表 RAG——路由的表格轴被形式化。 |
| [UNREAL](https://arxiv.org/abs/2610.08463) | 从单个长提示到整个语料库用同一套证据选择机制——长上下文 vs RAG 之争的统一器。 |
| [Agentic AutoRAG](https://arxiv.org/abs/2610.08452) | 推理驱动的 Agent 自己调优 RAG 管线——超参搜索成了 Agent 的工作。 |
| [Placebo 对照的文档结构消融](https://arxiv.org/abs/2610.10170) | 四种文档结构处理做安慰剂对照检验——切块正统性需要的那次核查。 |
| [RIT-RAG](https://arxiv.org/abs/2610.11370) | 检索诱导树让 agentic RAG 锚定文档结构，而非孤立切块。 |

## 值得了解的基准

| 基准 | 测什么 |
| --- | --- |
| BEIR | 异构语料上的零样本检索。 |
| HotpotQA / 2WikiMultiHopQA / MuSiQue | 多跳问答——RAG 推理标准三件套。 |
| MultiHop-RAG | 网页文档+图片上的多跳推理。 |
| GraphRAG-Bench | 面向 GraphRAG 系统的图推理问答。 |

<a id="practices"></a>

## 🏭 企业落地实践（人工精选）

RAG 在企业里究竟怎么运营——一手工程博客与可验证的案例，不是厂商宣讲稿。本节门槛：一手或可验证、带日期、技术含量大于营销。

| 实践 | 来源 | 年份 | 一句话教训 |
| --- | --- | :--: | --- |
| [Enhanced Agentic-RAG](https://www.uber.com/en-PK/blog/enhanced-agentic-rag/) | Uber 工程博客 | 2025 | 文档深度加工 + agentic 检索，把值班助手 Genie 的回答精度拉到接近人类。 |
| [What We Learned from a Year of Building with LLMs（I & II）](https://www.oreilly.com/radar/what-we-learned-from-a-year-of-building-with-llms-part-i/) | O'Reilly | 2023 | 生产级 LLM 应用的经典总结：评测先行、架构从简、成本是设计轴。至今仍然对。 |
| [Milvus 在携程酒店搜索中的应用](https://zilliz.com.cn/blog/usercase-milvus-trip) | Zilliz / 携程 | 2024 | 旅游行业规模的向量检索：真实排序约束下的召回工程。 |
| [得物：RAG 在开放平台智能答疑的探索](https://mp.weixin.qq.com/s/6yhYLKfNrumSMs7ELvktjg) | 得物技术 | — | 中文电商实践：从朴素知识库问答走向结构化、评测驱动的答疑。 |
| [从 RAG 到数据资产](https://www.dtstack.com/zh-cn/blogs/812-from-rag-to-data-assets-how-to-build-a-landing-oriented-enterprise-level-agent-knowledge-base) | 袋鼠云 DTStack | 2026 | 按数据形态路由访问方式——文档走 agentic 检索、结构化走 text-to-SQL、确定关系走图谱；带血缘与权限的资产目录是前提。（厂商工程博客） |
| [OODER 六层知识飞轮](https://cloud.tencent.com.cn/developer/article/2718117) | 腾讯云开发者社区 | 2026 | 值得抄的工程细节：RRF 混合检索、MD5 指纹增量索引、800/100 分块、每级降级容错。（有产品背景，技术含量高） |
| [按部门的问答策略引擎](https://www.datagrand.com/blog/%e7%9f%a5%e8%af%86%e5%ba%93-%e4%b8%80%e5%88%80%e5%88%87%ef%bc%9f%e8%be%be%e8%a7%82%e4%b8%93%e5%b1%9e%e9%97%ae%e7%ad%94%e7%ad%96%e7%95%a5%e5%bc%95%e6%93%8e%e6%8c%89%e9%83%a8%e9%97%a8.html) | 达观数据 | 2025 | 厂商软文但论点定义性：一刀切答题失效，需按部门定制问答策略（角色-部门-用户三维权限、政策时效适配）。 |
| [企业知识库问答 Multi-Agent 实战](https://adp.tencentcloud.com/zh/blog/enterprise-knowledge-qa-multiagent) | 腾讯云 ADP | 2026 | 平台教程，模式可迁移：主 Agent 按意图分发部门子 Agent，标签分域检索，显式兜底。 |
| [企业知识库运维实战手册：上线、验收、扛住生产](docs/enterprise-kb-ops-playbook.md) | 一手落地记录（本仓收录） | 2026 | 故事的另一半：三级部署验收（层指纹跨 daemon 不说谎）、2.1 万档积压的法医式清零、沙箱上线判据矩阵（嵌套虚拟化是一票否决项）、以及先于架构实测的路由经济学——无拥塞即无分流收益。 |

日期以来源发布为准；欢迎 PR 修正或补充——本节一次只长一条经过验证的条目。

<a id="routing"></a>

## 🧭 知识路由：素材 × 查询 → 架构

功能清单越长——多模态、图谱、工作流、skill、MCP、sandbox——企业反而越不知道该建什么。缺的不是能力，是选择逻辑。知识并不是齐整的"文档"，正确的架构取决于两个轴：素材**是什么**，查询**要干什么**。

| 素材 | 它的真实性质 | 典型查询 | 正确形态 |
| --- | --- | --- | --- |
| 财务/运营的电子表格 | 表格、带 schema、可计算 | "Q3 华东区合计多少？" | text-to-SQL 或语义层 + 代码执行——向量检索会摧毁数字语义 |
| 战略/HR 的 Word 与 PPT | 叙事性、政策性 | "差旅报销上限是多少？" | 经典 RAG；PPT 的瓶颈在解析 |
| 法务/工程的 PDF | 版式复杂、引用敏感 | "这条结论出自哪个条款？" | 高保真解析（MinerU / docling / PixelRAG）+ 强制引用 |
| 核心系统的 SQL 表 | 活数据，不是文档 | "当前库存多少？" | 原地查询 + 同步——永远不要"导入知识库" |
| 以上任何一种 | 时间敏感 | "截至现在？" | 带新鲜度 SLA 的增量同步，不是批量重嵌入 |

实践中站得住的五条（案例见[企业落地实践](#practices)）：

1. 从一个部门最高频的问题起步，而不是整个语料库。
2. 先给知识资产分类再选技术：叙事文档 / 表格 / 活数据。
3. 按查询类型路由：文字 → 检索；计算 → SQL 或代码执行；新鲜度 → 同步架构。
4. 分部门定制评测——文档问答看召回与引用忠实度，计算类看结果正确率，一把尺子量不了两者。
5. 治理决定成败：素材所有权、更新责任、权限边界——区分"落地"与"停在试点"的正是这些不性感的部分。

当前的几个浪潮正是市场在把这套路由内化：agentic RAG 把决策收进系统，决策层模型让每次路由调用变得廉价，skill 式 RAG 按素材类型挂接不同处理。


<a id="forms"></a>

## 🗂 知识形态：组织好的知识长什么样

上面的路由决定管线；这张表决定知识作为产物的形态。提炼自《[从 RAG 到知识编译](https://mp.weixin.qq.com/s/G5_XI7ZgCoyrfZGx6cEcow)》，完整论述与开放问题见 [docs/enterprise-kb-playbook.md](docs/enterprise-kb-playbook.md)。

| 形态 | 组织单元 | 适合 |
| --- | --- | --- |
| RAG | 检索证据 | 从大量资料中找到并综合信息 |
| FAQ | 问题 + 标准答案 | 稳定回答高频问题 |
| Wiki | 页面 + 内部链接 | 长期沉淀领域知识 |
| Graph | 实体 + 关系 | 探索对象之间的关联 |
| Tree | 父子主题 | 按主题逐级理解 |
| PageIndex | 长文档章节索引节点 | 定位复杂长文档中的信息 |
| MindMap | 中心主题 + 分支 | 快速把握知识整体结构 |
| Timeline | 时间 + 事件 | 理解演化与历史 |
| Skills | 任务说明 + 操作资源 | 支撑 Agent 复用操作知识 |
| PageCard | 页面摘要 + 链接 | 快速发现与筛选，不替代内容本身 |

按素材/任务优先生成的形态：

| 素材 / 任务 | 优先形态 |
| --- | --- |
| 产品帮助文档 | FAQ · RAG · Wiki |
| 架构文档 | Graph · Wiki · MindMap |
| 长研究报告 | PageIndex · RAG · PageCard |
| 行业知识 | Tree · Wiki · MindMap |
| 项目过程记录 | Timeline · Wiki · PageCard |
| SOP 与操作手册 | Skills · Wiki · FAQ |

多形态共存时应建立共享知识底座（Document / Content / Topic / Entity / Relation / Fact / Event / Page / Procedure 统一对象模型），而不是每种形态各自维护解析与溯源管线。

## 参与贡献

欢迎——见 **[CONTRIBUTING.md](CONTRIBUTING.md)**。项目收录改 `data/projects.json`；论文收录改上面章节；动态线索提 issue。

**利益披露：** 发起维护者是 [Tencent/WeKnora](https://github.com/Tencent/WeKnora) 的历史前 20 贡献者。WeKnora 按『知识库平台与产品』分类收录，与其他条目适用同一套公开标准——同样的门槛、同样的自动刷新、同样的除名规则。披露身份，而非隐瞒。

## Star 历史

[![Star History Chart](https://api.star-history.com/svg?repos=vicfei/Awesome-RAG-Frontier&type=Date)](https://star-history.com/#vicfei/Awesome-RAG-Frontier&Date)

## 许可证

[MIT](LICENSE)。精选内容本质是数据而非代码——随便复用，愿意的话回链一下。
