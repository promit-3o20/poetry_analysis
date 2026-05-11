# EEG Poetry Cognition Analysis Pipeline

This project aims to replicate the EEG spectral validation analysis and topographical results reported in:

> *Chaudhuri & Bhattacharya (2025), “An EEG Dataset on Aesthetic and Creative Judgments of Brief Structured Poetry”* 

The implemented pipeline follows the paper’s methodology, including:
- EEG preprocessing
- Epoch extraction
- Welch PSD computation
- Baseline normalization
- Early/Late temporal segmentation
- ROI-wise spectral analysis

Although the generated PSD plots and EEG topographies show meaningful and biologically plausible patterns, the current outputs are not yet visually identical to the published figures. Possible reasons include differences in:
- EEGLAB vs MNE implementations
- ICA component rejection
- PSD parameter settings
- Baseline normalization strategy
- Epoch rejection and averaging methods

Future work will focus on refining preprocessing and spectral estimation steps for closer replication of the original study.

---

# Overview

The pipeline processes EEG recordings collected during poetry cognition experiments and generates:

- Clean EEG epochs
- Behavioral-labeled EEG data
- Spectral bandpower features
- ROI-aggregated features
- ML-ready datasets

The workflow is built using:
- Python
- MNE-Python
- NumPy
- Pandas
- Scikit-learn

---

# Full Pipeline

```text
Raw EEG (.set)
    ↓
preprocess.py
    ↓
Epoched EEG (.fif)
    ↓
add_label.py
    ↓
Behavioral-labeled EEG
    ↓
features_extraction.py
    ↓
Channel-wise Bandpower Features
    ↓
roi_features.py
    ↓
ROI Features
    ↓
visualise.ipynb
    ↓
Statistics / ML / Visualization
```

---

# Example Project Structure

```text
project_root/
│
├── src/
│   ├── preprocessing/
│   │   ├── preprocess.py
│   │   ├── add_label.py
│   │   ├── features_extraction.py
│   │   └── roi_features.py
│   │
│   └── notebooks/
│       └── visualise.ipynb
│
├── data/
│   ├── raw_data/
│   │   └── ds006648-download/
│   │       ├── participants.tsv
│   │       │
│   │       ├── sub-001/
│   │       │   └── eeg/
│   │       │       └── sub-001_task-poetry_eeg.set
│   │       │
│   │       └── derivatives/
│   │           └── Behavioural_Ratings/
│   │               ├── P101.csv
│   │               ├── P102.csv
│   │               └── ...
│   │
│   ├── intrmd_data/
│   │   ├── filtered/
│   │   ├── ica_signal/
│   │   │
│   │   ├── epochs/
│   │   │   └── stim/
│   │   │       ├── whole_stim/
│   │   │       ├── g_stim/
│   │   │       ├── b_stim/
│   │   │       └── indices_stim/
│   │   │
│   │   ├── raw_label/
│   │   └── labeled/
│   │
│   └── features/
│       ├── bp0/
│       └── roi_ftrs/
│
├── logs/
│   ├── preprs/
│   └── fetrs/
│
└── results/
    ├── figures/
    ├── statistics/
    └── models/
```

---

# Experimental Design

The pipeline assumes the following experimental setup:

- 210 total trials
- 70 Haiku
- 70 Senryu
- 70 Control poems
- 7 blocks × 30 trials

Epoch structure:
- Baseline: -4s to 0s
- Stimulus: 0s to 10s
- Buffer: +1s

Total epoch window:
```text
-4s to +11s
```

---

# 1. EEG Preprocessing

## File

```text
preprocess.py
```

## Purpose

Automated EEG preprocessing using MNE-Python.

Converts raw EEGLAB EEG into:
- Filtered EEG
- ICA-cleaned EEG
- Stimulus epochs

---

## Main Processing Steps

### 1. Load EEGLAB EEG

Reads:
```text
*.set
```

using:
```python
mne.io.read_raw_eeglab()
```

---

### 2. Set Channel Types

Assigns:
- EOG channels
- ECG channels

Applies:
```text
raw.set_channel_types(
        {
            "EXG1": "eog",
            "EXG2": "eog",
            "EXG3": "eog",
            "EXG4": "eog",
            "EXG7": "ecg",
            "EXG8": "ecg",
        }
    )
    raw.set_montage("biosemi64", on_missing="ignore")
```

---

### 3. Filtering

