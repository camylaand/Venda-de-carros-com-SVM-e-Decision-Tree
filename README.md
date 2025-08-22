# Previsão de Venda de Carros com SVM e Decision Tree

Este projeto utiliza **SVM** e **Decision Tree** para prever se um carro será vendido com base em preço, idade e km rodados por ano.

## Funcionalidades

- Carrega dados de carros e cria colunas `idade` e `km_por_ano`.  
- Remove colunas desnecessárias (`milhas_por_ano`, `ano_do_modelo`).  
- Testa modelos **DummyClassifier** para referência de acurácia.  
- Normaliza dados com `StandardScaler` para modelos de SVM.  
- Treina modelos **LinearSVC** e **DecisionTreeClassifier** e calcula a acurácia.  
- Visualiza a árvore de decisão usando **Graphviz**.  
