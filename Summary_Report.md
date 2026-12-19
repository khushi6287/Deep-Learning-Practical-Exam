# Summary Report

## Overview
This practical contains five standalone deep-learning exercises. The ANN uses the Pima Indians Diabetes dataset (768 patient records and eight input measurements) to perform binary classification. The OpenCV exercise demonstrates a reproducible image-processing pipeline on five sample object images. The CNN uses a subset of CIFAR-10 (20,000 training images and 4,000 test images) to classify ten object categories. The RNN uses the 144 monthly observations in the Airline Passengers dataset to forecast the next month from the previous 12 months. The final exercise applies the pre-trained and fine-tuned DistilBERT sentiment pipeline to 25 custom movie-review sentences without additional training.

## Concepts learned
The ANN demonstrated how scaled tabular features can be passed through dense layers and a sigmoid output for binary classification. Precision, recall and F1-score supplement accuracy and provide a more complete view of classification performance. The OpenCV pipeline showed how resizing, grayscale conversion, Gaussian smoothing, edge detection and contour localisation can prepare and describe image content. The CNN demonstrated the advantage of convolutional filters and pooling for preserving and learning spatial image features. The RNN introduced recurrent connections and chronological sequence windows for forecasting. The Transformer exercise showed how attention-based language models can be reused through a pipeline when task-specific pre-trained weights are available.

## Results achieved
**Fill this section after running the notebook.** Copy the actual values from the final results table:
- ANN test accuracy: TO BE FILLED; precision: TO BE FILLED; recall: TO BE FILLED; F1-score: TO BE FILLED.
- OpenCV: five images processed; the 5×5 comparison grid and individual outputs are saved under `outputs/`.
- CNN test accuracy: TO BE FILLED.
- RNN test RMSE: TO BE FILLED passenger counts.
- Transformer: TO BE FILLED correct predictions out of the 20 clearly positive/negative examples. Review the five neutral/ambiguous predictions separately because the model only supports positive and negative labels.

## Challenges and next steps
The CNN and RNN may require more experimentation because their results depend on training duration, model initialisation and the limited data subsets. The English sentiment model may not interpret Indian-English slang, code-mixed language, sarcasm or neutral statements reliably. Future work could compare ANN regularisation methods, use transfer learning for image classification, compare SimpleRNN with LSTM, and evaluate a multilingual or domain-adapted sentiment model. A production version would require representative validation data, reproducible model versioning, monitoring, error analysis and a tested inference interface.

## Execution details
- Approximate time spent: ANN TO BE FILLED; OpenCV TO BE FILLED; CNN TO BE FILLED; RNN TO BE FILLED; Transformer TO BE FILLED.
- Video demonstration URL: TO BE FILLED.
