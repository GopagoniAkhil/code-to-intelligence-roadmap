# 08 · Deep Learning, CNNs and TensorFlow

A neural network learns a function by combining parameterized layers and nonlinear activation functions. Training iterates through data, computes loss, calculates gradients using backpropagation and adjusts weights with an optimizer. An epoch is one pass over the training data; batch size determines how many examples are processed per training step.

## Learning progression
1. Tensors, matrix operations, shapes, dense layers and activations (ReLU, sigmoid, softmax).
2. Forward pass, loss, backpropagation, learning rate, SGD/Adam, batches/epochs.
3. Validation, overfitting, early stopping, regularization, dropout and normalization.
4. CNNs: convolution learns local patterns; pooling reduces spatial dimensions; deeper layers can combine features. CNNs exploit spatial locality and weight sharing.
5. Sequences: recurrent/LSTM networks, embeddings, attention and transformers.
6. Transfer learning: start with an existing model, train a new head, optionally fine-tune relevant layers. Check dataset license and validation quality.
7. Advanced: custom training loops, mixed precision, model compression, distributed training and model deployment.

## Lab — small image classifier with TensorFlow/Keras
Install TensorFlow in a supported environment. MNIST loads handwritten digits; internet may be needed for the first download. This is an educational dataset, not a medical system.

```python
import tensorflow as tf
from tensorflow import keras
from tensorflow.keras import layers

(x_train, y_train), (x_test, y_test) = keras.datasets.mnist.load_data()
x_train = x_train[..., None].astype("float32") / 255.0
x_test = x_test[..., None].astype("float32") / 255.0

model = keras.Sequential([
    keras.Input(shape=(28, 28, 1)),
    layers.Conv2D(16, 3, activation="relu"),
    layers.MaxPooling2D(),
    layers.Conv2D(32, 3, activation="relu"),
    layers.GlobalAveragePooling2D(),
    layers.Dense(10, activation="softmax"),
])
model.compile(optimizer="adam",
              loss="sparse_categorical_crossentropy",
              metrics=["accuracy"])
model.fit(x_train, y_train, validation_split=0.1, epochs=3)
loss, accuracy = model.evaluate(x_test, y_test, verbose=0)
print({"test_loss": float(loss), "test_accuracy": float(accuracy)})
model.save("digits.keras")
```
Expected: model trains and reports metrics. Exact scores vary by runtime and architecture. For a serious experiment, use a representative validation split (including stratification/group constraints if needed), separate testing, reproducible seeds, class-wise evaluation and error analysis. Softmax outputs are not necessarily calibrated confidence scores.

## Exercise
Inspect the architecture's layers and parameter counts. Visualize correct and incorrect predictions, compare one change such as filters or learning rate, and report your own measured scores. Use a small CPU-friendly configuration first. Never claim medical diagnostic accuracy from an educational classifier.

## Resources
- [TensorFlow tutorials](https://www.tensorflow.org/tutorials)
- [Keras guides](https://keras.io/guides/)
- [TensorFlow image classification](https://www.tensorflow.org/tutorials/images/classification)
