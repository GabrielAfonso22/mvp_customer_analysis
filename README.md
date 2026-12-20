# mvp_customer_analysis

Análise exploratória de dados (EDA) e pré-processamento descritivo da base marketing_campaign.csv, com foco em qualidade dos dados, documentação de decisões e reprodutibilidade.

O projeto tem escopo descritivo e não treina nem avalia modelos de machine learning.

---

## Contexto e hipóteses

| Aspecto | Descrição |
| :--- | :--- |
| Base original | marketing_campaign.csv (separador de tabulação, 2.240 linhas e 29 colunas) |
| Unidade de análise | Cliente individual (ID como identificador único) |
| Período de cadastro | 30/07/2012 a 29/06/2014 (Dt_Customer, sem datas inválidas) |
| Variável de referência | Response (aceitação da última campanha, analisada de forma descritiva) |

**Perguntas investigadas:**

- **H1:** Clientes sem crianças nem adolescentes no domicílio (Kidhome + Teenhome = 0) gastam mais em vinhos (MntWines) e carnes (MntMeatProducts) do que clientes com dependentes, em faixas semelhantes de renda (Income)?
- **H2:** Clientes que aceitaram a última campanha (Response = 1) diferem dos que recusaram (Response = 0) quanto à recência da última compra (Recency) e ao gasto total acumulado (soma das colunas Mnt*)?

---

## Visões dos dados

| Visão | Dimensões | Finalidade |
| :--- | :---: | :--- |
| df_raw | 2.240 × 29 | Base original preservada intacta |
| df_eda | 2.240 × 34 | Cópia usada apenas nos gráficos da Seção 4.3 |
| df_tratado | 2.240 × 27 | Base final tratada e exportada em marketing_campaign_tratado.csv |

---

## Principais achados da análise exploratória

**Qualidade dos dados**

- **Valores ausentes:** apenas Income apresenta nulos (24 registros, 1,07%).
- **Duplicidades:** 0 linhas totalmente duplicadas e 0 IDs repetidos.
- **Colunas constantes:** Z_CostContact e Z_Revenue têm valor único em toda a base.
- **Extremos em Year_Birth:** 3 registros abaixo de 1910 — ID 7829 (1900), ID 11004 (1893) e ID 1150 (1899).
- **Extremos em Income:** 1 registro acima de 200.000 — ID 9432 (nascimento em 1977; renda de 666.666).

**Distribuições e perfil**

- **Gastos assimétricos:** em todas as categorias Mnt*, a média supera bastante a mediana — destaque para MntWines (mediana 173,5; média 303,94) e MntMeatProducts (mediana 67,0; média 166,95).
- **Recência equilibrada:** Recency varia de 0 a 99 dias, com média (49,11) e mediana (49,0) próximas.
- **Perfil demográfico:** Graduation concentra 50,31% de Education; Married e Together somam 64,46% de Marital_Status; Kidhome e Teenhome têm mínimo e mediana 0.
- **Visualizações produzidas:** distribuições gerais (boxplot e histograma), comparação por dependentes e faixa de renda (H1), densidades por Response (H2) e dispersão entre Income e Gasto_Total.

---

## Decisões de pré-processamento

| Decisão | Tratamento adotado | Resultado principal |
| :--- | :--- | :--- |
| D1 — Nulos em Income | Imputação pela mediana (51.381,50) | Nulos passaram de 24 para 0, preservando a mediana |
| D2 — Extremos | Manutenção sinalizada, sem exclusão nem corte | Todas as 2.240 linhas preservadas com impacto medido |
| D3 — Colunas constantes | Remoção de Z_CostContact e Z_Revenue | Total de colunas passou de 29 para 27 |

### D1 — Comparação entre imputação pela mediana e pela média (Income)

| Métrica | Original (2.216) | Mediana — escolhida (2.240) | Média (2.240) |
| :--- | :---: | :---: | :---: |
| Média | 52.247,25 | 52.237,98 | 52.247,25 |
| Mediana | 51.381,50 | 51.381,50 | 51.741,50 |
| Desvio-padrão | 25.173,08 | 25.037,96 | 25.037,80 |

### D2 — Impacto do extremo de renda (ID 9432 = 666.666)

| Métrica | Com extremo — mantido (2.240) | Sem extremo (2.239) | Variação |
| :--- | :---: | :---: | :---: |
| Média | 52.237,98 | 51.963,55 | -274,43 |
| Mediana | 51.381,50 | 51.381,50 | 0,00 |
| Desvio-padrão | 25.037,96 | 21.410,67 | -14,5% |

**Integridade final (df_tratado):** 0 nulos, 0 linhas duplicadas, 0 IDs duplicados e 0 colunas constantes restantes. A base df_raw segue intacta (2.240 × 29, com os 24 nulos originais).

**Prevenção de vazamento:** como o escopo é descritivo (sem treino nem avaliação de modelos), não há divisão entre treino e teste. Em eventual modelagem futura para Response, a divisão deve ocorrer antes do cálculo de imputações, codificações e escalas.

---

## Arquivos do repositório

- **README.md** — Documentação do projeto.
- **marketing_campaign.csv** — Base original (separador de tabulação; 2.240 × 29).
- **Saída gerada pela execução:** marketing_campaign_tratado.csv (2.240 × 27), exportado sem sobrescrever o arquivo original.
- **Notebook:** MVP_Gabriel_Afonso_Customer_Personality_Analysis_(40530010055_20260_02).ipynb / https://github.com/GabrielAfonso22/mvp_customer_analysis/blob/main/MVP_Gabriel_Afonso_Customer_Personality_Analysis_(40530010055_20260_02).ipynb

---

## Como reproduzir

1. Baixe ou clone este repositório.
2. Abra o notebook no Google Colab ou em ambiente Python local com pandas, matplotlib e seaborn.
3. Deixe o arquivo marketing_campaign.csv na mesma pasta de execução (leitura com separador de tabulação).
4. Execute todas as células em ordem para gerar as análises, gráficos e o arquivo marketing_campaign_tratado.csv.

---

## Limitações e próximos passos

**Limitações:** a base não informa moeda, país, data exata de extração, critérios de seleção dos clientes nem custos das campanhas. Por serem dados observacionais sem testes estatísticos formais, os resultados são apenas descritivos e não indicam causalidade.

**Próximos passos:**

1. Auditar na origem os quatro extremos da D2 (IDs 7829, 11004, 1150 e 9432) e buscar metadados ausentes.
2. Aplicar testes não paramétricos (por exemplo, Mann-Whitney) e intervalos de confiança para avaliar formalmente H1 e H2.
3. Expandir a análise para canais de compra, campanhas anteriores (AcceptedCmp1 a AcceptedCmp5) e variáveis demográficas.
4. Caso avance para modelagem preditiva de Response, dividir treino e teste antes de ajustar transformações.

---

Autor: GabrielAfonso22
