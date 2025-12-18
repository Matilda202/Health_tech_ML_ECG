# Health_tech_ML_EMG

## Facial Expression Classification Using EMG and Machine Learning

## Project Overview
This project focuses on classifying facial expressions using electromyography (EMG) signals for applications in facial reanimation and health technology. The work is part of the course **DTEK2093-3002 – Machine Learning in Health Technology**.

The system classifies facial expressions into three categories:
- **Frown**
- **Pucker**
- **Smile**

Classification is performed using machine learning models trained on features extracted from EMG signals recorded from facial muscles.

---

## Background
Facial paralysis occurs when facial nerves are damaged, often affecting only one side of the face. Facial pacing techniques aim to reanimate the paralyzed side by mimicking muscle activity from the healthy side.

This project uses EMG signals from the functioning side of the face to identify facial expressions. Accurate expression recognition is a key requirement for successful facial reanimation systems and can be achieved using signal processing and machine learning.

---

## Objective
The main objectives of this project are:
- Preprocess raw EMG signals
- Extract meaningful time-domain features
- Train machine learning classifiers
- Accurately classify EMG recordings into:
  - **Frown**
  - **Pucker**
  - **Smile**

---

## Dataset Description

### Data Collection Setup
- **Subjects:** 15  
- **Expressions:** Smile, Pucker, Frown  
- **Channels:** 4 EMG channels corresponding to:
  - Corrugator supercilii  
  - Zygomaticus major  
  - Orbicularis oris  
  - Orbicularis oculi  
- **Device:** NeXus-10 physiological monitoring device (Mind Media BV)  
- **Electrodes:** Pre-gelled sintered Ag–AgCl  
- **Sampling frequency:** 2048 Hz  
- **Recording duration:** 5 seconds per sample  
- **Dataset source:** Mimetic Interfaces EMG Dataset, Tampere University of Technology  

---

### Dataset Structure
- **Training subjects:** 12  
- **Test subjects:** 3  


- Each CSV file contains **4 columns** (one per EMG channel).


## Signal Processing Pipeline

### 1. Bandpass Filtering
- A Butterworth bandpass filter is applied to remove noise and motion artifacts.
- Typical EMG frequency range is preserved.
- Filtering is performed using `scipy.signal.butter` and `sosfiltfilt`.

---

## Feature Extraction
For each EMG channel, time-domain features are extracted, including:
- Mean Absolute Value (MAV)
- Root Mean Square (RMS)
- Variance
- Zero Crossing Rate
- Waveform Length

Features from all four channels are concatenated to form a single feature vector per recording.

---

## Machine Learning Workflow

### Data Loading
- Training and test data are loaded from their respective directories.
- Labels are inferred from folder names (`frown`, `pucker`, `smile`).

### Preprocessing
- Feature vectors are standardized using feature scaling.
- Labels are encoded for classification.

### Models Used
The notebook includes training and evaluation of machine learning classifiers such as:
- Support Vector Machine (SVM)
- k-Nearest Neighbors (KNN)
- Random Forest  

*(Exact models may vary depending on notebook configuration.)*

---

## Model Evaluation
- Models are evaluated on subject-independent test data.
- Performance metrics include:
  - Classification accuracy
  - Confusion matrix
  - Class-wise performance

---

## Project Files
- **Health_tech_project_6_EMG.ipynb** – Main notebook containing:
  - Data loading
  - Signal processing
  - Feature extraction
  - Model training and evaluation
- **Data/** – EMG dataset (Train/Test split)

---

## Applications
- Facial reanimation systems
- Assistive health technologies
- Human–machine interfaces
- Biomedical signal classification

---

## Authors
Project completed as part of **DTEK2093-3002 – Machine Learning Health Technology Project**  
Team-based implementation
