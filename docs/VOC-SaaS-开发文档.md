# VOC 体系化赋能 SaaS 平台 — 产品开发文档

> 基于《VOC体系化赋能：从洞察到创新的用户价值实战》方法论，落地为可商用的 SaaS 产品。

---

## 一、产品定位

将 VOC（Voice of Customer，客户之声）从"声音采集工具"升级为"用户研究与商业决策的系统化平台"，覆盖 **收集 → 解码 → 框架 → 回应 → 转译 → 增长** 六步闭环。

目标用户：出海企业产品团队、用户研究团队、市场营销团队、客户体验（CX）团队。

---

## 二、核心方法论映射（VOC 1.0 → 3.0）

| 阶段 | 能力 | SaaS 模块 |
|------|------|-----------|
| VOC 1.0 信息归档 | 关键词标签、情感分类、词频统计 | 数据采集 + 标签管理 |
| VOC 2.0 结构化建模 | 分层语义结构、客户旅程映射、业务指标挂钩 | 语义分析引擎 + 旅程画布 |
| VOC 2.5 规模化发现 | Embedding 向量化、自动聚类、跨语言对齐 | AI 聚类引擎 |
| VOC 3.0 组织决策 | LLM 深度理解、Agent 任务调度、策略建议生成 | AI 洞察 Agent + 决策看板 |

---

## 三、系统架构概览

```
┌─────────────────────────────────────────────────────────┐
│                    前端 (Web Dashboard)                    │
│  数据看板 │ 解码工作台 │ 旅程画布 │ 回应中心 │ 增长追踪  │
└──────────────────────┬──────────────────────────────────┘
                       │ REST / WebSocket
┌──────────────────────▼──────────────────────────────────┐
│                   API Gateway (BFF)                       │
└──────────────────────┬──────────────────────────────────┘
        ┌──────────────┼──────────────────┐
        ▼              ▼                  ▼
┌──────────────┐ ┌───────────────┐ ┌──────────────────┐
│ 数据采集服务  │ │ 分析引擎服务   │ │ AI Agent 服务     │
│ (Collector)  │ │ (Analyzer)    │ │ (Insight Agent)  │
└──────┬───────┘ └───────┬───────┘ └────────┬─────────┘
       ▼                 ▼                   ▼
┌──────────────────────────────────────────────────────────┐
│              数据层 (PostgreSQL + Elasticsearch +          │
│              Vector DB + Object Storage)                  │
└──────────────────────────────────────────────────────────┘
```

---

## 四、功能模块详细设计

### 模块 1：多渠道数据采集服务 (Collector)

**对应方法论**：VOC 数据收集方式（直接 + 间接渠道）

#### 1.1 数据源接入

| 渠道类型 | 数据源 | 接入方式 |
|----------|--------|----------|
| 电商平台 | Amazon、Shopee、TikTok Shop | API / 爬虫适配器 |
| 应用商店 | Google Play、Apple App Store | API |
| 社交媒体 | TikTok、YouTube、Facebook、Instagram、小红书、抖音 | API / OAuth |
| 专业论坛 | Reddit、Discord | API |
| 客服系统 | Zendesk、ServiceNow、飞书工单 | Webhook / API |
| 主动收集 | 应用内反馈、问卷（Typeform/腾讯问卷） | SDK / Webhook |
| 视频内容 | TikTok、YouTube 视频评论 + 视频转文字 | ASR + API |

#### 1.2 数据模型（核心表）

```sql
-- VOC 原始数据表
CREATE TABLE voc_raw (
    voc_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,              -- 多租户
    source_platform VARCHAR(50) NOT NULL,        -- 来源平台
    source_url      TEXT,                        -- 原始链接
    username        VARCHAR(255),                -- 用户名（脱敏）
    post_date       TIMESTAMPTZ,                 -- 发布时间
    collect_date    TIMESTAMPTZ DEFAULT NOW(),   -- 采集时间
    content_type    VARCHAR(20) DEFAULT 'text',  -- text/video/image/audio
    raw_text        TEXT,                        -- 原始文本
    language        VARCHAR(10),                 -- 语言代码
    region          VARCHAR(10),                 -- 地区代码
    product_id      VARCHAR(100),                -- 关联产品
    rating          DECIMAL(2,1),                -- 评分（如有）
    metadata        JSONB,                       -- 扩展元数据（订单号、规格等）
    status          VARCHAR(20) DEFAULT 'pending' -- pending/processed/archived
);

-- 索引
CREATE INDEX idx_voc_tenant_platform ON voc_raw(tenant_id, source_platform);
CREATE INDEX idx_voc_post_date ON voc_raw(post_date);
CREATE INDEX idx_voc_product ON voc_raw(tenant_id, product_id);
```

