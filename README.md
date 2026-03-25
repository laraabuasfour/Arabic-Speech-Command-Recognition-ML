# Arabic-Speech-Command-Recognition-ML

This project implements a simple Arabic spoken command recognition system using classical speech processing and machine learning techniques.

## Project Overview

The system recognizes isolated Arabic voice commands using MFCC features and machine learning classifiers.

Commands included in the dataset:

- افتح
- اغلق
- ابدأ
- توقف
- يمين
- يسار

## Methodology

The system follows these steps:

1. Data collection
2. Audio preprocessing
3. Feature extraction using MFCC
4. Machine learning classification

## Feature Extraction

Mel Frequency Cepstral Coefficients (MFCC) were extracted from audio signals to represent speech characteristics.

For each audio sample:
- MFCC coefficients are calculated
- Statistical features such as mean and standard deviation are used as input features

## Machine Learning Models

The following classifiers were evaluated:

- K-Nearest Neighbors (KNN)
- Support Vector Machine (SVM)
- Random Forest
- Gaussian Mixture Model (GMM)

## Results

The Random Forest classifier achieved the best performance among the tested models.

Accuracy results:

| Model | Accuracy |
|------|------|
| GMM | 69.7% |
| KNN | 81.8% |
| SVM | 80.3% |
| Random Forest | 83.3% |

## Dataset

A small Arabic spoken command dataset was created for this project.

- Audio format: WAV
- Sampling rate: 16 kHz
- Multiple speakers
- Quiet recording environment
