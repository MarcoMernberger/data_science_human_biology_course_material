# Course data

All data in this folder are **simulated**. They imitate a cancer research study, the fictional
CRC-P53 study, but they contain **no real patient data**, and the DNA sequences are random
sequences, not real gene sequences.

- `raw/`: the original data files. Notebooks only read them; never change or overwrite these
  files.
- `processed/`: files that you write yourself, only where an exercise asks for it (for example
  `crc_patients_clean.csv` in Hands-on 06).

All text files use the UTF-8 encoding.

## The study

The fictional CRC-P53 study follows 60 patients with colorectal cancer (IDs `P001` to `P060`). For
every patient there is a tumor sample (suffix `_T`) and a matched normal sample (suffix `_N`).
The study also contains experiments with the colorectal cancer cell line HCT116 (*TP53* wild type
and *TP53* knockout) and the drug Nutlin-3a, and a drug screen of tumor organoids grown from
tumors of the cohort.

## Files

### `raw/crc_amplicons.fasta` (Block 04)

DNA sequences of PCR products (amplicons) from the tumor samples of four patients, in the FASTA
format.

- Each record starts with a header line `>` followed by the name `<patient>_<gene>_<region>`, for
  example `>P001_TP53_ex5` (patient P001, gene *TP53*, exon 5).
- The sequence follows on the next lines, wrapped after 60 bases.
- Genes: *TP53*, *KRAS*, *APC*. Lengths: 150 to 300 bases.
- Letters: `A`, `C`, `G`, `T`; `N` stands for a base that could not be determined.

### `raw/crc_counts_small.csv` (Block 05)

Raw RNA-seq read counts of 10 genes in 8 samples (tumor and normal sample of four patients).

- One row per gene; the first column `gene` holds the gene symbol.
- One column per sample (`P001_T`, `P001_N`, ...): the number of sequencing reads assigned to the
  gene in that sample.

### `raw/crc_library_sizes_small.csv` (Block 05)

One row per sample of `crc_counts_small.csv`, in the same order.

| Column | Meaning |
|---|---|
| `sample_id` | sample ID: patient ID and `_T` (tumor) or `_N` (normal) |
| `tissue_type` | `tumor` or `normal` |
| `library_size` | total number of sequenced reads of the sample (all genes) |

### `raw/crc_patients.csv` and `raw/crc_patients.xlsx` (Blocks 06, 07, 10; practice)

One row per patient: clinical data and mutation status. The Excel file contains the same table.

| Column | Meaning | Unit or values |
|---|---|---|
| `patient_id` | patient ID | `P001` to `P060` |
| `age_years` | age at diagnosis | years |
| `sex` | sex | `female`, `male` |
| `height_cm` | body height | cm |
| `weight_kg` | body weight | kg |
| `tumor_stage` | tumor stage (UICC) | `I` to `IV` |
| `tumor_site` | location of the tumor | `right colon`, `left colon`, `rectum` |
| `tp53_status`, `kras_status`, `apc_status` | somatic mutation status of the gene in the tumor | `mutant`, `wild type` |

### `raw/crc_samples.csv` (Block 06)

The sample sheet of the RNA sequencing: one row per sample.

| Column | Meaning | Unit or values |
|---|---|---|
| `sample_id` | sample ID: patient ID and `_T` (tumor) or `_N` (normal) | |
| `patient_id` | patient ID | |
| `tissue_type` | tissue of the sample | `tumor`, `normal` |
| `batch` | sequencing batch | `B1`, `B2`, `B3` |
| `rin` | RNA integrity number, a quality score of the RNA | 1 (degraded) to 10 (intact) |
| `library_size` | total number of sequenced reads | reads |

### `raw/crc_mutations.csv` (practice)

One row per somatic mutation found in a tumor.

| Column | Meaning |
|---|---|
| `patient_id` | patient ID |
| `gene` | `TP53`, `KRAS` or `APC` |
| `protein_change` | the change in the protein, for example `G12D` (glycine 12 replaced by aspartate) or `R1450*` (a stop codon) |
| `allele_frequency` | fraction of sequencing reads that carry the mutation (0 to 1) |

### `raw/crc_expression_counts.tsv` (Block 08)

Raw RNA-seq read counts of 22 genes in all 120 samples of the study, as a tab-separated file.

- One row per sample; the first column `sample_id` holds the sample ID (as in `crc_samples.csv`).
- One column per gene (gene symbol): the number of sequencing reads assigned to the gene.

### `raw/crc_expression_log2cpm.csv` (Blocks 08, 09, 10; practice)

