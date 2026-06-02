# Gerador de Sequência de Fibonacci

Gera os primeiros 20 termos da sequência de Fibonacci e salva o resultado em um arquivo `.dat`.

## Como funciona

A sequência de Fibonacci é definida pela relação de recorrência:

```
F(0) = 0
F(1) = 1
F(n) = F(n-1) + F(n-2)
```

O script calcula os termos de `F(1)` até `F(20)` e os armazena em um arquivo de texto.

## Requisitos

- Python 3.x

## Como executar

```bash
python fibonacci.py
```

## Saída

Ao executar, o script:

1. Gera um arquivo `sequencia_fibonacci.dat` no diretório atual, com um termo por linha.
2. Exibe no terminal os 20 termos calculados.

**Exemplo de saída no terminal:**
```
Arquivo 'sequencia_fibonacci.dat' gerado com sucesso!
Primeiros 20 termos: [1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987, 1597, 2584, 4181, 6765]
```

**Exemplo do arquivo `sequencia_fibonacci.dat`:**
```
1
1
2
3
5
8
...
6765
```

## Estrutura do código

| Elemento | Descrição |
|---|---|
| `N` | Número de termos gerados (padrão: 20) |
| `x[]` | Lista que armazena os termos da sequência |
| `sequencia_fibonacci.dat` | Arquivo de saída com os termos, um por linha |
