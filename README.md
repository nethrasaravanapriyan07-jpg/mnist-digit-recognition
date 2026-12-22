# MNIST Handwritten Digit Recognition

Handwritten digit recognition using a Simple Neural Network and a CNN on the MNIST dataset.

## Models
1. Simple NN: Flatten, Dense(128, ReLU), Dense(10, softmax). Trained for 5 epochs with 20% validation split.
2. CNN: 2x Conv2D + MaxPooling, Dense(128, ReLU), Dense(10, softmax). Trained for 5 epochs with 20% validation split.

## Test Accuracy (measured on the test set)
| Model | Test Accuracy |
|-------|---------------|
| Simple NN | XX.XX% |
| CNN | XX.XX% |

**The CNN is better than the Simple NN by X.XX%.**

## Sample Images


![Sample Images](images/sample_images.png)



## Simple NN: Training Plots


![Simple NN](images/simple_nn_plots.png)



## CNN: Training Plots


![CNN](images/cnn_plots.png)



## Overfitting
In the Simple NN, training accuracy rose from 91.47% to 98.53% over 5 epochs, while validation accuracy rose from 95.56% to 97.38%. Training loss kept falling (0.2960 to 0.0501), but validation loss flattened around 0.09. This gap shows mild overfitting: the model fits the training data slightly better than unseen data.

## Wrong Predictions
Five digits the CNN predicted incorrectly, with the true and predicted labels:



![Wrong Predictions](images/wrong_predictions.png)



## Files
- `mnist_digit_recognition.ipynb`: Colab notebook
- `images/`: plots used in this README
