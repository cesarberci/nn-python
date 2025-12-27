# Scripts Python: Inteligência Artificial - Do Perceptron ao GPT

Este repositório contém os **scripts Python** complementares ao livro *"Inteligência Artificial: Do Perceptron ao GPT - Um guia prático de IA generativa com exemplos"*.

## Sobre o livro

O livro apresenta uma jornada completa pelos fundamentos da inteligência artificial moderna, desde o perceptron até modelos de linguagem baseados em Transformers (GPT). Todos os exemplos são implementados em **Python puro com NumPy**, sem frameworks de deep learning, para máximo entendimento dos mecanismos internos.

**Características:**
- 📚 Implementações didáticas e comentadas
- 🔢 NumPy puro (sem PyTorch/TensorFlow)
- 💻 CPU-only (sem necessidade de GPU)
- 🧮 Exemplos numéricos passo a passo
- 🎯 Foco em compreensão profunda dos algoritmos

## Estrutura do repositório

```
.
├── examples/              # Scripts de exemplo por capítulo
│   ├── ch01_*.py          # Capítulo 1: Fundamentos
│   ├── ch02_*.py          # Capítulo 2: Perceptron e regressão
│   ├── ch03_*.py          # Capítulo 3: Redes neurais multicamadas
│   ├── ch04_*.py          # Capítulo 4: Backpropagation
│   ├── ch05_*.py          # Capítulo 5: Otimização e regularização
│   ├── ch06_*.py          # Capítulo 6: CNNs
│   ├── ch07_*.py          # Capítulo 7: RNNs e LSTMs
│   ├── ch08_*.py          # Capítulo 8: Attention e Transformers
│   └── ch09_*.py          # Capítulo 9: GPT (Toy GPT)
├── src/                   # Mini-framework modular
│   ├── layers/            # Camadas (Dense, Conv2D, etc.)
│   ├── activations/       # Funções de ativação
│   ├── optimizers/        # Otimizadores (SGD, Adam, etc.)
│   ├── losses/            # Funções de perda
│   └── utils/             # Utilitários (inicialização, métricas)
├── tests/                 # Testes unitários
├── docs/                  # Documentação adicional
└── README.md
```

## Requisitos

### Python
- Python 3.8+
- NumPy 1.20+

### Instalação
```bash
# Clone o repositório
git clone https://github.com/cesardaltoe/nn-python.git
cd nn-python

# Instale as dependências
pip install -r requirements.txt
```

## Executando os exemplos

Os scripts em `examples/` são independentes e podem ser executados diretamente:

```bash
# Exemplo: Perceptron simples
python examples/ch02_perceptron.py

# Exemplo: Backpropagation em MLP
python examples/ch04_backprop_mlp.py

# Exemplo: Treinamento do Toy GPT
python examples/ch09_toy_gpt.py
```

## Mini-framework

O diretório `src/` contém componentes reutilizáveis que formam um mini-framework de redes neurais:

- **Layers**: Dense, Conv2D, LSTM, MultiHeadAttention
- **Activations**: Sigmoid, ReLU, Tanh, Softmax, GELU
- **Optimizers**: SGD, Momentum, RMSprop, Adam
- **Losses**: MSE, CrossEntropy, BinaryCrossEntropy
- **Utils**: Inicialização de pesos, métricas, data loaders

Cada componente implementa forward pass e backward pass (gradientes) de forma clara e didática.

## Filosofia do código

Os scripts priorizam:

1. **Clareza**: código legível e bem comentado
2. **Didática**: preferência por implementações explícitas vs. otimizadas
3. **Minimalismo**: apenas NumPy, sem dependências pesadas
4. **Reprodutibilidade**: seeds fixas para experimentos determinísticos

**Não** é otimizado para produção. O objetivo é **aprendizado**.

## Exemplos por capítulo

### Capítulo 1: Fundamentos
- Operações com vetores e matrizes
- Álgebra linear básica para redes neurais

### Capítulo 2: Perceptron e Regressão Linear
- Perceptron simples
- Regressão linear com gradiente descendente

### Capítulo 3: Redes Neurais Multicamadas
- MLP forward pass
- Funções de ativação

### Capítulo 4: Backpropagation
- Backpropagation passo a passo
- Treinamento de MLP completo

### Capítulo 5: Otimização e Regularização
- SGD, Momentum, Adam
- Dropout, L2 regularization, Batch Normalization

### Capítulo 6: Redes Convolucionais (CNNs)
- Convolução 2D do zero
- Pooling layers
- CNN para classificação de imagens

### Capítulo 7: Redes Recorrentes (RNNs/LSTMs)
- RNN vanilla
- LSTM implementação completa
- Geração de sequências

### Capítulo 8: Attention e Transformers
- Scaled Dot-Product Attention
- Multi-Head Attention
- Transformer encoder/decoder

### Capítulo 9: GPT (Toy GPT)
- Implementação completa de um GPT pequeno
- Treinamento em corpus de texto
- Geração de texto autoregressive

## Testando o código

```bash
# Rodar todos os testes
python -m pytest tests/

# Rodar testes de um módulo específico
python -m pytest tests/test_layers.py
```

## Contribuindo

Este repositório é mantido como material complementar ao livro. Sugestões de melhorias, correções de bugs e exemplos adicionais são bem-vindos via issues ou pull requests.

## Licença

MIT License - veja [LICENSE](LICENSE) para detalhes.

## Autor

**César Daltoé Berci**

## Links

- 📖 Livro: [link quando disponível]
- 🐙 GitHub: [github.com/cesardaltoe](https://github.com/cesardaltoe)
- 💼 LinkedIn: [linkedin.com/in/cesardaltoe](https://linkedin.com/in/cesardaltoe)

---

**Nota**: Este repositório contém o código-fonte dos exemplos. O texto completo do livro está em repositório privado separado.
