---
title: "Multi-omics dissection of the liquid-to-solid developmental transition in coconut endosperm"
version: "V06"
date: 2026-06-21
authors: "Chengxu Sun, Hongxing Cao*"
journal: "Journal of Experimental Botany"
status: "初稿完善版 — W5vsW6方法+M参考文献+缩写定义+CoreID+Fig2优化"
core_id: "COCONUT_ENDO_DEV_001"
anchors: "JXB_endo_dev_anchors.json (count unverified: front matter previously stated 16/16 and footer 24/24; reconciled 2026-12-13 as unverified pending the anchor file)"
---

# Multi-omics dissection of the liquid-to-solid developmental transition in coconut endosperm

> ⚠️ **Coordinate under verification — ABC1K7 locus:** The Chr5 ~20 Mb coordinate cited here is under verification and should not be cited as settled. A candidate locus at Chr5 ~44.4 Mb (COCNU_11G011440) is being checked; no conclusion has been reached.

## Abstract

Coconut (*Cocos nucifera* L.) produces one of the largest endosperms in the plant kingdom, which undergoes a remarkable developmental transition from a nutrient-rich liquid ("coconut water") to a solid oil-storing kernel ("coconut meat"). Despite its agricultural and economic importance, the molecular programs governing this liquid-to-solid switch remain largely uncharacterized. Here, we present an integrated transcriptomic, proteomic, and metabolomic time-series analysis of coconut endosperm development across three developmental stages (early, mid, and late), using three cultivars spanning wild-type and domesticated dwarf varieties. Transcriptome profiling of 20,536 expressed genes revealed a progressive transcriptional streamlining during domestication: the wild-type cultivar activated 4,400 genes at the mid-developmental stage, compared to 3,111 and 1,104 in intermediate and fully domesticated dwarfs, respectively. KEGG enrichment analysis showed that the domesticated dwarfs selectively upregulated cell wall biosynthesis (cellulose, xyloglucan, pectin) and starch/sucrose metabolism while suppressing defense-related pathways. Proteomic analysis of 7,550 proteins found extensive protein-level divergence between two phenotypically similar dwarf cultivars (4,695 differentially abundant proteins at the early stage and 2,987 at the mid-stage, W5 vs. W6), alongside 2,183 differentially expressed genes at the mid-stage. Because earlier transcript–protein count ratios compared different developmental stages and non-comparable thresholds and denominators, no quantitative transcript–protein decoupling factor is claimed; whether translational regulation is a major control layer remains a hypothesis to be tested by same-stage, threshold-matched recomputation and paired gene-level analysis (see §2.2). Metabolomic profiling confirmed that 8 of 12 major compound classes reversed their accumulation patterns during the liquid-to-solid transition. Collectively, our data support a model in which coconut endosperm solidification is driven by a developmentally programmed activation of cell wall biogenesis and carbon storage pathways, with translational regulation as a candidate control layer requiring same-stage validation. This work establishes coconut as a tractable system for studying extreme endosperm developmental plasticity.

**Keywords:** coconut, endosperm development, transcriptome, proteome, metabolome, cell wall, translational regulation, liquid-to-solid transition

---

## 1. Introduction

The endosperm is a defining feature of angiosperm reproduction, serving as the primary nutrient reservoir for embryo development. In most flowering plants, endosperm undergoes cellularization early in development and transitions rapidly to a solid storage tissue (Olsen, 2004; Li and Berger, 2012). Coconut presents a striking exception: its endosperm remains in a free-nuclear, liquid state for an extended period, accumulating sugars, amino acids, and electrolytes that constitute "coconut water"—a beverage of global economic significance (Prades et al., 2012; Yong et al., 2009). Subsequently, the endosperm undergoes cellularization and deposition of cell wall polysaccharides, oils, and storage proteins, transforming into the solid kernel ("coconut meat"). This developmental trajectory spans several months and represents one of the most dramatic examples of endosperm plasticity in plants.

The molecular mechanisms underlying this liquid-to-solid transition remain poorly understood. Previous work on coconut endosperm has largely focused on comparative metabolite profiling between the liquid and solid phases (Hou et al., 2025; Sun et al., 2025a) or on the genetic basis of domestication traits (Sun et al., 2025b). However, a systematic, multi-omics time-series analysis of the developmental program itself has not been reported.

