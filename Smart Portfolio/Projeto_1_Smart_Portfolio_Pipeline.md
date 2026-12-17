# Projeto 1 — Smart Portfolio Intelligence

**Pipeline de desenvolvimento | Marketing Portobello**  
**Versão:** 1.0 — 17/12/2026  
**Responsável pela execução:** Analista de Dados de Marketing  
**Stack:** Databricks SQL (leitura), Tableau; Python opcional em ambiente autorizado.

## 1. Objetivo e escopo

Identificar o perfil de consumo de cada ponto de venda (PDV) por faixa de preço e categoria de produto, reconhecer oportunidades de expansão do mix e subsidiar a decisão de quais produtos oferecer, expor ou testar em cada loja.

**Pergunta de negócio:** quais produtos, formatos e faixas de preço são mais adequados a cada PDV, levando em conta vendas observadas, disponibilidade, exposição, características da região e desempenho de lojas comparáveis?

O MVP será um BI descritivo e diagnóstico, não um modelo de previsão de demanda. Não confundir ausência de venda com ausência de interesse: o produto pode não ter sido ofertado ou estar indisponível. A recomendação de novos produtos será inicialmente uma hipótese comercial verificável.

### Entregas

- MVP: dashboard Tableau com perfil do PDV, mix por faixa de preço, comparação com pares, cobertura de dados e oportunidades justificadas.
- Versão 2: recomendações de produtos individuais e eventual modelo de demanda, condicionado à existência de dados de oferta/exposição e validação comercial.
- Documentação: SQL versionado, dicionário de dados, regras de cálculo, relatório de qualidade, manual e protocolo de atualização.

## 2. Restrições e arquitetura

O analista tem acesso à Gold e leitura da Silver. Bronze, novos pipelines, alterações estruturais, criação de tabelas complexas e implantação de jobs exigem TI. Não assumir permissão de escrita nem modificar objetos existentes.

```mermaid
flowchart TD
 A[Gold Marketing: Sell Out e produtos] --> E[SQL somente leitura: CTEs e agregações]
 B[Gold Pricing: preços] --> E
 C[Exposição, estoque e contexto regional] --> E
 D[Cadastros autorizados na Silver, se necessários] --> E
 E --> F[Validação de qualidade e cobertura]
 F --> G[Tableau: fonte publicada ou extração autorizada]
 G --> H[Perfil e oportunidades por PDV]
 H --> I[Validação comercial e piloto]
 I --> J[Versão 2: Python e recomendações]
 J --> K[TI: automação e produção, se necessárias]
```

Preferir SQL Custom Query/consulta salva com CTEs, sem CREATE, INSERT, UPDATE, DELETE ou MERGE. Caso a consulta fique pesada ou o conector não aceite a sintaxe, usar extrações agregadas autorizadas, ou solicitar à TI uma view governada. Não exportar dados brutos para dispositivos, nuvens ou aplicações não aprovados. Usar credenciais corporativas; não embutir tokens em scripts.

## 3. Inventário e evidências disponíveis

Prefixo das tabelas de Marketing: `gold.pb_marketing`. Pricing: `gold.pb_pricing`.

