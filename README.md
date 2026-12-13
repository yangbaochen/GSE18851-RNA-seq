# GSE18851 米曲霉转录组差异表达分析

个人生信项目：基于 GEO 公开数据 GSE18851，用 bulk RNA-seq 标准流程比较米曲霉（*Aspergillus oryzae* RIB40）**固态 vs 液态培养**、**对照 vs ER 应激**的转录组差异，为「形态工程以形促产」课题提供表达层面的背景证据与候选靶点。

- 数据集：[GSE18851](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE18851) · SRA [SRP001894](https://www.ncbi.nlm.nih.gov/sra?term=SRP001894) · BioProject PRJNA121091
- 原文：Wang B, et al. *Survey of the transcriptome of Aspergillus oryzae via massively parallel mRNA sequencing.* Nucleic Acids Res 2010;38(15):5075-87. PMID [20392818](https://pubmed.ncbi.nlm.nih.gov/20392818/)
- 样本清单：[`samplesheet.tsv`](samplesheet.tsv)

## 数据集事实

| 项 | 值 |
| --- | --- |
| 菌株 | RIB40（NBRC） |
| 仪器 | Illumina Genome Analyzer（2009—2010 年数据） |
| 读长 / 布局 | 44 bp 双端（PE），插入片段 500 ± 25 bp |
| 样本数 | 8（4 条件 × 2 重复） |
| 总数据量 | 约 6130 万 read pairs / 5.4 Gbase，SRA 原始文件合计约 2.5 GB |
| ER 应激处理 | 20 mmol/L DTT（菌体连同玻璃纸转至浸有 DTT 的滤纸表面） |
| 培养基 | 改良 CD 培养基（0.3% NaNO₃、0.2% KCl、0.05% MgSO₄·7H₂O、0.001% FeSO₄·7H₂O、0.1% K₂HPO₄、2.0% 葡萄糖，pH 5.5） |
| 原文比对 | SOAP2，允许 ≤2 错配；未比对 reads 从 3′ 端逐碱基截短后重比对 |

### 实验设计：2 × 2 析因

| | control | ER stress (DTT) |
| --- | --- | --- |
| **solid（固体培养）** | solid_ctrl_1/2 | solid_ER_1/2 |
| **liquid（液体培养）** | liquid_ctrl_1/2 | liquid_ER_1/2 |

**批次因素（B1 / B2）**：rep1（GSM467148—467151，2010-02 提交，标称插入 500 bp）与 rep2（GSM521244—521247，2010-05 提交，标称插入 200 bp）分属两批。批次与条件正交（每个条件各含一个 B1、一个 B2），因此可作为区组因素放进模型吸收批次效应，但**不能**当作真正的生物学重复来解读。

## 要回答的问题

1. **固态 vs 液态**：哪些基因在固态培养下显著上调？是否富集于蛋白分泌、细胞壁合成、内质网应激等通路？（原文结论：固态培养蛋白产量更高）
2. **细胞壁与形态相关基因的表达模式**：α-1,3-葡聚糖合成酶基因（agsA / agsB / agsC）、几丁质合成酶、细胞壁水解酶在两种培养方式下的表达差异——这是与形态工程课题的直接接口。
3. **流程自检**：ER 应激组中已知 UPR 标志基因（如 *bipA*、*hacA* 下游基因）是否显著上调？若是，说明流程与注释可用；若否，先排查注释版本或样本标签。

## 与课题的关系（重要边界）

本数据集**只有野生型 RIB40，没有 agsB 敲除株，也没有形态工程菌株**。因此：

- 能做：提供「固态培养下细胞壁/形态/分泌相关基因的表达背景」，为形态工程选题与候选靶点提供公开数据支撑。
- 不能做：不能直接验证「agsB 敲除 → 菌球变小 → 产酶提升」这条因果链。那需要自有菌株的转录组或表型数据。
- 写作时必须写清这一点，不能把本项目说成形态工程机制验证。

## 分析流程（Galaxy 网页平台）

本机无 Linux / R / conda 环境，先用 Galaxy（[usegalaxy.org](https://usegalaxy.org) 或国内 [usegalaxy.cn](https://usegalaxy.cn)）跑通全流程，拿到结果后再考虑本地命令行复现。

| 步骤 | 工具 | 产出 |
| --- | --- | --- |
| 1 取数 | Faster Download and Extract Reads in FASTQ（SRA → FASTQ） | 8 组 PE fastq |
| 2 质控 | FastQC → MultiQC | 质控汇总报告 |
| 3 质控修整（按需） | Cutadapt（去接头 / 低质量） | clean fastq |
| 4 比对 | HISAT2（44 bp 短读长优先）或 STAR | BAM + 比对率 |
| 5 定量 | featureCounts（基因水平） | counts 矩阵 |
| 6 差异表达 | DESeq2（design: `~ batch + culture + stress`，并检验交互项） | 差异基因表 |
| 7 可视化 | PCA、火山图、热图（top 差异基因） | 图表 |
| 8 富集 | GO 富集（需自备米曲霉 GO 注释）+ KEGG（需确认米曲霉的 KEGG 物种代码） | 富集结果 |
| 9 报告 | README + 分析报告 + 图表 | 可复现仓库 |

### 参考基因组与注释

- Ensembl Fungi：*Aspergillus oryzae* RIB40，组装 **ASM18445v3**（GCA_000184455.3），基因 ID 形如 `AO090011000745`，编码基因 12,074 个
- NCBI RefSeq：GCF_000184455.2
- 注意：2010 年原文使用的是旧的 `AOR_` 基因编号，与现行 `AO0900…` 编号**不是同一套**，与文献结果对照时需要 ID 映射。

### 待确认事项

- [ ] 确认 agsA / agsB / agsC 三个基因对应的 `AO0900…` 编号（米曲霉有三个 α-1,3-葡聚糖合成酶基因，agsB 为主要合成酶）。已初步定位到两个候选：`AO090010000106`（2404 aa）、`AO090003001500`（2430 aa），第三个待查。需在 FungiDB / UniProt 逐一核对，**不要凭推测填**。
- [ ] 准备米曲霉 GO 注释文件（GAF 或 gene2go 格式），用于富集分析。
- [ ] 确认 KEGG 中米曲霉的物种代码。

## 目录结构

```
samplesheet.tsv     样本元数据（SRR / GSM / 条件 / 重复 / 批次 / 数据量）
scripts/            分析脚本（Galaxy 导出的 workflow、后续 R/Python 脚本）
results/            图表与结果表（counts、差异基因表、火山图、热图、富集结果）
docs/               分析报告与流程说明
```

`data/`（原始 fastq、参考基因组、BAM）体积大，已在 `.gitignore` 中排除，不入库。

## 进度

- [x] 数据集核查与样本清单整理（`samplesheet.tsv`）
- [ ] Galaxy 注册与 RNA-seq 教程热身
- [ ] 取数 + FastQC/MultiQC 质控
- [ ] 比对 + 定量
- [ ] DESeq2 差异表达 + 图表
- [ ] GO/KEGG 富集
- [ ] 写分析报告（含结果解读章节）
- [ ] 整理可复现 workflow 并更新 README

## 已知局限

- **n = 2**：每个条件仅两个重复，且分属两个批次，统计功效有限。差异基因阈值建议 `|log2FC| > 1` 且 `padj < 0.05`，并在报告中说明检出力限制；交互项（培养方式 × ER 应激）只作探索性解读。
- **读长短（44 bp）**：2009 年数据，比对率与定量准确性不如现代读长，基因家族内部的区分度有限。
- **菌株与条件单一**：仅 RIB40、仅改良 CD 培养基、仅 DTT 诱导，结论外推需谨慎。
- **原文已做过固态 vs 液态比较**：本项目的增量价值在于重新分析、可复现流程，以及结合形态工程课题的解读视角，而非首次发现。

## 许可与数据来源

数据来自 NCBI GEO / SRA 公共库，使用须遵循 NCBI 数据使用政策并引用原文。本仓库代码以 MIT 许可开放。
