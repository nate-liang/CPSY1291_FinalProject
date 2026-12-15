# CPSY1291 Final Project

## Run the data alignment notebook

1. Clone the repository.
2. Install the notebook dependencies with `python -m pip install -r requirements.txt`.
3. Open `notebooks/02_data_alignment.ipynb` in Jupyter, VS Code, or another notebook editor and run its cells in order.

The required data is included in `data/`. No separate Drive folder or model download is required for this notebook. `01_category_counts.ipynb` also accepts the bundled data.

## Included data

- `things1854_clip.npz` contains the 1,854 concept IDs and their existing 512-dimensional CLIP image features, extracted without modification from the corresponding arrays in the course's `things1854_zoo.npz`.
- `category53_wide-format.tsv` is the THINGSplus category table from https://osf.io/download/pa9ry/.
- `behaviour/odd-one-out/variables/unique_id.txt` maps the human judgment IDs to object names.
- `behaviour/odd-one-out/data/triplet_dataset/` contains all training judgments in losslessly compressed `trainset.txt.gz` and the three original test files. NumPy reads the compressed training file directly.

The feature archive and judgments come from the CPSY1291 assignment data. THINGS data attribution and license terms are preserved in `data/LICENSE_THINGS.txt`. THINGS resources are available at https://osf.io/jum2f/ and https://osf.io/f5rn6/.

The current notebook covers loading and aligning the data. Model scoring is a subsequent step. Development notes are in `log.md` and `decisions.md`.
