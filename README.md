# DigitScan AI

DigitScan AI is a deep-learning project for recognizing handwritten digits from
images. The repository includes a Jupyter notebook for data exploration, model
training, evaluation, visualization, and a saved trained model for future use

## Project structure

```text
digit-scan-ai/
├── notebooks/
│   └── 01_digit_recognition_mnist.ipynb
├── models/
│   └── digit_model.keras
├── images/          # Project images and generated visualizations
├── requirements.txt # Python dependencies
└── README.md
```

## Getting started

### 1. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

On macOS or Linux:

```bash
source .venv/bin/activate
```

### 2. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 3. Start JupyterLab

```bash
jupyter lab
```

Open `notebooks/01_digit_recognition_mnist.ipynb` to explore MNIST, train the
model, evaluate its predictions, inspect mistakes, and save or reload the
classifier. The final Google Drive cells are intended for Google Colab and can
be skipped when running JupyterLab locally.

## Typical workflow

1. Load and inspect a handwritten-digit dataset such as MNIST.
2. Normalize and reshape the image data.
3. Train a neural-network classifier.
4. Evaluate accuracy and inspect incorrect predictions.
5. Save useful plots under `images/` and trained artifacts under `models/`.

## Reproducibility

The trained `models/digit_model.keras` artifact is included so the classifier can
be reloaded without retraining. Additional generated model files, downloaded
datasets, notebook checkpoints, and local environments are ignored. Record
random seeds and relevant training parameters when running new experiments.

## License

This project is available under the [MIT License](LICENSE).
