# TypeVision: Advanced Typeface Digit Recognition

A deep learning project implementing CNN-based digit classification on the TMNIST dataset, achieving 99.26% accuracy in recognizing digits across diverse typeface styles.

## 🎯 Overview

This project tackles the challenging task of typeface-aware digit recognition using the Typeface MNIST (TMNIST) dataset. Unlike traditional handwritten digit recognition, TMNIST presents digits in various font styles, making it ideal for developing robust OCR systems and font classification models.

## 📊 Dataset

- **Source**: TMNIST (Typeface MNIST) Dataset
- **Size**: Digital images of digits (0-9) in multiple typeface styles  
- **Format**: 28×28 grayscale images with corresponding font labels
- **Challenge**: Recognizing digits across diverse typographic representations

## 🔬 Methodology

### Data Preprocessing
- Pixel value normalization (0-1 scaling)
- Image reshaping for CNN compatibility
- Train-validation-test split (80-10-10)

### Data Augmentation
- Rotation range: ±10 degrees
- Width/height shifts: ±10%
- Shear and zoom transformations
- Preserves label integrity while expanding training diversity

### Model Architecture
CNN Sequential Model:
├── Conv2D (32 filters, 3×3, ReLU)
├── MaxPooling2D (2×2)
├── Conv2D (64 filters, 3×3, ReLU)
├── MaxPooling2D (2×2)
├── Flatten
├── Dense (128 units, ReLU)
└── Dense (10 units, Softmax)

## 🏆 Results

- **Test Accuracy**: 99.26%
- **Training Accuracy**: 99.77%
- **Validation Accuracy**: 98.79%
- **Model Size**: 225K parameters
- **Training Time**: 10 epochs with efficient convergence

## ✨ Key Features

- **High Performance**: State-of-the-art accuracy on typeface digit recognition
- **Robust Architecture**: CNN design optimized for font variation handling
- **Comprehensive Evaluation**: Training curves, accuracy metrics, and loss visualization
- **Production Ready**: Model serialization for deployment scenarios
- **Well Documented**: Extensive comments and methodology explanations

## 🛠 Tech Stack

- **Framework**: TensorFlow 2.x / Keras
- **Language**: Python 3.7+
- **Libraries**: NumPy, Pandas, Matplotlib, Scikit-learn
- **Environment**: Google Colab / Jupyter Notebook
- **Visualization**: Matplotlib for metrics and sample displays

## 📁 Project Structure
TMNIST-TypeVision/
├── TMNIST_Font_Classification.ipynb    # Main notebook
├── README.md                           # Project documentation
├── models/
│   ├── my_model/                      # SavedModel format
│   └── my_model.h5                    # HDF5 format
└── data/
└── TMNIST_Data.csv               # Dataset file

## 🚀 Installation & Usage

1. **Clone Repository**
```bash
   git clone https://github.com/yourusername/TMNIST-TypeVision.git
   cd TMNIST-TypeVision

Install Dependencies

bash   pip install tensorflow numpy pandas matplotlib scikit-learn

Run Notebook

bash   jupyter notebook TMNIST_Font_Classification.ipynb

Load Trained Model

python   import tensorflow as tf
   model = tf.keras.models.load_model('my_model')