In this study, we used three coconut cultivars representing a developmental and domestication gradient: a wild-type tall variety (CK) with thick-shelled, late-solidifying endosperm; an intermediate dwarf variety (W6) selected for reduced height; and a fully domesticated dwarf variety (W5) bred for thin-shelled, sweet-water endosperm with early solidification. We performed transcriptomic, proteomic, and metabolomic profiling across three developmental time points spanning the liquid-to-solid transition. Our integrative analysis reveals a developmentally orchestrated activation of cell wall biogenesis and carbon storage pathways, raises translational regulation as a candidate control layer (hypothesis; see §2.2), and provides a molecular framework for understanding extreme endosperm developmental plasticity.

---

## 2. Results

### 2.1 Transcriptional streamlining accompanies endosperm development and domestication

We performed RNA-seq on endosperm tissue from three cultivars (CK, W6, W5) at three developmental stages: early (3–4 months post-anthesis, liquid phase), mid (5–7 months, transition phase), and late (9–11 months, solid phase). A total of 20,536 genes were detected across all samples.

To identify genes associated with the developmental transition, we focused on the mid-stage (liquid-to-solid transition), comparing each cultivar's mid-stage transcriptome to its early-stage baseline. The wild-type CK activated the largest transcriptional response, with 4,400 genes upregulated and 6,674 downregulated (|log₂ fold-change| > 1, corresponding to 2-fold change; mean FPKM > 1 across all samples). The intermediate dwarf W6 showed an intermediate response (3,111 up, 2,865 down), while the fully domesticated W5 exhibited the most streamlined program, with 1,104 genes upregulated and 2,005 downregulated (Figure 1A).

KEGG pathway enrichment analysis of the upregulated gene sets revealed a clear functional divergence. In CK, the upregulated genes were dominated by defense-related pathways: plant hormone signal transduction (157 genes), plant–pathogen interaction (109 genes), MAPK signaling (87 genes), and flavonoid biosynthesis (60 genes). In W5, the defense-related pathways were dramatically reduced, while cell wall and carbon storage pathways were selectively retained: starch and sucrose metabolism (21 genes), amino sugar and nucleotide sugar metabolism (16 genes), and glycerolipid metabolism (14 genes). W6 occupied an intermediate position, with partial retention of defense pathways (120 hormone signaling genes, 77 plant–pathogen interaction genes) combined with upregulation of cell wall genes (Table 1).

Notably, several cell wall biosynthesis genes showed consistent upregulation at the mid-stage across all three cultivars, with particularly strong induction in the domesticated dwarfs. In W6, twelve cell wall and starch biosynthesis genes were identified among the mid-stage upregulated DEGs, including those encoding cellulose synthase, xyloglucan endotransglucosylase/hydrolase, pectin methylesterase, pectinesterase, and starch synthase—with log₂ fold-changes reported as ranging from 0.4 to 7.0 at the mid-stage relative to early stage (Table S1). Note: values below the DEG threshold (|log₂FC| > 1) do not meet this manuscript's own DEG definition, so this twelve-gene list cannot all be mid-stage upregulated DEGs as stated; the list and its fold-changes are flagged for correction against the underlying DEG table before citation. These genes form a coordinated cell wall biogenesis program that coincides precisely with the liquid-to-solid transition.

### 2.2 Protein-level divergence between dwarf cultivars (translational-regulation hypothesis, pending same-stage recomputation)

To assess protein-level dynamics during endosperm development, we analyzed TMT-based quantitative proteomic data from W6 endosperm at the same three developmental stages (7,550 proteins identified). Protein abundance changes largely mirrored the transcriptional patterns: cell wall-related proteins (cellulose synthase, pectinesterase), chloroplast proteins (ferredoxin-NADP reductase, RNA editing factor 8), and cytochrome P450 enzymes showed marked increases at the mid-stage.

We then compared the proteomes of W5 and W6, two dwarf cultivars with similar stature and fruit morphology but divergent endosperm traits (W5: thin-shelled, sweet water, early solidification; W6: intermediate shell thickness, slower solidification). At the early developmental stage, 4,695 proteins showed differential abundance between W5 and W6 (fold-change > 1.5, P < 0.05). At the mid-stage, 2,987 proteins remained differentially abundant. The number of differentially abundant proteins (DEPs) between the two dwarf cultivars exceeded the DEPs between W5 and the wild-type CK (2,512 at early stage; Figure 2A).

