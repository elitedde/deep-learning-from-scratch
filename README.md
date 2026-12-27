# Deep learning from scratch

I built a small feedforward network in Python to work through backpropagation one layer at a time.

## Inside the network

Start with [the training loop](Neural%20Network/neural_network.py) and [the layer implementation](Neural%20Network/layer.py). The [activation functions](Neural%20Network/activation_functions.py) and [losses](Neural%20Network/cost_functions.py) are separate, so you can follow how each contributes to the gradient.

The [configuration files](Neural%20Network/config_files) include networks with zero, two and five hidden layers. The [data generator](Neural%20Network/data_function/data_generator.py) builds the examples used for training.

## Run the training example

From the repository root, install the Python dependencies and run the training script.

```sh
python -m pip install numpy matplotlib pyyaml
python "Neural Network/main.py"
```

The script generates synthetic images of rectangles, squares, and horizontal and vertical bars. It trains the five-hidden-layer network, prints the test loss and accuracy, and opens a plot of training and validation metrics.

## Generating digits

In a separate experiment I used autoencoders and variational autoencoders on stacked MNIST digits. The [model](ProbabilisticAI/autoencoder.py) and [verification network](ProbabilisticAI/verification_net.py) handle generation and evaluation separately.

## Time series

The original forecasting notebooks are archived here. The [energy imbalance project](https://github.com/elitedde/energy-imbalance-forecasting) has the data, forecast plots and working notes.
