## Projeto 1 — Smart Portfolio Intelligence

### Objetivo

Desenvolver um dashboard no Tableau para identificar o perfil de consumo de cada ponto de venda (PDV), relacionando o histórico de Sell Out com as faixas de preço, características dos produtos, disponibilidade de estoque e potencial de consumo regional.

A ferramenta deverá auxiliar na definição do mix de produtos de cada loja, indicando oportunidades de expansão do portfólio, introdução de produtos premium e lançamentos, além de identificar segmentos com menor aderência ao perfil comercial do PDV. Futuramente, modelos de Machine Learning poderão complementar a análise com previsões de demanda e recomendações de produtos.

**Tecnologias:** Databricks SQL, Tableau e, na versão avançada, Python e Machine Learning.

### Pipeline de desenvolvimento — MVP

| Etapa | Descrição | Esforço estimado |
|---|---|---:|
| 1. Definição do escopo | Estabelecer regras de negócio e indicadores. | 3–5 h |
| 2. Validação dos dados | Avaliar Sell Out, preços, produtos, PDVs e disponibilidade de estoque. | 20–30 h |
| 3. Integração e indicadores | Consolidar as informações via SQL, classificar faixas de preço e definir critérios de recomendação. | 16–23 h |
| 4. Desenvolvimento do BI | Construir o dashboard interativo no Tableau. | 12–18 h |
| 5. Validação e entrega | Validar resultados com a área comercial, ajustar e documentar a solução. | 9–16 h |
| **Total do MVP** | | **60–92 h (3–5 semanas)** |

### Evolução — Machine Learning (opcional)

| Etapa | Descrição | Esforço estimado |
|---|---|---:|
| 1. Preparação e segmentação | Preparar dados para treinamento e identificar perfis de lojas. | 16–26 h |
| 2. Modelagem e avaliação | Desenvolver e avaliar modelos de previsão de demanda ou recomendação. | 24–40 h |
| 3. Integração e piloto | Incorporar recomendações ao BI e preparar testes comerciais. | 10–18 h |
| **Total adicional** | | **50–84 h (3–5 semanas)** |

**Resultado esperado:** decisões de portfólio mais fundamentadas, identificação de oportunidades comerciais e melhor adequação dos produtos ao perfil de cada loja.

---