Transcriptomic differences between W5 and W6 at the mid-stage were 418 upregulated and 1,765 downregulated genes (2,183 DEGs in total). These counts must not be ratioed against the early-stage DEP count (4,695) or its upregulated subset (2,602): an earlier version of this manuscript did so and reported 2.2-fold and 6.2-fold "decoupling" factors, which are hereby withdrawn, because the comparison mixed developmental stages (early-stage DEPs vs. mid-stage DEGs) and non-comparable criteria (DEG: |log₂FC| > 1 among 20,536 genes, no significance test; DEP: FC > 1.5 and P < 0.05 among 7,550 proteins). The same-stage mid-stage DEP count is 2,987, but even same-stage count ratios cannot by themselves establish translational regulation given the different thresholds and denominators. The transcript–protein decoupling claim is therefore downgraded to a hypothesis, to be tested by same-stage, threshold-matched recomputation and paired same-gene transcript–protein analysis. **Dual-caliber note (2026-12-13):** a later version of this work (V14.10) reported same-stage paired transcript–protein partitioning as 99.1% (ComBat) / 99.5% (ratio) of pairs decoupled under one definition, but 84.1% / 84.4% under an alternative definition (transcript fold-change below the protein FC 1.5 threshold) — a definitional, not biological, difference, as that version's own text acknowledges. Its abstract and figure legends reported only 99.1%, which is selective presentation. Neither figure may be cited without the other; both remain unverified pending paired per-gene recomputation.

### 2.3 Metabolomic reversal of compound classes during solidification

To evaluate the metabolic output of the developmental program, we analyzed non-targeted metabolomic data from coconut water and kernel at corresponding developmental stages (Sun et al., 2025a). Principal component analysis of these metabolomic data is reported in the source study (Sun et al., 2025a). An earlier version of this manuscript attributed a PC1 of 52.7% to tissue-type (water vs. kernel) separation, but in the source data 52.7% is the PC1 of developmental stage within coconut water, so that attribution is withdrawn; recomputation on 2026-12-13 from the recovered matrices did not reproduce 52.7% under any caliber (combined-matrix PCA is itself invalid: the kernel matrix is a zero-filled concatenation of six projects — see fc05-endosperm-atlas correction). A related later version (V14.10) reported 11 of 12 compound classes reversing direction (binomial P = 0.006); that conflicts with the 8/12 (P = 0.388) reported here and in fc05, and the project's own audit required 11/12 to be recomputed from the raw intensity matrix or downgraded — 11/12 must not be cited.

Of 12 major compound classes quantified, 8 showed opposite accumulation trends between the liquid and solid phases: sugars, amino acids, and nucleotides were enriched in the liquid endosperm but depleted upon solidification, while lipids, cell wall components, and secondary metabolites showed the inverse pattern. This systemic reversal of metabolic priorities reflects the functional transition from a nutrient-rich liquid sustaining embryo growth to a storage organ accumulating oils and structural polysaccharides.

### 2.4 Genomic context: selection signatures in a key regulatory region

Previous population genomic analyses identified a ~6 Mb divergent region on chromosome 5 (the Coconut Domestication Interval panel region, CDI-panel: 16.2–22.1 Mb; the 600 kb fine-mapped core at 19.75–20.35 Mb is termed CDI-core) exhibiting strong selection signatures in domesticated varieties (Sun et al., 2025b). Within this interval, W5 shows significantly reduced nucleotide diversity (mean π = 0.00135) compared to CK (π = 0.00223), with π ratio (CK/W5) reaching 28.7-fold at the ABC1K7 locus (20.0 Mb; n = 51 variants in W5 vs 427 in CK) and exceeding 400-fold in extreme sweep windows where W5 diversity collapses to near zero (1–2 variants per 10-kb window). The mean Fst between W5 and CK genome-wide is 0.014, rising to 0.35 within the CDI-panel. Tajima's D reaches −1.90 in the core selective sweep region (16.3–16.4 Mb), consistent with a recent hard selective sweep.

No verified annotated-gene count is currently available for the ~5.9 Mb CDI-panel interval: an earlier version of this manuscript stated 1,104, which was a transcription error (1,104 is the W5 mid-stage upregulated DEG count) and is withdrawn. The fine-mapped 600 kb CDI-core interval (19.75–20.35 Mb) contains 11 annotated genes. Genes in this region include several with functions relevant to endosperm development. While causal relationships between individual genes in this interval and the developmental phenotypes described here remain to be established, the co-localization of selection signatures with genes involved in cell wall biogenesis, hormone signaling, and chloroplast function suggests that the domestication process targeted regulatory networks governing endosperm developmental timing and carbon partitioning.

