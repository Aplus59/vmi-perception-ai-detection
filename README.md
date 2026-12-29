# Visual Perception and Lightweight AI-Generated Image Detection (M2 VMI)

Lightweight and explainable AI-generated image detection using frozen vision foundation models (DINOv3 and CLIP), evaluated under controlled compression and social-media pipelines (OpenFake and WildRF).

## Repository Structure

```text
vmi-perception-ai-detection/
├── README.md
├── requirements.txt
└── notebooks/
    └── 01_colab_step1_data.ipynb   # Step 1: OpenFake and WildRF download, Drive sync, E0 audit
```

## How to Run Step 1 (Google Colab)

1. Open [Google Colab](https://colab.research.google.com/) and load `notebooks/01_colab_step1_data.ipynb`.
2. Run Cells 1 to 4 sequentially:
   - Cell 1 mounts Google Drive (`/content/drive/MyDrive/vmi_project`) and automatically restores any previously saved archives (`openfake_step1.tar`, `wildrf_step1.tar`) if the runtime was reset.
   - Cells 2 and 3 download the balanced OpenFake (4,800 images) and WildRF subsets to local SSD (`/content/data`) and back them up to Google Drive immediately upon completion.
   - Cell 4 verifies split balance and zero group leakage, then exports `e0_dataset_bias_audit.csv` to both `/content/results/tables/` and Google Drive.