| Fonte | Campos de interesse confirmados no catálogo | Uso / ressalva |
|---|---|---|
| `rel_sellout` | `data_giro`, `cod_pdv`, `cod_cliente`, `cod_portobello`, `venda`, `venda_m2`, `estoque_volume`, `bandeira`, `uf`, `cidade`, `formato_nominal`, `material`, `categoria_1`, `unidade_medida`, `fase_vida`, `mix` | Base central; identificar período, devoluções, unidade, duplicidades e cobertura. |
| `fato_mercado_pricing` | `dat_referencia`, `des_site`, `des_bandeira`, `des_marca`, `cod_produto`, `cod_uf`, `val_preco`, `des_tipo_preco`, `des_formato`, `ide_referencia` | Preço de referência; confirmar unidade, natureza, vigência e granularidade; preço anunciado não equivale a preço transacionado. |
| `produtos_geral` | `cod_produto`, `org`, `unidade`, `formato_nom`, `class_port_1` a `class_port_4`, `fase_vida`, `marca`, `revenda` | Dimensão produto; verificar múltiplas organizações por código. |
| `vw_portfolio_ciclos` | `cod`, `cod_sufixo`, `ciclo`, `lcto`, `fv`, `categoria_1` a `categoria_4`, `acab_superficie` | Lançamentos e atributos; validar correspondência de códigos. |
| `carteira_faturado_v` | `dt_faturamento`, `cod_cliente`, `cod_produto`, `unid_medida`, `qtd_faturada`, `preco_medio`, `val_receita_prat_faturada`, `lucro_bruto` | Sell In e preço da indústria; nunca tratar como preço final ou margem da loja. |
| `vw_atualizacao_estoque` | `bandeira`, `cod_portobello`, `estoque_volume`, `Ultima_data_giro` | Estoque por bandeira/produto; não é estoque individual de PDV. |
| `vw_fato_estoques` | `cd_produto`, `qtd_disponivel`, `uom`, `org_deposito`, `data_atualizacao` | Disponibilidade em depósitos da indústria; não comprova oferta na loja. |
| `vw_inventarios_exposicao_produto_ora` | `cod_pdv`, `codigo_produto`, `data_inventario`, `quant`, `unidade` | Evidência de exposição quando houver inventário válido. |
| `vw_esqueleto_cluster` | `id`, `cluster`, `perfil_do_pdv`, `metragem_do_showroom_portobello`, `ativo`, `insertion_at` | Pares comparáveis; validar chave e vigência. |
| `vw_ipc_maps`, `vw_involves_giro_diario`, `rel_loja_amostras` | Metadados disponíveis no inventário anterior | Contexto regional, motivos de perda e amostras; complementos após validação. |

### Diagnóstico quantitativo (consultas de 17/12/2026)

| Indicador | Evidência |
|---|---:|
| Sell Out total | 1.298.491 registros |
| Sell Out de 2022 a nov/2026 | 994.647 registros |
| Sell Out de 2024 a nov/2026 | 742.152 registros |
| PDVs distintos por código em 2026 | 328 |
| Produtos distintos em 2026 | 1.445 |
| Venda em m² não nula, 2022–2026 | 962.216 (96,74%) |
| Estoque não nulo, 2022–2026 | 99.306 (9,98%) |
| Estoque não nulo em 2026 | 0 |
| Vendas negativas, 2022–2026 | 53.316 registros |
| Registros com data 1970 | 371 |
| Preços Portobello AGILE / LETT | 1.324.777 / 415.200 registros; 580 / 308 códigos distintos por fonte |
| Política Revenda | 3.195.745 registros; 1.106 códigos distintos |

A amostra de 100 preços AGILE é toda de 01/08/2021, com 50 repetições excedentes nas colunas selecionadas. Não representa a cobertura recente; não prova duplicação na chave completa. O volume de preços não garante correspondência com os produtos vendidos. Essas verificações são gates do projeto.

## 4. Cronograma detalhado do MVP

Estimativa para uma pessoa, com 20 h/semana dedicadas. Dificuldade: 1 = simples, 2 = básica, 3 = intermediária, 4 = avançada, 5 = alta complexidade/incerteza. Os intervalos são esforço de trabalho, não prazo garantido.

| ID | Etapa | Dependência | Esforço | Dificuldade | Entregável | Semana |
|---|---|---|---:|:---:|---|---|
| P1.01 | Definir escopo e regras comerciais | — | 3–5 h | 2/5 | Termo de escopo e KPIs | 1 |
| P1.02 | Auditar Sell Out e periodicidade | 01 | 6–9 h | 3/5 | Relatório de qualidade e chave candidata | 1 |
| P1.03 | Auditar Pricing e cobertura de JOIN | 01, 02 | 8–12 h | 4/5 | Matriz de cobertura e regra de preço | 1–2 |
| P1.04 | Construir dimensões e contexto | 02 | 6–9 h | 3/5 | Produto, PDV e pares validados | 2 |
| P1.05 | Construir dataset SQL e testar totais | 03, 04 | 10–14 h | 4/5 | Consulta analítica reproduzível | 2–3 |
| P1.06 | Definir KPIs e score explicável | 05 | 6–9 h | 3/5 | Dicionário e critérios comerciais | 3 |
| P1.07 | Desenvolver dashboard Tableau | 05, 06 | 12–18 h | 3/5 | Workbook e fonte de dados | 3–4 |
| P1.08 | Validar, publicar e documentar | 07 | 9–16 h | 3/5 | MVP homologado e plano de atualização | 4–5 |
| | **Total MVP** | | **60–92 h** | | | **3–5 semanas** |

