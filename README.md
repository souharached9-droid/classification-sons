# 🔊 Audio Classification Using Machine Learning

## 📌 Project Overview

This project aims to develop an intelligent system capable of automatically recognizing and classifying environmental sounds from audio files.

The main idea is to extract meaningful features from audio signals and use them as input for a Machine Learning algorithm to distinguish between different sound categories.

The project uses the **ESC-10 dataset**, a subset of ESC-50, containing different types of environmental sounds.

## 🎯 Project Objectives

- Understand and analyze audio signals.
- Load and preprocess audio files.
- Visualize audio signals using waveforms and spectrograms.
- Extract relevant audio features using MFCCs.
- Prepare audio data for automatic classification.
- Explore Machine Learning algorithms for sound recognition.

## 📂 Dataset

**ESC-10 – Environmental Sound Classification**

ESC-10 is a subset of the ESC-50 environmental sound dataset.

It contains:
- 10 different sound categories.
- 400 audio recordings.
- 40 audio samples per category.
- WAV audio files.

Dataset source: [ESC-50 – GitHub Repository](https://github.com/karoldvl/ESC-50)

## 🛠️ Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical operations |
| Pandas | Data manipulation |
| Librosa | Audio processing and analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning and classification |
| Joblib | Model serialization |

## ⚙️ Project Workflow

### 1. Dataset Loading

- Download the ESC-50 dataset.
- Select the audio files belonging to the ESC-10 categories.
- Load the corresponding metadata.

### 2. Audio Analysis and Visualization

Audio signals are analyzed and visualized through:

- Audio playback.
- Waveform visualization.
- Spectrogram generation to analyze frequency components.

### 3. Audio Preprocessing

Each audio file undergoes several preprocessing operations:

- Conversion to mono.
- Resampling to 22,050 Hz.
- Duration standardization to 5 seconds.
- Amplitude normalization.

These operations ensure that all audio signals have a consistent format and duration.

### 4. Feature Extraction Using MFCC

Audio features are extracted using **Mel-Frequency Cepstral Coefficients (MFCCs)**.

The project uses:

- 40 MFCC coefficients.
- Delta MFCCs to capture first-order variations.
- Delta-Delta MFCCs to capture second-order variations.

For each group of coefficients, two statistical measurements are calculated:

- Mean.
- Standard deviation.

This results in a feature vector containing **240 features per audio file**, representing important characteristics of the audio signal.

## 🧠 Machine Learning Approach

The extracted audio features are prepared for an automatic sound classification task.

The Scikit-learn library is imported, and the **Support Vector Machine (SVM)** algorithm is considered for classification.

The planned next steps include:

- Splitting the dataset into training and testing sets.
- Training the SVM classifier.
- Predicting sound categories from audio features.
- Evaluating model performance using accuracy, classification reports, and confusion matrices.
- Saving the trained model.

*Note: Model training and evaluation have not yet been implemented in the current notebook.*

## 📁 Project Structure

```text
Classification-Sons/
│
├── Classification_Sons.ipynb
│
├── README.md
│
└── Dataset/
    └── ESC-50/
        ├── audio/
        └── meta/
            └── esc50.csv
```

The dataset is automatically downloaded from GitHub when the notebook is executed.

## 🚀 Installation and Usage

### Requirements

- Python 3.x
- Jupyter Notebook or Google Colab

### Install Dependencies

```bash
pip install numpy pandas librosa matplotlib seaborn scikit-learn joblib
```

### Run the Project

1. Clone this GitHub repository.
2. Open `Classification_Sons.ipynb` using Jupyter Notebook or Google Colab.
3. Execute the notebook cells in order.
4. The ESC-50 dataset will be downloaded automatically.
5. Explore the audio preprocessing and MFCC feature extraction steps.

## 🔮 Future Improvements

- Implement and evaluate the SVM classification model.
- Experiment with different Machine Learning algorithms.
- Compare classification performance across models.
- Develop a user interface to upload audio files and predict their sound categories.
- Explore Deep Learning approaches to improve sound recognition accuracy.

## 👩‍💻 About the Project

This project was developed as part of an academic learning project focused on audio signal processing and Machine Learning.

**Domain:** Artificial Intelligence | Machine Learning | Audio Signal Processing

**Programming Language:** Python

---

⭐ If you find this project interesting, feel free to explore the notebook and follow its development!

