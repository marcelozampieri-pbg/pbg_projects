
## Projeto 2 — Marketing Investment Intelligence

### Objetivo

Desenvolver um sistema analítico para avaliar a eficiência dos investimentos de Marketing nos canais Exportação, Revenda e Engenharia, relacionando os valores investidos e os tipos de ações realizadas aos resultados comerciais.

O projeto buscará identificar quais canais e ferramentas de Marketing apresentam maior retorno incremental, utilizando métodos estatísticos e de inferência causal para distinguir o impacto dos investimentos de fatores como sazonalidade e crescimento natural das vendas. Em uma etapa avançada, modelos preditivos e técnicas de otimização poderão auxiliar na distribuição do orçamento, priorizando a rentabilidade e o retorno de investimentos adicionais.

**Tecnologias:** Databricks SQL, Excel, Python, Tableau, estatística, Machine Learning e otimização matemática.

### Pipeline de desenvolvimento — MVP

| Etapa | Descrição | Esforço estimado |
|---|---|---:|
| 1. Definição do escopo | Estabelecer métricas financeiras, hipóteses e critérios de comparação. | 4–6 h |
| 2. Auditoria e padronização | Validar e consolidar os dados de investimentos dos três canais. | 22–34 h |
| 3. Integração dos dados | Reconstruir os relacionamentos entre investimentos, beneficiários e resultados comerciais. | 26–44 h |
| 4. Análise exploratória e BI | Desenvolver indicadores e visualizações de desempenho histórico. | 10–16 h |
| 5. Modelagem estatística | Avaliar a viabilidade da inferência causal e estimar efeitos incrementais quando os dados permitirem. | 18–30 h |
| 6. Validação e entrega | Avaliar a confiabilidade dos resultados, documentar limitações e apresentar conclusões. | 18–28 h |
| **Total do MVP** | | **98–158 h (5–8 semanas)** |

### Evolução — Modelagem preditiva e otimização

| Etapa | Descrição | Esforço estimado |
|---|---|---:|
| 1. Expansão da análise causal | Replicar a metodologia para outras ações e canais elegíveis. | 20–36 h |
| 2. Modelagem preditiva | Prever resultados e estimar curvas de retorno marginal. | 28–48 h |
| 3. Otimização orçamentária | Desenvolver um simulador de alocação de investimentos. | 12–20 h |
| 4. Validação e integração | Validar o sistema e preparar sua implantação. | 12–20 h |
| **Total adicional** | | **72–124 h (4–7 semanas)** |

**Resultado esperado:** maior compreensão da eficiência das ações de Marketing e suporte à alocação estratégica do orçamento, com recomendações fundamentadas em evidências e acompanhadas de suas limitações.

---

## Cronograma consolidado

| Projeto | MVP | Versão avançada (adicional) | Esforço total |
|---|---:|---:|---:|
| Smart Portfolio Intelligence | 3–5 semanas | 3–5 semanas | 110–176 h |
| Marketing Investment Intelligence | 5–8 semanas | 4–7 semanas | 170–282 h |
| **Total** | **8–13 semanas** | **7–12 semanas por soma das etapas** | **280–458 h** |

Estimativas considerando um analista e aproximadamente 20 horas semanais de dedicação. Os prazos são aproximados e não incluem períodos de aprovação, implantação pela TI ou acompanhamento de experimentos comerciais.

## Premissas de implementação

Os MVPs utilizarão consultas de leitura às bases existentes do Databricks (Gold e Silver autorizada), sem alterações estruturais. O processamento em Python e a publicação de resultados ocorrerão em ambientes corporativos autorizados. A participação da TI será necessária quando houver demanda por novos pipelines, permissões, automação ou implantação em produção. A viabilidade das recomendações avançadas dependerá da qualidade dos relacionamentos entre as fontes e da validação dos modelos.