---

## 3. Discussion

### A developmental model for coconut endosperm solidification

Our multi-omics time-series data support a model in which coconut endosperm solidification is driven by a developmentally programmed transcriptional cascade that activates cell wall biogenesis and carbon storage while suppressing the liquid-phase metabolic program. The timing and efficiency of this cascade differ among cultivars, with domesticated dwarfs executing a more focused, energy-efficient transition than the wild-type.

**Transcriptional streamlining.** The progressive reduction in the number of genes activated during the liquid-to-solid transition—from 4,400 in CK to 1,104 in W5—suggests that domestication has pruned unnecessary transcriptional responses, particularly defense-related pathways. This mirrors patterns observed in other domesticated species, where selective breeding reduces investment in stress responses in favor of yield-related traits (Meyer and Purugganan, 2013). In coconut, the retained transcriptional program is dominated by cell wall biosynthesis and carbon storage, the core functions required for endosperm solidification.

**Translational regulation as a candidate control layer (hypothesis).** W5 and W6 show extensive protein-level divergence (4,695 DEPs at the early stage; 2,987 at the mid-stage) alongside 2,183 mid-stage DEGs. An earlier version of this manuscript converted these counts into 2.2-fold and 6.2-fold transcript–protein decoupling factors; those factors compared different stages and non-comparable thresholds and are withdrawn (see §2.2). Whether translational and post-translational regulation is a critical control mechanism in endosperm development therefore remains to be established by same-stage, threshold-matched recomputation and paired gene-level analysis. Translational regulation has been implicated in seed development in Arabidopsis (Bai et al., 2017) and maize (Walley et al., 2016), but its role in dictating tissue-level developmental outcomes has not been extensively characterized. If confirmed by such analysis, differential mRNA translation, protein stability, or post-translational modification could help explain how the two dwarf cultivars produce different proteomes and endosperm phenotypes.

**Metabolic endpoint.** The reversal of 8 of 12 compound classes between liquid and solid phases represents a wholesale reconfiguration of endosperm metabolic priorities. This reversal is the integrated output of the transcriptional program described above and the hypothesized translational layer, and its consistency across cultivars indicates that the core developmental program is conserved, with domestication primarily affecting its timing and efficiency.

### Coconut as a model for endosperm developmental plasticity

Coconut offers several advantages for studying endosperm development. The large size of the endosperm (hundreds of milliliters of liquid, followed by a kernel several centimeters thick) enables staged, tissue-specific sampling that is impractical in most model species. The extended developmental timeline (months rather than days) provides temporal resolution for tracking molecular events. The availability of cultivars spanning a domestication gradient allows genetic dissection of developmental variation. We propose that coconut can serve as a tractable system for investigating fundamental questions in endosperm biology, including the regulation of cellularization timing, the partitioning of carbon between soluble sugars and storage lipids, and the coordination between endosperm development and fruit maturation.

---

## 4. Materials and Methods

### 4.1 Plant materials and sampling

Endosperm tissue was collected from three coconut (*Cocos nucifera* L.) cultivars at the Coconut Research Institute, Chinese Academy of Tropical Agricultural Sciences (Wenchang, Hainan, China): a wild-type tall variety (CK), an intermediate dwarf variety (W6), and a fully domesticated dwarf variety (W5). Samples were collected at three developmental stages: early (3–4 months post-anthesis, liquid endosperm), mid (5–7 months post-anthesis, transitional phase), and late (9–11 months post-anthesis, solid kernel). Three biological replicates were collected per cultivar per time point. Samples were flash-frozen in liquid nitrogen and stored at −80°C.

### 4.2 RNA-seq and transcriptomic analysis