The same samples and genes, normalised: log2(CPM + 1), where CPM = count / library size x
1,000,000 and the library size is the total number of sequenced reads of the sample (column
`library_size` of `crc_samples.csv`). One row per sample.

| Column | Meaning | Unit or values |
|---|---|---|
| `sample_id` | sample ID: patient ID and `_T` (tumor) or `_N` (normal) | |
| `patient_id` | patient ID | |
| `tissue_type` | tissue of the sample | `tumor`, `normal` |
| `batch` | sequencing batch | `B1`, `B2`, `B3` |
| `tp53_status`, `kras_status`, `apc_status` | mutation status of the patient's **tumor**; repeated in the row of the normal sample | `mutant`, `wild type` |
| one column per gene (`CDKN1A` ... `ACTB`) | expression of the gene | log2(CPM + 1) |

### `raw/hct116_nutlin_viability.csv` (Blocks 07, 09)

Viability of HCT116 cells after 72 h of treatment with the MDM2 inhibitor Nutlin-3a: one row per
well.

| Column | Meaning | Unit or values |
|---|---|---|
| `experiment_id` | independent experiment (biological replicate) | `E1`, `E2`, `E3` |
| `cell_line` | cell line | `HCT116_TP53_wt` (*TP53* wild type), `HCT116_TP53_ko` (*TP53* knockout) |
| `replicate` | technical replicate (well) within the experiment | 1 to 3 |
| `concentration_uM` | Nutlin-3a concentration | µM |
| `viability_percent` | viability relative to the DMSO control of the same experiment | % |

### `raw/hct116_growth_curves.csv` (Blocks 07, 08)

Growth of HCT116 cells, measured by an imaging system as the percentage of the well surface
covered by cells (confluence) every 24 h. The system exports one scan of all wells per time point.
One row per well and time point.

| Column | Meaning | Unit or values |
|---|---|---|
| `time_h` | time after seeding | h (0 to 120) |
| `well` | well of the plate (one culture) | for example `B2` |
| `cell_line` | cell line | `HCT116_TP53_wt`, `HCT116_TP53_ko` |
| `treatment` | treatment from 0 h on | `DMSO` (solvent control), `Nutlin-3a` (5 µM) |
| `replicate` | replicate well of the same cell line and treatment | 1 to 3 |
| `confluence_percent` | confluence | % of the well surface |

### `raw/hct116_qpcr_wide.csv` (Block 09)

qPCR time course of HCT116 cells treated with 10 µM Nutlin-3a and harvested after 0, 4, 8 and
24 h (0 h: untreated). For each cell line and time point there are 3 biological replicates
(independent cultures); the cDNA of each culture was measured in 3 wells (technical replicates).
The file is the export of the qPCR instrument, one row per well.

| Column | Meaning | Unit or values |
|---|---|---|
| `well` | well of the qPCR plate | for example `A1` |
| `cell_line` | cell line | `HCT116_TP53_wt`, `HCT116_TP53_ko` |
| `time_h` | time after the start of the treatment | h (0, 4, 8, 24) |
| `bio_replicate` | biological replicate (culture) | 1 to 3 |
| `tech_replicate` | technical replicate (well of the same cDNA) | 1 to 3 |
| `ct_CDKN1A`, `ct_MDM2` | Ct of the p53 target genes *CDKN1A* (p21) and *MDM2* | cycles |
| `ct_GAPDH` | Ct of the reference gene *GAPDH* | cycles |

### `raw/hct116_qpcr_long.csv` (practice)

The same qPCR export as a long table: one row per well and gene, with the columns `well`,
`cell_line`, `time_h`, `bio_replicate`, `tech_replicate`, `gene` (`CDKN1A`, `MDM2`, `GAPDH`) and
`ct` (cycles).

### `raw/crc_organoid_screen.csv` (Block 10; practice)

Drug screen of 20 tumor organoids grown from tumors of the cohort. Each organoid was treated with
four drugs at seven concentrations, in three technical replicate wells per concentration, on eight
plates. Viability was measured relative to untreated wells of the same organoid. One row per well.

| Column | Meaning | Unit or values |
|---|---|---|
| `plate` | plate | `PL1` to `PL8` |
| `organoid_id` | organoid | `ORG01` to `ORG20` |
| `patient_id` | patient whose tumor the organoid was grown from | for example `P005` |
| `tp53_status`, `kras_status` | mutation status of the tumor | `mutant`, `wild type` |
| `drug` | drug | `5-FU`, `oxaliplatin`, `Nutlin-3a`, `cetuximab` |
| `concentration_uM` | drug concentration | µM |
| `replicate` | technical replicate well | 1 to 3 |
| `viability_percent` | viability | % of untreated wells |
