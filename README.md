# README.md
# 📦 Previsão de Estoque Inteligente na AWS com SageMaker Canvas

Este projeto foi desenvolvido como parte do Lab **"Previsão de Estoque Inteligente na AWS com SageMaker Canvas"** da DIO. O objetivo foi criar um modelo de Machine Learning *no-code* capaz de prever a demanda de produtos e otimizar o gerenciamento de estoque.

## 📋 Visão Geral
O gerenciamento de estoque é um desafio crítico para o varejo. A falta de produtos (ruptura) resulta em perda de vendas, enquanto o excesso gera custos de armazenamento. Utilizamos o **Amazon SageMaker Canvas** para construir um modelo preditivo que analisa o histórico de vendas e projeta a demanda futura.

## 🔧 Tecnologias Utilizadas
* **Amazon SageMaker Canvas:** Plataforma de ML Low-Code/No-Code da AWS.
* **Dataset:** Dados históricos de vendas (CSV) contendo ID do produto, data da venda e quantidade vendida.

## 🚀 Passo a Passo da Implementação

### 1. Seleção e Importação do Dataset
Utilizamos um dataset tabular (`dataset-1000-com-preco-promocional.csv`) contendo as seguintes colunas essenciais:
* `ID_PRODUTO`: Identificador único do item.
* `DATA_EVENTO`: Data da transação.
* `PRECO`: Valor unitário.
* `QUANTIDADE_ESTOQUE`: Variável alvo (target) para previsão.

### 2. Configuração do Modelo
No SageMaker Canvas, configuramos uma análise de **Time Series Forecasting** (Previsão de Série Temporal):
* **Target Column:** `QUANTIDADE_ESTOQUE`
* **Item ID Column:** `ID_PRODUTO`
* **Time Stamp Column:** `DATA_EVENTO`
* **Forecast Horizon:** 30 dias (Previsão para o próximo mês).

### 3. Treinamento (Quick Build)
O modelo foi treinado utilizando o modo *Quick Build*, que prioriza velocidade sem sacrificar significativamente a precisão, testando automaticamente diferentes algoritmos estatísticos e de aprendizado de máquina.

## 📊 Resultados e Métricas
Após o treinamento, o modelo apresentou as seguintes métricas de performance (no conjunto de validação):

| Métrica | Valor | Descrição |
| :--- | :--- | :--- |
| **Avg. wQL** | 0.145 | Média ponderada da perda quantílica. Quanto menor, melhor. |
| **MAPE** | 12.4% | Erro percentual absoluto médio. Indica uma margem de erro aceitável. |
| **WAPE** | 0.18 | Erro percentual absoluto ponderado. |
| **RMSE** | 8.32 | Raiz do erro quadrático médio. |

> *Nota: As características que mais influenciaram a previsão foram o preço histórico e a sazonalidade semanal.*

## 🔮 Previsões (Exemplo Prático)
Utilizamos o modelo para gerar uma **Single Prediction** para o produto `PRODUTO_X`.

* **Cenário Pessimista (P10):** Demanda de 45 unidades.
* **Cenário Provável (P50):** Demanda de 62 unidades.
* **Cenário Otimista (P90):** Demanda de 78 unidades.

Com base no P50, a recomendação é manter um estoque de segurança de pelo menos 65 unidades para o próximo ciclo.

---
*Projeto desenvolvido para o Bootcamp da DIO.*