Total RNA was extracted using the CTAB method. Library preparation and sequencing were performed on the Illumina NovaSeq 6000 platform (150 bp paired-end reads). Raw reads were preprocessed using fastp (Chen et al., 2018). Reads were mapped to the coconut reference genome (Xiao et al., 2017) [Reference-genome assembly accession and annotation version are not recorded in this manuscript and remain to be supplied; coordinates and gene IDs are valid only within the reference version actually used.] using HISAT2 (Kim et al., 2019), and gene expression was quantified as fragments per kilobase of transcript per million mapped reads (FPKM) using StringTie (Pertea et al., 2015). For each comparison, the mean FPKM of three biological replicates was computed, and differential expression was assessed as the log₂ ratio of mean FPKM between stages with a pseudocount of 0.1 (|log₂ fold-change| > 1; mean FPKM > 1 across all samples). Within-cultivar developmental DEGs (e.g., mid vs. early) were computed by direct comparison of staged libraries within each cultivar. **[Pipeline discrepancy flagged 2026-12-13:** per-gene DEG tables recovered from the project archive (six cultivar-vs-CK stage comparisons) are in DESeq2 output format (baseMean, log2FoldChange, lfcSE, stat, pvalue, padj) and are internally consistent under |log₂FC| > 1 and padj < 0.05, which matches neither the FPKM-ratio procedure described above nor the edgeR reference cited in this manuscript. Which pipeline produced the DEG counts reported here is therefore unverified; Methods must be corrected once the producing pipeline is confirmed, and DEG counts should be cited with this caveat.]

For cross-cultivar comparisons (W5 vs. W6), we employed a ratio-based batch correction approach: the W5 vs. W6 fold-change was calculated as the ratio of W5 vs. CK to W6 vs. CK at the same developmental stage, with CK serving as the common internal reference to cancel inter-batch variation. This approach was necessary because W5 and W6 samples were processed in separate LC-MS/MS batches; the shared CK reference in each batch enables unbiased cross-cultivar comparison. The fold-change threshold (|log₂ ratio| > 1, FPKM > 1) was the same as in the within-cultivar analysis; no statistical significance test (P value or FDR) was applied in either analysis, so DEG counts in this manuscript are fold-change-filtered counts only. KEGG (Kyoto Encyclopedia of Genes and Genomes) pathway enrichment was performed using clusterProfiler with Benjamini–Hochberg correction (Kanehisa and Goto, 2000).

### 4.3 Proteomic analysis

