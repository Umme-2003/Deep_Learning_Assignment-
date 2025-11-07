## 1. Convolutional Neural Network (CNN)

### Project Goal
The objective of this project was to build and train a Convolutional Neural Network to classify images from the Fashion-MNIST dataset.

### Dataset
- **Name:** Fashion-MNIST
- **Description:** A dataset of 70,000 grayscale images (28x28 pixels) of 10 different clothing items.

### Model Architecture
The CNN was built using a Keras Sequential model with the following layers:
- Conv2D (32 filters, 3x3 kernel, ReLU activation)
- MaxPooling2D (2x2)
- Conv2D (64 filters, 3x3 kernel, ReLU activation)
- MaxPooling2D (2x2)
- Flatten
- Dense (128 units, ReLU activation)
- Dropout (0.5)
- Dense (10 units, Softmax activation for output)

### Results
The model was trained for 10 epochs and achieved the following performance on the test set:
- **Final Test Loss:** 0.2587
- **Final Test Accuracy:** 90.62%

### How to Run
The complete code, training process, and results are available in the `cnn_fashion_mnist.ipynb` notebook. It can be opened and run in Google Colab.

---

## 2. Recurrent Neural Network (RNN)

### Project Goal
The objective of this project was to build and train a Recurrent Neural Network with LSTM units to perform sentiment analysis on tweets directed at U.S. airlines.

### Dataset
- **Name:** Twitter US Airline Sentiment
- **Description:** A dataset of tweets from 2015 classified as having a positive, negative, or neutral sentiment. For this project, only positive and negative tweets were used to create a binary classification model.

### Model Architecture
The RNN was built using a Keras Sequential model with the following layers:
- Embedding (10,000-word vocabulary, 128-dimensional vectors)
- Bidirectional LSTM (64 units)
- Bidirectional LSTM (32 units)
- Dense (64 units, ReLU activation)
- Dropout (0.5 for regularization)
- Dense (1 unit, Sigmoid activation for binary output)

### Results
The model was trained for 10 epochs. While the training accuracy approached 99%, the model showed signs of overfitting after the first epoch. The final performance on the unseen test set was:
- **Final Test Loss:** 0.4620
- **Final Test Accuracy:** 90.99%

### How to Run
The complete code—including data loading, preprocessing, model training, and performance visualization—is available in the `RNN_Sentiment_Analysis.ipynb` notebook. It can be opened and run in Google Colab.
