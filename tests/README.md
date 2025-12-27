# Testes

Este diretório contém testes unitários para os componentes do mini-framework.

## Executando os testes

```bash
# Todos os testes
python -m pytest tests/

# Testes específicos
python -m pytest tests/test_layers.py
python -m pytest tests/test_activations.py

# Com cobertura
python -m pytest --cov=src tests/

# Verbose
python -m pytest -v tests/
```

## Estrutura

- `test_layers.py` - testes para camadas (Dense, Conv2D, etc.)
- `test_activations.py` - testes para funções de ativação
- `test_optimizers.py` - testes para otimizadores
- `test_losses.py` - testes para funções de perda
- `test_gradients.py` - verificação numérica de gradientes
- `test_integration.py` - testes end-to-end

## Verificação de gradientes

Os testes incluem verificação numérica de gradientes usando diferenças finitas para garantir que as implementações de backpropagation estão corretas.