Reservar folga adicional para aprovações, disponibilidade dos responsáveis e retrabalho de chaves. A TI não é pré-requisito para consultas permitidas e prototipagem, mas pode ser necessária para publicação, acesso ou desempenho.

## 5. Pipeline executável — passo a passo

### P1.01 — Escopo e regras de negócio (3–5 h; 2/5)

- [ ] Alinhar com Marketing/Comercial: decisão desejada (mix, exposição, lançamento ou estoque), público do BI e forma de uso.
- [ ] Selecionar inicialmente Revenda, PDVs com coleta confiável, janela de 2024 a nov/2026; painel padrão dos últimos 12 meses fechados disponíveis.
- [ ] Definir categorias comparáveis (material, formato e tipologia), moeda BRL e unidade m².
- [ ] Definir com Pricing se faixas Econômico/Intermediário/Premium/Luxo terão limites comerciais ou quartis por categoria. Não chamar o quartil superior de luxo sem validação de posicionamento.
- [ ] Registrar indicadores de vendas brutas, devoluções e vendas líquidas separadamente; preservar negativos na base.

**Aceite:** escopo e regras aprovados pelo responsável de negócio; faixas de preço possuem significado comercial.

### P1.02 — Auditoria de Sell Out (6–9 h; 3/5)

- [ ] Isolar registros de 1970 e investigar sua origem; não utilizá-los no MVP.
- [ ] Verificar se `data_giro` é evento, competência mensal, fotografia acumulada ou correção. Comparar a frequência por bandeira; não somar fotografias acumuladas.
- [ ] Auditar `cod_pdv`, `cod_portobello`, `cod_cliente`, `unidade_medida`, `venda_m2` e `status`; validar zeros, nulos, strings vazias e códigos inválidos.
- [ ] Verificar a granularidade real (PDV × SKU × data é apenas uma candidata). Investigar multiplicidade antes de deduplicar.
- [ ] Criar calendário de cobertura: PDV × mês recebido/completo. Ausência de coleta não é venda zero.
- [ ] Separar unidades e devoluções; conferir amostras por bandeira com os relatórios oficiais.

SQL diagnóstico inicial (somente leitura):

```sql
SELECT bandeira, CAST(date_trunc('MONTH', data_giro) AS DATE) AS mes,
       COUNT(*) AS linhas, COUNT(DISTINCT cod_pdv) AS pdvs,
       COUNT_IF(venda_m2 IS NULL) AS sem_venda_m2,
       COUNT_IF(venda_m2 < 0) AS negativas,
       COUNT_IF(estoque_volume IS NOT NULL) AS com_estoque
FROM gold.pb_marketing.rel_sellout
WHERE data_giro >= DATE '2024-01-01'
GROUP BY 1, 2 ORDER BY 2, 1;
```

**Aceite:** regra temporal documentada, cobertura mensal visível, reconciliação dos totais de amostras, chave ou regra de agregação definida.

### P1.03 — Preços e cobertura de relacionamento (8–12 h; 4/5)

