# muse-launch-planner

> 在你花 3 个月埋头做产品之前，先帮你泼冷水、砍掉伪工作的 AI 商业落地教练。

[English README (README.md)](./README.md)

**`muse-launch-planner`** 是一个遵循标准 `SKILL.md` 规范的开源 AI 技能，把《每周工作4小时》（*The 4-Hour Workweek*）中的 **DEAL 框架**与**“缪斯（Muse）”三步法（选品 → 测试 → 缺席管理）**迁移到了 **2026 年的单人创业工作流**中。

和普通的“点子夸夸群”提示词不同，它采用**理性犀利、敢泼冷水 + 分步拆解教练风**：先帮你找出致命硬伤，禁止在卖出第一单之前做任何伪工作，给出带量化红绿灯的 7 天/30 天最小成本验证方案，并**默认附带可直接复制修改的落地页文案、测试帖、FAQ 与外包 SOP 雏形**。

## 核心特点

1. **先泼冷水再给方案**：按 4 个维度进行 1–5 分“缪斯”体检，明确给出 **Go / 调整定位 / 砍掉重来** 结论，并附带**60 天失败预演（Pre-Mortem）**。
2. **先精简再自动化（Elimination First）**：明确列出在拿到第一笔真实付费之前**严禁去做的事**（注册公司、做 Logo、搭完美官网、囤货等）。
3. **适配 2026 国内外双环境**：将原书中已停服/过时的工具（如 Skype、Elance、Alexa.com、CreateSpace、TrueCrypt）升级为 2026 年海内外平替，独立维护在 [`references/tools-2026.md`](./references/tools-2026.md) 中。
4. **默认输出可执行弹药**：每次完整规划默认附带落地页核心文案、冷启动测试短文案、常见异议 FAQ 及未来外包/AI 交接 SOP 雏形，使用人可自行决定是否采用或提出修改。
5. **快筛 / 完整双模式**：默认出完整 5 步方案；输入 **「只要快筛」** 即可只做 2 分钟可行性排雷。

## 实测对比案例

查看 [`examples/korea-quick-screen.md`](./examples/korea-quick-screen.md)：用同一个真实问题（*“27 年 3 月 TikTok 开放韩国市场，预算 3000 元有机会进入吗？”*），对比**未调用 Skill 的普通回答** vs. **调用 `muse-launch-planner` 快筛模式**的输出差异。

## 仓库结构

```text
muse-launch-planner/
├── SKILL.md                        # 核心技能指令与 YAML 元数据
├── references/
│   └── tools-2026.md               # 2026 国内外单人创业与轻资产工具对照表
├── examples/
│   └── korea-quick-screen.md       # 真实实测对比案例（TikTok 韩国站快筛）
├── README.md                       # 英文说明文档
├── README_zh.md                    # 中文说明文档
└── LICENSE                         # MIT 开源协议
```

## 快速上手

### 方式一：在支持 `SKILL.md` 的 Agent 工具中使用
将本仓库克隆到你的技能目录（如 `skills/muse-launch-planner/`）：

```bash
git clone https://github.com/lenecomeback-cmd/muse-launch-planner.git
```

或者直接将 `SKILL.md` 和 `references/tools-2026.md` 导入对应平台的 Skill 管理界面。

### 方式二：在 ChatGPT / Claude / Gemini 对话中直接粘贴使用
打开 [`SKILL.md`](./SKILL.md)，复制正文部分作为自定义指令 / 系统提示词即可使用；需要选工具时可搭配 [`references/tools-2026.md`](./references/tools-2026.md)。

## 使用示例

- **完整规划**：
  > 用 `muse-launch-planner` 帮我评估一个想法：面向国内自由设计师卖一套 99 元的 Notion 接单+财务管理模板，预算 500 元，你觉得能做吗？给我落地计划。
- **快筛排雷**：
  > 只要快筛：我想在海外做一款 AI 简历润色小工具，月订阅 \$19，启动预算 \$200。

## 致谢与协议

方法论灵感来源于 Timothy Ferriss 的《每周工作4小时》（*The 4-Hour Workweek*），本仓库所有流程、审查标准与工具清单均为针对 2026 年场景的原创提炼与适配。

采用 [MIT License](./LICENSE) 开源。
