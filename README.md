# Image Classification with Transfer Learning (Oxford-IIIT Pet)

**Computer Vision — Homework 2** | **Author:** Alberto Spada (`VR541032`)

> **Note:** All experiments were executed on **Google Colab** (CPU runtime). The Python script (`hw_2_cv_2627.py`) was exported directly from the original Colab notebook (`HW_2_CV_2627.ipynb`). 

---

## Dataset & License

* **Dataset:** [Oxford-IIIT Pet Dataset](https://www.robots.ox.ac.uk/~vgg/data/pets/) (37 cat and dog breeds, 7,349 images).
* **Citation:** O. M. Parkhi, A. Vedaldi, A. Zisserman, and C. V. Jawahar, *"Cats and Dogs"*, CVPR, 2012.
* **License:** Distributed under the **Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0)**.
* **Download:** Raw files are not redistributed here. Running the code automatically downloads and extracts the dataset into `./data` via `torchvision.datasets.OxfordIIITPet`.

---

## Environment & Versions

Tested on **Google Colab** with the following package versions:

* **Python:** `3.13.15`
* **PyTorch (`torch`):** `2.11.0`
* **TorchVision (`torchvision`):** `0.26.0`
* **Scikit-Learn (`scikit-learn`):** `1.6.1`
* **NumPy (`numpy`):** `2.0.2`
* **Matplotlib (`matplotlib`):** `3.10.0`

Install dependencies locally via `pip`:
```bash
pip install torch==2.11.0 torchvision==0.26.0 scikit-learn numpy matplotlib
```

---

## How to Run

### 1. Google Colab (Original Environment)
1. Upload `HW_2_CV_2627.ipynb` to [Google Colab](https://colab.research.google.com/).
2. Click **Runtime → Run all** to download the dataset, run all experiments (seed `42`), and generate the results.

### 2. Command Line
Run the exported Python file directly from the terminal:
```bash
python hw_2_cv_2627.py
```
The script uses a fixed seed (`42`) for data splitting, DataLoader shuffling, and scikit-learn classifiers, saves the best PyTorch checkpoints (`.pth`), and displays the $37 \times 37$ confusion matrices.