# Classificacao de churn com regressao logistica

Notebook de classificacao binaria para prever cancelamento de clientes.

## Ideia

A proposta e identificar clientes com risco de churn antes do cancelamento, para permitir acoes preventivas como oferta de desconto, melhoria de atendimento ou ajuste de contrato.

## O que este notebook cobre

1. Importacao de bibliotecas
2. Carregamento e exploracao dos dados
3. Separacao entre treino e teste
4. Montagem de um pipeline de preprocessing + modelo
5. Treino da regressao logistica
6. Avaliacao com acuracia e matriz de confusao
7. Interpretacao dos coeficientes
8. Experimento com threshold

## Dados usados

Arquivo de entrada: `clientes_churn.csv`

Variaveis numericas e categoricas sao combinadas para prever:

- `churn = 1`: cancelou
- `churn = 0`: permaneceu

## Pipeline

```mermaid
flowchart LR
  A[CSV clientes_churn] --> B[Split treino/teste]
  B --> C[Preprocessamento]
  C --> D[StandardScaler nas numericas]
  C --> E[OneHotEncoder nas categoricas]
  D --> F[Regressao logistica]
  E --> F
  F --> G[Avaliacao]
  G --> H[Threshold e interpretacao]
```

## Modelo usado

Regressao logistica para classificacao binaria.
Ela foi escolhida por ser simples, interpretavel e boa para comparar efeito das variaveis sobre a probabilidade de churn.

## Saidas esperadas

- Acuracia no teste
- Matriz de confusao
- Coeficientes interpretaveis
- Comparacao de desempenho ao alterar o threshold

## Como usar

Abra `classificacao-churn-regressao-logistica.ipynb` e execute as celulas em ordem.

## Observacao

A principal leitura deste projeto e entender quais fatores mais influenciam o cancelamento e como a escolha do threshold altera a decisao final.
