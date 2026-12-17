# Real-World Example: TikTok Shop Korea (Fast Triage Mode)

> A **Before vs. After** comparison showing how `muse-launch-planner` behaves differently from a standard AI chat on the exact same prompt.

[English Summary](#english-summary) | [中文实测原文整理](#中文实测原文整理)

---

## English Summary

**User Prompt (Fast Triage):**
> Quick screen: TikTok Shop is opening the Korea market in March 2027. Do I have a chance to enter? My budget is 3,000 RMB (~$410 USD), and I haven't decided what to sell or which role to play yet.

**Standard AI Response (Without Skill):**
- Gave a general market overview: advised against opening a store, suggested becoming an affiliate creator first, and listed "start warming up an account now" plus buying a second-hand phone and testing products.
- Ended politely with two open-ended questions.

**`muse-launch-planner` Response (With Skill — Fast Triage Mode):**
- **Blunt Verdict upfront**: **Kill** (opening a store on 3,000 RMB) / **Fix Positioning** (creator/affiliate = disguised time-for-money) / **Go** (standardized B2B "picks & shovels" service for incoming sellers).
- **Step 1 (Missing Boundary Check)**: Pinned down the 3 missing variables needed for a full plan: TMI (target monthly net profit), weekly time cap, and unfair advantages.
- **Step 2 (Scored Audit Matrix)**: Scored all 3 paths 1–5 across *Price & Margin*, *Founder Independence*, *Niche Accessibility*, and *One-Sentence Clarity*.
- **60-Day Failure Pre-Mortem**: Flagged 3 fatal risks with concrete guardrails (mistaking platform hype for personal edge, burning the 3,000 RMB before first payment, and falling into custom low-ticket client work).

**Follow-Up Inputs (Unlocking Full Plan):**
- Target net profit: 20,000+ RMB/month
- Time: 30 hrs/week during launch, 10 hrs/week maintenance
- Skills/assets: No Korean, no video editing, strong with AI tools, outdoor-gear supply chain in China
- Preferred path: **Path C (B2B picks & shovels)**

---

## 中文实测原文整理

### 测试输入
> 调用 `muse-launch-planner`，帮我快筛：27 年 3 月 TikTok 要开放韩国市场，我有机会进入吗？预算 3000 元人民币，但具体卖什么或者做成哪类市场参与者我还没想好。

### 对比：未调用 Skill 时的普通回答
- 正常分析 3000 元不适合开店，建议先做带货达人、花几百块搭环境养号、买二手工作机测品；
- 语气偏温和常规，没有给出评分裁决、反面死亡预演，也没有提醒“先收钱再买工具/手机”。

### 对比：调用 `muse-launch-planner`（快筛模式）后的输出

**快筛结论**：**Kill**（直接否定“3000 元做跨境卖家/开店”） / **Fix Positioning**（修正定位：只允许以“卖铲子/工具服务”或“极轻资产达人”切入）。

#### Step 1：边界缺口确认
1. **目标月净利润（TMI）**：稳定后每月净赚多少钱才算成功？
2. **时间上限**：启动期每周能投入多少小时？稳定后希望每周花多少小时维护？
3. **不公平优势（Unfair Advantage）**：会不会韩语、懂短视频剪辑/AI 工具、有没有当地朋友或国内供应链资源？

#### Step 2：Muse 可行性审计与裁决（满分 5 分）

| 评估维度 | 路径 A：开店卖货 | 路径 B：带货达人 / 联盟营销 | 路径 C：卖铲子（AI 韩语素材包 / 达人撮合） |
| :--- | :---: | :---: | :---: |
| 价格与利润率 | 1 / 5 | 3 / 5 | 4 / 5 |
| 创始人独立性 | 2 / 5 | 2 / 5 | 3 / 5（需产品化，否则变外包） |
| 细分人群可达性 | 1 / 5 | 3 / 5 | 4 / 5（精准触达首批招商卖家） |
| 一句话清晰度 | 2 / 5 | 3 / 5 | 5 / 5 |
| **裁决** | **Kill（立刻放弃）** | **Fix Positioning（谨慎可试）** | **Go（最符合 Muse 逻辑）** |

#### 60 天死亡验尸报告（Top 3 致命风险与防线）
1. **陷入“宏大叙事”陷阱，误把平台红利当个人红利**：防线是绝不碰囤货和重资产开店，只做不承担库存、物流和退货风险的轻资产环节。
2. **没有明确买家和付费意愿前，盲目烧钱“做准备”**：防线是先收钱/拿正反馈再买工具，3000 元中至少锁死 2000 元安全垫，测试预算严格卡在 500–1000 元内。
3. **沦为低单价、高沟通成本的“廉价劳动力”**：防线是标准化、产品化（一口价、固定交付物、不接受无限修改）。

#### 后续推进（补充约束后进入完整 5 步规划）
- 目标月净利：2 万元/月以上
- 时间：启动期 30 小时/周，稳定后 10 小时/周维护
- 不公平优势：不懂韩语和剪辑，但懂 AI 工具，有国内户外用品供应链资源
- 选定方向：**路径 C（卖铲子服务首批韩国站卖家）**
