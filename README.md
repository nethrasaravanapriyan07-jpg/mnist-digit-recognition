,# MNIST Handwritten Digit Recognition

Handwritten digit recognition using a Simple Neural Network and a CNN on the MNIST dataset.

## Models
1. Simple NN: Flatten, Dense(128, ReLU), Dense(10, softmax). Trained for 5 epochs with 20% validation split.
2. CNN: 2x Conv2D + MaxPooling, Dense(128, ReLU), Dense(10, softmax). Trained for 5 epochs with 20% validation split.

## Test Accuracy (measured on the test set)
| Model | Test Accuracy |
|-------|---------------|
| Simple NN | 97.27% |
| CNN | 98.66% |

**The CNN is better than the Simple NN by 1.39%.**

## Sample Images


![Sample Images](sample_images.png)



## Simple NN: Training Plots


![Simple NN](simple_nn_plots.png)



## CNN: Training Plots


![CNN](cnn_plots.png)



## Overfitting
In the Simple NN, training accuracy rose from 91.47% to 98.53% over 5 epochs, while validation accuracy flattened around 97.3%. Training loss kept falling (0.2960 to 0.0501), but validation loss stopped improving around 0.09. This growing gap shows mild overfitting: the model fits the training data better than unseen data. The CNN shows a similar but smaller gap.

## Wrong Predictions
Five digits the CNN predicted incorrectly, with the true and predicted labels:



![Wrong Predictions](wrong_predictions.png)



## Files
- `mnist_digit_recognition.ipynb`: Colab notebook
- `sample_images.png`, `simple_nn_plots.png`, `cnn_plots.png`, `wrong_predictions.png`: plots used in this README
