# DDoS Attack Detection with Deep Learning (CNN / CNN-LSTM)

This repository contains my undergraduate project on **DDoS traffic detection** using deep learning models.  
The implementation is notebook-based and includes multiple experimental settings: **CNN vs. CNN-LSTM**, **random split vs. time-based split**, **ablation studies**, and **parameter sensitivity analysis**.

**Why it matters:** Random split can overestimate performance when network traffic has temporal correlation. Therefore, I also include **time-based split** to better simulate real-world deployment.

---

## Highlights

- **Models:** CNN baseline and CNN-LSTM (for sequential modeling)
- **Evaluation settings:** Random split and **time-based split** (to reduce temporal leakage)
- **Experiments:** Ablation + parameter sensitivity (kernel size / dropout / filters / LSTM units)
- **Outputs:** Training curves, ROC/PR curves, confusion matrix, and classification report

---

## Representative Results (example run)

From a representative run (see the corresponding notebook output for full details):

- **Test Accuracy:** 0.9983  
- **BENIGN:** Precision 0.9986 | Recall 0.9985 | F1 0.9986  
- **DDoS:** Precision 0.9978 | Recall 0.9979 | F1 0.9978  

> Note: Results may vary slightly depending on data split, seed, and training settings.

---

## What’s in this repo (Notebooks)

Main experiments:
- `CNN.ipynb`  
  CNN model with random split evaluation
- `CNN(TIME).ipynb`  
  CNN model with **time-based split** evaluation
- `CNN-LSTM.ipynb`  
  CNN-LSTM model with random split evaluation
- `CNN-LSTM(TIME).ipynb`  
  CNN-LSTM model with **time-based split** evaluation

Additional analysis:
- `CNN消融.ipynb`, `CNN-LSTM消融.ipynb`  
  Ablation studies
- `CNN敏感.ipynb`, `CNN-LSTM敏感.ipynb`  
  Parameter sensitivity experiments
- `CNN(Pytorch）.ipynb`  
  Optional PyTorch implementation

---

## Dataset

This repo does **not** include raw datasets.

The project uses CIC datasets such as **CIC-DDoS2019 / CIC-IDS2019**.  
After downloading, place your CSV locally (recommended structure):

- `data/Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv`

Most notebooks load data using a `file_path` variable.  
If your path is different, modify the path in the notebook, e.g.:

```python
file_path = "data/Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv"
Environment & Running

This project is designed to run in a Python environment with Jupyter.

Install dependencies (recommended):

pip install -r requirements.txt

Start Jupyter:

jupyter notebook

Then open and run notebooks. If you only want the most “realistic” evaluation, start with:

CNN-LSTM(TIME).ipynb (time-based split)

Notes

For reproducibility, you may set a random seed in the notebooks (if not already set).

If you encounter file path issues on Windows, use double slashes \\ or forward slashes /.

Time-based split is included to better reflect a deployment setting where future traffic is unseen during training.