Applies:
- Notch filter: 50 Hz, 100 Hz
- Bandpass filter: 0.5–48 Hz

---

### 4. ICA Artifact Removal

Removes:
- Eye blinks
- Eye movement artifacts

using:
```python
mne.preprocessing.ICA
```

---

### 5. Event Extraction

Extracts event markers from EEG annotations.

Stimulus codes:
```python
65281
65282
65283
65284
```

Main onset marker:
```python
65282
```

---

### 6. Epoching

Creates epochs:
```text
-4s → +11s
```

with baseline correction:
```text
-4s → 0s
```

---

### 7. Trial Indexing

Adds:
```python
trial_index
```

metadata for behavioral alignment.

---

### 8. Optional Bad Epoch Rejection

Uses amplitude threshold:
```python
200e-6
```

---

## Input

```text
data/raw_data/ds006648-download/sub-*/eeg/*.set
```

---

## Output

### Filtered EEG

```text
data/intrmd_data/filtered/
```

Example:
```text
sub-021_filtered_raw.fif
```

---

### ICA-cleaned EEG

```text
data/intrmd_data/ica_signal/
```

Example:
```text
sub-021_ica_raw.fif
```

---

### Epochs

```text
data/intrmd_data/epochs/stim/whole_stim/
```

Example:
```text
sub-021_allstim_epo.fif
```

---

# 2. Behavioral Label Attachment

## File

```text
add_label.py
```

## Purpose

Align EEG epochs with behavioral ratings and attach labels to EEG metadata.

Converts EEG epochs into:
- Labeled EEG datasets
- ML-ready datasets

---

## Main Processing Steps

### 1. Load Participant Mapping

Reads:
```text
participants.tsv
```

Maps:
```text
EEG Subject → Behavioral File
```

Example:
```text
sub-021 → P122.csv
```

---

### 2. Load Behavioral Ratings

Behavioral labels:
- PoemType
- Block
- AA
- Imagery
- Moved
- Originality
- Creativity

---

### 3. Validate Trial Consistency

Checks:
```python
len(df) == 210
```

---

### 4. Align EEG with Behavioral Trials

Uses:
```python
trial_index
```

from EEG metadata.

---

### 5. Attach Labels

Adds labels into:
```python
epochs.metadata
```

---

### 6. Encode Categorical Labels

Encodes:
- PoemType
- Block

using:
```python
LabelEncoder
```

---

### 7. Save Labeled Data

Outputs:
- Labeled FIF files
- Parquet datasets

---

## Input

### EEG Epochs

```text
data/intrmd_data/epochs/stim/whole_stim/
```

### Behavioral Ratings

```text
data/raw_data/ds006648-download/derivatives/Behavioural_Ratings/
```

### Participant Mapping

```text
participants.tsv
```

---

## Output

### Labeled FIF

```text
data/intrmd_data/raw_label/
```

Example:
```text
sub-021_whole_epo.fif
```

---

### ML-ready Dataset

```text
data/intrmd_data/labeled/
```

Example:
```text
sub-021_whole.parquet
```

---

# 3. Bandpower Feature Extraction

## File

```text
features_extraction.py
```

## Purpose

Extract spectral bandpower EEG features from labeled EEG epochs.

Converts EEG signals into:
- Numerical features
- ML-ready feature matrices

---

# Frequency Bands

| Band | Frequency Range |
|---|---|
| Delta | 0.5–4 Hz |
| Theta | 4–8 Hz |
| Alpha | 8–12 Hz |
| Beta | 12–30 Hz |
| Gamma | 30–48 Hz |

---

# Feature Extraction Pipeline

## 1. Select EEG Channels

Removes:
- EOG
- ECG
- Non-EEG channels

---

## 2. Sliding Window Segmentation

Uses:
- Window size: 2s
- Overlap: 0.5s

---

## 3. PSD Computation

Uses Welch PSD estimation.

---

## 4. Bandpower Extraction

Computes power for:
- Delta
- Theta
- Alpha
- Beta
- Gamma

---

## 5. Temporal Segmentation

Features are extracted for:

| Segment | Time |
|---|---|
| Baseline | -4 to 0 s |
| Early | 0 to 5 s |
| Late | 5 to 10 s |

---

## 6. Baseline Normalization

Uses:

```python
log10((power + eps) / (baseline + eps))
```

---

## 7. Feature Flattening

