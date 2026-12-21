# CPSY 1291 Final Project

**Kathleen Li and Nathan Liang**

We compare how well CLIP predicts people's odd-one-out choices from pictures versus object names. We ask whether the difference between the two encoders change for categories based on appearance, such as mammals, versus categories based on use, such as tools.

## Data

We use photographs, object names, category labels, and human judgments from THINGS. In each judgment, a person chose the odd object from a set of three. We keep judgments where all three objects belong to the same category.

- **Appearance:** mammal and produce (fruit and vegetables combined).
- **Function:** tool, container, electronic device, vehicle, and sports equipment.

Objects belonging to more than one of these seven categories are excluded. The main analysis has 2,378 judgments. There are another 36 eligible judgments in the test files, saved separately.

## Method

We use the image and text encoders from OpenAI CLIP ViT-B/32. Each encoder finds the most similar pair in a triple and chooses the remaining object. We then check whether that choice matches the person's answer.

We checked the supplied image features against features from our downloaded CLIP checkpoint. They did not match closely enough, so we re-encoded all 1,854 photographs. The image and text features therefore come from the same checkpoint. For text, we use the object names without adding a sentence around them.

Our main measure is text accuracy minus image accuracy in function categories, minus the same difference in appearance categories. A positive result means text does better relative to images in function categories. Neither encoder is trained on our judgment data.

We also check ambiguous object names, score an embedding learned from human judgments, and measure visual variety using early pretrained ResNet-18 features. We dropped the untrained ResNet prediction baseline to keep the main comparison focused on CLIP.

## Notebooks

| File | Purpose | Author |
| --- | --- | --- |
| `01_category_counts.ipynb` | Select categories and save object membership | Kathleen |
| `02_data_alignment.ipynb` | Match objects across the data files | Nathan |
| `03_clip_paired_predictions.ipynb` | Check CLIP and save both models' predictions | Nathan |
| `04_stats.ipynb` | Calculate the gap, uncertainty intervals, and supporting checks | Kathleen |
| `05_visual_variety.ipynb` | Measure visual differences within each category | Nathan |

## Setup

Install NumPy and pandas:

```sh
python -m pip install -r requirements.txt
```

Open the notebooks in Jupyter or VS Code and run their cells in order. The notebooks read THINGS data from the course folder, found automatically at `~/Desktop/CPSY1291/things` or set with `CPSY1291_THINGS`. The repository `data/` folder holds only our category list and the THINGS license.

### CLIP Predictions

Notebook 03 also requires:

```sh
python -m pip install torch torchvision Pillow ftfy regex tqdm
python -m pip install git+https://github.com/openai/CLIP.git@d05afc436d78f1c48dc0dbf8e5980a9d471f35f6
```

Set the `CPSY1291_THINGS` environment variable to the full course THINGS folder if the notebook does not find it. That folder needs the original feature archive, category table, judgment files, and photographs in `images_real/triplets/`.

The CLIP checkpoint downloads on the first run. If downloading it manually, save `ViT-B-32.pt` in `.cache/clip/` inside the repository.

### Statistics

Notebook 04 reads `data/final_categories.csv` and `outputs/clip_paired/paired_predictions.csv`. The prediction CSV is already on GitHub, so CLIP does not need to be rerun to analyze it.

For the human-embedding section, change `THINGS_DIR` to the folder containing `spose_embedding_66d_sorted.txt` and the validation judgments. Notebook 01 also has a local validation-file path and saves categories relative to the notebooks folder; check those paths before rerunning it.

## Saved Results

- `outputs/clip_paired/paired_predictions.csv`: the objects, category, human choice, both model choices, and correctness for every eligible judgment.
- `outputs/visual_variety/category_visual_variety.csv`: average visual distance within each of the seven categories.

The main gap is about 9.7 percentage points in the predicted direction. Images outperform text in six of seven categories. Both uncertainty intervals include zero, bootstrap −5.3 to 25.2 points and jackknife −0.6 to 20.0 points, so we cannot establish a reliable difference between the groups.

The checkpoint and most generated outputs are excluded from Git. The prediction CSV was added separately so it could be shared.

## Sources

The course supplied the THINGS images, judgments, and feature archive. Category labels come from [THINGSplus](https://osf.io/jum2f/), and the human embedding comes from the [THINGS Odd-One-Out Project](https://osf.io/f5rn6/). License information is in `data/LICENSE_THINGS.txt`.

Completed work is recorded in `log.md`. Earlier plans and later revisions are in `decisions.md`.
