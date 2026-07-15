<div align="center">

<img src="assets/ecg-project-banner.svg" alt="ECG Heartbeat Classification banner" width="100%">

# ECG Heartbeat Classification Using Deep Learning

**Perceptron · MLP · 1D CNN · LSTM · PyTorch**

Prepared by **Yasmine Sellaouti** and **Yesmine Belghith**

[Notebook](notebooks/ECG_Heartbeat_Classification.ipynb) ·
[Full report](reports/ECG_Heartbeat_Classification_Report.docx) ·
[Methodology](docs/methodology.md) ·
[Model card](docs/model-card.md)

</div>

> **Technical scope:** This is a machine-learning classification study.
> It is not a clinically validated diagnostic system and must not replace
> medical expertise.

## Project overview

This project classifies individual ECG heartbeat segments into five classes:
**Normal, Supraventricular, Ventricular, Fusion and Unknown**.

The workflow progresses from a simple Perceptron baseline to MLP, 1D CNN
and LSTM architectures. Because the data is strongly imbalanced, model
selection prioritizes **macro-F1** and **abnormal-class recall**, rather
than accuracy alone.

## Reported results

The submitted report selects **CNN_1D_deeper**.

| Metric | Validation | Unseen test |
|---|---:|---:|
| Accuracy | **0.9373** | **0.9328** |
| Macro-F1 | **0.7713** | **0.7617** |
| Abnormal recall | **0.8929** | **0.8795** |
| Loss | **0.2527** | **0.2421** |

The model detects approximately **88% of abnormal heartbeats** on unseen
test data while maintaining balanced performance across the five classes.

## Why the 1D CNN is appropriate

ECG classes differ through local morphology: peak positions, slopes and
short temporal patterns. A 1D CNN learns these structures directly from
the full signal.

- The Perceptron loses morphology by using global statistics.
- The MLP uses the full vector but does not explicitly model local patterns.
- The LSTM baseline is less suited to isolated heartbeat segments than to
  longer continuous sequences.

## Methodology

```mermaid
flowchart LR
    A[MIT-BIH CSV files] --> B[EDA and imbalance analysis]
    B --> C[Stratified train and validation split]
    C --> D[Training-only standardization]
    D --> E[Perceptron]
    D --> F[MLP]
    D --> G[1D CNN]
    D --> H[LSTM]
    E --> I[Validation comparison]
    F --> I
    G --> I
    H --> I
    I --> J[Select by macro-F1 and abnormal recall]
    J --> K[Final evaluation on untouched test data]
```

## Exploratory analysis

### Class imbalance

![MIT-BIH class distribution](assets/figures/class-distribution.png)

The Normal class dominates the training set, while Fusion is especially rare.
This motivates class weighting and imbalance-aware metrics.

### ECG morphology

![ECG waveforms by class](assets/figures/ecg-waveforms-by-class.png)

Waveforms differ in amplitude, peak location and local shape, supporting the
use of convolutional models.

## Repository structure

```text
.
├── .github/workflows/python-checks.yml
├── archive/original_submission.ipynb
├── assets/
├── data/README.md
├── docs/
├── notebooks/ECG_Heartbeat_Classification.ipynb
├── reports/ECG_Heartbeat_Classification_Report.docx
├── results/
├── src/ecg_heartbeat/
├── tests/
├── CITATION.cff
├── environment.yml
├── LICENSE
├── pyproject.toml
└── requirements.txt
```

## Quick start

### Clone

```bash
git clone https://github.com/YOUR-USERNAME/ecg-heartbeat-classification-deep-learning.git
cd ecg-heartbeat-classification-deep-learning
```

### Install

```bash
python -m venv .venv
pip install -r requirements.txt
```

For development:

```bash
pip install -e ".[dev]"
```

### Add the dataset

Download the Kaggle ECG Heartbeat Categorization Dataset and add:

```text
data/mitbih_train.csv
data/mitbih_test.csv
```

See [data/README.md](data/README.md).

### Run

```bash
jupyter notebook notebooks/ECG_Heartbeat_Classification.ipynb
```

## Reproducibility

- The cleaned notebook adds the missing explicit data-loading step.
- Random seeds and deterministic PyTorch settings are configured.
- The validation split is stratified.
- Standardization is fitted on training data only.
- The test file is reserved for final evaluation.
- The exact original notebook is preserved in `archive/`.
- Deep-learning metrics may still vary slightly across runtimes.

## Limitations

- strong class imbalance;
- preprocessed heartbeat segments rather than raw continuous ECG;
- limited manual hyperparameter tuning;
- no clinical validation;
- the LSTM baseline may require longer sequential inputs.

## Potential improvements

- focal loss and advanced imbalance handling;
- augmentation for minority classes;
- residual 1D CNN or CNN-LSTM architectures;
- explainability for influential ECG regions;
- broader tuning with stronger GPU resources.

## References

1. PhysioNet MIT-BIH Arrhythmia Database:
   https://physionet.org/content/mitdb/1.0.0/
2. Kaggle ECG Heartbeat Categorization Dataset:
   https://www.kaggle.com/datasets/shayanfazeli/heartbeat
3. Paszke et al. (2019), PyTorch.
4. Pedregosa et al. (2011), Scikit-learn.

## License

Code is released under the [MIT License](LICENSE). Dataset files are not
included and remain subject to their original terms.

## Authors

- **Yasmine Sellaouti**
- **Yesmine Belghith**