- [ ] Confirmar com Pricing o significado de AGILE, LETT, REVENDA e SHOP, frequência, preços promocionais, unidade e forma de cálculo.
- [ ] Comparar cobertura recente por produto, bandeira, UF e mês. Não unir fontes de natureza diferente como se fossem iguais.
- [ ] Normalizar códigos como texto, preservando zeros e sufixos. Criar mapa de bandeiras/nomes com validação humana; não usar fuzzy matching automaticamente.
- [ ] Investigar `ide_referencia`, `des_site`, `dat_aberta`, `ide_semana_fechamento` e demais campos para definir chave de observação de preço.
- [ ] Consolidar preços comparáveis por produto × bandeira × UF × mês, com mediana ou outra regra aprovada, contagem de observações e indicador da fonte. Excluir preço <= 0 apenas da métrica de preço, registrando rejeições.
- [ ] Definir política de fallback: mesma bandeira/UF → referência regional → referência nacional → sem preço. Nunca tratar fallback como preço observado daquela loja.
- [ ] Em análises históricas, não usar preços futuros para classificar vendas passadas; limitar defasagem (proposta: 90 dias, ajustar com Pricing).
- [ ] Medir cobertura por quantidade de SKUs e por volume de Sell Out; comparar preços com amostra comercial. Se unidades não forem comparáveis, usar posicionamento oficial de produto ou preço de Sell In como proxy separado.

**Gate G1:** referência de preço válida, com unidade conhecida e cobertura aceitável. Proposta inicial: >=80% do volume elegível em um piloto, negociável antes do desenvolvimento. Se falhar, publicar apenas o recorte coberto e a limitação, ou utilizar proxy claramente identificado. Não inventar preços para preencher lacunas.

### P1.04 — Dimensões, disponibilidade e pares (6–9 h; 3/5)

- [ ] Validar relacionamento `rel_sellout.cod_portobello` → `produtos_geral.cod_produto` / `vw_portfolio_ciclos.cod` e resolver organizações, sufixos e vigências.
- [ ] Definir identificador estável de PDV; validar relações PDV ↔ cliente ↔ bandeira, inclusive clientes que centralizam várias lojas.
- [ ] Utilizar `vw_inventarios_exposicao_produto_ora` para evidência de oferta/exposição, sem inferir disponibilidade diária de um único inventário.
- [ ] Avaliar `vw_atualizacao_estoque` como contexto por bandeira; estoque de fábrica como contexto separado. Nulo não vira zero.
- [ ] Formar pares usando cluster existente ou regras de bandeira/região/perfil/porte. Utilizar IPC municipal como contexto, não como renda individual dos clientes.
- [ ] Registrar quantidade de lojas comparáveis e suprimir benchmark de grupos pequenos (proposta: mínimo 5 outras lojas; validar).

**Aceite:** uma linha por chave da dimensão ou regra temporal explícita; relação de oferta marcada como confirmada, desconhecida ou não ofertada quando houver evidência.

### P1.05 — Dataset analítico e qualidade (10–14 h; 4/5)

- [ ] Construir CTEs independentes para vendas, produto, preço e PDV; agregar cada fato antes do JOIN.
- [ ] Definir a granularidade final do MVP: `mes × cod_pdv × cod_produto` (após confirmar regra temporal).
- [ ] Utilizar LEFT JOIN de vendas para preço e dimensões; não perder vendas não correspondidas.
- [ ] Conservar flags de origem, qualidade, unidade, correspondência e exposição.
- [ ] Testar cardinalidade: contagem de linhas e soma de volume antes/depois de cada JOIN. Diferença não explicada bloqueia publicação.
- [ ] Testar chaves únicas, dados faltantes, duplicidades, preço válido e consistência de totais por mês e bandeira.
- [ ] Usar EXPLAIN e limitar campos/período. Se necessário, criar extrato aprovado em Tableau em vez de recomputar consultas em cada filtro.

Esqueleto inicial, **executar apenas depois de confirmar que `venda_m2` é aditiva no mês**:

