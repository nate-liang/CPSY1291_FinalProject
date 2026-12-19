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

## Paired prediction handoff

Run `notebooks/03_clip_paired_predictions.ipynb` to generate `outputs/clip_paired/paired_predictions.csv`. It requires the full course `things` folder (including photographs), the dependencies listed in the notebook, and the official CLIP ViT-B/32 checkpoint. Set `CPSY1291_THINGS` to that folder if needed. The checkpoint downloads on first run.

Each row represents one eligible judgment, preserving repeated judgments. `split` and zero-based `source_row` identify its source; test rows index testset1, testset2, then testset3 concatenated. Object IDs index the feature archive's concepts. `image_correct` and `text_correct` compare model choices with the human-selected third object. `text_minus_image` is +1, 0, or -1. Tie flags allow ties to be excluded. Training judgments are the main comparison; test judgments are separate. Statistical inference is left for Kathleen.
