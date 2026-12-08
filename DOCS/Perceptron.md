# Perceptron Model

It is the Fundamental building block of Artificial Neural Network.

```mermaid
graph LR
    Input1([X1]) --> Perceptron((Perceptron))
    Input2([X2]) --> Perceptron
    Input3([X3]) --> Perceptron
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

$$y = f(w_1x_1 + w_2x_2 + w_3x_3 + b)$$

Where:

- $x_1, x_2, x_3$ are the inputs
- $w_1, w_2, w_3$ are the weights
- $b$ is the bias
- $f$ is the activation function
- $y$ is the output