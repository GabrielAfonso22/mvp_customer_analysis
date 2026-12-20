# mvp_customer_analysis

MVP de análise exploratória de dados (EDA) e pré-processamento descritivo da base `marketing_campaign.csv`, com foco em qualidade dos dados, documentação de decisões e reprodutibilidade.

---

## Contexto e hipóteses

- **Unidade de análise:** cliente individual (`ID` tratado como identificador único).
- **Período de cadastro (`Dt_Customer`):** 30/07/2012 a 29/06/2014 (sem datas inválidas).
- **Perguntas investigadas:**
  - **H1:** clientes sem crianças nem adolescentes no domicílio (`Kidhome + Teenhome = 0`) gastam mais em vinhos (`MntWines`) e carnes (`MntMeatProducts`) do que clientes com dependentes, em faixas semelhantes de renda (`Income`)?
  - **H2:** clientes que aceitaram a última campanha (`Response = 1`) diferem dos que recusaram (`Response = 0`) quanto à recência da última compra (`Recency`) e ao gasto total acumulado (soma das colunas `Mnt*`)?

---

## Estrutura do repositório

Atualmente, o repositório contém:

```text
mvp_customer_analysis/
├── README.md                  # Documentação do projeto
└── marketing_campaign.csv     # Base original (separador de tabulação; 2.240 × 29)
```

> **Saída gerada pela execução do notebook:** `marketing_campaign_tratado.csv` (2.240 × 27), exportado sem sobrescrever o arquivo original. *(Adicione o arquivo `.ipynb` ou o link do Google Colab aqui ao finalizar o envio.)*

---

## Visões dos dados preservadas

| Visão | Dimensões | Finalidade |
| :--- | :---: | :--- |
| `df_raw` | 2.240 × 29 | Base original preservada intacta |
| `df_eda` | 2.240 × 34 | Cópia usada exclusivamente nas visualizações exploratórias (Seção 4.3) |
| `df_tratado` | 2.240 × 27 | Base final tratada e exportada em `marketing_campaign_tratado.csv` |

---

## Principais achados da análise exploratória

- **Ausências:** entre as medidas numéricas analisadas, apenas `Income` apresenta valores ausentes (24 registros; 1,07%).
- **Duplicidades:** 0 linhas totalmente duplicadas e 0 IDs repetidos.
- **Colunas constantes:** `Z_CostContact` e `Z_Revenue` possuem valor único em toda a base.
- **Valores extremos:**
  - `Year_Birth < 1910`: 3 registros (IDs `7829` — 1900; `11004` — 1893; `1150` — 1899), sugerindo possível erro cadastral.
  - `Income > 200.000`: 1 registro (ID `9432`, renda `666.666`, frente à mediana de `51.381,50`).
- **Perfil e distribuição:**
  - Gastos assimétricos à direita, liderados por `MntWines` (mediana `173,5`; média `303,94`) e `MntMeatProducts` (mediana `67,0`; média `166,95`).
  - `Recency` distribuída entre 0 e 99 dias, com média (`49,11`) e mediana (`49,0`) próximas.
  - `Education`: `Graduation` concentra `50,31%` da base; `Marital_Status`: `Married` e `Together` somam `64,46%`.
- **Visualizações produzidas:** distribuições gerais (boxplot/histograma), comparação de gastos por dependentes e faixa de renda (H1), densidades de recência e gasto total por `Response` (H2) e gráfico de dispersão entre `Income` e `Gasto_Total`.

---

## Decisões de pré-processamento

| Decisão | Tratamento adotado | Comparação / Efeito verificado |
| :--- | :--- | :--- |
| **D1 — Nulos em `Income`** | Imputação pela mediana (`51.381,50`) | Zerou os 24 nulos mantendo as 2.240 linhas. A mediana foi preservada em `51.381,50` (média `52.237,98`; DP `25.037,96`), enquanto imputar pela média (`52.247,25`) deslocaria a mediana para `51.741,50` (DP `25.037,80`). |
| **D2 — Extremos** | Manutenção sinalizada, sem exclusão nem corte | Preservou os 3 casos de `Year_Birth < 1910` e o ID `9432` (`Income = 666.666`). Sem esse registro, a média de `Income` cai de `52.237,98` para `51.963,55`, a mediana segue em `51.381,50` e o DP cai de `25.037,96` para `21.410,67` (-14,5%). |
| **D3 — Colunas constantes** | Remoção de `Z_CostContact` e `Z_Revenue` | `df_tratado` passou de 29 para 27 colunas, mantendo as 2.240 linhas e preservando `df_raw` intacto. |

**Verificação final de integridade (`df_tratado`):** 0 nulos, 0 linhas duplicadas, 0 IDs duplicados e 0 colunas constantes restantes.

**Prevenção de vazamento de dados:** como o escopo desta entrega é descritivo (sem treino nem avaliação de modelos), não há divisão treino/teste. Em eventual modelagem futura para prever `Response`, a divisão deverá ocorrer antes de recalcular imputação, codificação ou escalas.

---

## Limitações e próximos passos

- **Limitações:** a base não informa moeda, país, data exata de extração, custos das campanhas nem critérios de seleção dos clientes. Por se tratar de dados observacionais sem testes estatísticos formais, os resultados são descritivos e não implicam causalidade.
- **Próximos passos:**
  1. Auditar na origem os quatro registros extremos da D2 e buscar os metadados ausentes.
  2. Aplicar testes não paramétricos (ex.: Mann-Whitney) e intervalos de confiança para avaliar formalmente H1 e H2.
  3. Expandir a análise para canais de compra, campanhas anteriores (`AcceptedCmp1` a `AcceptedCmp5`) e variáveis demográficas.
  4. Caso avance para classificação binária de `Response`, realizar divisão estratificada treino
