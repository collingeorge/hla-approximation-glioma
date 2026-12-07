# Genome build mismatch silently corrupts neoantigen prediction from the TCGA MC3 callset

**Collin B. George, BS** · Independent research
ORCID [0009-0007-8162-6839](https://orcid.org/0009-0007-8162-6839)
6 December 2026

---

## Summary

The TCGA MC3 public mutation callset reports variant coordinates on **GRCh37**.
Resolving those coordinates against a GRCh38-era Ensembl release discards about
6% of variants outright and silently generates incorrect peptides for a further
2% — the second category being the dangerous one, because it fails without
any error.

Measured across 39,806 missense variants in 531 TCGA glioma cases:

| Annotation | Variants resolved | Reference amino acid mismatch |
|---|---|---|
| Ensembl GRCh37 | 39,806 / 39,806 (100%) | **0 (0.0000%)** |
| Ensembl GRCh38, release 108 era | ~93.6% | **2.45% of those resolved** |

Roughly **8.7% of the input is compromised** by the wrong annotation choice,
and only the first 6.4% announces itself.

## Why this is worth writing down

Neoantigen prediction pipelines take somatic variants, reconstruct the mutant
protein, and slide a window across the mutated residue to generate candidate
peptides. Reconstructing the protein requires a genome annotation. If that
annotation disagrees with the callset's coordinates, you do not get an error —
you get a peptide built around the wrong amino acid.

A pipeline in that state reports plausible counts, produces plausible peptides,
and correlates with tumour mutational burden exactly as expected. Nothing looks
wrong.

MC3 is among the most widely used somatic callsets in cancer genomics, and
current Ensembl releases are the natural default for anyone building a pipeline
today. The mismatch is easy to create by accident and invisible once created.

## The check

For every missense variant, compare the reference amino acid the callset
reports at `Protein_position` against the residue the annotation reports at
that position of that transcript. They should agree.

```python
from pyensembl import EnsemblRelease
ens = EnsemblRelease(75)          # GRCh37, matching MC3

def ref_aa_matches(transcript_id, protein_position, amino_acids):
    """amino_acids is VEP-style 'R/H'; protein_position is 1-based."""
    tid = transcript_id.split(".")[0]
    pos = int(str(protein_position).split("/")[0].split("-")[0])
    ref = amino_acids.split("/")[0]
    seq = ens.transcript_by_id(tid).protein_sequence
    if seq is None or pos > len(seq):
        return "unresolved"
    return "match" if seq[pos - 1] == ref else "mismatch"
```

Run it before prediction, report the rate, and treat anything above about 1% as
a stop condition rather than a footnote. It costs minutes and it is the
difference between a pipeline you can defend and one you cannot.

## What the perfect score does and does not mean

The GRCh37 result is 0 mismatches in 39,806 variants. That is **not independent
validation**, and should not be presented as such: MC3's own VEP annotation was
produced against this same GRCh37 annotation set, so complete agreement largely
confirms internal consistency. It is close to tautological.

It is nevertheless exactly the property peptide generation requires. The
generator must answer *what residue does the callset say is there*, not *what
does the newest annotation think*. Using a later release introduces
disagreement with your own input, and corrupts part of the output without
saying so.

## Method

- **Variants:** `mc3.v0.2.8.PUBLIC.maf.gz`, TCGA PanCanAtlas, open access.
  SHA-256 `cb0caa0e…aa3f6b81`. All 3,600,963 rows carry `NCBI_Build = GRCh37`;
  no mixed builds.
- **Cohort:** 531 TCGA GBM/LGG cases present in both the PanImmune neoantigen
  file and the pMHC reference summary; 39,806 missense variants across 13,539
  transcripts.
- **GRCh37 annotation:** Ensembl GRCh37 REST endpoint, all 13,539 transcripts
  returned, no failed batches.
- **GRCh38 comparison:** Ensembl REST current release, measured on a random
  1,500-transcript sample (4,456 variants) drawn from the full TCGA set.
  6.37% of variants unresolved; 2.445% mismatched among those resolved. Of
  variants resolvable by both annotations, 386 were correct only on GRCh37 and
  **zero** were correct only on GRCh38.

Two notes on scope. The GRCh38 figure comes from a sample, not the full cohort,
so treat it as an estimate with the GRCh37 figure as the exact one. And the
GRCh37 REST endpoint serves a frozen annotation that is close to release 75 but
is not pinned to a release number; a local `pyensembl` release 75 install is
preferable for anything you intend to publish, and any discrepancy should be
reported rather than reconciled quietly.

## One thing I got wrong on the way

The Ensembl REST `sequence/id` endpoint returns the **protein** identifier
(`ENSP…`) in its `id` field, even when you submitted a transcript (`ENST…`).
The submitted identifier comes back in `query`.

Keying results on `id` matches nothing at all, and the failure presents as a
clean, confident 100% unresolved rate — which looks like a real finding about
annotation coverage rather than a bug. Key on `query`.

## Availability

The cohort table, the stage-by-stage attrition counts and the full method are
in this repository: [results/cohort.csv](results/cohort.csv),
[results/pipeline_attrition.csv](results/pipeline_attrition.csv),
[ANALYSIS_PLAN.md](ANALYSIS_PLAN.md) and
[STAGE1-2_RESULTS.md](STAGE1-2_RESULTS.md). Raw inputs are not redistributed;
acquisition URLs, retrieval dates and checksums are in
[docs/data_acquisition.md](docs/data_acquisition.md).

This note reports a methodological measurement. It makes no claim about glioma
biology, neoantigen immunogenicity, or clinical practice.
