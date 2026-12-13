English | [中文](README_CN.md)

# Multi-Omics Dissection of the Liquid-to-Solid Developmental Transition in Coconut Endosperm

**Authors:** Chengxu Sun, Hongxing Cao*  
**Affiliation:** Coconut Research Institute, Chinese Academy of Tropical Agricultural Sciences (CRI-CATAS), Wenchang, Hainan, China  
**Target Journal:** *Journal of Experimental Botany* (JXB)  
**Version:** V06 (2026-06-21) | Core ID: `COCONUT_ENDO_DEV_001`

> ⚠️ **Coordinate under verification — ABC1K7 locus:** The Chr5 ~20 Mb coordinate cited here is under verification and should not be cited as settled. A candidate locus at Chr5 ~44.4 Mb (COCNU_11G011440) is being checked; no conclusion has been reached.

## Highlights

- **Time-Series Multi-Omics:** Integrates transcriptomics (20,536 expressed genes), TMT proteomics (7,550 proteins), and metabolomics across early (liquid), mid (transition), and late (solid) endosperm stages in CK, W6, and W5.
- **Transcriptional Streamlining:** Mid-stage upregulated genes decrease from 4,400 (CK) to 3,111 (W6) and 1,104 (W5), pruning defense pathways while retaining cell wall biogenesis and starch/sucrose metabolism.
- **Protein-Level Divergence (hypothesis):** Between phenotypically similar dwarfs W5 and W6, protein-level divergence is extensive (4,695 DEPs at the early stage; 2,987 at the mid-stage) alongside 2,183 mid-stage DEGs. Earlier 2.2-fold/6.2-fold transcript–protein decoupling factors compared different stages and non-comparable thresholds and are withdrawn; translational regulation as a control layer is a hypothesis pending same-stage, threshold-matched recomputation. **Dual-caliber note (2026-12-13):** a later version (V14.10) reported paired transcript–protein decoupling as 99.1%/99.5% under one definition but 84.1%/84.4% under another (definitional, not biological); its abstract/legends reported only 99.1% (selective presentation). Neither figure may be cited without the other. Recovered per-gene DEG tables are DESeq2-format, matching neither the manuscript's FPKM-ratio Methods nor its edgeR citation — pipeline unverified, Methods correction pending. The 11/12 class-reversal figure in V14.10 conflicts with 8/12 (P = 0.388) and must not be cited.
- **Metabolic Priority Reversal:** 8 of 12 major metabolite classes reverse accumulation polarity between liquid coconut water and solid kernel, co-localizing with selection signatures in the Chr5 Coconut Domestication Interval (CDI-panel: 16.2–22.1 Mb; 600 kb fine-mapped core = CDI-core).

## Abstract

Coconut (*Cocos nucifera* L.) produces one of the largest endosperms in the plant kingdom, undergoing a remarkable developmental transition from a nutrient-rich liquid ("coconut water") to a solid oil-storing kernel ("coconut meat"). We present an integrated transcriptomic, proteomic, and metabolomic time-series analysis across three developmental stages (early, mid, late) in three cultivars spanning wild-type (CK) and domesticated dwarf varieties (W6, W5). Transcriptome profiling of 20,536 genes revealed progressive transcriptional streamlining during domestication (4,400 → 3,111 → 1,104 mid-stage upregulated genes), with domesticated dwarfs selectively upregulating cell wall biosynthesis and starch/sucrose metabolism while suppressing defense pathways. Proteomic profiling of 7,550 proteins found extensive protein-level divergence between W5 and W6 (4,695 DEPs at the early stage; 2,987 at the mid-stage) alongside 2,183 mid-stage DEGs; no quantitative decoupling factor is claimed (earlier fold-ratios mixed stages and thresholds and are withdrawn). Metabolomic profiling confirmed that 8 of 12 major compound classes reversed accumulation patterns during solidification, establishing coconut as a tractable model for extreme endosperm developmental plasticity.

## Contents

| Path | Description |
|:-----|:------------|
| `JXB_endo_dev_V06.md` | Full manuscript (V06) |
| `figures/Fig1_transcriptional_dynamics.{pdf,png}` | Figure 1: Transcriptional dynamics and streamlining |
| `figures/Fig2_transcript_protein_decoupling.{pdf,png}` | Figure 2: Transcriptomic and proteomic divergence between W5 and W6 (counts not directly comparable; decoupling factor withdrawn) |
| `figures/Fig3_metabolic_reversal.{pdf,png}` | Figure 3: Metabolomic reversal across liquid-to-solid phases |
| `figures/Fig4_developmental_model.{pdf,png}` | Figure 4: Integrated developmental model of endosperm solidification |

## Related Repositories (CRI-CATAS Coconut Research Platform)

- [`bmc-endosperm`](https://github.com/suncx-catas/bmc-endosperm) — Transcriptional streamlining and post-transcriptional uncoupling (*BMC Plant Biology*)
- [`fc05-endosperm-atlas`](https://github.com/suncx-catas/fc05-endosperm-atlas) — Multi-tissue metabolome atlas of coconut endosperm
- [`pbj-abc1k7`](https://github.com/suncx-catas/pbj-abc1k7) — Multi-omics evidence linking *ABC1K7* to defense release and carbon reallocation
- [`icp-24snp`](https://github.com/suncx-catas/icp-24snp) — 24-SNP panel for industrial variety authentication
- [`hr01-breeding`](https://github.com/suncx-catas/hr01-breeding) — Forward–reverse framework for empirical breeding indicator simplification
- [`ptm-align`](https://github.com/suncx-catas/ptm-align) — Cross-species meristem functional alignment framework

## Data Availability

This repository contains only the manuscript and figure files; proteomic/metabolomic data, supplementary materials, and analysis scripts are not in this repository and remain to be deposited. Verified on 2026-12-13 via the submitter's NCBI Submission Portal account: BioProject PRJNA1477953 ("Transcriptomic profiling of coconut endosperm development across three cultivars reveals decanalization of flavonoid pathway during dwarf cultivar domestication") is the authors' RNA-seq dataset — 27 samples (W5/W6/CK × TP1/TP2/TP3 × three biological replicates; NovaSeq 6000, paired-end 150 bp, ~6 Gb per sample; BioSample SAMN60825199–SAMN60825225; SRA runs SRR39650742–SRR39650768) — currently under embargo (status: to be released) with a scheduled public release date of 2027-12-31, so its absence from public NCBI search until that date is expected.

## License

MIT License
