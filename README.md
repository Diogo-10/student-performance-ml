# Previsão do Desempenho Acadêmico de Estudantes

Projeto de Machine Learning desenvolvido na disciplina de Computação Cognitiva (Sistemas de Informação — Faculdade Impacta).

O objetivo foi prever a nota no exame final (`Exam_Score`) de estudantes com base em fatores acadêmicos, comportamentais, socioeconômicos e escolares.

---

## Problema

Dado um conjunto de características de um aluno — horas de estudo, frequência, envolvimento dos pais, acesso a recursos, motivação, entre outros — conseguimos prever com precisão sua nota no exame final?

**Tipo:** Regressão (variável resposta contínua)  
**Dataset:** [Student Performance Factors — Kaggle](https://www.kaggle.com/datasets/lainguyn123/student-performance-factors)  
**Registros:** 6.607 alunos | **Variáveis:** 20

---

## Pipeline

```
Dados brutos → EDA → Tratamento de outliers e missings
→ Feature Engineering → Seleção de variáveis (Lasso + Random Forest)
→ Treinamento de 4 modelos → Comparação de métricas → Modelo final
```

---

## Modelos treinados

| Modelo | RMSE | MAE | R² |
|---|---|---|---|
| **Regressão Linear ★** | **0.3268** | **0.2713** | **0.9897** |
| SGD Regressor | 0.3545 | 0.2889 | 0.9879 |
| Random Forest | 1.0542 | 0.8308 | 0.8932 |
| Árvore de Decisão | 1.6417 | 1.3245 | 0.7411 |

> **Melhor modelo: Regressão Linear** com R² de 98,97% — o modelo mais simples superou os mais complexos, confirmando que as variáveis possuem relação predominantemente linear com a nota final.

---

## Principais variáveis preditoras

De acordo com os coeficientes da Regressão Linear e a importância do Random Forest:

- `Hours_Studied` — horas de estudo por semana
- `Attendance` — percentual de presença nas aulas
- `Previous_Scores` — nota em avaliações anteriores
- `Study_x_Attendance` — variável criada: interação entre estudo e frequência
- `Tutoring_Sessions` — sessões de tutoria por mês
- `Motivation_Level` — nível de motivação do aluno

---

## Etapas do projeto

1. **Análise exploratória** — distribuição da variável resposta, correlações numéricas e comportamento das variáveis categóricas
2. **Tratamento de outliers** — método IQR aplicado na variável `Exam_Score`
3. **Tratamento de missings** — 3 colunas categóricas preenchidas com moda do treino
4. **Encoding** — ordinal manual (Low=0, Medium=1, High=2) e binário (Yes/No → 1/0)
5. **Feature Engineering** — criação de `Study_x_Attendance`, `Family_Support` e `Learning_Index`
6. **Seleção de variáveis** — Lasso (L1) + confirmação com Random Forest
7. **Modelagem** — 4 modelos comparados com RMSE, MAE e R²

---

## Tecnologias

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.x-orange)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458)
![Seaborn](https://img.shields.io/badge/Seaborn-0.13-teal)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)

**Bibliotecas:** pandas · numpy · scikit-learn · matplotlib · seaborn

**Modelos:** LinearRegression · SGDRegressor · DecisionTreeRegressor · RandomForestRegressor

**Técnicas:** IQR outlier removal · Ordinal encoding · Feature engineering · Lasso feature selection · StandardScaler

---

## Como rodar

```bash
# Clone o repositório
git clone https://github.com/Diogo-10/student-performance-ml
cd student-performance-ml

# Instale as dependências
pip install -r requirements.txt

# Abra o notebook
jupyter notebook notebooks/AP02_ComputacaoCognitiva_StudentPerformance.ipynb
```

---

## Estrutura

```
student-performance-ml/
├── data/
│   └── StudentPerformanceFactors.csv
├── notebooks/
│   └── AP02_ComputacaoCognitiva_StudentPerformance.ipynb
├── requirements.txt
└── README.md
```

---

## Aprendizados

- Modelos mais simples podem superar ensemble methods quando os dados têm estrutura linear
- Feature engineering (como `Study_x_Attendance`) pode capturar interações importantes mesmo em modelos lineares
- A remoção de outliers na variável resposta teve impacto direto na qualidade dos modelos lineares
- Separar treino/teste **antes** de qualquer transformação é essencial para evitar data leakage

---

*Projeto acadêmico — Computação Cognitiva | Sistemas de Informação | Faculdade Impacta de Tecnologia*