#### 1.3 采集调度

- 使用消息队列（RabbitMQ/Kafka）解耦采集任务
- 每个数据源一个 Adapter，统一输出 `voc_raw` 格式
- 支持定时采集（Cron）和实时 Webhook 两种模式
- 视频内容通过 ASR（Whisper）转文字后入库
- 内置去重逻辑（基于 source_url + content hash）

---

### 模块 2：标签管理与编码系统 (Tag Engine)

**对应方法论**：VOC 1.0 标签化 + MECE 标签库管理

#### 2.1 三级标签体系

```
L1 业务维度标签（MECE）
├── 产品
│   ├── L2: 功能/性能/质量/设计/创新
│   │   ├── L3: 画质清晰度/夜视效果/防抖/...
├── 服务
│   ├── L2: 客服响应/问题解决/售后流程
├── 物流
│   ├── L2: 配送速度/包装质量/安装体验
├── 价格
│   ├── L2: 性价比/溢价感知/促销敏感
```

#### 2.2 标签数据模型

```sql
CREATE TABLE tag_taxonomy (
    tag_id      UUID PRIMARY KEY,
    tenant_id   UUID NOT NULL,
    parent_id   UUID REFERENCES tag_taxonomy(tag_id),
    tag_name    VARCHAR(100) NOT NULL,
    tag_level   INT NOT NULL,           -- 1/2/3
    tag_type    VARCHAR(30) NOT NULL,    -- sentiment/business/journey/scene
    is_auto     BOOLEAN DEFAULT FALSE,   -- AI自动发现的标签
    created_at  TIMESTAMPTZ DEFAULT NOW(),
    updated_at  TIMESTAMPTZ DEFAULT NOW()
);

-- VOC 与标签的关联（多对多）
CREATE TABLE voc_tags (
    voc_id      UUID REFERENCES voc_raw(voc_id),
    tag_id      UUID REFERENCES tag_taxonomy(tag_id),
    confidence  DECIMAL(3,2),           -- AI标注置信度
    source      VARCHAR(20),            -- manual/ai/rule
    PRIMARY KEY (voc_id, tag_id)
);
```

#### 2.3 标签能力

- 情感标签：正面/中性/负面 + 情感强度分（0-1）
- 声量标签：自动统计各标签出现频次
- 客户旅程标签：售前（认知/比较/决策）→ 售中（安装/使用/体验）→ 售后（客服/维修/退货）
- AI 自动发现新标签：基于聚类结果，发现未被覆盖的新兴主题
- 标签体系支持导出/导入，可对接飞书/钉钉工单系统

---

### 模块 3：三层解码分析引擎 (Decoder)

**对应方法论**：修辞层 → 语用层 → 文化层 分层解码

这是本平台的核心差异化能力，区别于传统 VOC 工具只做关键词统计。

#### 3.1 解码流水线

```
原始 VOC 文本
    │
    ▼
[预处理] 语言检测 → 翻译（可选）→ 清洗去噪
    │
    ▼
[修辞层分析]
  ├── 删除主观修饰词，保留核心实体与功能点
  ├── 实体锚点检测：情绪词删除后是否仍有信息量
  ├── 输出：feature_points[], sentiment_score, noise_flag
    │
    ▼
[语用层解码]
  ├── 行为路径识别：使用场景、触发条件、对比预期
  ├── 用户动机推断：控制权/安全感/效率/共创
  ├── 输出：motivations[], behavior_patterns[], use_context
    │
    ▼
[文化层溯源]
  ├── 文化符号匹配（基于文化敏感术语表）
  ├── 期待原型识别：用户对行业成熟度的假设
  ├── 输出：cultural_symbols[], cultural_archetype
    │
    ▼
[结构化输出] → 写入分析结果表
```

