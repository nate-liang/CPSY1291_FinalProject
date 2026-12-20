## Log for Data

I created a folder on my Desktop called 'CPSY1291' and then downloaded the things data folder provided by the course, so my setup path is `~/Desktop/CPSY1291/things`.

### Dec 12 - Kathleen 

- Copied the `things` folder from the course Google Drive (`MyDrive/cpsy1291/things`, the folder used in A2). It has the THINGS odd-one-out judgments in `behaviour/odd-one-out/data/triplet_dataset` (train set 4,120,663 judgments, test sets 88,448, plus a validation set) and the network features in `things1854_zoo.npz`.
- Downloaded `category53_wide-format.tsv` from the THINGS database on OSF (https://osf.io/jum2f, folder `03_category-level`). It lists which of 53 higher-level categories each of the 1,854 objects belongs to (1 = member, 0 = not), from THINGSplus.
- Downloaded `category-level_description` from the same OSF folder. It explains the category files and their columns.
- Added `.gitignore` so data files and Jupyter backups never get uploaded.
- Started `notebooks/01_category_counts.ipynb`. It loads the object names and the test and train triplets (the test count matches A2), checks which data files we have, and loads the category file.

### Dec 13 - Kathleen 
- Made many categorization decisions and created decision.md to log all the finals changes I want to make for how to categorize the data.
- Downloaded `spose_embedding_66d_sorted.txt` from the THINGS odd-one-out repository on OSF (https://osf.io/f5rn6, folder `data`). The 66-dimension human embedding fit to the odd-one-out judgments, used as our human ceiling.
- Downloaded semantic-embedding_sensevec-augmented-with-wordvec_things.csv from the THINGS database on OSF, https://osf.io/jum2f, folder 02_object-level, semantic-embedding_things. Word sense vectors for each object name, with word vectors filling in missing ones. Used as our text model. 10 objects still have no vector and are left out for every model.

### Dec 15 - Nathan

- Started `notebooks/02_data_alignment.ipynb`. It loads the 1,854 object IDs and CLIP image features from the course data, maps the training and test judgment IDs to the feature-file order, and aligns the category table by `uniqueID`.
- Checked that the object IDs match across files and that the judgment counts match A2 (4,120,663 training and 88,448 test). Combined fruit and vegetables into produce and printed counts for the seven planned categories before overlap removal. Category filtering and model scoring are still next.
- Added the files needed to run the notebooks under `data/`, including a smaller archive containing the existing CLIP image features and compressed training judgments. Included the THINGS license, added `requirements.txt`, and updated the README with setup instructions.
- Fixed the missing training-judgment load in `01_category_counts.ipynb` and updated both notebooks to use the included data.

## Dec 17 - Changes after the feedback

- Hypothesis is a different question from the one in our proposal, which compared the network with how much people agree with each other. We changed it because almost no triplets inside a single category were judged more than once.
- The THINGS human embedding is reported as an estimate of how predictable people are, not a noise ceiling. This replaces "human ceiling" above.
- Visual variety: for each category, the average distance between its objects in low-level image features, an early ResNet-18 layer if available, otherwise pixels. Exploratory.
- Overlap order: categories below the minimum are dropped first, then objects that belong to more than one of the remaining categories are left out, and counts are redone. Applying the rule across all 11 candidates would have removed objects shared with categories we don't use, cutting tool from 594 to 62 triplets.
- Category source: the 53 THINGSplus categories. Mammal is one of these 53. Produce is our merge of fruit and vegetable.
- Updated limits to reflect the categories we were using to train.

### Dec 18 - Nathan

- Added `03_clip_paired_predictions.ipynb` to predict the odd one out using CLIP image features and CLIP text features from the object names.
- Kept the seven selected categories and removed objects belonging to more than one of those categories. Objects shared with categories we had dropped were kept. The remaining training counts were mammal 401, produce 243, tool 594, container 661, electronic device 149, vehicle 184, and sports equipment 146.
- Checked the CLIP checkpoint and compared features from 16 photographs with the course's saved image features. They did not match closely enough, so re-encoded all 1,854 photographs with the same model used for text.
- Saved 2,378 training and 36 test judgments in `outputs/clip_paired/paired_predictions.csv`. Each row includes the objects, category, human choice, both model choices, and whether each model was correct, so Kathleen can use it for the stats. Checked for duplicate rows and verified sample predictions with separate cosine calculations. Neither model had any ties.

### Dec 19 - Kathleen
- Renamed code to match Nate's
- Recorded in decisions.md the re-encoded CLIP image features, the plain-name text input, and a robustness check that leaves out the 18 objects with ambiguous names. Decided before looking at any model accuracies.
- Added notebooks/04_stats.ipynb to calculate the function–appearance gap, bootstrap and jackknife intervals over objects, and the ambiguous-name robustness check.
- Validated on simulated data with a known gap of 0.10. The bootstrap interval was wider than expected, so added jackknife as a second check. Documented decisions in decisions.md before analyzing real data.
- Analyzed Nate’s paired_predictions.csv (2,378 training judgments, all objects matching final_categories.csv). Images outperformed text in every category except vehicle.
- Found a gap of 0.097 in the predicted direction, but it was not statistically reliable (bootstrap interval −0.05 to 0.25; jackknife interval −0.01 to 0.20). Excluding ambiguous names left the gap unchanged at 0.097.
- Electronic devices behaved like appearance categories, with images ahead by 0.13. Marked this finding as exploratory only.

- 


### Dec 19 - Nathan

- Added `05_visual_variety.ipynb` to measure average cosine distance between object pairs in each category using early ResNet-18 features. Used the same objects as the CLIP comparison and excluded self-comparisons.
- Saved the seven category values to `outputs/visual_variety/category_visual_variety.csv`. Checked the pair counts and verified the average distances with a separate calculation.
- Average visual variety was 0.0250 across appearance categories and 0.0265 across function categories. The category correlation with text-minus-image accuracy was -0.145; with only seven categories this is descriptive, and does not give a clear explanation of the model gap.

- Dropped the untrained ResNet prediction baseline because the main comparison uses paired CLIP encoders. Early pretrained ResNet features are used only to describe visual variety. Included those features in a compact archive so that notebook runs from the repo data.
