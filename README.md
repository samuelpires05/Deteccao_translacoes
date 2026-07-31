# Detecção de Anomalias em Transações

**Créditos e Referência:** Este projeto foi desenvolvido como parte de um desafio da plataforma DIO (Digital Innovation One), ministrado por Isadora Ferrão, que apresentou conceitos e técnicas de análise de dados e Machine Learning utilizando Python.

## 🛠️ Tecnologias Utilizadas

*   **Python 3**
*   **Pandas** & **NumPy** (Manipulação e Análise de Dados)
*   **Scikit-Learn** (Pré-processamento, Modelagem e Métricas)
*   **Imbalanced-Learn (SMOTE)** (Tratamento de Desbalanceamento)
*   **XGBoost** (Modelo de Árvore de Decisão Avançado)
*   **Matplotlib** (Visualização de Dados)
*   **SHAP** (Explicabilidade de Modelos)

## 🧠 Técnicas Abordadas e Melhorias Implementadas

*   **Correção de Data Leakage:** Separação estrita dos dados de treino e teste antes da aplicação do método de *oversampling* (SMOTE).
*   **Feature Engineering e Escalonamento:** Transformação de variáveis (log) e padronização com `StandardScaler`, além da remoção de variáveis originais redundantes para evitar ruído no modelo.
*   **Lidando com Dados Desbalanceados:** *Undersampling* e *Oversampling* aplicados exclusivamente nos dados de treino.
*   **Modelos de Classificação Treinados:**
    *   Regressão Logística (Baseline)
    *   Random Forest Classifier
    *   XGBoost Classifier
*   **Avaliação de Desempenho:**
    *   Foco em métricas reais de fraude: **Recall**, **Precision** e **F1-Score**.
    *   Análise através das curvas ROC, AUC e Precision-Recall.
*   **Otimização de Hiperparâmetros:** Uso de `GridSearchCV` para tunagem do modelo.
*   **Explicabilidade:** Uso da biblioteca SHAP para entender a importância das *features* na tomada de decisão.