Feature naming:
```text
early_alpha_Fp1
late_beta_O2
```

---

## Input

```text
data/intrmd_data/raw_label/
```

Example:
```text
sub-021_whole_epo.fif
```

---

## Output

### Channel-wise Features

```text
data/features/bp0/
```

Example:
```text
sub-021_bpfeatures.parquet
```

---

### Combined Dataset

```text
all_subjects_features.parquet
```

---

# 4. ROI Feature Aggregation

## File

```text
roi_features.py
```

## Purpose

Convert channel-wise bandpower features into ROI-wise averaged features.

Advantages:
- Reduced dimensionality
- Better interpretability
- Lower overfitting risk

---

# ROI Definitions

| ROI | Region |
|---|---|
| CL1_lf | Left Frontal |
| CL2_lft | Left Frontotemporal |
| CL3_lpo | Left Parieto-Occipital |
| CL4_rf | Right Frontal |
| CL5_rft | Right Frontotemporal |
| CL6_rpo | Right Parieto-Occipital |

---

# Example ROI

```python
ROI_MAP = {
    "CL1_lf": ["Fp1", "AF7", "AF3", "F1", "F3", "F5", "F7"],
    "CL2_lft": ["FT7", "FC5", "FC3", "FC1", "T7", "C5", "C3", "C1",  "CP1", "CP3", "CP5", "TP7"],
    "CL3_lpo": ["P7", "P5", "P3", "P1", "PO7", "PO3", "O1"],

    "CL4_rf": ["Fp2", "AF4", "AF8", "F2", "F4", "F6", "F8"],
    "CL5_rft": ["FT8", "FC6", "FC4", "FC2", "T8", "C6", "C4", "C2", "CP2", "CP4", "CP6", "TP8"],
    "CL6_rpo": ["P8", "P6", "P4", "P2", "PO8", "PO4", "O2"],
}
```

---

# Main Processing Steps

### 1. Load Channel-wise Features

Input example:
```text
early_alpha_Fp1
late_beta_O2
```

---

### 2. Group Channels into ROIs

Averages channels belonging to each ROI.

---

### 3. Preserve Metadata

Keeps:
- Labels
- Behavioral scores
- Subject IDs

---

### 4. Save ROI Features

Creates lower-dimensional EEG datasets.

---

## Input

```text
data/features/bp0/
```

---

## Output

```text
data/features/roi_ftrs/
```

Example:
```text
sub-021_roi_bpfeatures.parquet
```

---

# 5. Visualization Notebook

## File

```text
visualise.ipynb
```

## Purpose

Interactive exploratory analysis and visualization.

Possible analyses:
- Descriptive statistics
- Boxplots
- Violin plots
- Correlation analysis
- Heatmaps
- Subject-wise analysis
- Feature distributions
- ROI comparisons
- Statistical testing
- ML visualization

---

# Feature Naming Convention

Format:
```text
<time>_<band>_<channel_or_roi>
```

Examples:
```text
early_theta_F3
late_gamma_CL5_rft
```

---

# Dependencies

Install required packages:

```bash
pip install mne numpy pandas scikit-learn pyarrow fastparquet
```

Optional:
```bash
pip install matplotlib seaborn jupyter
```

---

# Running the Pipeline

## Step 1 — EEG Preprocessing

```bash
python preprocess.py
```

---

## Step 2 — Attach Behavioral Labels

```bash
python add_label.py
```

---

## Step 3 — Extract Bandpower Features

```bash
python features_extraction.py
```

---

## Step 4 — Generate ROI Features

```bash
python roi_features.py
```

---

## Step 5 — Visualization

```bash
jupyter notebook visualise.ipynb
```

---

# Important Notes

## Trial Alignment

Behavioral ratings are aligned with EEG using:
```python
trial_index
```

This is critical for correct label assignment.

---

## Baseline Normalization

Improves:
- Inter-subject consistency
- Spectral comparability
- Statistical robustness

---

## ROI Features

ROI averaging:
- Reduces feature dimensionality
- Improves interpretability
- Helps ML generalization

---

# Intended Applications

This pipeline is suitable for:

- EEG-based poetry cognition studies
- Creativity analysis
- Emotion analysis
- Cognitive neuroscience
- Computational neuroscience
- Spectral EEG analysis
- Machine learning classification
- Brain-computer interface research

---

# Author

Pramit Biswas  
MSc Computer Science

---