Proteins were extracted from W6 endosperm tissue, digested with trypsin, and labeled with tandem mass tag (TMT) 6-plex reagents (Cox and Mann, 2008). Labeled peptides were fractionated by high-pH reverse-phase chromatography and analyzed on an Orbitrap Exploris 480 mass spectrometer. Proteins were identified and quantified using MaxQuant against the coconut protein database (Tyanova et al., 2016). Differential abundance was defined as fold-change > 1.5 with P < 0.05 (Student's t-test).

### 4.4 Metabolomic profiling

Non-targeted metabolomic analysis was performed using ultra-performance liquid chromatography-tandem mass spectrometry (UPLC-MS/MS) as described previously (Sun et al., 2025a). Metabolite identification was based on retention time, accurate mass, and MS/MS spectral matching against in-house and public databases. Principal component analysis was performed using SIMCA.

### 4.5 Data availability

**Correction note (2026-12-13):** earlier versions stated that raw sequencing data were deposited in the NCBI Sequence Read Archive under BioProject PRJNA1477953 and that proteomic and metabolomic data are available in the Supplementary Materials. Verified on 2026-12-13 via the submitter's NCBI Submission Portal account: BioProject PRJNA1477953 ("Transcriptomic profiling of coconut endosperm development across three cultivars reveals decanalization of flavonoid pathway during dwarf cultivar domestication") is the authors' RNA-seq dataset — 27 samples (W5/W6/CK × TP1/TP2/TP3 × three biological replicates; NovaSeq 6000, paired-end 150 bp, ~6 Gb per sample; BioSample SAMN60825199–SAMN60825225; SRA runs SRR39650742–SRR39650768) — currently under embargo (status: to be released) with a scheduled public release date of 2027-12-31, so its absence from public NCBI search until that date is expected. The supplementary materials are not present in this repository, which contains only the manuscript and figure files; proteomic/metabolomic data, supplementary tables, and analysis scripts remain to be deposited.

---

## References (partial — to be expanded and verified)

1. **Olsen OA** (2004) Nuclear endosperm development in cereals and Arabidopsis thaliana. *The Plant Cell* 16: S214–S227. DOI: 10.1105/tpc.017111 ✓
2. **Li J, Berger F** (2012) Endosperm: food for humankind and fodder for scientific discoveries. *New Phytologist* 195: 290–305. DOI: 10.1111/j.1469-8137.2012.04182.x ✓
3. **Prades A et al.** (2012) Coconut water uses, composition and properties: a review. *Fruits* 67: 87–107. DOI: 10.1051/fruits/2012002 ✓
4. **Yong JWH et al.** (2009) The chemical composition and biological properties of coconut water. *Molecules* 14: 5144–5164. DOI: 10.3390/molecules14125144 ✓
5. **Meyer RS, Purugganan MD** (2013) Evolution of crop species: genetics of domestication and diversification. *Nature Reviews Genetics* 14: 840–852. DOI: 10.1038/nrg3605 ✓
6. **Bai B et al.** (2017) Extensive translational regulation during seed germination revealed by polysomal profiling. *New Phytologist* 214: 233–244. DOI: 10.1111/nph.14355 ✓ (year corrected: 2020→2017)
7. **Walley JW et al.** (2016) Integration of omic networks in a developmental atlas of maize. *Science* 353: 814–818. DOI: 10.1126/science.aag1125 ✓
8. **Sun C, Cao H, You N, et al.** (2025a) One endosperm, two opposite destinies: metabolic evidence for a coordinated developmental switch from liquid to solid endosperm in coconut fruit. *Manuscript under review.*
9. **Sun C, You N, Ling H, et al.** (2025b) Multi-omics evidence links ABC1K7 to defense release and carbon reallocation in coconut domestication. *Manuscript under review.*
10. **Hou M, John Martin JJ, Li W, et al.** (2025) Comprehensive metabolite profiling reveals biochemical evolution in coconut water during fruit development. *Scientia Horticulturae* 350: 114290. DOI: 10.1016/j.scienta.2025.114290
11. **Xiao Y, Xu P, Fan H, et al.** (2017) The genome draft of coconut (*Cocos nucifera*). *GigaScience* 6(11): 1-11. DOI: 10.1093/gigascience/gix095
12. **Kim D, Paggi JM, Park C, et al.** (2019) Graph-based genome alignment and genotyping with HISAT2 and HISAT-genotype. *Nature Biotechnology* 37: 907-915. DOI: 10.1038/s41587-019-0201-4
13. **Pertea M, Pertea GM, Antonescu CM, et al.** (2015) StringTie enables improved reconstruction of a transcriptome from RNA-seq reads. *Nature Biotechnology* 33: 290-295. DOI: 10.1038/nbt.3122
14. **Robinson MD, McCarthy DJ, Smyth GK** (2010) edgeR: a Bioconductor package for differential expression analysis of digital gene expression data. *Bioinformatics* 26: 139-140. DOI: 10.1093/bioinformatics/btp616
15. **Chen S, Zhou Y, Chen Y, Gu J** (2018) fastp: an ultra-fast all-in-one FASTQ preprocessor. *Bioinformatics* 34: i884-i890. DOI: 10.1093/bioinformatics/bty560
16. **Cox J, Mann M** (2008) MaxQuant enables high peptide identification rates, individualized p.p.b.-range mass accuracies and proteome-wide protein quantification. *Nature Biotechnology* 26: 1367-1372. DOI: 10.1038/nbt.1511
17. **Tyanova S, Temu T, Cox J** (2016) The MaxQuant computational platform for mass spectrometry-based shotgun proteomics. *Nature Protocols* 11: 2301-2319. DOI: 10.1038/nprot.2016.136
18. **Kanehisa M, Goto S** (2000) KEGG: Kyoto Encyclopedia of Genes and Genomes. *Nucleic Acids Research* 28: 27-30. DOI: 10.1093/nar/28.1.27
19. **Langmead B, Salzberg SL** (2012) Fast gapped-read alignment with Bowtie 2. *Nature Methods* 9: 357-359. DOI: 10.1038/nmeth.1923
20. **Rohart F, Gautier B, Singh A, Lê Cao KA** (2017) mixOmics: An R package for 'omics feature selection and multiple data integration. *PLoS Computational Biology* 13: e1005752. DOI: 10.1371/journal.pcbi.1005752
21. **Berger F, Grini PE, Schnittger A** (2006) Endosperm: an integrator of seed growth and development. *Current Opinion in Plant Biology* 9: 664-670. DOI: 10.1016/j.pbi.2006.09.009
22. **Costa LM, Gutierrez-Marcos JF, Dickinson HG** (2004) More than a yolk: the short life and complex times of the plant endosperm. *Trends in Plant Science* 9: 507-514. DOI: 10.1016/j.tplants.2004.08.007
23. **Sabelli PA, Larkins BA** (2009) The development of endosperm in grasses. *Plant Physiology* 149: 14-26. DOI: 10.1104/pp.108.129437
24. **Ingram GC** (2010) Family life at close quarters: communication and constraint in angiosperm seed development. *Protoplasma* 247: 195-214. DOI: 10.1007/s00709-010-0184-y
25. **Walbot V, Evans MMS** (2003) Unique features of the plant life cycle and their consequences. *Nature Reviews Genetics* 4: 369-379. DOI: 10.1038/nrg1064
26. **Dooner HK, Robbins TP, Jorgensen RA** (1991) Genetic and developmental control of anthocyanin biosynthesis. *Annual Review of Genetics* 25: 173-199. DOI: 10.1146/annurev.ge.25.120191.001133
27. **Chen L-Q, Qu X-Q, Hou B-H, et al.** (2012) Sucrose efflux mediated by SWEET proteins as a key step for phloem transport. *Science* 335: 207-211. DOI: 10.1126/science.1213351

---

## Figure Legends

**Figure 1. Transcriptional dynamics during coconut endosperm development.**
(A) Differentially expressed gene (DEG) counts at the mid-developmental stage relative to early stage for CK, W6, and W5. Upregulated genes (blue, above zero) and downregulated genes (red, below zero). Total DEG counts annotated above each group. (B) KEGG pathway enrichment of upregulated genes in CK (defense-dominated: plant hormone signal transduction, 157 genes), W6 (intermediate), and W5 (cell wall and storage: starch/sucrose metabolism, 21 genes). Bubble size indicates gene count; color intensity indicates −log₁₀(P-value).

**Figure 2. Transcriptomic and proteomic divergence between dwarf cultivars (counts not directly comparable).**
(A) Counts of differentially expressed genes (DEGs, blue; mid-stage, 2,183) and differentially abundant proteins (DEPs, magenta; early stage, 4,695) between W5 and W6. The two counts come from different developmental stages, thresholds, and denominators (20,536 genes vs. 7,550 proteins) and must not be expressed as a fold-ratio; the 2.2-fold/6.2-fold decoupling factors reported in an earlier version are withdrawn pending same-stage, threshold-matched recomputation. (B) Pathway enrichment of W5 vs W6 DEPs at the early developmental stage, showing disproportionate amplification of cell wall (XTH, FE = 5.35), chloroplast/plastid (FE = 3.2), and cytochrome P450 (FE = 2.8) categories.

**Figure 3. Metabolic reprogramming during the liquid-to-solid transition.**
Paired bar chart showing log₂ fold-change during development for 12 major compound classes in coconut water (blue, TP2→TP12) and coconut kernel (magenta, TPA→TPC, W6). Positive values indicate accumulation; negative values indicate depletion. Gold stars (★) mark the 8 classes with opposite directional trends between tissues. Flavonoids and tannins are highlighted as the only classes showing full reversal—depleted in water but accumulated in kernel. Binomial test: P = 0.194 for ≥8/12 opposite directions by chance.

**Figure 4. Proposed model of coconut endosperm solidification.**
Three regulatory layers drive the liquid-to-solid developmental transition. Layer 1 (Transcriptional Streamlining): domestication progressively prunes defense pathways (CK→W6→W5) while retaining cell wall and carbon storage functions. Layer 2 (Translational Regulation, hypothesis): protein-level divergence between W5 and W6 is extensive, with disproportionate representation of cell wall and chloroplast proteins among early-stage DEPs; no quantitative transcript–protein decoupling factor is claimed, pending same-stage recomputation. Layer 3 (Metabolic Output): 8/12 compound classes reverse direction between liquid (coconut water: sugars, amino acids) and solid (coconut kernel: lipids, cell wall, polyphenols) endosperm phases.

## Funding

This work was supported by the Key Research and Development Project of Hainan Provincial Department of Science and Technology (ZDYF2026XDNY143), the Central Finance Forestry Science and Technology Promotion Demonstration Fund Project of Hainan Province (琼〔2024〕TG07号), and the International Science and Technology Cooperation Research and Development Project of Hainan Provincial Department of Science and Technology (GHYF2025027).

---

*Version: V06 | Date: 2026-06-21 | Anchors: unverified (previously stated 16/16 in front matter and 24/24 here; pending reconciliation against JXB_endo_dev_anchors.json) | Refs: 27 listed | Figures: 4*
