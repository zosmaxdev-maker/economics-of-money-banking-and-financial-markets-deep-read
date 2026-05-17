# Mishkin《The Economics of Money, Banking and Financial Markets》深读包

8 章可自学的 HTML 教程，把 Mishkin 的标准货银教材（26+ 章）压成可用的能力金字塔。中文写作，对教材结论保持挑战姿态——不是替代教材，而是把骨架抓出来 + 把盲点暴露出来。

## 章节

| # | 文件 | 主题 | 一行钩子 |
|---|---|---|---|
| ★ | `index.html` | 能力金字塔 | 自评 + 学习路径 + 压力测试题（首页） |
| 📚 | `outline.html` | 章节地图 | 章节卡片 + 依赖关系 |
| 01 | `ch1-why-money-banking.html` | 为什么学货银 | 把"资金 → 项目"这条管道拆开看 |
| 02 | `ch2-interest-rates.html` | 利率的本质 | 时间 / 风险 / 期限的三维价格 |
| 03 | `ch3-asset-pricing-emh.html` | 资产价格 / EMH | 你打不过市场，也不代表市场是对的 |
| 04 | `ch4-financial-structure.html` | 金融结构 | 所有金融制度都是为信息不对称交的税 |
| 05 | `ch5-banking.html` | 银行业 | 脆弱性是设计特性 |
| 06 | `ch6-money-supply.html` | 货币供给 | 钱到底是谁造的 |
| 07 | `ch7-monetary-policy.html` | 货币政策 | 预期才是央行的杠杆 |
| 08 | `ch8-crisis-and-qe.html` | 危机与 QE | 标准模型的边界在哪 |

## 怎么用

1. **完全离线**：把整个文件夹下载到本地，双击 `index.html` 就能看。
2. **想给自己一个进度仪表盘**：从 `index.html` 进入，按页面里的 capability map 勾选已掌握的能力。
3. **想发布到自己的 GitHub Pages**：
   ```bash
   cd ~/deep-reads/the-economics-of-money-banking-and-financial-markets
   bash deploy.sh
   ```
   脚本会自动创建 repo、推送、开 Pages。HTML 内置 `noindex` meta + `robots.txt`，不会被搜索引擎收录——但仍是公开链接，请自行衡量。
4. **想在 Obsidian 里阅读**：把文件夹拖进 vault；Obsidian 的 HTML 阅读体验良好。

## 引用与延伸阅读

每章 §Citations 列了原始文献。所有引用来自一份 P0 阶段建立的"白名单"——20 篇核心文献（Diamond-Dybvig、Akerlof、Modigliani-Miller、Friedman-Schwartz、Fama、Shiller、Taylor、Bernanke 系列、Reinhart-Rogoff 等）。这份白名单的来源、详细解析和 URL 都在 `_research/sources.md`。

不在白名单里的文献，本深读包<strong>不引用</strong>——避免编造、避免炫学。如果你想往下扎，从 `_research/sources.md` 的 URL 入手。

## 关于"教材没教完的事"

这本教材本身是市场领导者，但有清晰局限（详见 ch8 §6）：

- 采用外生货币观，对内生货币 / 银行内生信用创造讨论薄弱（Schumpeter 所谓 "money theories of credit"）。
- Minsky 金融不稳定假说几乎不提。
- 对宏观审慎政策的讨论是 2008 之后补的，结构不深。
- 对中国 / 欧 / 日货币政策的覆盖不平衡，仍是 Fed-中心叙事。

这些都是本深读包的"反向价值"——读教材时，知道这些边界，比读完教材更重要。

## 不要做的事

- 把这份深读当成"读完教材"的替代品。它是骨架 + 反思工具，不是替代品。
- 把每章的"中国对照"黄色 pullbox 当成完整覆盖。它只是入口，自己得延伸。
- 把白名单当成"全部应该读的"。它只是这份深读包的引用约束，远不是货币与银行学的全部经典。

## 反馈

发现错误、不同意论点、想补充章节、或者通过压力测试题发现自己卡在哪一章了——欢迎在 GitHub Issues 或 PR 里说明（如果你把它发布到 GitHub）。

---

生成自 `book-to-deep-reads` skill。CSS 视觉基线锁定，所有章节 `<style>` 块 SHA-256 一致。未使用 `--cohort` 个性化——这是公开通用版本。