```sql
WITH vendas AS (
  SELECT CAST(date_trunc('MONTH', data_giro) AS DATE) AS mes,
         cod_pdv, cod_portobello,
         SUM(venda_m2) AS volume_liquido_m2,
         SUM(CASE WHEN venda_m2 > 0 THEN venda_m2 ELSE 0 END) AS volume_bruto_m2,
         SUM(CASE WHEN venda_m2 < 0 THEN -venda_m2 ELSE 0 END) AS devolucoes_m2,
         COUNT(venda_m2) AS observacoes_validas
  FROM gold.pb_marketing.rel_sellout
  WHERE data_giro >= DATE '2024-01-01'
    AND data_giro < DATE '2026-12-01'
  GROUP BY 1, 2, 3
)
SELECT * FROM vendas;
-- Acrescentar dimensões e preço somente após validar unicidade das chaves.
```

**Gate G2:** totais reconciliados, sem multiplicação indevida, amostra manual por PDV/SKU confirmada e atualização reproduzível.

### P1.06 — Indicadores e recomendação inicial (6–9 h; 3/5)

| Indicador | Definição operacional |
|---|---|
| Sell Out líquido | Soma do volume líquido válido em m² na janela |
| Sell Out bruto | Soma dos volumes positivos, com devoluções exibidas separadamente |
| Participação por faixa | Volume bruto classificado na faixa / volume bruto com preço válido; mostrar cobertura sobre o total |
| Preço de referência ponderado | Σ(preço de referência × volume bruto válido) / Σ(volume bruto válido) |
| Cobertura de preço | Volume bruto com preço válido / volume bruto total elegível |
| Gap premium | Participação premium dos pares − participação premium do PDV; em pontos percentuais |
| Exposição | Número de SKUs com exposição confirmada em inventário válido |
| Sell-through | Somente com estoque inicial e entradas confiáveis: unidades vendidas / unidades disponíveis, mesma unidade e janela |
| Oportunidade | Hipótese baseada em gap, volume, evidência de oferta, contexto e confiança; não previsão causal |

- [ ] Definir regras iniciais: expandir (bom desempenho e disponibilidade), testar (gap positivo e evidência de potencial), manter ou investigar (baixa cobertura ou dados insuficientes).
- [ ] Mostrar ausência de evidência como "dados insuficientes", não "baixa demanda".
- [ ] Não apresentar um score 0–100 com pesos arbitrários como probabilidade. Caso utilizado, documentar pesos, testar sensibilidade e obter aprovação comercial.

**Aceite:** fórmulas aprovadas, denominadores claros e exemplos manuais conferidos.

### P1.07 — Tableau (12–18 h; 3/5)

- [ ] Página 1: visão geral — filtros de período, bandeira, regional, categoria e faixa; volume, cobertura, participação e ranking.
- [ ] Página 2: perfil do PDV — evolução mensal, mix por preço, formato, material, produtos e comparação com pares.
- [ ] Página 3: oportunidade — matriz desempenho × potencial, lista de SKUs/categorias candidatos, justificativa e confiança dos dados.
- [ ] Página 4: qualidade — última atualização, meses ausentes, preço observado/proxy, estoque desconhecido e número de pares.
- [ ] Validar interações, escopo dos filtros, denominadores e desempenho. Testar em Tableau Server/Cloud com permissões existentes, se autorizado.

**Aceite:** usuários conseguem localizar uma loja, interpretar o perfil, entender a recomendação e reconhecer limitações sem explicação adicional do analista.

### P1.08 — Homologação, publicação e atualização (9–16 h; 3/5)

- [ ] Selecionar 5–10 PDVs variados com Comercial (quantidade proposta, não amostra estatística).
- [ ] Comparar o painel com conhecimento de loja, registros de vendas e portfólio efetivamente ofertado.
- [ ] Registrar falsos positivos, cobertura insuficiente e mudanças de regras.
- [ ] Testar reconciliação após nova carga mensal e documentar procedimento de atualização manual.
- [ ] Publicar em pasta autorizada, com permissões e proprietário definidos; manter histórico de versões.
- [ ] Aprovar MVP e definir piloto de oferta de produtos em lojas candidatas.

**Gate G3:** aceite comercial e técnico; sem números inconsistentes; atualização reproduzível e limitações explícitas.

## 6. Versão avançada — ML opcional após MVP

