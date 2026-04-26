# 🩺 Predição de Diabetes com Machine Learning

Projeto de **Classificação Supervisionada** para prever risco de diabetes a partir de variáveis clínicas e biométricas utilizando algoritmos de Machine Learning.

## 🎯 Objetivo

Desenvolver um modelo preditivo capaz de classificar pacientes com maior probabilidade de diabetes e comparar diferentes algoritmos de classificação.

Problema tratado como:

- Binary Classification  
- Risk Prediction  
- Healthcare Analytics  
- Predictive Modeling

Variável alvo:

```python id="7lbqq5"
Outcome
0 = Não diabético
1 = Diabético
```

---

# 🚀 Pipeline do Projeto

## 1. Entendimento dos Dados

Base contendo variáveis clínicas como:

- Pregnancies  
- Glucose  
- Blood Pressure  
- Skin Thickness  
- Insulin  
- BMI  
- Diabetes Pedigree Function  
- Age

---

## 2. Análise Exploratória (EDA)

Foram investigados:

- Distribuições das variáveis
- Correlações
- Outliers
- Desbalanceamento de classes
- Relação entre fatores clínicos e diagnóstico

Análises realizadas com:

- Histogramas  
- Boxplots  
- Heatmaps de correlação  
- Pairplots

---

## 3. Pré-processamento

Etapas aplicadas:

- Tratamento de valores inconsistentes
- Missing value handling
- Padronização / Scaling
- Train-test split
- Feature selection

---

## 🧠 Feature Engineering
Possíveis transformações realizadas:

- Normalização de variáveis
- Tratamento de outliers
- Criação de variáveis derivadas
- Seleção de atributos relevantes

---

# 📊 Modelos Avaliados

Foram comparados múltiplos algoritmos:

- Logistic Regression
- Decision Tree
- Random Forest
- K-Nearest Neighbors
- Support Vector Machine
- XGBoost

---

## 📈 Métricas de Avaliação

Modelos avaliados por:

- Accuracy
- Precision
- Recall
- F1-score
- ROC AUC

```python id="2q5l3x"
accuracy_score()
precision_score()
recall_score()
roc_auc_score()
```

Especial foco em **Recall**, devido à importância de reduzir falsos negativos em problemas de saúde.

---

## ⚙️ Técnicas Aplicadas

### Machine Learning
- Supervised Learning
- Binary Classification
- Ensemble Models

### Model Selection
- Cross Validation
- Hyperparameter Tuning
- Grid Search

---

## 🔍 Principais Insights

- Glicose apresentou alto poder preditivo.
- BMI e idade mostraram relação com risco.
- Modelos ensemble tiveram melhor desempenho.
- Ajuste de threshold melhora sensibilidade do modelo.

---

## 🛠️ Stack Utilizada

### Linguagem
- Python

### Bibliotecas
- Pandas
- Numpy
- Scikit-learn
- Matplotlib
- Seaborn
- XGBoost

---

## 💼 Competências Demonstradas

Este projeto cobre:

- Machine Learning  
- Classification Models  
- Healthcare Analytics  
- Feature Engineering  
- Model Evaluation  
- Predictive Modeling  
- Python for Data Science

---

## 🔖 Palavras-Chave ATS
Machine Learning • Classification • Healthcare Analytics • Risk Prediction • Logistic Regression • Random Forest • XGBoost • Predictive Modeling • Python • Supervised Learning

---
