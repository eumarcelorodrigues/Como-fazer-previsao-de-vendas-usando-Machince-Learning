
---

# Previsão de Vendas com Regressão Linear

Este projeto apresenta uma implementação prática e objetiva de um modelo de Machine Learning para a previsão de vendas com base em dados históricos mensais. Utilizando Python e a biblioteca Scikit-Learn, o modelo analisa a tendência de meses anteriores para projetar o faturamento dos meses subsequentes.

## 📌 Visão Geral do Projeto

O objetivo principal é prever o volume de vendas para os próximos períodos (Meses 24, 25 e 26) a partir de um histórico de 24 meses. A modelagem utiliza **Regressão Linear Simples**, ideal para identificar e estender tendências lineares claras em séries temporais estruturadas.

## 🛠️ Tecnologias Utilizadas

* **Python 3.x**: Linguagem base do projeto.
* **Pandas**: Manipulação, estruturação e concatenação dos dados.
* **Scikit-Learn**: Treinamento do modelo estatístico (`LinearRegression`).
* **Plotly Express**: Criação de gráficos interativos e visualização da linha de tendência de mínimos quadrados (OLS).

## 📊 Estrutura dos Dados

O modelo consome um arquivo chamado `historico.csv` contendo as seguintes colunas:

* `Mês`: Variável preditora (independente $X$).
* `Vendas`: Variável alvo (dependente $Y$).

---

## 💻 Como Funciona o Código

O pipeline de dados está dividido em quatro etapas principais dentro do Jupyter Notebook:

### 1. Carga de Dados e Análise Inicial

Os dados históricos são carregados e o comportamento inicial das vendas é exibido.

```python
import pandas as pd
import plotly.express as px
from sklearn.linear_model import LinearRegression

tabela_historico = pd.read_csv('historico.csv')

```

### 2. Separação de Atributos (Features) e Alvo (Target)

Definição das variáveis de treino para o algoritmo.

```python
Y = tabela_historico['Vendas']
Lista_colunas = ['Mês']
X = tabela_historico[Lista_colunas]

```

### 3. Treinamento e Previsão

O modelo é ajustado com os dados históricos e, em seguida, gera as previsões para os períodos futuros especificados.

```python
modelo = LinearRegression()
modelo.fit(X, Y)

meses_prever = pd.DataFrame({"Mês": [24, 25, 26]})
previsoes = modelo.predict(meses_prever)

```

### 4. Visualização dos Resultados

Os dados reais e as previsões são unificados e plotados com uma linha de tendência OLS (Ordinary Least Squares) para validação visual do ajuste.

```python
tabela_historico['Tipo'] = 'Historico'
tabela_previsoes['Tipo'] = 'Previsao'
tabela_grafico = pd.concat([tabela_historico, tabela_previsoes])

grafico = px.scatter(tabela_grafico, x="Mês", y="Vendas", color="Tipo", trendline="ols")
grafico.show()

```

---

## 📈 Resultados Obtidos

O modelo apresentou um ajuste quase perfeito aos dados históricos, indicado pelo coeficiente de determinação obtido na análise de tendência:

* **$R^2$ (Histórico):** `0.9956` (Indica que 99.56% da variabilidade das vendas é explicada pelo passar dos meses).
* **Equação da Reta Gerada:** 
$$\text{Vendas} = 3.82957 \times \text{Mês} + 95.9638$$



### Projeções Geradas:

| Mês | Previsão de Vendas (Unidades/Valor) |
| --- | --- |
| **24** | 187.87 |
| **25** | 191.70 |
| **26** | 195.53 |

---

