# Mini-framework de Redes Neurais

Este diretório contém os componentes reutilizáveis do mini-framework, implementados em NumPy puro.

## Estrutura

```
src/
├── layers/          # Camadas de redes neurais
├── activations/     # Funções de ativação
├── optimizers/      # Algoritmos de otimização
├── losses/          # Funções de perda
└── utils/           # Utilitários gerais
```

## Filosofia de implementação

Todos os componentes seguem um padrão consistente:

- **Forward pass**: método `forward(inputs)` que retorna as ativações
- **Backward pass**: método `backward(grad_output)` que retorna gradientes
- **Parâmetros**: propriedades `params` e `grads` quando aplicável
- **Estado**: armazenamento interno necessário para backpropagation

## Uso

```python
from src.layers import Dense
from src.activations import ReLU
from src.optimizers import Adam
from src.losses import CrossEntropy

# Construir modelo
layer1 = Dense(input_dim=784, output_dim=128)
activation1 = ReLU()
layer2 = Dense(input_dim=128, output_dim=10)

# Forward pass
h1 = layer1.forward(x)
h1_act = activation1.forward(h1)
logits = layer2.forward(h1_act)

# Backward pass
grad = loss.backward(logits, y)
grad = layer2.backward(grad)
grad = activation1.backward(grad)
grad = layer1.backward(grad)

# Atualizar pesos
optimizer.step([layer1, layer2])
```

## Componentes

### Layers
- `Dense`: camada totalmente conectada
- `Conv2D`: convolução 2D
- `MaxPool2D`: max pooling
- `LSTM`: Long Short-Term Memory
- `MultiHeadAttention`: atenção multi-cabeça
- `LayerNorm`: normalização de camada
- `Dropout`: regularização por dropout

### Activations
- `Sigmoid`: σ(x) = 1/(1+e^(-x))
- `Tanh`: tanh(x)
- `ReLU`: max(0, x)
- `LeakyReLU`: max(αx, x)
- `GELU`: Gaussian Error Linear Unit
- `Softmax`: normalização exponencial

### Optimizers
- `SGD`: Stochastic Gradient Descent
- `Momentum`: SGD com momento
- `RMSprop`: Root Mean Square Propagation
- `Adam`: Adaptive Moment Estimation

### Losses
- `MSE`: Mean Squared Error
- `CrossEntropy`: Cross Entropy Loss
- `BinaryCrossEntropy`: Binary Cross Entropy

### Utils
- `xavier_init`: inicialização Xavier/Glorot
- `he_init`: inicialização He
- `Metrics`: accuracy, precision, recall, F1
- `DataLoader`: iteração sobre batches
