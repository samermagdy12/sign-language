# Data

The dataset is not stored in this repository.

Download **ARSL-No-BackGround-V2** From Kaggle: https://www.kaggle.com/datasets/rabieelkharoua/arsl-no-background-v2 
(Arabic sign-language letters, 31 classes) and extract it like this:

```
data/
└── ARSL-No-BackGround-V2/
    ├── Ain/
    ├── Al/
    ├── Alef/
    ├── ...
    └── Zain/
```

Then run `notebooks/00_prepare_dataset.ipynb`. It creates (next to the original folder, never modifying it):

```
data/
├── arsl_augmented/        # step 1
├── arsl_prepared_all/     # step 2
├── arsl_prepared_300/     # step 3: 300 images per class (notebooks 01 and 03)
└── arsl_prepared_500/     # step 3: 500 images per class (notebooks 02 and 04)
```
