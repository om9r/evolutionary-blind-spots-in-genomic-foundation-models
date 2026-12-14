# EvoBlind: Evolutionary Blind Spots in Genomic Foundation Models

A preliminary comparative genomics and machine learning study of cross-species promoter recognition using frozen genomic foundation model embeddings.

## Research question

Can a classifier trained on human promoter sequences recognize promoters in mouse and zebrafish? Does the advantage of a genomic foundation model over simple sequence-based classifiers persist across species?

## Preliminary results

| Human-trained classifier | Human AUROC | Mouse AUROC | Zebrafish AUROC |
|---|---:|---:|---:|
| GC + CpG composition | 0.816 | 0.761 | 0.687 |
| 3–6-mer frequencies | 0.816 | 0.770 | 0.700 |
| Nucleotide Transformer | **0.912** | **0.824** | **0.717** |

| Model | Human − mouse AUROC | Human − zebrafish AUROC |
|---|---:|---:|
| Composition | 0.055 | 0.129 |
| K-mer | 0.046 | 0.116 |
| Nucleotide Transformer | 0.088 | 0.195 |

The frozen Nucleotide Transformer probe achieved the highest AUROC in every species, but its advantage over the k-mer baseline decreased from 0.096 in human to 0.017 in zebrafish. Calibration curves also suggested overconfidence in zebrafish. These are descriptive pilot results, not evidence of statistical significance or a causal evolutionary mechanism. Gaps are calculated from rounded AUROCs.

<!-- After adding the generated figures to your repository, uncomment these lines:
![Cross-species AUROC](figures/transfer_auroc.png)
![Transfer gap](figures/transfer_gap.png)
![Calibration](figures/calibration.png)
-->

## Methodology

1. Download reference genomes and GTF annotations from [Ensembl](https://ftp.ensembl.org/pub/), using a consistent numbered release. The protocol uses GRCh38 (human), GRCm39 (mouse), and GRCz11 (zebrafish).
2. Parse transcript and CDS features, sum CDS lengths per transcript, and retain autosomal protein-coding transcripts with annotated CDS. Select one transcript per gene: canonical first, longest CDS second, transcript ID as deterministic tie-breaker. Human selection yielded 18,815 transcripts (18,814 canonical).
3. Extract 512 bp TSS-centered windows from FASTA, reverse complementing minus-strand windows so the TSS is always at index 256. Reject ambiguous or out-of-bounds sequences.
4. Generate one putative background window per positive on the same chromosome, matching GC fraction within 0.02 and assigning the same strand. Exclude windows overlapping ±2 kb around any annotated transcript TSS, ambiguous bases and previously selected negative windows. Record unmatched positives.
5. Target 1,000 pairs per species for the pilot; remove exact and reverse-complement duplicates by removing affected pairs. Preserve pairs during splitting.
6. Train only on human chromosomes 1–16; tune on 17–19; test on 20–22. Reserve mouse and zebrafish for external evaluation.
7. Compare standardized GC/CpG logistic regression, L1-normalized 3–6-mer logistic regression, and a standardized logistic regression probe on frozen last-layer mean-pooled [Nucleotide Transformer v2 50M multi-species](https://huggingface.co/InstaDeepAI/nucleotide-transformer-v2-50m-multi-species) embeddings. Exclude padding and special tokens during pooling.
8. Select regularization C from 0.01, 0.1, 1, 10 using human validation average precision. Select the balanced-accuracy threshold on human validation only. Evaluate AUROC, average precision, sensitivity, specificity, balanced accuracy, Brier score, transfer gaps and calibration. Use matched-pair bootstrap for uncertainty.

## Setup

Python 3.10 is a suggested starting environment. Exact tested versions should be recorded from the completed run.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install numpy pandas scipy scikit-learn biopython pyfaidx pyarrow tqdm matplotlib seaborn joblib torch transformers accelerate huggingface_hub
```

Use the checkpoint's documented compatible Transformers version and review any remote model code before enabling `trust_remote_code`. A GPU is helpful but not required for a small pilot.

## Data preparation

Download primary-assembly FASTA and matching GTF files, decompress them, and organize them as follows:

```text
data/raw/human/genome.fa
data/raw/human/annotation.gtf
data/raw/mouse/genome.fa
data/raw/mouse/annotation.gtf
data/raw/zebrafish/genome.fa
data/raw/zebrafish/annotation.gtf
```

Record assembly, Ensembl release, download URL, date and SHA-256 checksum for each input. Verify chromosome names and lengths before extracting sequences. Do not commit full genomes or model weights.

## Suggested repository layout

The following is a proposed organization for the existing implementation; script names are not a claim that these files have already been created.

```text
EvoBlind/
├── README.md
├── requirements.txt
├── data_manifest.tsv
├── src/
│   ├── 01_build_dataset.py
│   ├── 02_annotate_and_split.py
│   ├── 03_baselines.py
│   ├── 04_embed.py
│   └── 05_evaluate.py
├── notebooks/
├── data/processed/
├── models/
├── results/
├── figures/
└── tests/
```

## Reproducing the experiment

Run the existing notebook or implementation in the following order: transcript parsing and selection; positive extraction; GC-matched negative sampling for each species; deduplication and splitting; baseline training; frozen embedding extraction and caching; linear probe fitting; evaluation and figure generation. If converting notebook cells to scripts, preserve this order and add explicit input/output paths before documenting command-line invocations.

Expected outputs from the workflow include `master_dataset.parquet`, `nt_embeddings.npz`, `nt_metadata.json`, trained model files, `thresholds.json`, `predictions.parquet`, `transfer_metrics.csv`, `confidence_intervals.csv`, `transfer_gap_intervals.csv`, and the three figures above. Confirm actual files before publishing.

Use seed 42 and save the model checkpoint commit, software versions (`pip freeze > requirements.txt`), final sample counts per split, chosen C values, thresholds and bootstrap intervals. Cache embeddings together with sample IDs. Verify sequence length, pair balance, GC tolerance, TSS-mask exclusion and split integrity.

## Limitations

- Annotated TSS windows and sampled backgrounds are proxy labels, not experimentally verified promoter activity.
- GC matching does not control every composition, repeat or genomic-context difference.
- Chromosome splitting and exact deduplication do not guarantee orthogroup independence.
- The foundation model may have encountered the target genomes during pretraining; this is downstream cross-species transfer, not unseen-genome pretraining generalization.
- Calibration applies to the balanced benchmark, not genome-wide promoter prevalence.
- Final sample counts, exact software versions and numerical uncertainty intervals should be added from the actual run. Only the supplied AUROC and calibration plots are summarized here.

## Future work

- [ ] Orthology-aware and orthogroup-disjoint evaluation
- [ ] Conservation and repeat annotation; adjusted false-negative analysis
- [ ] Repeat- and genic-context-matched robustness experiments
- [ ] TBP motif perturbation with matched substitution controls
- [ ] Comparison with DNABERT-2

## Resources

- [Ensembl](https://www.ensembl.org/)
- [Nucleotide Transformer checkpoint](https://huggingface.co/InstaDeepAI/nucleotide-transformer-v2-50m-multi-species)
- [scikit-learn](https://scikit-learn.org/stable/)
- [Biopython](https://biopython.org/)

## Author

Omar Ali — independent computational genomics project.

Project status: preliminary benchmark completed; biological mechanism analysis ongoing. Choose a repository license before distributing code.
