# Arabic Text Diacritization — Reproducible Notebook

## Contents
- `arabic_diacritization_reproducible.ipynb`: portable training notebook
- `requirements.txt`: pinned Python dependencies

## Requirements
- Python 3.10 or 3.11
- Git installed and available on PATH
- Internet access for the first run (the notebook clones the public dataset and constants repositories)
- A GPU is recommended for full training; CPU is supported but slower

## Setup (Windows PowerShell)
```powershell
py -3.10 -m venv .venv
.venv\\Scripts\\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name arabic-diacritization --display-name "Python (Arabic Diacritization)"
```

## Setup (macOS/Linux)
```bash
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name arabic-diacritization --display-name "Python (Arabic Diacritization)"
```

Open the notebook in Jupyter and select the `Python (Arabic Diacritization)` kernel. Run cells from top to bottom.

## Data sources
The notebook downloads:
- Dataset: https://github.com/AliOsm/arabic-text-diacritization
- RNN constants and mappings: https://github.com/AliOsm/shakkelha

The first execution requires Git and internet access. The repositories are cloned into `./data/`, so no Kaggle paths or Google Drive are needed.

## Training
The notebook defaults to `MAX_TRAIN_LINES = 2000` and `EPOCHS = 2` for a quick pipeline test. Set `MAX_TRAIN_LINES = None` to use all prepared training lines. Increase epochs for a real training run. The smoke-test configuration is not expected to reproduce published benchmark scores.

## Important
This is a cleaned and portability-focused adaptation of the uploaded notebook. It retains its stacked bidirectional LSTM architecture but fixes its dependency strategy, file paths, variable-length batching, and prediction/save workflow. It is not a claim of bit-for-bit reproduction of every experiment in the original research.
