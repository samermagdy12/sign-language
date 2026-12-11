# Arabic Sign Language Recognition

Real-time recognition of **Arabic sign-language letters** (31 classes) from a webcam. Two families of models are built and
compared on the same dataset:

* **Landmarks + classic ML:** MediaPipe finds the hand landmarks and a KNN / SVM classifies the letter. Very light.
* **Deep learning on images:** a CNN from scratch and MobileNetV2 transfer learning (frozen backbone vs. full fine-tuning).

The final image model is a fully fine-tuned MobileNetV2 (`models/mobilenetv2_finetune.h5`), used by the real-time demo.

## Dataset

**ARSL-No-BackGround-V2**: images of Arabic sign-language letters with the background removed, one folder per class.

Download: https://www.kaggle.com/datasets/rabieelkharoua/arsl-no-background-v2

| Property | Value |
|----------|-------|
| Classes  | 31: `Ain, Al, Alef, Beh, Dad, Dal, Feh, Ghain, Hah, Heh, Jeem, Kaf, Khah, Laa, Lam, Meem, Noon, Qaf, Reh, Sad, Seen, Sheen, Tah, Teh, Teh_Marbuta, Thal, Theh, Waw, Yeh, Zah, Zain` |
| Layout   | `data/ARSL-No-BackGround-V2/<class>/*.jpg` (see [`data/README.md`](data/README.md)) |

The dataset is not stored in this repository. `notebooks/00_prepare_dataset.ipynb` turns it into the folders used for training
(augmentation, MediaPipe filter and mirroring, 300 / 500 images per class).

## Results

| Notebook | Model | Input | Accuracy |
|----------|-------|-------|----------|
| `01_landmarks_svm_knn` | KNN (k = 3) | 42 landmark features | about 90 % (test, 1,855 samples) |
| `01_landmarks_svm_knn` | SVM (RBF, C = 9) | 42 landmark features | about 95 % (test, 1,855 samples) |
| `02_cnn_from_scratch` | CNN from scratch | 224x224 RGB | about 86 % (validation) |
| `03_mobilenetv2_frozen_backbone` | MobileNetV2, frozen backbone | 224x224 RGB | about 90 % (validation, 1,866 images) |
| `04_mobilenetv2_finetune` | MobileNetV2, **full fine-tuning** | 224x224 RGB | about **99 %** (validation, 3,106 images) |

**How to read these numbers**

* The experiments use different data subsets (300 images per class for 01 and 03, 500 for 02 and 04), so they are only roughly comparable.
* The augmented copies are created before the train / validation split, so the same original image can appear (slightly modified)
  on both sides. The scores are therefore optimistic.
* The training images have the background removed, while webcam frames do not. The real-time demo is the more honest test.

## Repository structure

```
sign-language/
├── notebooks/
│   ├── 00_prepare_dataset.ipynb            # raw dataset -> augmented -> MediaPipe-filtered -> 300 / 500 per class
│   ├── 01_landmarks_svm_knn.ipynb          # landmarks + KNN / SVM, Arabic sentence builder demo
│   ├── 02_cnn_from_scratch.ipynb           # baseline CNN trained from scratch
│   ├── 03_mobilenetv2_frozen_backbone.ipynb# transfer learning, backbone frozen
│   ├── 04_mobilenetv2_finetune.ipynb       # transfer learning, full fine-tuning (final model)
│   └── 05_realtime_demo.ipynb              # webcam demo with the final model
├── models/
│   ├── mobilenetv2_finetune.h5             # final image model (notebook 04)
│   └── landmarks_svm.pkl                   # SVM on landmarks (created by notebook 01)
├── data/                                   # dataset goes here (not tracked)
├── requirements.txt
└── README.md
```

## Getting started

```bash
git clone https://github.com/samermagdy12/sign-language.git
cd sign-language
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

* **Just try it:** open `notebooks/05_realtime_demo.ipynb` and run it. It only needs the webcam and `models/mobilenetv2_finetune.h5`.
  Press `q` to quit.
* **Landmarks demo:** run `notebooks/01_landmarks_svm_knn.ipynb`; the last cell builds an Arabic sentence from the letters you
  sign (Space = space, `c` = clear, `q` = quit).
* **Retrain:** put the dataset in `data/ARSL-No-BackGround-V2/`, run `00_prepare_dataset.ipynb` (set the `RUN_*` flags), then `01` to `04`.

## Processing the models expect

The models only work as well as the preprocessing matches training:

1. The training images are **mirrored** (webcam "selfie" view), so the live frame is mirrored too.
2. MobileNetV2 models use **RGB** input and MobileNetV2's `preprocess_input` (scaling to [-1, 1]). OpenCV gives BGR and `/255`
   is not the same scaling.
3. The demo **crops around the hand** (MediaPipe) because the training images are close-ups of a hand. Set `CROP_TO_HAND = False`
   in `05_realtime_demo.ipynb` to compare with the whole frame.
4. The landmark models use the same function (`detect_hand`) for training and for the live demo.

## Tech stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| Deep learning | TensorFlow / Keras, MobileNetV2 | Image classification |
| Classic ML | scikit-learn (KNN, SVM) | Classification of landmark features |
| Computer vision | MediaPipe Hands, OpenCV | Hand detection, webcam, preprocessing |
| Augmentation | Albumentations | Dataset balancing |
| Arabic text | arabic-reshaper, python-bidi, Pillow | Showing Arabic letters on the video |

## Notes

* The models were saved with Keras 3.9, so use TensorFlow 2.19 or newer.
* For Arabic text in the landmarks demo a font with Arabic glyphs is needed (`arial.ttf` on Windows, `DejaVuSans.ttf` elsewhere).
* Use only model files you trust; `.h5` and `.pkl` files can execute code when loaded.
