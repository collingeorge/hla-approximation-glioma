# Stage 1 results — 26 October 2026

Run on a Windows machine under Application Control, using PowerShell and the
Ensembl GRCh37 REST API. No Python, no cloud notebook, no account required.
This substitutes for `src/stage1.py`, which could not be executed locally.

**Gate status: PASS.** Stage 2 may proceed.

> **Correction, 6 December 2026.** The section on specimen type below originally
> concluded that hypermutation in this cohort is "more plausibly constitutional
> or sporadic MMR deficiency" and that temozolomide attribution is "almost
> certainly wrong." Mutational spectra have since been computed and do not
> support either statement. The section is revised and the analysis is reported
> under *Hypermutation mechanism* below.

---

## Cohort

531 patients, being every TCGA GBM/LGG case present in both the PanImmune
neoantigen file and the pMHC reference summary.

| | GBM | LGG | Total |
|---|---|---|---|
| Patients | 123 | 408 | 531 |
| Specimen type | **all 01 (primary)** | **all 01 (primary)** | 531 |
| Missense variants | 17,293 | 22,513 | 39,806 |
| Median variants/patient | 43 | 24 | — |
| Mean variants/patient | 140.6 | 55.2 | — |
| Max variants/patient | 10,817 | 9,642 | — |

The gap between median and mean, and the five-figure maxima, are the
hypermutators. They are a small minority pulling the mean far above the median,
which is the expected shape and a sanity check that the cohort is behaving.

Reference burden from the pMHC file (patient-HLA based, the comparator for
Stage 3): mean 237.5 binding pMHC in GBM, 79.3 in LGG, range 0–18,807.

### Every specimen is a primary tumour

Not one recurrence (`sample_type` 02) in 531 patients.

A previous analysis by this author attributed its hypermutated stratum to
temozolomide-induced hypermutation, conceding only that TMZ attribution "cannot
be confirmed." Specimen type is checkable, and it establishes **timing, not
mechanism**: these specimens were catalogued as resected before adjuvant
therapy, which makes post-treatment alkylator hypermutation an unlikely
explanation for most of the cohort.

It does not establish what the mechanism *is*, and it does not rule alkylator
damage out in every case. See below.

## Hypermutation mechanism

*Added 6 December 2026. Cohort characterization, not a research result; the
mechanisms of glioma hypermutation are established in the literature
(Acta Neuropathologica 2023; Nature Genetics 2026).*

All 3,600,963 MAF rows were rescanned and a 96-channel trinucleotide spectrum
computed per patient, normalised to pyrimidine reference. **Six of 531 patients
exceed TMB ≥ 10/Mb** (total variants ÷ 38 Mb).

| Patient | Type | SNVs | C>T | CpG share of C>T | C>A | Dominant channels | Reading |
|---|---|---|---|---|---|---|---|
| TCGA-06-5416 | GBM | 18,258 | 60% | 61% | 26% | T[C>T]G 19.4%, T[C>A]T 15.4% | POLE (SBS10a + SBS10b peaks) |
| TCGA-DU-6392 | LGG | 15,669 | 60% | 54% | 24% | G[C>T]G, C[C>A]T, A[C>T]G | Mixed; not confidently assignable |
| TCGA-DU-6407 | LGG | 2,661 | 97% | 3.6% | 0.7% | C[C>T]C, G[C>T]C, T[C>T]C | SBS11-like (alkylator) |
| TCGA-19-1787 | GBM | 845 | 92% | 91% | 3.1% | G[C>T]G, A[C>T]G, C[C>T]G | Clock-like (SBS1) |
| TCGA-HT-8564 | LGG | 630 | 92% | 91% | 3.0% | A[C>T]G, G[C>T]G, C[C>T]G | Clock-like (SBS1) |
| TCGA-DU-7298 | LGG | 407 | 4.7% | — | 89% | C[C>A]T, C[C>A]A, T[C>A]C | C>A dominant; possible oxidative artifact |

Non-hypermutated baseline (10 largest, pooled, n = 2,044): C>T 54.5%, CpG share
of C>T 70.6%, C>A 16.6%.

**These six do not share a mechanism.** One is POLE. One carries an alkylator
profile. Two are CpG-C>T dominated above 90%, which is clock-like deamination
rather than a repair defect — they cross the TMB threshold without being
hypermutators in the mechanistic sense. One is almost entirely C>A, a pattern
more consistent with oxidative damage or a sequencing artifact. One is mixed.

The supportable statement is that hypermutation in this cohort is
**mechanistically heterogeneous, and a TMB threshold alone does not identify a
coherent biological group.**

### An open provenance question

TCGA-DU-6407 shows a textbook SBS11 profile — 97% C>T, only 3.6% of it at CpG,
concentrated at NpCpC and NpCpT — in a specimen whose barcode ends `-01`
(Primary Solid Tumor), as do all 531.

Either prior alkylator exposure is not captured by the barcode, or the specimen
label is wrong, or the signature call is unreliable at this sample size. This
should be checked against GDC treatment annotation before anyone describes this
cohort as alkylator-naive.

### Discrepancy with the withdrawn analysis

