# Women Decision Intelligence · 女性高成就者决策智库

🌐 **English / 双语总览** | **[🇨🇳 国内用户直达 · 支付宝 AI 付纯中文完整版（无需外币卡）](README_ZH.md)**

> **An AI agent skill for real-world decision support, built on panoramic life cases of women high-achievers.**
> 基于女性高成就者全景人生案例的 AI 决策智能 Skill：不默认男性成功路径可迁移，把生育窗口、照护责任、资本偏见、年龄与社会评价等女性特有结构性变量单独建模，输出严谨、可迁移、带风险边界的决策推演。

Works with **Claude / Claude Code, Antigravity, and any AI agent** that supports skill files.

---

## Start Free First · 先免费体验与自测（免登录 / 开源工具）

1. **Free Interactive Web Assessment · 免登录在线六维决策与现金跑道自测：**
   👉 **[Run the 3-Minute Interactive Assessment on UseTheLever](https://usethelever.com/wdi/)**（在线测算现金流安全垫、六维约束与红线预警，无需注册）
2. **Free Open-Source MCP Server (MIT) · 免费开源 MCP 决策引擎：**
   👉 **[`alicexixi85/wdi-decision-mcp` (MIT License)](https://github.com/alicexixi85/wdi-decision-mcp)**（零依赖本地 Python MCP Server，可在 Claude Desktop / Cursor / Antigravity 中直接调用确定性跑道压力测试与证据分级）
3. **Free Worksheet & Full Case Samples in This Repo · 本仓内置免费清单与完整样板：**
   - [7-Minute Six-Constraint Checklist · 中英双语六维约束清单](FREE-DECISION-CHECKLIST.md)
   - 完整人物与剧本样板：[Sara Blakely](cases/sara_blakely.yaml) · [董明珠](cases/dong_mingzhu.yaml) · [Career Transition 职业转轨](playbooks/career_transition.md) · [高薪高压 vs 稳定降薪决策卡](samples/decision_card_sample.md)

### Full Commercial Edition · 完整 75 文件离线智库包
需要完整 22 份全景女性案例库、7 套行动手册、20 套现实决策场景卡与 70 张地区制度事实卡，可按支付习惯任选入口：
- **🇨🇳 国内支付宝直接买断（纯中文国内版 v2.5，适配豆包 / DeepSeek / Kimi，无需外币卡）：** [**支付宝 AI 付 ·《辞职买房借钱怕吃亏？30秒算清退路》**](https://skillpay.alipay.com/public/junbo-skills)
- **🌍 海外美元购买（Gumroad · US$35 one-time）：** [Women's Decision Intelligence · US$35 one-time](https://dejunchen770231.gumroad.com/l/wdi-womens-decision-intelligence?utm_source=github&utm_medium=readme&utm_campaign=wdi_gumroad_launch_20261026)
- **Agensi：** [Women's Decision Intelligence on Agensi](https://agensi.io/creators/xixi)

---

## Why this exists · 为什么需要它

Traditional career and business decision models have three fatal flaws:

1. **Male-as-Default Bias（男性常模偏差）**：默认创业者拥有无休止的时间精力、默认没有无偿家务与生育哺乳负担、默认社会人脉网络与权力背书天然开放。
2. **Chicken-Soup Degeneration（女性主义口号化）**：把系统性困境降维成心理激励，既无操作抓手，又遮蔽真实的结构性成本。
3. **Context Flattening（商业成功单一化）**：把女性人生扁平化为"估值"或"融资额"，隐去关键决策背后的真实年龄、生育窗口、婚姻变故、老人照护、健康透支与终身代价。

**This skill's goal**: a decision intelligence system grounded in panoramic real-life cases of women, modeling women-specific structural variables explicitly — outputting rigorous, transferable strategy options with clear risk boundaries. Not success stories. Decision infrastructure.

---

## What's inside the full version · 完整版内容

| 模块 | 内容 | 规模 |
| --- | --- | --- |
| `SKILL.md` | Skill 主定义：触发条件、8 步决策工作流、核心防线原则 | 1 |
| 案例库 `cases/` | 女性全息案例 YAML 档案（公开事实 + 决策结构 + 可迁移性判定 + 证据分级） | 22 |
| `frameworks/` | 核心约束与推演理论模型（约束/人生阶段/资本/家庭/职业/可迁移性） | 6 |
| `categories/` | 8 大领域深度决策逻辑（创业/财富/投资/科技/媒体/消费/领导力/重构） | 8 |
| `playbooks/` | 场景化实操行动指南（转轨/创业/财富/重启/投资/IP/日常生活） | 7 |
| 双语决策场景卡 | 中英双语现实决策卡（工作、现金流、家庭、照护、债务、健康等场景） | 20 |
| 地区事实卡 | CN/US/UK/DE/FR 五地事实卡（来源标注、按需核查） | 70 |
| `decision_rules.md` | 严密推理逻辑与质检守则（推理铁律） | 1 |
| `evaluation/` | 验证基准：决策场景实测集 + 真实案例平行推演沙盘 | 100+ 题 |

每份案例档案统一包含 14 个结构化字段：身份、出身与起点、人生阶段、十维约束、职业与资本路径、关键决策（情境/备选项/风险/动因/结果）、失败、转折点、关系与权力、财富结构、可复用决策模式、反模式、三级可迁移性判定、信源与证据分级。

---

## Case library · 案例库（22）

| # | 人物 | 一句话标签 | 类型 |
| --- | --- | --- | --- |
| 1 | Sara Blakely | Spanx 创始人：5000 美元白手起家，零外部融资，100% 所有权 | 正面 |
| 2 | Estée Lauder（雅诗·兰黛） | 美妆帝国：线下触点式销售、品牌心智沉淀、家族传承 | 正面 |
| 3 | Oprah Winfrey（奥普拉） | 传媒帝国：极低起点逆袭，收回所有权，版权即权力 | 正面 |
| 4 | Melanie Perkins | Canva 创始人：澳洲年轻女性，经历 100+ 次 VC 拒绝，产品先行 | 正面 |
| 5 | Whitney Wolfe Herd | Bumble 创始人：职场危机后绝地反击，女性友好型社交产品 | 正面 |
| 6 | Rihanna（蕾哈娜） | Fenty Beauty：娱乐顶流向百亿实业跃迁，包容性美妆颠覆品类 | 正面 |
| 7 | Madam C.J. Walker | 首位非裔女性百万富翁：零资源起步，建立数万女性代理网络 | 正面 |
| 8 | Arianna Huffington | 55 岁创办赫芬顿邮报，严重倦怠后创立 Thrive Global | 正面 |
| 9 | 董明珠 | 格力：36 岁单亲妈妈南下做销售，销售回款铁律，权力掌控 | 正面 |
| 10 | 陶华碧 | 老干妈：42 岁不识字寡母起步，零负债、强现金流壁垒 | 正面 |
| 11 | 张茵 | 玖龙纸业：借款 3 万元起步，废纸原料控制，穿越周期 | 正面 |
| 12 | Diane Hendricks | ABC Supply：单亲妈妈起步，危机后独掌百亿集团 | 正面 |
| 13 | Cathie Wood（凯茜·伍德） | ARK Invest：58 岁遭遇职场瓶颈后创立，主题投资与极高争议 | 正面 |
| 14 | Muriel Siebert | 首位纽交所女性会员，单挑华尔街全男性封闭俱乐部 | 正面 |
| 15 | 李飞飞（Fei-Fei Li） | ImageNet：移民贫困起步，学术破局，斯坦福 AI 与创业 | 正面 |
| 16 | 苏姿丰（Lisa Su） | AMD CEO：半导体技术领袖，带领破产边缘的 AMD 逆风翻盘 | 正面 |
| 17 | Indra Nooyi | 百事 CEO：跨国巨头掌舵，传统母职期待与商业权力的撕扯代价 | 正面 |
| 18 | J.K. Rowling | 单亲贫困救济金起步，严格守住版权控制权实现财富跨越 | 正面 |
| 19 | 李子柒（Li Ziqi） | 农村低起点顶流：遭遇 MCN 股权与品牌控制权断裂、重组 | 正面 |
| 20 | Coco Chanel（可可·香奈儿） | 孤儿院底层起步，借力阶层网络重构女性服饰，品牌权力控制 | 正面 |
| 21 | 何巧女 | 东方园林疯狂加杠杆，PPP 概念陷阱导致债务崩塌 | 警示 |
| 22 | Elizabeth Holmes | Theranos 技术造神与欺诈，迎合权贵虚妄预期的代价 | 警示 |

> 案例覆盖不同年代、国别、阶层与资本路径，并刻意纳入反面警示案例——决策智库的价值一半在"什么路走得通"，一半在"什么坑不能踩"。

---

## Architecture · 六层决策架构

```
Layer 6: Decision Playbook（战略推演与选项沙盘 Option A/B/C）
Layer 5: Decision Comparison & Transferability（可迁移性矩阵）
Layer 4: Multi-Dimensional Case Retrieval（多维情境匹配）
Layer 3: Decision & Anti-Patterns（真实规律与致命陷阱提炼）
Layer 2: Female-Specific Constraint Model（女性特有约束建模）
Layer 1: Female Case Knowledge Base（全景真实人物 YAML 档案）
```

核心防线：**男性案例隔离原则**（不默认男性路径可迁移）· **反鸡汤协议**（禁空洞口号，只谈事实与权衡）· **证据分级与隐私克制**（事实/引言/分析/推论四级标注）

---

## Example prompts · 典型提问（完整版可直接这样问）

- *"我今年 38 岁，在传统大厂担任中层，有两个小孩需要照顾，手里有 100 万现金，想辞职做独立品牌但担心现金流和精力崩盘——历史上有相似处境的女性吗？"*
- *"45 岁遭遇职业断崖，如何在中年重新积累财富？有哪些真实女性走通过这条路？"*
- *"女性在科技和硬件领域融资，常被投资人问防御性问题（风险控制而非市场规模），如何破局？"*
- *"没有伴侣或家庭的资金人脉支持，白手起家有哪些真正被验证过的路径？"*

系统将启动 8 步工作流：情境参数提取 → 约束建模 → 案例检索 → 模式对照 → 可迁移性判定 → 多路径推演 → 风险边界 → 行动剧本。日常决策场景则按"30 秒判断 → 已知与未知 → 现实选项 → 72 小时行动 → 30 天复查"输出完整决策卡。

---

---

## Free 7-minute decision worksheet · 7分钟免费决策清单

[**Try the bilingual six-constraint checklist (free, no sign-in)**](FREE-DECISION-CHECKLIST.md) — Cash, time, care, safety, decision control, and institutional barriers. It includes a direct link to the $35 WDI product for readers who need the guided version.

[**免费试用中英双语六维约束清单**](FREE-DECISION-CHECKLIST.md)：检查现金、时间、照护、安全、实控权和制度门槛；需要完整引导时可从清单进入 WDI 付费商品。

---

## Samples · 免费样例

想先看看质量？仓库里留了 4 份完整样例，免费读：

- 案例样例：[Sara Blakely](cases/sara_blakely.yaml)、[董明珠](cases/dong_mingzhu.yaml)（完整版共 22 个案例）
- Playbook 样例：[Career Transition 职业转轨](playbooks/career_transition.md)（完整版共 7 个 playbooks + 框架与评测集）
- 决策卡样例：[高薪高压 vs 稳定降薪](samples/decision_card_sample.md)（完整版含 20 张双语决策场景卡 + 70 张地区事实卡）

喜欢这个质量？Gumroad 完整版 US$35 一次性购买：[立即查看 WDI](https://dejunchen770231.gumroad.com/l/wdi-womens-decision-intelligence?utm_source=github&utm_medium=readme&utm_campaign=wdi_gumroad_launch_20261026)；也可通过 [Agensi](https://agensi.io/creators/xixi) 购买。

## Get the full version · 购买完整版

- 🇨🇳 **[国内支付宝直接买断（纯中文国内版 v2.5）· 支付宝 AI 付 SkillPay 公开货架](https://skillpay.alipay.com/public/junbo-skills)**（搜索或进入货架选《辞职买房借钱怕吃亏？30秒算清退路》，适配豆包 / DeepSeek / Kimi 等国内 AI 工具）
- 🌍 **[Buy WDI on Gumroad — US$35 one-time](https://dejunchen770231.gumroad.com/l/wdi-womens-decision-intelligence?utm_source=github&utm_medium=readme&utm_campaign=wdi_gumroad_launch_20261026)** | Also available on [Agensi](https://agensi.io/creators/xixi).

一次性付费 · 含完整 75 文件离线包（22 案例库、6 框架、7 手册、20 套现实决策卡、25 例普通女性困境与 70 张地区事实卡）· 适用于豆包 / DeepSeek / Kimi / Claude / Cursor 及支持 Skill 规范的 AI 工具。

## License · 协议

© 2026 Dejun Chen (Xixi). **All rights reserved.** 本产品为付费商业产品，未经书面授权禁止复制、修改、分发与商用。详见 [LICENSE](LICENSE)。

---

*Built for women facing real decisions — not success stories, but decision infrastructure.* *为面临真实抉择的女性而建：不要成功学，要决策基础设施。*
