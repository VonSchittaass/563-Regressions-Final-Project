# Pattern Discovery in a Five-Class Cancer RNA-Seq Dataset

Research blog for the Fall 2026 Regression Analysis (16:960:563) course project,
Data Analysis Track — Denis Parfilko.

This repository hosts the project's **final report as a research blog** on GitHub Pages.

## Contents

| Path | What it is |
|---|---|
| `index.html` | The blog post itself (single static HTML page, no build step) |
| `figures/` | The 18 analysis figures referenced by the post |
| `code/` | The complete reproducible Python pipeline (7 scripts + driver) |
| `assets/katex/` | Vendored KaTeX for math rendering (works offline / no CDN) |
| `Cancer_RNASeq_Analysis_Report.pdf` | PDF version of the same report |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |

## View the blog

<https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/>

(replace with your actual GitHub Pages URL once enabled — see the setup guide)

## Regenerate the analysis

```bash
cd code
# put cancer1.csv ... cancer5.csv + labels.csv into ./data  (or export CANCER_DATA_DIR=/path/to/csvs)
pip install -r requirements.txt
python run_all.py
```

Every number in the blog is read from the JSON files this pipeline writes to
`code/results/`. One global seed (`SEED = 42`) makes everything deterministic.

## Data

UCI Machine Learning Repository — *Gene Expression Cancer RNA-Seq*
(PANCAN HiSeq extraction): https://archive.ics.uci.edu/dataset/401 — CC BY 4.0.