The withdrawn Section 4 of the companion manuscript reported **37 hypermutated
of 243** samples. This run finds **6 of 531**. Those cannot both describe the
same underlying data. The difference is presumably a different TMB denominator
or variant-counting rule; the withdrawn section stated neither, and its code no
longer exists. This is independent evidence that those numbers were unreliable.

### Limitations of the spectra

Channels were summarised by substitution type and CpG share, **not** deconvolved
against COSMIC reference signatures. The POLE and SBS11 calls are clear on
inspection; the mixed case is not callable this way. n = 6, so every statement
describes individual samples rather than a population. The TMB denominator
(38 Mb) is approximate and the threshold choice moves group membership. No
artifact filtering was applied, which matters most for the C>A-dominant case.

---

## Annotation gate

| | Value |
|---|---|
| Variants evaluated | 39,806 |
| Resolved against Ensembl GRCh37 | 39,806 (100.00%) |
| Unresolved | 0 |
| Reference AA match | 39,806 |
| **Reference AA mismatch** | **0 (0.0000%)** |
| GBM | 17,293 resolved, 0 mismatch |
| LGG | 22,513 resolved, 0 mismatch |

All 3,600,963 MAF rows carry `NCBI_Build = GRCh37`. No mixed builds.
All 13,539 unique transcripts resolved; no failed REST batches.

Plan threshold was ≤1% mismatch. Observed 0.0000%.

The cohort was independently rebuilt from a fresh download on 6 December 2026
(SHA-256 identical) and returned **exactly 531 patients**, matching
`results/cohort.csv`.

### The necessary caveat

**This is not independent validation and must not be written up as though it
were.** MC3's VEP annotation was produced against this same GRCh37 annotation
set, so complete agreement largely confirms internal consistency. It is close
to tautological.

It is nevertheless the property peptide generation requires: the generator must
answer *what residue does the callset say is there*, not *what does the newest
annotation think*. Resolving MC3 coordinates against Ensembl 108/GRCh38 instead
discards about 6.4% of variants and silently mis-generates a further 2.4%,
measured on a random 1,500-transcript sample. Both numbers belong in the
Methods of any resulting paper.

---

# Stage 2 results — peptide generation

Complete. 8–11mers generated around every variant position, from the GRCh37
protein sequences retrieved in Stage 1.

| | Value |
|---|---|
| Variants processed | 39,806 |
| Variants skipped | **0** |
| Peptide instances | 1,494,894 |
| Unique peptides | 1,448,687 |
| Mean peptides per variant | 37.6 |
| Runtime | 263 s |

## Internal consistency

For a peptide of length *L*, exactly *L* windows contain the mutated residue,
so instance counts should divide to roughly the variant count. They do:

| Length | Instances | ÷ length |
|---|---|---|
| 8 | 315,460 | 39,432 |
| 9 | 354,378 | 39,375 |
| 10 | 393,182 | 39,318 |
| 11 | 431,874 | 39,261 |

All four land within 0.5% of the 39,806 variant total, the shortfall being
variants close enough to a protein terminus to lose windows. Nothing is
silently dropping out.

## Positive control

The pipeline independently reproduces the IDH1 R132H epitope:

```
TCGA-02-2483  R132H  WVKPIIIGH
TCGA-02-2483  R132H  VKPIIIGHH
TCGA-02-2483  R132H  KPIIIGHHA
TCGA-02-2483  R132H  PIIIGHHAY
TCGA-02-2483  R132H  IIIGHHAYG
```

The tiling matches the IDH1 reference sequence `…GWVKPIIIG[R>H]HAYGDQYRAT…`
exactly, and the same peptides appear in other R132H-positive cases
(TCGA-06-0129 among them), as they must.

Note what this does and does not establish. It confirms the **pipeline**
generates the correct mutant peptide — a software check. It says nothing about
immunogenicity, and the clinically validated IDH1 R132H epitope is MHC class II
restricted, whereas these are class I candidates.

## Artefacts

| File | Size | Status |
|---|---|---|
| `results/cohort.csv` | 44 KB | committed |
| `results/pipeline_attrition.csv` | 0.4 KB | committed |
| `cohort_missense.tsv` | 2.9 MB | regenerable |
| `cohort_peptides.tsv` | 87.7 MB | regenerable; Zenodo at release |
| `unique_peptides.txt.gz` | 3.6 MB | regenerable |
| `mc3.v0.2.8.PUBLIC.maf.gz` | 718 MB | not redistributed; see `docs/data_acquisition.md` |

The attrition table has no unexplained gaps. An unreconciled variant count was
the defect that sank the previous attempt; every count here traces end to end.

---

# Stage 3 — pending

Binding prediction is the first step the originating machine cannot run:
MHCflurry needs Python, and Application Control forbids it.

**Scale:** 1,448,687 unique peptides against 6 supertype alleles. The
presentation predictor returns the best allele per peptide, so this is
1.45M rows rather than 8.7M — and best-allele is the quantity the analysis
uses, since the question is how many peptides bind *any* allele in the panel.

`src/stage3.py` targets a GitHub Codespace and writes `predictions.tsv.gz`.
Until it runs, this study has no result.
