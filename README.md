# 🏋️ Previsão de Rotatividade de Clientes — Model Fitness

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-2.1.0-orange)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-1.3.0-green)
![Seaborn](https://img.shields.io/badge/Seaborn-0.13.0-green)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-red)

## Sobre o Projeto

Projeto completo de ciência de dados para analisar, modelar e mitigar a rotatividade (churn) de clientes da rede de academias **Model Fitness**. A análise explora perfil comportamental dos clientes, constrói modelos preditivos de classificação e segmenta a base em 5 clusters com diferentes padrões de fidelidade. O objetivo é fornecer recomendações acionáveis de marketing e retenção baseadas nos dados.

## Pergunta de Negócio

**Quais fatores levam um cliente a cancelar a assinatura da academia e como podemos identificar previamente os usuários com maior risco de evasão para direcionar campanhas de retenção?**

## Dataset

- **4000 registros** de clientes, 14 colunas (13 features + variável alvo `Churn`)
- **Sem valores ausentes** — dados prontos para modelagem
- **Taxa de churn média**: **26.53%** (~1.061 clientes cancelaram)
- **Grupos de features**:
  - **Demografia**: `gender`, `Age`
  - **Localização**: `Near_Location`
  - **Contrato**: `Contract_period`, `Month_to_end_contract`, `Lifetime`
  - **Engajamento**: `Group_visits`, `Avg_class_frequency_total`, `Avg_class_frequency_current_month`
  - **Financeiro**: `Avg_additional_charges_total`
  - **Social**: `Partner`, `Promo_friends`, `Phone`

## Tecnologias

Python · Pandas · Scikit-learn · Seaborn · Matplotlib · Scipy · Jupyter Notebook

## Estrutura do Projeto

```
gym-churn-analysis/
├── data/
│   └── gym_churn_us.csv
├── notebooks/
│   └── gym_churn_analysis.ipynb
├── requirements.txt
└── README.md
```

## Como Executar

```bash
git clone https://github.com/aquilesbraga/gym-churn-analysis.git
cd gym-churn-analysis
pip install -r requirements.txt
jupyter notebook notebooks/gym_churn_analysis.ipynb
```

## Principais Insights

1. **Duração do contrato é o fator mais crítico**: Clientes com planos mensais (Contract_period médio de 1,73 meses) desistem em massa. Já os que permanecem têm contratos de 5,75 meses em média. Planos semestrais e anuais criam forte barreira de saída.

2. **O primeiro mês é decisivo**: O Lifetime médio de quem cancela é de apenas **0,99 meses**, enquanto clientes fiéis permanecem **4,71 meses** em média. A maior parte do churn acontece na primeira mensalidade.

3. **Queda na frequência antecede o cancelamento**: Clientes que cancelaram tinham frequência média de **1,04 treinos/semana** no mês atual, contra **2,03 treinos/semana** dos que ficaram. Uma queda de 50% na frequência é o principal sinal de alerta.

4. **Aulas em grupo reduzem churn pela metade**: Apenas **26,9%** dos que saíram participavam de aulas coletivas, contra **46,4%** dos que ficaram. O fator comunitário é um forte inibidor de evasão.

5. **Indicação de amigos e parcerias corporativas fidelizam**: **35,4%** dos clientes fiéis vieram por indicação (Promo_friends) contra **18,4%** dos que saíram. Parceiros corporativos também têm retenção significativamente maior.

6. **Proximidade da academia importa**: **87,3%** dos que ficaram moram perto vs. **76,8%** dos que saíram. A conveniência logística é um diferencial de retenção.

## Modelos Utilizados

| Modelo | Acurácia | Precisão | Sensibilidade (Recall) |
|--------|----------|----------|------------------------|
| Regressão Logística | **91,63%** | **87,29%** | **78,22%** |
| Random Forest | 91,00% | 84,95% | **78,22%** |

A **Regressão Logística** foi o modelo escolhido por apresentar a melhor acurácia e precisão com a mesma sensibilidade, além de ser mais simples, computacionalmente mais rápido e permitir interpretação direta dos coeficientes.

## Perfis de Cluster

| Cluster | Nome | Churn Rate | Perfil |
|---------|------|------------|--------|
| **0** | Altíssimo Risco | **58,77%** | Contratos curtos (1,73 meses), moram longe, sem indicação, frequência baixa (0,99/semana), não participam de aulas em grupo |
| **1** | Risco Moderado | **28,59%** | Moram perto, 100% vieram por indicação, mas contrato curto (2,74 meses) e frequência baixa (1,49/semana) |
| **4** | Leais Independentes | **10,51%** | Entraram sozinhos, contratos curtos (2,12 meses), mas alta frequência (2,65/semana) por gosto individual |
| **3** | Leais em Hibernação | **4,23%** | Contratos longos (11,19 meses), parceria corporativa, mas frequência baixa (1,14/semana) — risco de não-renovação |
| **2** | Extremamente Leais | **1,39%** | Contratos longos (10,50 meses), alta frequência (~3x/semana), participam de aulas (50,6%), altos gastos adicionais |
