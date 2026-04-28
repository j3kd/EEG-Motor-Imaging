# EEG Motor Imaging

Classifies imagined left vs. right hand movement from EEG brain signals using logistic regression and band-power features, trained on the freely available [PhysioNet EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/).

---

## Overview

Brain-machine interfaces (BMIs) let people control devices using only their thoughts. One of the most studied BMI paradigms is **motor imagery** — imagining a movement without physically performing it. When you imagine moving your left hand, the motor cortex on the right side of your brain activates in a measurable way, and vice versa. This project builds a simple classifier that detects which hand a person is imagining moving from their EEG signal alone.

This work is directly relevant to research in clinical neuroprosthetics, where BMIs are used to restore movement in patients with paralysis.

**Features:** Band-power extracted across five standard EEG frequency bands:

| Band  | Range (Hz) | Relevance to motor imagery |
|-------|-----------|---------------------------|
| Delta | 1–4       | Baseline, slow cortical activity |
| Theta | 4–8       | Motor preparation |
| Alpha / Mu | 8–13 | Suppressed over active motor cortex |
| Beta  | 13–30     | Strongest signal for left vs. right classification |
| Gamma | 30–45     | Fine motor processing |

**Model:** Logistic regression — interpretable and well-suited to this feature size.

---

## Dataset

[PhysioNet EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/) — 109 subjects performing real and imagined hand/foot movements. No login or application required. MNE downloads it automatically when you run the notebook.

---

## Project Structure

```
EEG-Motor-Imaging/
├── EEG Motor Imaging.ipynb    # Full pipeline
├── requirements.txt
└── README.md
```

---

## Quickstart

```bash
pip install -r requirements.txt
```

Open the notebook and run all cells. MNE will automatically download the data for subjects 1–5 on first run (~30 seconds).

---

## Key Findings

- ~75% classification accuracy on held-out test trials
- Beta band (13–30 Hz) is the strongest single-band predictor — consistent with event-related desynchronisation (ERD) literature
- C3 and C4 electrodes (directly over left and right motor cortex) show the highest model coefficients, confirming the neurophysiological basis of the classification
- Single-trial prediction cell demonstrates real-time BCI inference

---

## Why This Matters

The CNBI Lab at UT Austin works on deploying BMI systems for patients with severe motor disabilities. The core challenge they study — decoding motor intention from EEG — is exactly what this project addresses at an introductory level.
