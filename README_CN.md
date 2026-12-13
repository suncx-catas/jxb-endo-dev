[English](README.md) | 中文

# 椰子胚乳由液态向固态发育转变的多组学解析

**作者：** 孙程旭（Chengxu Sun），曹红星*（Hongxing Cao*）  
**单位：** 中国热带农业科学院椰子研究所（CRI-CATAS），海南文昌  
**目标期刊：** *Journal of Experimental Botany*（JXB）  
**版本：** V06（2026-06-21）| Core ID：`COCONUT_ENDO_DEV_001`

> ⚠️ **坐标待核实——ABC1K7 位点：** 本文引用的 Chr5 约 20 Mb 坐标正在核实中，不应作为定论引用。Chr5 约 44.4 Mb 处有一候选位点（COCNU_11G011440）正在核查，尚未得出结论。

## 核心亮点

- **时间序列多组学整合**：整合野生高种（CK）与驯化矮种（W6、W5）在早（液态）、中（转换期）、晚（固态）三个发育阶段的转录组（20,536 个表达基因）、TMT 蛋白组（7,550 个蛋白）与代谢组数据。
- **驯化驱动转录精简**：中期上调基因数从 CK 的 4,400 个递减至 W6 的 3,111 个与 W5 的 1,104 个；驯化矮种选择性保留细胞壁合成与淀粉/蔗糖代谢，同时显著压缩防御相关通路。
- **蛋白水平分化（假说）**：表型相近的矮种 W5 与 W6 之间蛋白水平差异广泛（早期 4,695 DEPs；中期 2,987 DEPs），同期中期转录组差异为 2,183 DEGs。此前 2.2 倍/6.2 倍转录–蛋白解偶联倍数系不同发育阶段、不可比阈值之间的比值，已撤回；翻译调控作为控制层为假说，待同阶段、同阈值重算验证。**双口径标注（2026-12-13）**：后续版本（V14.10）同阶段配对解偶联按一种定义为 99.1%/99.5%、换定义为 84.1%/84.4%（定义差、非生物学差异），其摘要/图注只报 99.1% 属选择性呈现；两口径不得单独引用。找回的逐基因 DEG 表为 DESeq2 输出格式，与手稿 Methods 的 FPKM 比值法及所引 edgeR 均不一致——产生管线未核实，Methods 待更正。V14.10 的 11/12 大类反向与 8/12（P=0.388）冲突，不得引用。
- **代谢优先级系统逆转**：12 个主要化合物大类中有 8 类在液态椰子水向固态椰肉转变期间呈相反积累趋势，并与第 5 染色体椰子驯化区间（CDI-panel：16.2–22.1 Mb；600 kb 精细定位核心为 CDI-core）的选择信号共定位。

## 摘要

椰子（*Cocos nucifera* L.）拥有植物界最庞大的胚乳之一，在发育过程中经历从富含营养的液态胚乳（“椰子水”）向富含油脂的固态胚乳（“椰肉”）的剧烈转变。本研究对跨越野生型（CK）和驯化矮种（W6、W5）的三个椰子品种在早、中、晚三个发育时期的胚乳开展了转录组、蛋白组与代谢组整合分析。20,536 个基因的转录组图谱揭示了驯化过程中的渐进式转录精简（中期上调基因数 4,400 → 3,111 → 1,104），驯化矮种优先激活细胞壁生物合成与碳储藏通路并抑制防御通路。7,550 个蛋白的定量分析发现 W5 与 W6 蛋白水平差异广泛（早期 4,695 DEPs；中期 2,987 DEPs），中期转录组差异为 2,183 DEGs；不再宣称定量解偶联倍数（此前倍数混合了不同阶段与阈值，已撤回）。代谢组证实 12 类主要代谢物中有 8 类在固态化过程中发生方向逆转。本研究构建了椰子胚乳固态化的多组学发育调控模型，翻译调控是否为关键控制层尚待同阶段重算验证。

## 仓库目录

| 路径 | 说明 |
|:-----|:-----|
| `JXB_endo_dev_V06.md` | 论文完整手稿（V06） |
| `figures/Fig1_transcriptional_dynamics.{pdf,png}` | Figure 1：转录动态与转录精简 |
| `figures/Fig2_transcript_protein_decoupling.{pdf,png}` | Figure 2：W5 与 W6 的转录组与蛋白组分化（计数不可直接相比；解偶联倍数已撤回） |
| `figures/Fig3_metabolic_reversal.{pdf,png}` | Figure 3：液–固转变中的代谢逆转 |
| `figures/Fig4_developmental_model.{pdf,png}` | Figure 4：椰子胚乳固态化发育模型 |

## 相关研究仓库（中国热科院椰子研究所研究平台）

- [`bmc-endosperm`](https://github.com/suncx-catas/bmc-endosperm) — 椰子胚乳驯化中的转录精简与转录后解偶联（*BMC Plant Biology*）
- [`fc05-endosperm-atlas`](https://github.com/suncx-catas/fc05-endosperm-atlas) — 椰子液/固胚乳多组织发育代谢图谱
- [`pbj-abc1k7`](https://github.com/suncx-catas/pbj-abc1k7) — *ABC1K7* 调控椰子驯化防御释放与碳重分配的多组学证据
- [`icp-24snp`](https://github.com/suncx-catas/icp-24snp) — 椰子品种工业原料鉴定的 24-SNP 芯片面板
- [`hr01-breeding`](https://github.com/suncx-catas/hr01-breeding) — 椰子育种经验指标简化的正向–反向多组学验证框架
- [`ptm-align`](https://github.com/suncx-catas/ptm-align) — 椰子初生加厚分生组织跨物种功能对齐框架

## 数据获取

本仓库仅含手稿与图文件；蛋白组/代谢组数据、补充材料与分析脚本不在本仓库内，尚待存入。2026-12-13 经提交者 NCBI Submission Portal 账号核实：BioProject PRJNA1477953（"Transcriptomic profiling of coconut endosperm development across three cultivars reveals decanalization of flavonoid pathway during dwarf cultivar domestication"）为作者上传的 RNA-seq 数据——27 个样本（W5/W6/CK × TP1/TP2/TP3 × 3 个生物学重复；NovaSeq 6000 双端 150 bp，约 6 Gb/样本；BioSample SAMN60825199–SAMN60825225；SRA run SRR39650742–SRR39650768）——目前处于 embargo 状态（to be released），计划 2027-12-31 公开释放；在此之前公开检索不到属正常。

## 许可协议

MIT License
