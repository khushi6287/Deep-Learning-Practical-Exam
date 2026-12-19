# Deep Learning Practical Exam – Set A

## Project Overview

This project demonstrates five important Deep Learning concepts using Python, TensorFlow, Keras, OpenCV and Hugging Face.

The project includes data preprocessing, model building, model training, evaluation, visualisation and saving trained models.

## Practical Topics Covered

### 1. ANN – Artificial Neural Network
- Dataset: Pima Indians Diabetes Dataset
- Task: Diabetes prediction (binary classification)
- Data preprocessing and feature scaling.
- Built an ANN using Dense layers.
- Evaluated using Accuracy, Precision, Recall and F1-Score.

### 2. OpenCV – Image Preprocessing
- Dataset: Five sample images.
- Resizing images to 128 × 128.
- Grayscale conversion.
- Gaussian Blur.
- Canny Edge Detection.
- Contour detection and bounding rectangle.
- Displayed results in a 5 × 5 grid.

### 3. CNN – Convolutional Neural Network
- Dataset: CIFAR-10.
- Training samples: 20,000.
- Testing samples: 4,000.
- Built a CNN using Conv2D, MaxPooling, Flatten and Dense layers.
- Evaluated image classification performance.

### 4. RNN – Recurrent Neural Network
- Dataset: Monthly Airline Passengers.
- Task: Predict next month's passenger count.
- Used the previous 12 months as input.
- Built a SimpleRNN model.
- Evaluated performance using RMSE.

### 5. Transformers – Sentiment Analysis
- Model: DistilBERT.
- Platform: Hugging Face.
- Dataset: 25 custom movie review sentences.
- Classified reviews into positive and negative sentiments.
- Analysed prediction labels and confidence scores.

## Technologies Used

- Python
- Google Colab
- TensorFlow
- Keras
- OpenCV
- Hugging Face Transformers
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Project Structure

```text
deep-learning-practical-exam-set-a/
│
├── DeepLearning_Practical_Exam_SetA.ipynb
├── ann_diabetes_model.h5
├── cnn_cifar10_model.h5
├── rnn_airline_model.h5
│
├── outputs/
│   ├── opencv_originals/
│   ├── opencv_5x5_grid.png
│   └── transformer_sentiment_results.csv
│
├── summary_report.md
├── requirements.txt
└── README.md
```

## Installation

Install the required libraries:

```bash
pip install -r requirements.txt
```

## How to Run the Project

1. Download or clone this GitHub repository.
2. Open Google Colab.
3. Upload `DeepLearning_Practical_Exam_SetA.ipynb`.
4. Install the required libraries.
5. Run all notebook cells sequentially.
6. View the model outputs, graphs and evaluation results.

## Results Summary

| Practical | Task | Evaluation |
|---|---|---|
| ANN | Diabetes Classification | Accuracy, Precision, Recall, F1 |
| OpenCV | Image Preprocessing | 5 × 5 Grid |
| CNN | Image Classification | Test Accuracy |
| RNN | Passenger Forecasting | RMSE |
| Transformer | Sentiment Analysis | Correct Predictions |

Actual numerical results are available in the executed notebook.

## Learning Outcomes

- Learned to build and train Artificial Neural Networks.
- Understood image preprocessing using OpenCV.
- Learned image classification using CNN.
- Understood sequential data prediction using RNN.
- Learned text sentiment classification using pre-trained Transformers.
- Learned model evaluation and saving techniques.

## Conclusion

This project provided practical experience with different Deep Learning techniques and their applications in real-world problems. It helped develop an understanding of neural networks, image processing, time-series forecasting and natural language processing.
