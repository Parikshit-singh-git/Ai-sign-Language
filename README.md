# AI-Sign-Language-Translator
A computer vision and machine learning based sign language interpretation system for individuals with speech impairments, featuring real-time gesture detection and translation.

---

## 🚀 Features
- **Real-time Detection**: Uses MediaPipe for high-precision hand landmark tracking.
- **Instant Translation**: Classifies gestures into ASL letters (A-Z) with low latency.
- **Lightweight**: Optimized to run on standard CPUs without requiring expensive GPUs.
- **Training Pipeline**: Ready-to-use scripts for custom data collection and model training.

---

## 🛠️ Installation
Follow these steps to set up the environment on your local machine:

```bash
# 1. Clone the repository
git clone <repository-url>
cd AI-Sign-Language-Translator

# 2. Create a virtual environment (Recommended)
python3 -m venv venv

# 3. Activate the environment
# On macOS/Linux:
source venv/bin/activate
# On Windows:
# venv\Scripts\activate

# 4. Install dependencies
pip install -r requirements.txt
```

---

## 💻 How to Run

### 1. Real-Time Translation
This is the main application. It opens your webcam and translates gestures instantly.
```bash
python3 src/inference_classifier.py
```
> **Controls**: Press **'q'** in the camera window to exit.

### 2. Manual Data Collection
If you want to train the model on new classes or improve accuracy:
```bash
python3 src/collect_data.py
```
> **Controls**: Type the label name, then press **'s'** to start/pause saving frames.

### 3. Model Training
To retrain the Random Forest model using the collected dataset:
```bash
python3 src/train_pixel_classifier.py
```

---

## 🏗️ System Architecture
The pipeline consists of:
1. **Camera Feed**: Captured via OpenCV.
2. **Hand Detection**: mediapipe Extracts 21 landmarks.
3. **Preprocessing**: Hand region is cropped, gray-scaled, and normalized to 28x28.
4. **Intelligence**: A pre-trained **Random Forest** classifier predicts the character.
5. **UI**: Results are rendered on-screen using OpenCV.

---

## 📦 Tech Stack
- **Python 3.x**
- **OpenCV**: Visual processing.
- **MediaPipe**: Landmark tracking.
- **Scikit-Learn**: Machine Learning.
- **NumPy & Pandas**: Data manipulation.
- **Matplotlib & Seaborn**: Evaluation metrics.

---

## 📊 Performance
The current model achieves **~81% accuracy** on the Sign MNIST dataset. Performance may vary based on lighting and background conditions.

---

> [!NOTE]
> Ensure your webcam is not being used by another application before running the inference script.
