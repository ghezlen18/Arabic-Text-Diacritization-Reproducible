# Arabic Text Diacritization — Reproducible Notebook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ghezlen18/Arabic-Text-Diacritization-Reproducible/blob/main/arabic_diacritization_reproducible.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A clean, portable TensorFlow 2 notebook for automatic Arabic text diacritization (*Tashkeel*) using a character-level stacked bidirectional LSTM architecture.

## Example

| Input (undiacritized) | Target / Output (diacritized) |
| --- | --- |
| `ذهب الطالب الى المدرسة` | `ذَهَبَ الطَّالِبُ إِلَى الْمَدْرَسَةِ` |

## Contents

- `arabic_diacritization_reproducible.ipynb`: end-to-end portable preprocessing, training, evaluation, and inference notebook
- `requirements.txt`: pinned Python / TensorFlow 2.x dependencies

## Architecture Overview

- **Task:** Character-level sequence labeling predicting Arabic diacritic classes (Fatha, Damma, Kasra, Sukun, Shadda, Tanween combinations).
- **Model:** Character embedding layer followed by stacked **Bidirectional LSTM** layers and a dense classification head with variable-length masked batching.
- **Portability:** Automatically clones the public dataset and constants into `./data/`—no hardcoded Kaggle or Google Drive paths.

## Requirements

- Python 3.10 or 3.11
- Git installed and available on `PATH`
- Internet access for the first run (downloads the public dataset and constants repositories)
- A GPU is recommended for full training; CPU is supported for smoke tests

## Setup (Windows PowerShell)

```powershell
py -3.10 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name arabic-diacritization --display-name "Python (Arabic Diacritization)"
```

## Setup (macOS / Linux)

```bash
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name arabic-diacritization --display-name "Python (Arabic Diacritization)"
```

Open the notebook in Jupyter (or Google Colab via the badge above), select the `Python (Arabic Diacritization)` kernel, and run cells from top to bottom.

## Data Sources

The notebook automatically clones:
- Dataset: [AliOsm/arabic-text-diacritization](https://github.com/AliOsm/arabic-text-diacritization)
- RNN constants and mappings: [AliOsm/shakkelha](https://github.com/AliOsm/shakkelha)

## Training & Smoke-Test Mode

The notebook defaults to `MAX_TRAIN_LINES = 2000` and `EPOCHS = 2` for a quick pipeline verification run. Set `MAX_TRAIN_LINES = None` and increase `EPOCHS` for full training. The smoke-test configuration is meant to verify end-to-end execution rather than reproduce full benchmark DER/WER scores.

## Notes

This is a cleaned, portability-focused adaptation retaining the stacked BiLSTM architecture while fixing dependency pinning, local paths, variable-length batching, and model saving/prediction workflows.

## License

This project is licensed under the [MIT License](LICENSE).
