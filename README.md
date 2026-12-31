# Detecção de Fraudes em Transações de Cartão de Crédito

## Objetivo
Este projeto utiliza técnicas de Machine Learning para identificar transações fraudulentas em cartões de crédito. A base é altamente desbalanceada: a classe normal é muito mais frequente que a classe fraude. Por isso, a acurácia isolada não representa adequadamente a qualidade do modelo.

## Base de dados
O notebook carrega os dados diretamente da URL:
https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

O CSV não é incluído no repositório. O notebook faz a leitura pela URL.

## Etapas desenvolvidas
- Exploração da base e proporção das classes.
- Criação da variável `Amount_log`.
- Divisão estratificada entre treino e teste.
- Treinamento de Logistic Regression, Random Forest e XGBoost.
- Avaliação com Precision, Recall, F1-score, ROC AUC e Average Precision.
- Curvas ROC e Precision-Recall.
- Ajuste do threshold para 0,3.
- Comparação de Undersampling e SMOTE, aplicados somente ao treino.
- Otimização de hiperparâmetros com GridSearchCV.
- Análise de importância das variáveis e explicabilidade com SHAP.

## Resultados
Execute o notebook no Google Colab e preencha esta seção com os valores reais da tabela de comparação:
- Melhor modelo pelo Recall da classe fraude:
- Precision da classe fraude:
- Recall da classe fraude:
- F1-score da classe fraude:
- Resultado do threshold 0,3:
- Principais variáveis observadas no SHAP:

## O que foi ajustado em relação à aula
- A padronização foi colocada dentro de um Pipeline para evitar vazamento de dados.
- Undersampling e SMOTE são aplicados apenas ao conjunto de treinamento.
- Os modelos são comparados usando métricas adequadas à classe minoritária.
- O peso positivo do XGBoost é calculado a partir dos dados de treinamento.
- Foi adicionada uma seção de conclusões para registrar os resultados obtidos.

## Como executar
1. Abra o notebook `deteccao_fraudes.ipynb` no Google Colab.
2. Execute as células em ordem, do início ao fim.
3. Confira e salve as saídas, gráficos e tabelas.
4. Atualize a seção de resultados deste README com os valores gerados.
