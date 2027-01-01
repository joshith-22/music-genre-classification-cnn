# Music Genre Classification using CNN 🎵

## Overview
This project implements a **Convolutional Neural Network (CNN)** for automatic music genre classification.
Instead of relying on handcrafted audio features, the model learns **time–frequency patterns directly from Mel-spectrogram representations**, enabling robust and scalable genre prediction.

The system is evaluated using **confusion matrices** and **ROC-AUC scores**, and model interpretability is enhanced through **activation map visualization**, highlighting regions of the spectrogram that influence predictions.

---

## Motivation
Manual feature engineering for audio classification is time-consuming and often dataset-specific.
This project demonstrates how **deep learning can automatically learn discriminative audio representations**, improving genre separability and generalization.

---

## Dataset
- Audio files labeled by genre
- Converted from raw waveform to **Mel-spectrograms**
- Train / validation / test split used

*(Dataset source can be added here if public)*

---

## Methodology
1. Audio preprocessing and Mel-spectrogram extraction
2. Spectrogram normalization
3. CNN-based feature learning
4. Softmax-based genre classification
5. Performance evaluation and visualization

---

## Model Architecture
- Convolutional layers for local time–frequency feature extraction
- ReLU activations and max pooling
- Fully connected layers for classification
- Dropout for regularization

---

## Evaluation Metrics
- Accuracy
- Confusion Matrix
- ROC-AUC (multi-class)
- Activation Maps for explainability

---

## Results
- Improved genre separability across multiple classes
- Clear confusion matrix diagonals
- Interpretable activation maps highlighting genre-specific frequency regions

---

## Technologies Used
- Python
- TensorFlow / Keras
- Librosa
- NumPy, Matplotlib, Scikit-learn

---

## Future Improvements
- Experiment with deeper CNN or CRNN architectures
- Data augmentation for robustness
- Transformer-based audio models
- Multi-label genre classification

---