#### 3.2 分析结果数据模型

```sql
CREATE TABLE voc_analysis (
    analysis_id         UUID PRIMARY KEY,
    voc_id              UUID REFERENCES voc_raw(voc_id),
    tenant_id           UUID NOT NULL,

    -- 修辞层
    feature_points      JSONB,          -- ["夜视效果", "PTZ追踪", "防水"]
    entity_anchors      JSONB,          -- 核心实体
    noise_flag          BOOLEAN,        -- 是否为情绪噪音
    sentiment_score     DECIMAL(3,2),   -- -1.0 ~ 1.0

    -- 语用层
    motivations         JSONB,          -- ["控制权", "安全感", "效率"]
    behavior_patterns   JSONB,          -- ["跨品牌对比", "DIY安装", "多设备联动"]
    use_context         TEXT,           -- 使用场景描述

    -- 文化层
    cultural_symbols    JSONB,          -- ["DIY文化", "隐私焦虑", "品牌共创"]
    cultural_archetype  VARCHAR(100),   -- 文化原型

    -- 综合
    voc_tier            VARCHAR(20),    -- extreme/mixed/common（极端/权衡/共性）
    engagement_score    DECIMAL(3,2),   -- 参与度评分
    severity            VARCHAR(10),    -- low/medium/high/critical
    rice_score          DECIMAL(5,2),   -- RICE优先级分数

    analyzed_at         TIMESTAMPTZ DEFAULT NOW()
);
```

#### 3.3 噪音过滤规则

基于方法论中"短期情绪噪音 vs 长期价值信号"的区分：

| 维度 | 噪音特征 | 高价值特征 |
|------|----------|------------|
| 修辞层 | 删除情绪词后句子失去信息 | 删除情绪词后功能问题仍成立 |
| 语用层 | 无使用场景、无行为路径 | 有场景、触发条件、排查过程 |
| 文化层 | 无期待原型参照 | 有对标产品/行业成熟度假设 |
| 来源 | KOL商业合作、刷单 | 普通用户真实反馈 |
| 深度 | "不好用""太贵了"等笼统表达 | 带具体场景+痛点+潜在方案 |

#### 3.4 VOC 价值金字塔分类

系统自动将每条 VOC 归入三层：

```
        ┌─────────────┐
        │  极端边界     │  ← 少量但高创新价值
        │ (Extreme)    │     新品类/新场景信号
        ├─────────────┤
        │  权衡型       │  ← 映射真实决策逻辑
        │ (Mixed)      │     功能接受度验证
        ├─────────────┤
        │  大众共性     │  ← 普遍痛点/共性需求
        │ (Common)     │     基础优化优先级
        └─────────────┘
```

---

### 模块 4：文化敏感术语表 (Cultural Lexicon)

**对应方法论**：跨文化敏感词汇术语表 + 文化符号库

#### 4.1 术语表数据模型

```sql
CREATE TABLE cultural_lexicon (
    term_id     UUID PRIMARY KEY,
    tenant_id   UUID NOT NULL,
    term        VARCHAR(200) NOT NULL,      -- 术语
    language    VARCHAR(10) NOT NULL,        -- 语言
    region      VARCHAR(10),                 -- 地区
    category    VARCHAR(50),                 -- sensitivity/growth/taboo
    local_meaning   TEXT,                    -- 当地文化含义
    risk_level      VARCHAR(10),             -- low/medium/high
    examples        JSONB,                   -- 示例语境
    alternatives    JSONB,                   -- 推荐替代表达
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- 文化符号库
CREATE TABLE cultural_symbols (
    symbol_id       UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    symbol_name     VARCHAR(200),            -- 如 "DIY文化", "管家原型"
    archetype       VARCHAR(100),            -- 心理原型
    regions         JSONB,                   -- 适用地区
    description     TEXT,
    frequency       INT DEFAULT 0,           -- 出现频次
    sentiment_avg   DECIMAL(3,2),            -- 平均情感倾向
    last_seen       TIMESTAMPTZ
);
```

#### 4.2 内置术语示例

