# Análise Exploratória de Dados - PNAD Renda 2015

Este projeto consiste na análise exploratória de dados (EDA), limpeza, tratamento de outliers e análise estatística da Pesquisa Nacional por Amostra de Domicílios (PNAD) de 2015. O principal objetivo é preparar o conjunto de dados, aplicando técnicas de filtragem para eliminar valores extremos (outliers) e ajustar curvas de probabilidade para modelagens preditivas mais robustas.

## 📌 Conteúdo

* [Visão Geral do Dataset](#-visão-geral-do-dataset)
* [Tratamento de Outliers (Antes vs. Depois)](#-tratamento-de-outliers-antes-vs-depois)
* [Distribuição e Ajuste Paramétrico (Curva de Gauss)](#-distribuição-e-ajuste-paramétrico-curva-de-gauss)
* [Relação de Regressão: Anos de Estudo vs. Renda](#-relação-de-regressão-anos-de-estudo-vs-renda)
* [Tecnologias Utilizadas](#-tecnologias-utilizadas)
* [Como Executar o Projeto](#-como-executar-o-projeto)

---

## 📊 Visão Geral do Dataset

O conjunto de dados original (`pnad_renda_2015.csv`) contém dados socioeconômicos da população brasileira em 2015. Para as análises estatísticas mais aprofundadas, o foco foi direcionado a três variáveis fundamentais:
* **Idade** (em anos)
* **Anos de Estudo** (tempo de escolaridade)
* **Renda** (rendimento mensal em R$)

---

## 🧹 Tratamento de Outliers (Antes vs. Depois)

Para evitar que valores extremos distorcessem as análises e os futuros modelos de machine learning, foi aplicada uma limpeza de outliers. A comparação abaixo demonstra os limites antes e depois do filtro:

### Comparativo dos Boxplots

| Variável | Estado Original (Vermelho) | Estado Filtrado (Verde) |
| :--- | :--- | :--- |
| **Idade** | Apresentava indivíduos de até 100 anos (presença de outliers no topo). | Limitado à faixa de **16 a 75 anos**, eliminando os extremos. |
| **Renda** | Fortemente distorcida por rendas de até **R$ 200.000**, achatando a distribuição. | Filtrada para focar na classe trabalhadora de renda média-baixa: **R$ 600 a R$ 2.000**. |
| **Anos de Estudo** | Registrava valores de 1 a 17 anos, com outliers na cauda inferior. | Concentrada na faixa de **5 a 17 anos** de estudo. |

---

## 📈 Distribuição e Ajuste Paramétrico (Curva de Gauss)

Após a filtragem dos dados, as distribuições foram ajustadas a curvas normais teóricas (Curvas de Gauss) para entender o comportamento probabilístico de cada variável.

### 1. Distribuição de Idade (Filtrado)
* **Média ($\mu$):** 41.3 anos
* **Desvio Padrão ($\sigma$):** 11.5 anos
* **Perfil:** É a variável que melhor se ajustou à curva normal teórica, apresentando um comportamento simétrico ao redor dos 41 anos.

### 2. Distribuição de Renda (Filtrado: R$ 600 a R$ 2.000)
* **Média ($\mu$):** R$ 1.216,00
* **Desvio Padrão ($\sigma$):** R$ 410,20
* **Perfil:** Apresenta forte característica multimodal. Há picos muito claros em valores específicos, com destaque para a barra próxima a **R$ 800,00** (refletindo o salário mínimo vigente na época, que era de R$ 788,00), além de acúmulos em R$ 1.000,00, R$ 1.200,00, R$ 1.500,00 e R$ 2.000,00.

### 3. Distribuição de Anos de Estudo (Filtrado: 5 a 17 anos)
* **Média ($\mu$):** 10.2 anos
* **Desvio Padrão ($\sigma$):** 3.1 anos
* **Perfil:** Altamente concentrada em **12 anos de estudo** (pico isolado com frequência superior a 14.000 registros), o que representa a conclusão do Ensino Médio regular brasileiro.

---

## 📉 Relação de Regressão: Anos de Estudo vs. Renda

Ao analisar a correlação linear entre o tempo de escolaridade e o rendimento mensal no dataset completo (incluindo as rendas mais altas), nota-se:

* **Linha de Regressão:** Apresenta uma inclinação positiva consistente. À medida que os *Anos de Estudo* progridem de 1 para 16 anos, a expectativa de renda média representada pela linha vermelha cresce gradualmente.
* **Dispersão de Alta Renda:** Os maiores salários (acima de R$ 50.000, chegando ao teto de R$ 200.000) estão quase exclusivamente concentrados nas faixas de escolaridade mais altas (12, 15 e 16 anos de estudo), evidenciando o impacto da educação formal na renda extrema.

---

## 🛠️ Tecnologias Utilizadas

O projeto foi estruturado em Python e utiliza o seguinte ecossistema de bibliotecas:

* **Manipulação e Álgebra:** `pandas`, `numpy`
* **Visualização Avançada:** `matplotlib`, `seaborn`
* **Ajustes de Curvas e Modelos:** `scipy.stats` (para cálculo da PDF Gaussiana), `scikit-learn` / `statsmodels` (para linhas de tendência e regressão)

---

## 🚀 Como Executar o Projeto

1. Clone este repositório no seu ambiente local:
   ```bash
   git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)
