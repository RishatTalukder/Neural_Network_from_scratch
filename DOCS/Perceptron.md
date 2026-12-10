# Perceptron Model

It is the Fundamental building block of Artificial Neural Network.

```mermaid
graph LR
    Input1([X1]) --> Perceptron((Perceptron))
    Input2([X2]) --> Perceptron
    Input3([Xn]) --> Perceptron
    Bias([b]) --> Perceptron
    
    Perceptron --> Activation(Activation Function)
    Activation --> Output([y])

    style Input1 fill:#f9f,stroke:#333,stroke-width:2px
    style Input2 fill:#f9f,stroke:#333,stroke-width:2px
    style Input3 fill:#f9f,stroke:#333,stroke-width:2px
    style Bias fill:#ccf,stroke:#333,stroke-width:2px
    style Perceptron fill:#9cf,stroke:#333,stroke-width:4px
    style Output fill:#ff9,stroke:#333,stroke-width:2px
    style Activation fill:#ff9,stroke:#333,stroke-width:2px
```

This simply represents the equation:

$$y = f(w_1x_1 + w_2x_2 + ... + w_nx_n + b)$$

Where:

- $x_1, x_2, x_3$ are the inputs
- $w_1, w_2, w_3$ are the weights
- $b$ is the bias
- $f$ is the activation function
- $y$ is the output

It's pretty simple to implement a perceptron in numpy:

```python
import numpy as np

class Perceptron:
    def __init__(self, input_size):
        self.weights = np.random.randn(input_size)
        self.bias = np.random.randn()
```

Weight for every input is initialized randomly, and bias is also initialized randomly. 

Now, for activation function, we can use the very simple `ReLU` function, which is defined as:

$$f(x) = \begin{cases} 
      x & x \geq 0 \\
      0 & x < 0 
   \end{cases}$$

Or we can just say `max(0, x)`.


We can add a method to our `Perceptron` class to implement this activation function and a method to make predictions based on the inputs:

```python
class Perceptron:
    def __init__(self, input_size):
        ...

    def activation_function(self, x):
        return np.maximum(0, x)
    
```


# Example usage
perceptron = Perceptron(3)
inputs = np.array([1, 2, 3])
output = perceptron.predict(inputs)
print(output)
``````