| Etapa | Esforço | Dificuldade | Entrega |
|---|---:|:---:|---|
| P1.09 Definir exposição/assortment e dataset temporal de treinamento | 10–16 h | 4/5 | Painel PDV-SKU-mês com rótulos válidos |
| P1.10 Baselines e segmentação de lojas | 6–10 h | 3/5 | Média histórica, pares, clustering se agregar valor |
| P1.11 Modelo supervisionado de demanda ou ranking | 14–24 h | 4/5 | Modelo interpretável, por exemplo gradient boosting |
| P1.12 Backtest temporal, análise por segmento e explicação | 10–16 h | 4/5 | Relatório de WAPE/MAE, viés e cobertura; precisão@K se houver rótulos de ranking |
| P1.13 Piloto de recomendações e integração ao BI | 10–18 h | 4/5 | Ranking e plano de teste comercial |
| **Total adicional** | **50–84 h** | | **3–5 semanas dedicadas, mais piloto de campo** |

Separar treino/validação/teste cronologicamente. Ajustar pré-processamento apenas no treino. Não classificar SKU nunca ofertado como venda zero. Para novos SKUs, usar atributos disponíveis no lançamento e testar retenção de coleções/produtos inéditos. Comparar com baseline simples; ML somente avança se trouxer melhoria consistente e utilidade comercial. Avaliar canibalização, disponibilidade e rentabilidade em piloto; previsão não comprova que ofertar um SKU causará vendas adicionais.

## 7. Riscos, responsabilidades e manutenção

| Risco | Mitigação | Responsável |
|---|---|---|
| Preço de mercado sem unidade ou correspondência | Validar Pricing; limitar recorte ou usar proxy rotulado | Analista + Pricing |
| Estoque PDV ausente | Usar exposição e cobertura; nunca presumir estoque zero | Analista + Comercial |
| Dados cumulativos ou JOIN multiplicador | Auditoria da granularidade e reconciliação | Analista |
| Mudança de sortimento/cliente ao longo do tempo | Vigência temporal e flags de cobertura | Analista + Comercial |
| Consulta pesada/publicação sem permissão | Extrato autorizado ou solicitação pontual à TI | Analista + TI |
| Recomendação reforça mix existente | Piloto de produtos não ofertados e comparação de lojas | Comercial |

### Estrutura de arquivos sugerida (repositório corporativo)

```text
smart_portfolio/
  README.md
  sql/01_auditoria.sql
  sql/02_precos.sql
  sql/03_dimensoes.sql
  sql/04_dataset.sql
  docs/dicionario.md
  docs/qualidade.md
  docs/regras_kpi.md
  docs/homologacao.md
  tableau/smart_portfolio.twb
  ml/                       # versão 2, opcional
  tests/                    # consultas de reconciliação
```

Não versionar dados sensíveis, credenciais ou extratos em repositório de código. Registrar versão, data de corte, origem e parâmetros de cada atualização. Acompanhar mensalmente cobertura de preços, PDVs com coleta, divergências e feedback comercial.

## 8. Primeiro dia de execução

1. Criar estrutura do projeto e alinhar unidade/faixa de preço com Pricing.
2. Rodar auditoria de Sell Out por mês e bandeira.
3. Medir correspondência dos SKUs de Sell Out com preços contemporâneos e comparáveis.
4. Somente após G1, construir SQL consolidado e esboço de dashboard.

## 9. Fontes e limitações do planejamento

Baseado nos CSVs fornecidos em 17/12/2026: inventário `New_Query_2026_12_17_13_22_36 (1).csv`; histórico `New_Query_2026_12_17_13_53_56.csv`; Pricing `New_Query_2026_12_17_14_13_43.csv`, `Info (1).csv` e `Info (2).csv`; estoque/canais `Info (3).csv`; qualidade Sell Out `New_Query_2026_12_17_14_13_55.csv`; amostra de faturamento `New_Query_2026_12_17_14_13_28.csv`. Não houve conexão direta com o Databricks nem validação de todas as chaves e políticas de acesso. Prazos, recortes, limiares e tamanho do piloto são propostas, não acordos da empresa.
