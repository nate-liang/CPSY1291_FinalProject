# CPSY1291_FinalProject

## Log for Data

I created a folder on my Desktop called 'CPSY1291' and then downloaded the things data folder provided by the course, so my setup path is `~/Desktop/CPSY1291/things`.

### Dec 12 - Kathleen 

- Copied the `things` folder from the course Google Drive (`MyDrive/cpsy1291/things`, the folder used in A2). It has the THINGS odd-one-out judgments in `behaviour/odd-one-out/data/triplet_dataset` (train set 4,120,663 judgments, test sets 88,448, plus a validation set) and the network features in `things1854_zoo.npz`.
- Downloaded `category53_wide-format.tsv` from the THINGS database on OSF (https://osf.io/jum2f, folder `03_category-level`). It lists which of 53 higher-level categories each of the 1,854 objects belongs to (1 = member, 0 = not), from THINGSplus.
- Downloaded `category-level_description` from the same OSF folder. It explains the category files and their columns.
- Added `.gitignore` so data files and Jupyter backups never get uploaded.
- Started `notebooks/01_category_counts.ipynb`. It loads the object names and the test and train triplets (the test count matches A2), checks which data files we have, and loads the category file.