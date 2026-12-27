# ✍️ Handwritten Digit Recognition Using Deep Learning

A machine learning application that recognizes handwritten digits (0–9) using a Convolutional Neural Network (CNN). Users can draw a digit on an interactive canvas, and the trained model predicts the digit with confidence scores.

## 🚀 Features

- Interactive drawing canvas.
- Recognizes handwritten digits from 0 to 9.
- CNN-based deep learning model.
- Prediction confidence scores.
- Trained using the MNIST dataset.
- Interactive web interface using Gradio.
- Model evaluation and accuracy visualization.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| TensorFlow / Keras | Deep learning model |
| NumPy | Numerical operations |
| OpenCV | Image preprocessing |
| Matplotlib | Data visualization |
| Gradio | Interactive web interface |

## 📊 Dataset

This project uses the **MNIST Handwritten Digit Dataset**.

- Training images: 60,000
- Testing images: 10,000
- Image size: 28 × 28 pixels
- Classes: 10 (digits 0–9)
- Image format: Grayscale

## 🧠 Model Architecture

The project uses a Convolutional Neural Network (CNN) with:

1. Input Layer (28 × 28 × 1)
2. Convolutional Layer (32 filters)
3. Max Pooling Layer
4. Convolutional Layer (64 filters)
5. Max Pooling Layer
6. Flatten Layer
7. Dense Layer (128 neurons)
8. Dropout Layer
9. Output Layer (10 classes)

**Optimizer:** Adam

**Loss Function:** Sparse Categorical Crossentropy

**Epochs:** 5

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/handwritten-digit-recognition.git
```

### 2. Navigate to the project

```bash
cd handwritten-digit-recognition
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Open Google Colab

Upload the notebook or open it directly from GitHub.

### 5. Run the notebook

Execute the cells in order to train the model and launch the Gradio application.

## 🎯 How to Use

1. Open the interactive application.
2. Draw a handwritten digit on the canvas.
3. Click the **Predict Digit** button.
4. View the predicted digit.
5. Check the confidence scores.

## 📁 Project Structure

```text
handwritten-digit-recognition/
│
├── Handwritten_Digit_Recognition.ipynb
├── README.md
├── requirements.txt
└── handwritten_digit_model.keras
```

## 📈 Expected Output

The application displays:
- Predicted handwritten digit.
- Prediction confidence percentage.
- Top prediction results.

## 🔮 Future Improvements

- Improve prediction accuracy.
- Support different handwriting styles.
- Add image upload functionality.
- Improve the user interface.
- Deploy the application online.

## 👨‍💻 Author

**Your Name**

GitHub: https://github.com/YOUR-USERNAME

---

⭐ If you find this project interesting, consider giving it a star!

**Built with Python, TensorFlow and Deep Learning.**