| 术语 | 中国含义 | 美国含义 | 风险等级 |
|------|----------|----------|----------|
| Smart（智能） | 高端、先进、AI能力强 | 可能隐含：自动决定、不可控、不透明 | medium |
| Simple（简单） | 简单 = 好 | Simple sometimes = limited | low |
| Sensitive（灵敏） | 灵敏 = 好 | 经常是负面含义 | high |
| Free（免费） | 吸引力 | What's the catch? 数据隐私担忧 | high |

---

### 模块 5：AI 聚类与向量化引擎 (Cluster Engine)

**对应方法论**：VOC 2.5 NLP + Embedding

#### 5.1 技术方案

```
VOC 文本 → 多语言 Embedding（multilingual-e5 / BGE-M3）
         → 存入 Vector DB（Milvus / Pgvector）
         → HDBSCAN 自动聚类
         → 簇标签由 LLM 自动命名
         → 人工审核确认
```

#### 5.2 关键能力

- 跨语言语义对齐：中/英/泰/葡/西/日/韩 统一向量空间
- 自动发现"结构之外的结构"：如"夜间误报链路"这类跨标签主题
- 聚类结果可视化：2D/3D 散点图，支持交互式探索
- 定期重跑机制：随新数据涌入，自动更新聚类结果

---

### 模块 6：客户旅程画布 (Journey Canvas)

**对应方法论**：客户旅程映射 + AIPL 断点识别

#### 6.1 旅程阶段定义

```
认知(Awareness) → 兴趣(Interest) → 购买(Purchase) → 使用(Loyalty)
     │                  │                 │                │
     ▼                  ▼                 ▼                ▼
  品牌认知           功能对比          安装/开箱        长期体验
  差异理解           场景匹配          首次设置          复购/推荐
  信息来源           价格评估          配件完整度        售后服务
```

#### 6.2 断点检测

系统自动从 VOC 中识别各阶段的"断点"：

| 阶段 | 典型断点 | VOC 信号 |
|------|----------|----------|
| 认知 | 产品差异认知不清 | "不知道和XX有什么区别" |
| 兴趣 | 关键决策指标不明确 | "主要看什么参数？" |
| 购买 | 安装不确定性 | "不知道我家能不能装" |
| 使用 | 功能不符预期 | "以为能XX，结果不行" |

#### 6.3 功能

- 可视化旅程画布，每个阶段展示 VOC 热力图
- 断点自动标注 + 改进建议生成
- 支持按产品线/地区/用户群切换视图
- VOC 可拖拽归类到旅程阶段

---

### 模块 7：VOC 驱动用户画像 (Persona Engine)

**对应方法论**：VOC 驱动的动态画像生成

#### 7.1 与传统画像的区别

| 维度 | 传统画像 | VOC 驱动画像 |
|------|----------|--------------|
| 数据基底 | 人口统计学 | 语言DNA（隐喻/修辞/文化符号） |
| 生成原理 | 行为聚类 | 心理原型提取 |
| 时效性 | 滞后 | 实时流解析 |
| 洞察深度 | 行为层 | 文化心理层 |

#### 7.2 画像数据模型

```sql
CREATE TABLE voc_personas (
    persona_id      UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    persona_name    VARCHAR(200),           -- 如 "系统优化型家庭安防用户"
    persona_name_en VARCHAR(200),           -- "Security System Optimizer"
    user_type       VARCHAR(100),           -- 用户类型
    tech_level      VARCHAR(20),            -- low/medium/high
    typical_scenes  JSONB,                  -- 典型使用场景
    psychological_archetype VARCHAR(200),   -- 心理原型
    cultural_archetype      VARCHAR(200),   -- 文化原型
    key_motivations JSONB,                  -- 核心动机
    key_behaviors   JSONB,                  -- 典型行为
    pain_points     JSONB,                  -- 核心痛点
    voc_count       INT,                    -- 关联VOC数量
    auto_generated  BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

#### 7.3 生成逻辑

1. 基于 `voc_analysis` 中的 motivations + behavior_patterns + cultural_symbols 进行聚类
2. LLM 为每个聚类生成结构化画像描述
3. 人工审核 + 微调
4. 画像随新 VOC 持续更新（增量学习）

---

### 模块 8：回应中心 (Response Hub)

**对应方法论**：反应性倾听四层回应 + 跨文化回应策略

#### 8.1 四层回应模板引擎

```
用户原文 → AI 自动生成四层回应草稿：

