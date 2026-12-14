# Predicting Chess Game Outcomes from Early-Game Features

Course project for *Métodos Basados en el Conocimiento* (2026), Licenciatura en Tecnologías para la Información en Ciencias, UNAM ENES Morelia.

**Author:** Enrique Luviano

## What it is

Can a chess game's winner be predicted from only a handful of pre-game and early-game features? This project compares four classifiers on ~20k real games from Lichess (via the public Kaggle "Chess Games" dataset):

| Model | Test accuracy |
|---|---|
| K-Nearest Neighbors | 0.643 |
| Naive Bayes | 0.602 |
| Decision Tree (CART) | **0.720** |
| Linear Regression | 0.647 |
| Voting ensemble (top 3) | 0.706 |

## Key findings

- A **rating-difference feature** (white rating − black rating) gave a small but consistent boost across models.
- Dropping the ~6% of drawn games raised Naive Bayes from ~20% to ~60% accuracy — draws were essentially unpredictable for every model.
- Removing `victory_status` early on avoided target leakage, but once draws were excluded it could be added back for a tiny gain.
- Decision trees beat the voting ensemble, likely because they exploit **interactions**: e.g. an unusual opening combined with a high rating points to a stronger player experimenting.
- Rare openings (used < 50 times) were collapsed into a single "unknown opening" category, which turned out informative: novices overwhelmingly play the passive Van't Kruijs Opening.

## Reproducing

```bash
pip install pandas scikit-learn matplotlib jupyter
jupyter notebook notebook.ipynb
```

The notebook reads `data/games.csv` (already cleaned to the 20,058 games used in the report).

## Building the PDF

Requires a TeX installation with `acmart` (TeX Live 2025+).

```bash
xelatex paper.tex
xelatex paper.tex   # second pass for references
```

## Layout

```
paper.tex       # LaTeX source (single file)
notebook.ipynb  # analysis: cleaning, feature engineering, models, cross-validation
figs/           # confusion matrices, ensemble plots
data/games.csv  # dataset used in the report
```

## Notes

- The original report was written for a class and kept its **casual tone** on purpose; it has not been edited for publication style.
- Text is in Spanish (the class language).
- This is *not* a published ACM submission: the ACM template is used in `nonacm` mode, so the copyright/DOI block that ships with the template has been removed.
- Shared under CC BY 4.0.

## Dataset

DataSnaek, *Chess Games*, Kaggle — <https://www.kaggle.com/datasets/datasnaek/chess>
