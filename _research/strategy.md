# Strategy — Mishkin 货银教材深读

## 1. 章节决策

教材原书 26+ 章太冗。深读包压成 **8 章**，每章对应一项"独立可用"的能力，串成一座从微观资产到宏观政策的能力金字塔。

| # | 主题 | 一行钩子 |
|---|---|---|
| ch1 | 为什么学货银：金融体系与你的生活 | 把"资金 → 项目"这条管道拆开看，理解为什么管道堵了你也要付代价。 |
| ch2 | 利率的本质：现值、风险结构、收益率曲线 | 利率不是数字，是时间 + 风险 + 期限的三维价格。 |
| ch3 | 资产价格与有效市场：理性预期、EMH 与行为金融的反击 | 你打不过市场——也不代表市场是对的。 |
| ch4 | 金融结构的经济学：逆向选择、道德风险、银行为何存在 | 信息不对称才是金融体系的根问题，所有制度都是它的副产品。 |
| ch5 | 银行业：资产负债表、流动性创造与 Diamond-Dybvig | 银行的本质：用短钱做长投——脆弱性是设计特性，不是 bug。 |
| ch6 | 货币供给与央行：基础货币、乘数、Fed 资产负债表 | 钱到底是谁造的——不是你想的那个答案。 |
| ch7 | 货币政策框架：工具、目标、Taylor 规则、零下限 | 央行只有几把工具，但每把工具都通过预期放大。 |
| ch8 | 危机与非常规政策：金融加速器、QE、教材没教完的事 | 标准模型在 2008 失灵了——你要看到框架的边界。 |

## 2. 引用白名单（仅这些可以出现在 §Citations）

| ID | 引用 | 类别 |
|---|---|---|
| W1 | Mishkin, F.S. *The Economics of Money, Banking, and Financial Markets*. Pearson. | 书评 |
| W2 | Diamond, D.W. & Dybvig, P.H. (1983). Bank Runs, Deposit Insurance, and Liquidity. JPE 91(3): 401–419. | 理论 |
| W3 | Akerlof, G.A. (1970). The Market for "Lemons". QJE 84(3): 488–500. | 理论 |
| W4 | Modigliani, F. & Miller, M.H. (1958). The Cost of Capital, Corporation Finance and the Theory of Investment. AER 48(3): 261–297. | 理论 |
| W5 | Friedman, M. & Schwartz, A.J. (1963). *A Monetary History of the United States, 1867–1960*. Princeton/NBER. | 实证 |
| W6 | Fama, E.F. (1970). Efficient Capital Markets: A Review of Theory and Empirical Work. JF 25(2): 383–417. | 理论 |
| W7 | Shiller, R.J. (2003). From Efficient Markets Theory to Behavioral Finance. JEP 17(1): 83–104. | 理论 |
| W8 | Taylor, J.B. (1993). Discretion versus Policy Rules in Practice. CRCS PP 39: 195–214. | 实证 |
| W9 | Bernanke, B.S. & Gertler, M. (1995). Inside the Black Box: The Credit Channel of Monetary Policy Transmission. JEP 9(4): 27–48. | 理论 |
| W10 | Bernanke, B.S., Gertler, M. & Gilchrist, S. (1999). The Financial Accelerator in a Quantitative Business Cycle Framework. *Handbook of Macroeconomics* Vol. 1C, Ch. 21. | 理论 |
| W11 | Bernanke, B.S. (2007). The Financial Accelerator and the Credit Channel. Federal Reserve speech. | 案例 |
| W12 | Bernanke, B.S. (2009). The Crisis and the Policy Response. LSE Stamp Lecture, Jan 13. | 案例 |
| W13 | Bernanke, B.S. (2009). Federal Reserve Policies to Ease Credit. NABE speech, Feb 18. | 案例 |
| W14 | Reinhart, C.M. & Rogoff, K.S. (2009). *This Time Is Different*. Princeton. | 案例 |
| W15 | Mishkin, F.S. (2011). Monetary Policy Strategy: Lessons from the Crisis. NBER WP 16755. | 实证 |
| W16 | Federal Reserve Board. Policy Rules and How Policymakers Use Them. federalreserve.gov. | 延伸 |
| W17 | Federal Reserve Bank of Richmond. Banks and Liquidity Creation: A Simple Exposition of the Diamond-Dybvig Model. *Economic Quarterly* (2007). | 延伸 |
| W18 | San Francisco Fed. What is Taylor's Rule? Doctor Econ 1998. | 延伸 |
| W19 | Federal Reserve History. The Great Recession and Its Aftermath. | 延伸 |
| W20 | Goodreads 评价合集. The Economics of Money, Banking and Financial Markets. | 书评 |

**硬规则**：每章 §Citations 列表条目必须从这张表抽取。无合适白名单条目则不放引用，绝不编造。

## 3. 各章引用映射 + 反思/Quiz 数量

| Ch | 适用引用 | 反思 # | Quiz # |
|---|---|---|---|
| ch1 | W1, W3, W4, W14, W19, W20 | 4 | 4 |
| ch2 | W1, W6, W8, W18 | 3 | 4 |
| ch3 | W1, W6, W7 | 4 | 4 |
| ch4 | W1, W3, W4, W20 | 4 | 5 |
| ch5 | W1, W2, W14, W17 | 5 | 5 |
| ch6 | W1, W5, W13, W19, W20 | 3 | 4 |
| ch7 | W1, W8, W15, W16, W18 | 4 | 5 |
| ch8 | W1, W9, W10, W11, W12, W13, W14, W15, W19, W20 | 5 | 5 |

## 4. 写作策略

- 语言：中文为主，技术词保留英文（adverse selection、Taylor rule 等）。
- 语调：直接挑战、第二人称。常用 pullbox.warn 反击读者直觉。
- 中国语境补充：每章给 1–2 个中国市场的对照例子（理财、城投、PSL、降准等），用 pullbox.note 标注"中国对照"。这是教材本身没有的视角，是这份深读包的独特价值。
- 不假设读者是经济学专业，但假设读者有耐心啃 60 分钟一章。
- 反思题必须分析性（"分析 X / 比较 Y / 论证 Z"），禁止"描述你的感受"。
- Quiz 多选题每题 4 选项（A/B/C/D），答案隐藏在 details.quiz 内。

## 5. 无 cohort

`--cohort` 未提供 → 跳过 §N+1 个性化段、跳过 P5 PII 处理、单层输出在根目录。

## 6. Agent 并行策略

- ch1 主线程写（baseline + voice anchor）。
- ch2–ch8 共 7 章。复杂度差异不大，每章一个 agent 并行（7 个 agent 同时跑），可控且最短路径。
- 所有 agent 输出后主线程 grep 检验：CSS 是否一致、引用号是否落在 W1–W20 内。