Layer 1 - 镜像：重复用户核心表述，确认听到
Layer 2 - 释义：用自己的话总结用户意思
Layer 3 - 核心信息：抓住背后动机
Layer 4 - 情绪标签：承认并映射用户情绪（含文化情境）
```

#### 8.2 功能

- AI 生成回应草稿，人工审核后发布
- 支持公开回复 + 私信跟进双通道
- 回应模板库：按平台/语言/文化分类
- 回应效果追踪：用户是否修改评分、后续互动
- 文化红线检查：回应内容自动检测敏感表达

---

### 模块 9：需求转译与优先级排序 (Translator)

**对应方法论**：VOC → 产品语言转译 + RICE 优先级模型

#### 9.1 转译流程

```
VOC 原始表达          →  核心体验概念      →  可衡量技术指标
"画面不稳"            →  稳定              →  防抖算法帧率偏移量
"扫得不干净"          →  干净              →  清扫覆盖率/边角残留率
"夜视噪点多"          →  可靠/看得清       →  夜视信噪比/识别距离
"连接老断"            →  连接稳定          →  断连率/重连时间
```

#### 9.2 RICE 优先级打分（三层解码映射）

```sql
CREATE TABLE opportunity_matrix (
    opportunity_id  UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    title           VARCHAR(500),
    description     TEXT,

    -- RICE 四维度
    reach           DECIMAL(5,2),   -- 语用层：场景规模 × 触发频率
    impact          DECIMAL(5,2),   -- 文化层：差异化与战略价值
    confidence      DECIMAL(5,2),   -- 修辞层：需求显性度（表达具体程度）
    effort          DECIMAL(5,2),   -- 开发/落地成本评估

    rice_score      DECIMAL(7,2) GENERATED ALWAYS AS
                    (reach * impact * confidence / NULLIF(effort, 0)) STORED,

    status          VARCHAR(20) DEFAULT 'identified',  -- identified/validated/in_backlog/shipped
    linked_voc_ids  JSONB,          -- 关联的VOC ID列表
    linked_persona  UUID,           -- 关联画像
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
```

#### 9.3 需求池管理

- 自动从 VOC 分析结果中提取候选需求
- 支持手动创建 + AI 推荐
- 需求卡片展示：关联 VOC 数量、用户画像、RICE 分数
- 可导出到 Jira / Linear / 飞书项目

---

### 模块 10：竞品 VOC 对比 (Competitor Bench)

**对应方法论**：竞品反馈 + 品类发展历史

#### 10.1 功能

- 采集竞品在各平台的 VOC 数据
- 竞品 vs 自身 VOC 对比看板：
  - 共性痛点（品类问题）vs 差异化痛点
  - 竞品已解决但自身未解决的问题 → "补课清单"
  - 自身独有优势 → "差异化资产"
- 品类 VOC 趋势时间线：用户痛点的演进轨迹
- 竞品情感分数对比、功能提及率对比

---

### 模块 11：闭环追踪与增长看板 (Growth Tracker)

**对应方法论**：VOC 闭环管理 + 商业转化

#### 11.1 闭环追踪表

```sql
CREATE TABLE voc_closure_tracking (
    tracking_id     UUID PRIMARY KEY,
    tenant_id       UUID NOT NULL,
    voc_id          UUID REFERENCES voc_raw(voc_id),
    core_demand     TEXT,                   -- 核心诉求
    response_date   DATE,                   -- 回应日期
    response_method VARCHAR(100),           -- 回应方式
    improvement     TEXT,                   -- 改进措施
    expected_date   DATE,                   -- 预计完成日
    verification_metrics JSONB,             -- 验证指标
    closure_status  VARCHAR(30),            -- responded/in_progress/shipped/verified
    final_result    JSONB,                  -- 最终验证结果
    business_impact JSONB,                  -- 商业影响（留存/评分/成本）
    owner_team      VARCHAR(100),           -- 归属团队
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

#### 11.2 增长看板指标

| 指标类别 | 具体指标 |
|----------|----------|
| VOC 健康度 | 正/负面比率趋势、情感分数变化、新兴主题数 |
| 闭环效率 | 平均响应时间、闭环率、改进采纳率 |
| 商业关联 | VOC 改进 vs 评分变化、VOC 改进 vs 退货率、口碑词频 vs 自然搜索量 |
| NPS 追踪 | NPS 分数趋势、推荐者/贬损者 VOC 特征对比 |
| 口碑飞轮 | 品牌搜索量变化、自然评论增速、"推荐"类关键词占比 |

---

### 模块 12：AI 洞察 Agent (Insight Agent)

**对应方法论**：VOC 3.0 组织决策阶段

#### 12.1 Agent 能力

```
用户提问（自然语言）
    │
    ▼
[意图识别] → 路由到对应分析任务
    │
    ├── "最近一个月安防摄像头的主要痛点是什么？"
    │   → 聚合分析 + 趋势对比 + 生成摘要
    │
    ├── "巴西市场用户对安装体验的反馈如何？"
    │   → 地区筛选 + 文化层解码 + 场景还原
    │
    ├── "和 Reolink 相比，我们的优劣势在哪？"
    │   → 竞品对比分析 + 差异化机会识别
    │
    └── "生成一份本月 VOC 洞察报告"
        → 自动汇总 + 图表生成 + 行动建议
```

#### 12.2 技术实现

- 基于 LLM（GPT-4 / Claude）+ RAG 架构
- 向量检索 VOC 数据 + 结构化查询数据库
- 支持多轮对话，逐步深入分析
- 输出格式：文本摘要 / 图表 / 结构化报告

---

## 五、研究债务审计功能

**对应方法论**：研究框架是对"研究债务"的一次审计

### 5.1 概念

研究债务 = 企业过去的研究结论和认知假设，随时间/用户/市场变化而过时、失效甚至误导的部分。

### 5.2 功能设计

- "公司假设"录入：团队可录入当前产品/市场的核心假设
- VOC 自动对账：系统持续将新 VOC 与已录入假设进行比对
- 偏差预警：当 VOC 信号与公司假设出现显著不一致时，触发预警
- 审计报告：并排展示"公司假设" vs "VOC 实际信号"，突出差异点

---

## 六、多租户与权限设计

```
租户 (Tenant)
├── 工作空间 (Workspace) — 按产品线/品牌划分
│   ├── 项目 (Project) — 按研究主题划分
│   │   ├── 数据源配置
│   │   ├── 标签体系
│   │   ├── 分析结果
│   │   └── 闭环追踪
│   └── ...
├── 成员管理
│   ├── Admin — 全部权限
│   ├── Analyst — 分析+标注+报告
│   ├── Responder — 回应中心权限
│   └── Viewer — 只读看板
└── 计费管理
```

---

## 七、技术栈建议

| 层级 | 技术选型 |
|------|----------|
| 前端 | React + TypeScript + Ant Design / Shadcn UI |
| BFF | Node.js (NestJS) 或 Python (FastAPI) |
| 数据采集 | Python + Scrapy/Playwright + Kafka |
| 分析引擎 | Python + LangChain + Hugging Face |
| LLM | OpenAI GPT-4 / Anthropic Claude / 本地部署 Qwen |
| Embedding | BGE-M3 / multilingual-e5-large |
| 向量数据库 | Pgvector (轻量) / Milvus (大规模) |
| 关系数据库 | PostgreSQL |
| 搜索引擎 | Elasticsearch |
| 消息队列 | Kafka / RabbitMQ |
| 对象存储 | S3 / MinIO（视频/音频/图片） |
| ASR | OpenAI Whisper |
| 部署 | Docker + Kubernetes |
| 监控 | Prometheus + Grafana |

---

## 八、MVP 分期规划

### Phase 1：数据基座（4-6周）
- 多渠道数据采集（Amazon + App Store + 应用内反馈）
- 基础标签体系 + 情感分析
- VOC 数据看板（列表 + 筛选 + 基础统计）
- 多租户 + 权限

### Phase 2：智能分析（6-8周）
- 三层解码引擎（LLM 驱动）
- Embedding 聚类 + 主题发现
- 客户旅程画布 + 断点检测
- 文化敏感术语表（内置 + 自定义）

### Phase 3：闭环增长（4-6周）
- 回应中心 + 四层回应模板
- 需求转译 + RICE 优先级矩阵
- 闭环追踪表
- 增长看板

### Phase 4：高级能力（6-8周）
- AI 洞察 Agent（自然语言问答）
- VOC 驱动用户画像自动生成
- 竞品 VOC 对比
- 研究债务审计
- 视频 VOC 分析（ASR + 画面理解）

---

## 九、关键 API 设计（核心接口）

```yaml
# 数据采集
POST   /api/v1/voc/collect          # 手动提交 VOC
POST   /api/v1/voc/import           # 批量导入（CSV/JSON）
GET    /api/v1/voc/sources           # 数据源列表
POST   /api/v1/voc/sources           # 配置新数据源

# 标签管理
GET    /api/v1/tags/taxonomy         # 获取标签树
POST   /api/v1/tags                  # 创建标签
PUT    /api/v1/tags/:id              # 更新标签
POST   /api/v1/voc/:id/tags          # 为 VOC 打标签

# 分析
POST   /api/v1/analysis/decode       # 触发三层解码
GET    /api/v1/analysis/clusters      # 获取聚类结果
GET    /api/v1/analysis/journey       # 获取旅程断点
GET    /api/v1/analysis/trends        # 趋势分析

# 画像
GET    /api/v1/personas               # 画像列表
POST   /api/v1/personas/generate      # 触发画像生成

# 回应
POST   /api/v1/responses/draft        # 生成回应草稿
POST   /api/v1/responses/publish      # 发布回应
GET    /api/v1/responses/tracking      # 回应效果追踪

# 需求管理
GET    /api/v1/opportunities           # 机会列表
POST   /api/v1/opportunities           # 创建机会
PUT    /api/v1/opportunities/:id/rice  # 更新 RICE 评分

# 闭环追踪
GET    /api/v1/closure                 # 闭环追踪列表
POST   /api/v1/closure                 # 创建追踪记录
PUT    /api/v1/closure/:id             # 更新状态

# AI Agent
POST   /api/v1/agent/ask              # 自然语言提问
POST   /api/v1/agent/report           # 生成洞察报告

# 竞品
GET    /api/v1/competitors             # 竞品列表
GET    /api/v1/competitors/compare     # 竞品对比分析
```

---

## 十、LLM Prompt 设计参考

### 三层解码 Prompt（核心）

```
Role: 专业的产品文化分析师
Background: 对产品反馈进行深度分析，借助三层解码框架（修辞层、语用层、文化层）
处理用户反馈，挖掘深层信息，形成可支持产品迭代的结构化结果。

Workflow:
1. 修辞层分析
   - 删除主观修饰词，保留名词性核心实体
   - 抽取具体功能点 → feature_points
   - 执行替换测试：删除情绪词后命题是否仍聚焦实体功能

2. 语用层解码
   - 基于核心实体和功能点，解码用户个体意图/动机
   - 识别行为模式 → behavior_patterns

3. 文化层溯源
   - 解读文化符号
   - 归纳集体心理原型

OutputFormat (JSON):
{
  "feature_points": [],
  "sentiment_score": 0.0,
  "noise_flag": false,
  "motivations": [],
  "behavior_patterns": [],
  "use_context": "",
  "cultural_symbols": [],
  "cultural_archetype": "",
  "voc_tier": "common|mixed|extreme",
  "severity": "low|medium|high|critical"
}
```

---

## 十一、商业模式建议

| 版本 | 目标用户 | 核心功能 | 定价参考 |
|------|----------|----------|----------|
| Free | 个人/小团队 | 500条VOC/月，基础标签+情感分析 | 免费 |
| Pro | 中小企业 | 5万条VOC/月，三层解码，旅程画布，回应中心 | ¥2,999/月 |
| Enterprise | 大型出海企业 | 无限VOC，AI Agent，竞品对比，私有部署 | 按需报价 |

按 VOC 处理量 + AI 分析调用次数 + 数据源数量 阶梯计费。

---

> 本文档基于《VOC体系化赋能：从洞察到创新的用户价值实战》(Hover Xiao, 2026.3.25) 的方法论框架，
> 将其核心理念转化为可实现的 SaaS 产品技术方案。
