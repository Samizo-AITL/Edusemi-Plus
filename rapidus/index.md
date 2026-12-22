---
layout: default
title: "📘 Rapidusと2nm技術の挑戦 / The Challenge of Rapidus and 2nm Technology"
---

# 📘 Rapidusと2nm技術の挑戦 / The Challenge of Rapidus and 2nm Technology

**技術実証から量産・事業化へ / From Technology Demonstration to Commercial Manufacturing**

**最終更新 / Last updated: 2026-12-23**

---

## 🔗 公式リンク / Official Links

| 言語 / Language | GitHub Pages 🌐 | GitHub 💻 |
|---|---|---|
| 🇯🇵 日本語 / Japanese | [![GitHub Pages JP](https://img.shields.io/badge/GitHub%20Pages-日本語版-brightgreen?logo=github)](https://samizo-aitl.github.io/Edusemi-Plus/rapidus/) | [![GitHub Repo JP](https://img.shields.io/badge/GitHub-日本語版-blue?logo=github)](https://github.com/Samizo-AITL/Edusemi-Plus/tree/main/rapidus) |

- [Rapidus 公式サイト / Corporate website](https://www.rapidus.inc/)

---

## 🏁 概要 / Overview

**🇯🇵 JP:**  
2025年7月18日、Rapidusは北海道千歳市の製造拠点 **IIM-1（Innovative Integration for Manufacturing）** において、2nm世代のGAAトランジスタの試作と電気特性の確認を発表しました。IBMとの共同開発を基盤とする国内先端ロジック製造の重要な成果です。[1], [2], [3]

ただし、トランジスタの電気特性確認は、顧客向けSoCの動作検証、量産歩留まりの確立、商用出荷とは異なります。2026年は、設計環境、製造運用、解析・後工程、顧客エコシステムを整備する段階です。2026年12月3日の公式見解では、**2027年度後半の量産開始目標**を維持しています。[4]

**🇺🇸 EN:**  
On July 18, 2025, Rapidus announced the fabrication and initial electrical characterization of prototype 2nm-generation GAA transistors at its IIM-1 fab in Chitose, Hokkaido. This is a major domestic manufacturing milestone based on joint development with IBM.[3]

Device characterization is distinct from validating a customer's SoC, establishing production yield, or shipping commercial products. In 2026, the focus is on design enablement, manufacturing operations, analysis and packaging, and the customer ecosystem. The company's December 3, 2026 statement maintains its target of starting mass production in the second half of FY2027.[4]

---

## 🧪 技術的背景 / Technical Background: 2nm & GAAFET

**🇯🇵 JP:**
- **FinFET**：フィン状チャネルの三面をゲートで制御する構造。
- **GAAFET（ナノシート型）**：積層したシート状チャネルをゲートで囲み、短チャネル効果を抑制する。シート幅の調整による駆動力と面積の最適化も可能。
- **EUV（極端紫外線露光）**：微細パターン形成の中核技術。確率的欠陥やパターンばらつきの管理が必要。
- IBMは2021年に2nm世代のナノシート試作チップを発表し、2022年12月にRapidusと共同開発提携を締結した。[1], [2]
- 2nmはプロセス世代の名称であり、実際のゲート長が一律2nmという意味ではない。

**🇺🇸 EN:**
- **FinFET:** controls a fin-shaped channel from three sides.
- **Nanosheet GAAFET:** surrounds stacked sheet-shaped channels, improving electrostatic control. Nanosheet width offers another degree of freedom for drive-current and area optimization.
- **EUV:** enables fine patterning; stochastic defects and pattern variation must be controlled.
- IBM demonstrated its 2nm-generation nanosheet test chip in 2021 and agreed to joint development with Rapidus in December 2022.[1], [2]
- “2nm” denotes a technology generation, not a universal physical gate length.

---

## 📊 先端ノード比較 / Advanced Node Comparison

| ノード / Node | 構造 / Structure | 代表例 / Examples | 2026年12月時点 / Status as of Dec. 2026 |
|---|---|---|---|
| 5nm級 / class | FinFET | TSMC N5, Samsung 5nm | 成熟した量産世代 / Established production generation |
| 3nm級 / class | FinFET または GAA / or GAA | TSMC N3, Samsung SF3 | 構造選択が分岐 / Different transistor architectures in production |
| 2nm級 / class | Nanosheet GAA | TSMC N2, Samsung SF2 | 各社公表では2025年に量産開始 / Both report production started in 2025 [13], [14] |
| 2nm級 / class | Nanosheet GAA | Rapidus IIM-1 | 2025年に試作・電気特性確認、2027年度後半の量産開始目標 / Device milestone in 2025; H2 FY2027 production target [3], [4] |
| 18A級 / class | RibbonFET (GAA) + PowerVia | Intel 18A | 2025年生産開始、2026年12月に量産中と公表 / Entered production in 2025; high-volume production reported in Dec. 2026 [15], [16], [23] |
| 14A級 / class | 改良型GAA / Advanced GAA | Intel 14A, TSMC A14 | IntelはPDK 0.9提供を公表、TSMCは2028年量産計画 / Intel reports PDK 0.9 release; TSMC targets 2028 production [15], [16], [17] |
| 将来世代 / Future | CFET (Complementary FET) | imec 等 / others | nMOSとpMOSを上下積層する研究段階 / Research into vertically stacked nMOS and pMOS [18] |

**注 / Note:** ノード名だけでは性能・電力・密度・歩留まりを比較できません。裏面電源供給（BSPDN）は配線技術であり、CFETとは別の技術軸です。14A/A14はCFET採用を意味しません。  
Node names alone do not establish equivalent performance, power, density, or yield. Backside power delivery is distinct from CFET device integration; 14A/A14 does not imply CFET.

📎 **関連教材 / Related Material:**
- [Edusemi-v4x 特別編：FinFETとGAAFETの構造比較](https://github.com/Samizo-AITL/Edusemi-v4x/tree/main/f_chapter1_finfet_gaa)
- [CFET構造と課題（appendixf1_04_cfet.md）](https://github.com/Samizo-AITL/Edusemi-v4x/blob/main/f_chapter1_finfet_gaa/appendixf1_04_cfet.md)

---

## 🗓️ 年表 / Timeline

| 年月 / Date | 出来事 / Event |
|---|---|
| 2021-05 | IBMが2nm世代試作チップを発表 / IBM demonstrates its 2nm-generation test chip [1] |
| 2022-12 | IBMとRapidusが共同開発提携 / Joint development partnership [2] |
| 2023–2024 | IIM-1着工、クリーンルーム整備、EUV装置搬入 / Fab construction, cleanroom setup and EUV equipment delivery [3] |
| 2024-06 | IBMとの協業をチップレットパッケージへ拡大 / IBM collaboration expanded to chiplet packaging [5] |
| 2025-04 | IIM-1でEUV露光に成功 / Successful EUV exposure at IIM-1 [3] |
| 2025-07 | 2nm GAA試作・電気特性確認 / Initial GAA device characterization [3] |
| 2025-12 | Raadsツール群発表、先行評価用PDKリリース（業界報道） / Raads tool announcement; early PDK release (trade report) [6], [22] |
| 2026-02 | 政府・民間の出資 / Government and private-sector investment [8] |
| 2026-04 | 解析センターとRCS開所、研究開発追加支援 / Analysis Center and RCS opened; additional R&D support [9], [10] |
| 2026-06 | 政府がIPA経由で追加出資 / Additional government equity via IPA [8] |
| 2026-07 | CadenceとAI設計支援で協業 / Cadence collaboration on agentic AI design [11] |
| 2026-10-05 | Rapidus CORE発表、設計支援17社 / CORE launched with 17 design associates [12] |
| 2026-12-03 | 量産に関する一部報道と公式見解 / Production reports and company clarification [4], [19] |
| 2026-12-08 | COREを5カテゴリー・37社へ拡充 / CORE expands to five categories and 37 companies [20] |
| 2026-12-09 | Rapidus DREAM発表 / DREAM announced [21] |
| 2026年度 / FY2026 | PDK整備・Raads順次提供計画 / Planned PDK enablement and phased Raads rollout [6], [7] |
| 2027年度後半 / H2 FY2027 | 2nm量産開始の公式目標 / Official target for starting 2nm mass production [4] |

---

## 🧩 設計環境 / Design Enablement: PDK, Raads & CORE

### PDKと顧客設計 / PDK and Customer Design

**🇯🇵 JP:**  
PDK（Process Design Kit）は、製造プロセスを設計者に提供するインターフェースです。素子モデル（SPICE）、設計ルール（DRC）、寄生抽出（PEX）、LVS検証などを支え、標準セル・SRAM・各種IPやEDA設計フローと組み合わせて使用します。

経産省の2026年10月19日財政投融資分科会提出資料では2025年度に先行評価用PDK、2026年度にPDKの提供が位置づけられています。2025年12月の先行評価版リリースは業界報道にも記載されています。[7], [22] ただし、先行評価版、顧客向け提供、量産認定版は区別すべきであり、全顧客向けの正式版提供完了や全IPの認定完了は本稿で確認できていません。

**🇺🇸 EN:**  
A PDK connects the process to chip design through device models, design rules, parasitic extraction, and layout verification. It works with standard cells, SRAM, IP and EDA flows. METI's October 19, 2026 financing roadmap distinguishes an early evaluation kit in FY2025 from a further PDK release in FY2026. Trade coverage reports an early evaluation release in December 2025.[7], [22] This is not confirmation of general availability, production qualification, or complete IP readiness.

### Raads：AI設計支援 / AI Design Enablement

**🇯🇵 JP:**  
2025年12月17日に発表されたRaadsは、従来のAI-Assistedから **Rapidus AI-Agentic Design Solution** へ発展する構想です。Raads GeneratorのRTL生成、Raads PredictorのPPA予測・物理設計支援などを、既存EDAやPDK、リファレンスフローと組み合わせ、2026年度から順次提供する計画です。2026年7月にはCadenceとのAIエージェント連携も発表されました。[6], [11]

**🇺🇸 EN:**  
Raads is evolving toward agent-based design assistance. Its announced tools include RTL generation and PPA prediction with physical-design assistance. The rollout is planned to begin during FY2026 alongside existing EDA tools, PDKs and reference flows. The July 2026 Cadence collaboration extends this approach.[6], [11] These announcements describe intended capabilities, not verified design productivity for every customer.

### Rapidus CORE：協業エコシステム / Partner Ecosystem

2026年10月5日に発表、12月8日に5分野・37社へ拡充された **Rapidus Collaborative Open Rapid Ecosystem（CORE）** は、顧客設計から製造・実装までの協業基盤です。[12], [20]  
Announced on October 5 and expanded on December 8, CORE brings together 37 associate companies across five areas.

| 分野 / Category | 役割 / Role | 参画例 / Examples |
|---|---|---|
| Design Solution | 設計サービス / Design services | eInfochips, Virtusa |
| IP | 再利用可能な回路資産 / Reusable circuit IP | Arm, MIPS, Analog Bits |
| EDA | 設計・検証ツール / Design and verification tools | Cadence, Siemens, Synopsys, Keysight |
| Cloud | クラウド設計環境 / Cloud design infrastructure | AWS, Microsoft |
| Chiplet Solution | 実装・接続・テスト / Package integration and test | Advantest, Kyocera, Seiko Epson, Zuken |

参画企業数は量産顧客数や受注件数を意味しません。  
Associate membership does not establish the number of volume customers or orders.

---

## 🏭 製造・後工程 / Manufacturing & Packaging

| 基盤 / Platform | 技術的役割 / Technical Role | 発表・進捗 / Status |
|---|---|---|
| **IIM-1** | 2nm GAA、EUV、前工程 / Front-end processing | 2025年にデバイス試作 / Device prototypes in 2025 [3] |
| **RUMS** (Rapid and Unified Manufacturing Service) | 全面枚葉処理、設計から製造・実装の短TAT化 / Single-wafer processing and reduced end-to-end turnaround | サービス構築中 / Under development [3], [6] |
| **Rapidus DREAM** (Digital Reinvention Engine for Autonomous Manufacturing) | 製造シミュレーション、デジタルツイン、AIによる条件最適化 / Virtual simulation and AI-assisted process optimization | 2026-12-09発表 / Announced [21] |
| **解析センター / Analysis Center** | 物理・化学分析、電気特性、信頼性試験 / Physical and chemical analysis, electrical and reliability testing | 2026-04-11開所 / Opened [9] |
| **RCS** (Rapidus Chiplet Solutions) | 先端後工程、RDLインターポーザー、チップレット実装 / Advanced packaging R&D | 2026-04-11開所、600mm角RDLパネル試作実績 / Opened; 600 mm square RDL panel prototyped [9] |

**🇯🇵 JP:**  
RUMSはウェーハ単位の制御やデータ収集により、改善サイクルの高速化とTAT（Turnaround Time）の短縮を目指します。DREAMは実ファブのデータを仮想モデルへ戻し、設計・製造条件や工場運用を仮想環境で検証する仕組みです。両者の効果は、実生産での歩留まり、スループット、コスト、再現性の評価を要します。

RCSはセイコーエプソン千歳事業所内の後工程研究開発拠点です。前工程の2nm CMOSを、チップレットや先端パッケージによるシステム集積につなぐ役割を担います。研究拠点の開所は、商用パッケージ量産の開始とは異なります。

**🇺🇸 EN:**  
RUMS aims to reduce turnaround through wafer-level control and data collection. DREAM links factory data to virtual models for testing design choices, process settings and fab operations. Production yield, throughput, cost and repeatability remain essential validation criteria. RCS, located at Seiko Epson's Chitose site, extends the development effort into chiplet-based system integration. Opening an R&D facility is not equivalent to commercial packaging production.

### 技術体系の概念図 / Conceptual Technology Map

~~~text
Customer specification / 顧客要求
              |
   CORE: Design / IP / EDA / Cloud / Chiplet
              |
   Raads + PDK + EDA reference flow
              |
      DTCO / Verification
              |
    RUMS: Manufacturing service
              |
      IIM-1 -----> RCS -----> Product
        ^ |
        | v
      DREAM / Analysis feedback
~~~

※ 教材用概念図。公式組織図ではなく、設計・前工程・後工程・解析の相互関係を簡略化したもの。DREAMの公式発表は主にIIM-1を対象とし、RCSとの完全統合を示すものではありません。  
Educational schematic, not an official architecture or evidence of full integration. The announced DREAM platform focuses on IIM-1.

---

## 📈 量産ロードマップ / Production Roadmap

| 区分 / Classification | 時期 / Timing | 内容 / Meaning |
|---|---|---|
| 公表済み成果 / Demonstrated | 2025-07 | 2nm GAA素子の電気特性確認 / Electrical characterization [3] |
| 開発計画 / Development plan | FY2026 | PDK・IP・試作・製造条件の整備 / Design and process readiness [7] |
| 公式目標 / Official target | H2 FY2027（2027-10〜2028-03） | 2nm量産開始を目指す / Targeted start of 2nm mass production [4] |
| 報道 / Media report | FY2028以降（2028-04以降） | 一部の高要求製品の量産時期が遅れるとの報道 / Certain demanding products reported to start later [19] |

**🇯🇵 JP:**  
2026年12月3日、Reutersは顧客の要求高度化に伴い、一部製品の量産が2029年3月期以降になると報じました。一方、同日のRapidus公式声明は、量産時期に関する当該報道は自社発表ではないとし、2027年度後半の量産開始目標を維持しています。[4], [19]

したがって、全製品の一律延期とも、全製品の予定どおりの量産とも断定できません。具体的な製品別量産時期、顧客、出荷量、認定歩留まりは公開情報で確認する必要があります。

**🇺🇸 EN:**  
On December 3, 2026, Reuters reported that some more demanding products would enter production in the fiscal year ending March 2029 or later. On the same date, Rapidus stated that the reports were not its own announcement and maintained its H2 FY2027 production-start target.[4], [19] Neither a universal delay nor an on-time ramp for every product is established. Product-specific schedules, customers, volumes and qualified yields require separate confirmation.

---

## ⚙️ 量産成立に向けた技術課題 / Technical Challenges for Volume Manufacturing

以下は先端ファウンドリ一般の工学的評価項目であり、Rapidusで個々の問題が発生したと断定するものではありません。  
These are general advanced-foundry engineering criteria, not claims of specific failures at Rapidus.

| 技術領域 / Domain | 評価項目 / Evaluation Criteria |
|---|---|
| Device | Vthばらつき、ナノシート厚・幅、接触抵抗 / Threshold variation, sheet geometry, contact resistance |
| Lithography & Process | EUV確率的欠陥、CD・Overlay、工程再現性 / Stochastic defects, critical dimensions, overlay, repeatability |
| Interconnect | 配線RC、EM、誘電膜信頼性 / Wiring RC, electromigration, dielectric reliability |
| Circuit & Design | SPICEモデル整合、SRAM最低動作電圧、PPA、DTCO、サインオフ / Model correlation, SRAM Vmin, PPA, co-optimization, sign-off |
| Yield & Reliability | 欠陥密度、良品率、経時劣化、製品認定 / Defect density, yield, aging, product qualification |
| Manufacturing | TAT、装置稼働率、WPH、ウェーハコスト / Turnaround, equipment utilization, wafers per hour, wafer cost |
| Packaging | 接合歩留まり、熱、反り、KGD・テスト / Bond yield, thermal behavior, warpage, known-good die and testing |
| Business | 顧客採用、量産能力、継続投資、収益性 / Customer adoption, capacity, sustained investment, profitability |

**ポイント / Key Point:**  
短TATと高スループットは同じ指標ではありません。素子の動作、回路の動作、製品認定、経済的に持続可能な量産を区別して評価することが重要です。  
Short turnaround and high throughput are different metrics. Evaluate device functionality, circuit operation, product qualification and economically sustainable production as distinct milestones.

---

## 🌏 戦略的意義 / Strategic Significance

**🇯🇵 JP:**
- 先端ロジックの国内製造基盤を再構築し、供給網の強靱化と選択肢の拡大を目指す。
- IBM・imecなどとの国際協業、NEDOのポスト5G研究開発事業、経産省・IPAによる支援を組み合わせる。
- 2026年2月に政府1,000億円・民間等1,676億円の出資、6月に政府1,500億円の追加出資が公表された。4月には前・後工程の2026年度研究開発支援上限6,315億円が承認された。[8], [10]
- 2026年10月の経産省資料では、2027年度以降に合計4,000億円の産業投資を要求する方針が示された。毎年度の承認を前提とする計画であり、実行済み出資とは区別する。[7]
- 国家支援は事業化を後押しするが、量産技術の完成、顧客獲得、採算性を保証するものではない。

**🇺🇸 EN:**
- Rebuild domestic advanced logic manufacturing and diversify semiconductor supply chains.
- Combine international research collaboration with the NEDO post-5G program and METI/IPA support.
- Authorities reported February 2026 equity contributions of ¥100 billion from the government and ¥167.6 billion from other investors, followed by ¥150 billion in additional government equity in June. The April approval set an FY2026 R&D support ceiling of ¥631.5 billion for front-end and back-end development.[8], [10]
- In October 2026, METI outlined a request for ¥400 billion in further industrial investment from FY2027 onward, subject to annual approval. It is not an executed investment.[7]
- Public support enables commercialization efforts but does not guarantee technical readiness, demand, or profitability.

---

## 🎓 教材としての意義 / Educational Value

**🇯🇵 JP:**
- FinFET、GAAFET、CFETの構造・設計・製造課題の比較。
- 素子試作、PDK、顧客テープアウト、製品認定、量産の段階的理解。
- DTCO、AI設計支援、デジタルツイン、チップレットの相互作用。
- 技術移転と産業政策、短TATとファウンドリの事業成立条件の分析。

**🇺🇸 EN:**
- Compare FinFET, GAAFET and CFET structures and integration challenges.
- Distinguish device prototypes, PDKs, customer tape-outs, qualification and volume production.
- Study interactions among DTCO, AI design, digital twins and chiplets.
- Analyze technology transfer, industrial policy, turnaround and foundry economics.

---

## 📚 出典 / References

公式発表・政府資料を優先し、報道は別記しています。将来計画は2026年12月23日時点の情報であり、実績を意味しません。  
Primary company and government sources are prioritized; reporting is identified separately. Forward-looking plans are not completed milestones.

### 公式・一次資料 / Primary Sources

- [1. IBM Research — 2nm test chip, 2021-05-06][1]
- [2. Rapidus & IBM — Joint development, 2022-12-13][2]
- [3. Rapidus — 2nm GAA device milestone, 2025-07-18][3]
- [4. Rapidus — 量産報道についての公式見解, 2026-12-03][4]
- [5. Rapidus & IBM — Chiplet packaging partnership, 2024-06-04][5]
- [6. Rapidus — Raads design tools, 2025-12-17][6]
- [7. METI — 財政投融資分科会提出資料（2026-10-19、資金計画 p.24）][7]
- 8. METI — 出資に関する会見 [2026-02-27][8] / [2026-06-05](https://www.meti.go.jp/speeches/kaiken/2026/20260605001.html)
- [9. Rapidus — Analysis Center and RCS, 2026-04-11][9]
- [10. METI — 追加研究開発支援, 2026-04-11][10]
- [11. Rapidus — Cadence AI design partnership, 2026-07-17][11]
- [12. Rapidus — CORE launch, 2026-10-05][12]
- [13. TSMC — N2 process][13]
- [14. Samsung Foundry — Logic node technology][14]
- [15. Intel — 18A production and 14A PDK progress, 2026-12-03][15]
- [16. Intel Foundry — Process technology][16]
- [17. TSMC — A14 development and production roadmap][17]
- [18. imec — Functional CFET research, 2024-06-18][18]
- [20. Rapidus — CORE expansion, 2026-12-08][20]
- [21. Rapidus — DREAM platform, 2026-12-09][21]
- [23. Intel — Process milestones at VLSI Symposium, 2026-06-16][23]

### 報道 / Media Reports

- [19. Reuters — Product-specific production schedule report, 2026-12-03][19]
- [22. EE Times Japan — PDK and investment progress, 2026-10-20][22]

[1]: https://research.ibm.com/blog/2-nm-chip
[2]: https://www.rapidus.inc/en/news_topics/information/ibm-and-rapidus-form-strategic-partnership-to-build-advanced-semiconductor-technology-and-ecosystem-in-japan/
[3]: https://www.rapidus.inc/en/news_topics/news-info/rapidus-achieves-significant-milestone-at-its-state-of-the-art-foundry-with-prototyping-of-leading-edge-2nm-gaa-transistors/
[4]: https://www.rapidus.inc/news_topics/news-info/20261203-2/
[5]: https://www.rapidus.inc/news_topics/information/rapidus-and-ibm-expand-collaboration-to-chiplet-packaging/
[6]: https://www.rapidus.inc/news_topics/information/rapidus-unveils-new-ai-design-tools-for-advanced-semiconductor-manufacturing/
[7]: https://www.mof.go.jp/about_mof/councils/fiscal_system_council/sub-of_filp/proceedings/material/zaitoa20261019/zaito20261019_05.pdf#page=25
[8]: https://www.meti.go.jp/speeches/kaiken/2025/20260227001.html
[9]: https://www.rapidus.inc/en/news_topics/news-info/rapidus-opens-analysis-center-and-rapidus-chiplet-solutions/
[10]: https://www.meti.go.jp/policy/mono_info_service/joho/post5g/pdf/260411_results_stagegate.pdf
[11]: https://www.rapidus.inc/news_topics/news-info/20260717-3/
[12]: https://www.rapidus.inc/news_topics/information/20261005-2/
[13]: https://www.tsmc.com/english/dedicatedFoundry/technology/logic/l_2nm
[14]: https://semiconductor.samsung.com/foundry/process-technology/logic-node/
[15]: https://www.intel.com/content/www/us/en/newsroom/opinion/inventing-next-semiconductors-america.html
[16]: https://www.intel.com/content/www/us/en/foundry/process.html
[17]: https://www.tsmc.com/english/dedicatedFoundry/technology/platform_HPC_tech_advancedTech
[18]: https://www.imec-int.com/en/press/imec-demonstrates-functional-monolithic-cfet-devices-stacked-bottom-and-top-contacts
[19]: https://www.reuters.com/business/japans-rapidus-delays-production-start-some-cutting-edge-chips-2026-12-03/
[20]: https://www.rapidus.inc/news_topics/information/20261208-1/
[21]: https://www.rapidus.inc/en/news_topics/information/20261209-2/
[22]: https://eetimes.itmedia.co.jp/ee/articles/2610/20/news052_2.html
[23]: https://www.intel.com/content/www/us/en/newsroom/news/corporate/intel-foundry-details-process-milestones-future-innovation-at-vlsi-symposium.html

---

## 🔗 関連リンク / Related Links

- [地政学教材（日本の戦略）](../geopolitics/japan.md) / [Geopolitics: Japan Strategy](../geopolitics/japan.md)
- [技術ロードマップ編（2nm以降）](../tsmc-insight/roadmap.md) / [Tech Roadmap: Beyond 2nm](../tsmc-insight/roadmap.md)

---

## 👤 **著者・ライセンス | Author & License**

| 📌 項目 / Item | 📄 内容 / Details |
|---|---|
| **著者 / Author** | **三溝 真一**（Shinichi Samizo） |
| **💻 GitHub** | [![GitHub](https://img.shields.io/badge/GitHub-Samizo--AITL-black?logo=github)](https://github.com/Samizo-AITL) |
| **📜 ライセンス / License** | [![Hybrid License](https://img.shields.io/badge/license-Hybrid-blueviolet)](https://samizo-aitl.github.io/Edusemi-Plus/#-ライセンス--license)<br>コード / Code: [MIT](https://opensource.org/licenses/MIT)<br>教材テキスト / Text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)<br>図表 / Figures: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) |

---

## 🔙 戻る / Back

- **JP:** [Edusemi-Plus トップへ戻る](https://samizo-aitl.github.io/Edusemi-Plus/index.html)
- **EN:** [Return to Edusemi-Plus Top](https://samizo-aitl.github.io/Edusemi-Plus/index.html)
