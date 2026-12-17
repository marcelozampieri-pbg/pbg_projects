# Projeto 2 — Marketing Investment Intelligence

**Pipeline de desenvolvimento | Marketing Portobello**  
**Versão:** 1.0 — 17/12/2026  
**Responsável pela execução:** Analista de Dados de Marketing  
**Stack:** Databricks SQL (leitura), Python em ambiente corporativo aprovado e Tableau.

## 1. Objetivo, perguntas e entregas

Medir a eficiência das ações de Marketing de Revenda, Engenharia e Exportação; identificar quais ferramentas geram melhores resultados; estimar, quando identificável, o retorno incremental de cada investimento; e propor uma distribuição de orçamento fundamentada em evidências e restrições comerciais.

O projeto deve distinguir quatro níveis de maturidade:

| Nível | Pergunta | Entregável |
|---|---|---|
| Descritivo | Quanto investimos, onde, como e com quais resultados observados? | BI auditável dos três canais |
| Analítico/causal | Quanto do resultado adicional pode ser atribuído à ação? | Estimativas com premissas e intervalos de incerteza |
| Preditivo | Quais resultados comerciais são esperados em cenários futuros? | Modelo validado contra baselines |
| Prescritivo | Onde alocar o próximo real para melhorar o resultado? | Simulador com curvas de resposta e restrições |

**Não confundir receita total dividida pelo investimento com retorno causal.** Um canal de elevada receita natural pode apresentar uma razão elevada mesmo que a campanha não tenha gerado vendas adicionais. A alocação adicional deve considerar retorno marginal, margem, prazos, saturação e incerteza.

Estratégia: construir BI descritivo para os três canais; iniciar a inferência causal por Revenda, onde a base consolidada tem melhor identificação de PDV; expandir para Engenharia e Exportação após validar suas chaves e métricas. Não prometer recomendação causal para todos os canais se os dados não permitirem.

## 2. Restrições e arquitetura

O analista tem acesso à Gold e leitura da Silver. Bronze, novos pipelines, alterações complexas e jobs precisam passar pela TI. O MVP não cria nem altera objetos persistentes no Databricks. O acesso a Python, extração, publicação e armazenamento deve estar aprovado pela empresa. Se não existir ambiente aprovado, priorizar BI SQL/Tableau e solicitar à TI solução de processamento governada.

```mermaid
flowchart TD
 A[Gold: operações dos três canais] --> D[SQL somente leitura]
 B[Gold: faturamento e Sell Out] --> D
 C[Planilhas de controle, se necessárias e autorizadas] --> E[Python corporativo]
 D --> E
 E --> F[Normalização e conciliação financeira]
 F --> G[Mapa de beneficiários e painel temporal]
 G --> H[BI descritivo Tableau]
 G --> I[Inferência causal: piloto Revenda]
 I --> J[Validação e intervalos]
 J --> K[Previsão e curvas de resposta]
 K --> L[Otimização e simulador]
 L --> M[Validação em campo e implantação com TI]
```

Não utilizar arquivos duplicados como fontes adicionais. Não enviar planilhas comerciais, identificadores, tokens ou dados brutos para serviços não autorizados. Consultar e agregar no Databricks antes da extração; utilizar Parquet/Hyper/CSV somente em armazenamento aprovado. Preferir scripts versionados a etapas manuais ocultas. Não usar IA generativa ou redes neurais como núcleo do estudo: estatística, econometria e otimização interpretáveis são prioritárias.

## 3. Dados e diagnóstico atual

Todas as tabelas abaixo pertencem ao schema `gold.pb_marketing`.

| Fonte | Campos confirmados / função | Limitação |
|---|---|---|
| `vw_orcamento_mkt_revenda_operacoes` | `cod_cliente`, `id_pdv`, `nome_pdv`, `ferramenta`, `projeto`, `valor_nf`, `data`, `num_nf`, `num_ov`, `forma_pagamento`, `status_nota`, `classificacao_valor` | Fonte primária candidata de ações detalhadas; validar cobertura histórica, natureza e conciliação. |
| `vw_orcamento_mkt_engenharia_operacoes` | `cod_cliente`, `cliente`, `cod_vendedor`, `filial`, `obra_se_houver`, `ferramenta`, `valor_nf`, `data`, `num_nf`, `oc_ov`, `classif_valor` | Ações podem beneficiar vendedor, obra ou filial em vez de cliente individual. |
| `vw_orcamento_mkt_exportacao_operacoes` | `cod_cliente`, `cliente`, `id_pdv`, `filial`, `macro_regional`, `ferramenta`, `valor_nf`, `data_nf_expo`, `num_nf`, `num_ov_oc`, `classificacao_valor` | Validar moedas, mercados e ciclos comerciais. |
| `vw_base_grafico_orcamento_giro` | `canal`, `filial`, `data`, `classificacao`, `cliente_oracle`, `id_pdv`, `ferramenta`, `despesa_mkt`, `rol`, `ano`, `data_giro`, `giro` | Registros empilhados de orçamento, realizado, ROL e giro; não somar sem separar tipos. |
| `orcamento_mkt_revenda_performance` | `cod_cliente`, `id_pdv`, `cod_cliente_erp`, `custo_realizado`, `vl_rol_A`, `vl_lob_A`, `sell_out_A`, `mes_ano` | Não é painel causal pronto; investimento e identificação ERP não coexistem nos registros positivos. |
| `carteira_faturado_v` | `dt_faturamento`, `cod_cliente`, `cod_filial`, `cod_canal`, `cod_canal_performance`, `sub_canal`, `rol_log`, `val_receita_contabil`, `lucro_bruto`, `qtd_faturada`, `unid_medida` | Validar definição financeira, moeda, chave e códigos de canal. |
| `rel_sellout` | `cod_pdv`, `cod_cliente`, `data_giro`, `venda_m2`, `cod_portobello`, `bandeira` | Métrica complementar sobretudo para Revenda; estoque muito incompleto. |
| `vw_esqueleto_cluster`, `vw_ipc_maps`, `vw_inventarios_exposicao_produto_ora`, `rel_loja_amostras` | Contexto de loja, região, exposição e amostras | Variáveis auxiliares; validar momento de medição e evitar controles pós-tratamento. |
| Planilhas Engenharia, Revenda e Exportação | Cadastro de ações, operações, orçamento e contabilidade | Engenharia 2026 recebida; equivalentes dos outros canais informadas pelo usuário, não inspecionadas diretamente. |

### Evidências das consultas de 17/12/2026

- Faturamento: 3.015.098 registros de 2020 a dezembro de 2026; 14 códigos de canal no período. Mudança expressiva na distribuição dos códigos 4 e 27 a partir de 2024, cuja causa não foi confirmada.
- Base consolidada de orçamento/giro: 58.608 linhas, incluindo 45.170 registros sem classificação (giro), 11.294 realizados e 2.144 orçados iniciais. Maior detalhamento de investimentos de 2022 a 2026. Há registros futuros de 2027, que não devem ser tratados como realizados.
- Performance de Revenda: 162.623 registros; 123.413 com `cod_cliente_erp` não nulo; 5.714 com custo realizado > 0; **zero desses 5.714 tem `cod_cliente_erp` não nulo**. Existem 5.715 custos não zero (inclui sinal negativo). Há 122.652 candidatos de comparação definidos por custo zero, ERP preenchido e ROL não zero. Isso não prova ausência de tratamento nem elegibilidade para controle.
- A ROL realizada na view consolidada aparenta granularidade anual; não é substituto para faturamento mensal por cliente. A quantidade de linhas não equivale a amostra independente para inferência.

**Decisão:** reconstruir ligação ação → beneficiário → resultado usando as operações originais, mapeamento de PDV/cliente e faturamento. A tabela de performance servirá para diagnóstico e reconciliação, não como dataset final sem correção validada.

## 4. Cronograma e dificuldade

Estimativa para 20 horas semanais de dedicação por um analista. Dificuldade de 1 (simples) a 5 (alta complexidade/incerteza). Esforços são estimativas; aprovações, acesso, coleta adicional e maturação de resultados não estão incluídos.

| ID | Etapa do MVP analítico | Dependência | Esforço | Dificuldade | Entregável | Semana |
|---|---|---|---:|:---:|---|---|
| P2.01 | Escopo, métrica e hipóteses | — | 4–6 h | 3/5 | Protocolo de negócio | 1 |
| P2.02 | Auditar operações e contabilidade | 01 | 10–16 h | 4/5 | Inventário e relatório de conciliação | 1–2 |
| P2.03 | Padronizar investimentos e ações | 02 | 12–18 h | 4/5 | Fato de investimentos | 2–3 |
| P2.04 | Reconstruir beneficiário e canal | 02, 03 | 14–24 h | 5/5 | Mapa de chaves e cobertura | 2–4 |
| P2.05 | Construir painel mensal e reconciliar | 03, 04 | 12–20 h | 4/5 | Painel analítico validado | 3–5 |
| P2.06 | EDA e BI descritivo dos três canais | 05 | 10–16 h | 3/5 | Tableau inicial | 4–6 |
| P2.07 | Desenho causal e modelos preliminares | 05, 06 | 18–30 h | 5/5 | Diagnóstico de identificabilidade e estimativas, se viáveis | 5–7 |
| P2.08 | Validação, documentação e apresentação | 07 | 18–28 h | 4/5 | MVP analítico com limitações e próximos testes | 6–8 |
| | **Total** | | **98–158 h** | | | **5–8 semanas** |

O MVP pode concluir que não existe identificação causal suficiente. Essa é uma entrega científica legítima, não um motivo para publicar números artificiais. BI descritivo pode ser publicado antes do término da etapa causal.

## 5. Pipeline executável — MVP

### P2.01 — Perguntas e regras de negócio (4–6 h; 3/5)

- [ ] Definir a decisão: orçamento anual entre canais, mix de ferramentas dentro de cada canal, ou ambos.
- [ ] Escolher resultado principal comparável entre canais: margem de contribuição incremental da Portobello, se disponível e aprovada por Finanças; caso contrário ROL incremental, sem chamar de lucro/ROI financeiro.
- [ ] Definir Sell Out como desfecho complementar de Revenda e outros canais apenas onde houver cobertura válida.
- [ ] Definir unidade de tratamento (cliente, PDV, filial, obra, mercado) de acordo com a ação. Separar campanhas gerais das direcionadas.
- [ ] Definir período inicial 2022–2026 com meses fechados; 2020–2021 como histórico de resultado quando comparável. Excluir futuro e mês parcial das avaliações.
- [ ] Registrar hipóteses e desfechos antes da modelagem, incluindo janelas de 1, 3, 6 ou mais meses conforme ciclo comercial. Não escolher a janela apenas porque gerou melhor resultado.

**Aceite:** Marketing, Comercial e Finanças concordam com definições, denominadores, canais e interpretação de ROI.

### P2.02 — Auditoria das fontes (10–16 h; 4/5)

- [ ] Inspecionar as três views de operações por ano, ferramenta, status, forma de pagamento, tipo de despesa e preenchimento dos códigos.
- [ ] Verificar se planilhas equivalentes estão refletidas nas views, inclusive arquivos históricos. Usar planilha original somente para preencher lacunas justificadas; evitar dupla contagem.
- [ ] Diferenciar data de planejamento, autorização, execução, NF, competência e pagamento. Para causalidade, usar exposição efetiva; NF é proxy se não houver outra data.
- [ ] Identificar despesas da empresa, pagamentos de clientes, descontos, estornos, provisionamentos, orçamento e realizado. Alinhar regras com Finanças.
- [ ] Verificar granularidade de NF/linha/projeto, múltiplas despesas na mesma ação e beneficiários compartilhados.
- [ ] Verificar moeda (principalmente Exportação), conversão histórica e comparabilidade dos valores; separar moeda original e BRL aprovado.
- [ ] Conciliar valores mensais por canal com contabilidade/controles oficiais, registrando discrepâncias e cobertura.

Exemplo de auditoria de Revenda (não é cálculo financeiro definitivo):

```sql
SELECT ano, ferramenta, status_nota, forma_pagamento,
       COUNT(*) AS linhas,
       COUNT_IF(cod_cliente IS NOT NULL AND trim(CAST(cod_cliente AS STRING)) <> '') AS com_cliente,
       COUNT_IF(id_pdv IS NOT NULL AND trim(CAST(id_pdv AS STRING)) <> '') AS com_pdv
FROM gold.pb_marketing.vw_orcamento_mkt_revenda_operacoes
GROUP BY 1,2,3,4 ORDER BY 1,2,3,4;
```

Repetir Engenharia sem `id_pdv` (não consta na view de operações) e Exportação adaptando campos, especialmente `data_nf_expo`.

**Gate G1:** fontes de investimento e regras contábeis aprovadas, período de cobertura conhecido; conciliação dentro de tolerância acordada (proposta inicial: 1% de diferença, com exceções explicadas). Caso falhe, limitar escopo ou encaminhar inconsistência ao dono do dado.

### P2.03 — Normalização e fato de investimentos (12–18 h; 4/5)

- [ ] Criar scripts de extração SQL e transformação Python (pandas/Polars conforme volume), sem gravar no Databricks.
- [ ] Harmonizar os três schemas: datas, ferramenta, canal, identificadores de projeto, NF, status, forma de pagamento e natureza da despesa.
- [ ] Criar taxonomia de ferramentas em conjunto com Marketing; manter valor original, categoria harmonizada e versão do mapeamento.
- [ ] Interpretar valores monetários considerando formatação, moeda, sinais e nulos; não converter falhas em zero silenciosamente.
- [ ] Definir identificador estável de ação e de linha de despesa; manter trilha de origem (view/arquivo/linha), desduplicar apenas evidência de mesma transação e não NFs legitimamente parceladas.
- [ ] Separar tabela de despesas (uma linha por despesa válida) e ações (uma linha por ação/episódio). Não repetir valor total da ação em cada beneficiário.
- [ ] Preservar orçamento em fato separado por canal × período × categoria; preservar realizado e estornos conciliados.

**Estrutura conceitual:** `id_despesa`, `id_acao`, `canal`, `ferramenta`, `tipo_despesa`, `data_execucao`, `data_competencia`, `valor_original`, `moeda`, `valor_brl`, `status`, `nivel_beneficiario`, `cod_cliente_raw`, `id_pdv_raw`, `filial`, `fonte`, `qualidade`.

**Aceite:** despesas reconciliadas, ação rastreável à origem, nenhuma dupla contagem entre planilha, view consolidada e operação.

### P2.04 — Reconstruir relacionamento entre investimento e resultado (14–24 h; 5/5)

Esta é a etapa de maior risco e condição para o avanço causal.

- [ ] Revenda: começar por `id_pdv` e `cod_cliente` originais das operações; validar `id_pdv` ↔ `rel_sellout.cod_pdv` e `cod_cliente` ↔ `carteira_faturado_v.cod_cliente`. Investigar diferenças de formato, zeros, centralizadores e vigência.
- [ ] Engenharia: usar código de cliente, cadastro oficial, obra e vendedor conforme beneficiário real. Não atribuir a receita de todos os clientes de um vendedor a uma ação direcionada.
- [ ] Exportação: utilizar cliente/filial/mercado; verificar alteração de código e moeda. Ações gerais ficam no nível de mercado ou filial.
- [ ] Construir tabela de correspondência com `origem`, `chave_origem`, `tipo_entidade`, `chave_destino`, `vigencia_inicio/fim`, `metodo`, `confianca`, `status_validacao`.
- [ ] Hierarquia: correspondência exata de código → cadastro oficial com identificador alternativo → nome normalizado com contexto e revisão humana. Fuzzy matching só para sugerir candidatos; nunca aprovação automática de ambíguos.
- [ ] Mapear `cod_canal`, `cod_canal_performance` e `sub_canal` para os três canais com Comercial/Finanças. Investigar mudanças de classificação, inclusive códigos 4 e 27; usar mapa com vigência.
- [ ] Campanhas coletivas: manter exposição no grupo real. Se rateio financeiro for indispensável, documentar regra ex ante; não distribuir custo com base em vendas posteriores.
- [ ] Medir cobertura por quantidade de despesas e por valor, canal, ferramenta, mês e nível de beneficiário. Registrar casos não mapeados sem eliminá-los do BI financeiro.

**Gate G2:** vínculo consistente, sem multiplicação de receita/despesa, e cobertura suficiente no recorte causal. Proposta inicial de objetivo: >=80% do valor direcionado do piloto mapeado com confiança; amostra de mapeamentos auditada e exclusões avaliadas quanto a viés. Se falhar, restringir piloto a ferramenta/filial com dados confiáveis, usar nível agregado adequado ou manter apenas análise descritiva. Não presumir que clientes sem vínculo são não tratados.

### P2.05 — Construção do painel analítico (12–20 h; 4/5)

- [ ] Agregar faturamento por cliente × canal × mês fechado, com regra de ROL e margem acordada e deduplicação legítima do faturamento.
- [ ] Agregar Sell Out de Revenda por PDV × mês (mesma regra do Projeto 1), com flag de coleta válida e tratamento de vendas negativas.
- [ ] Agregar investimentos por beneficiário × mês × ferramenta, mantendo despesas de nível superior separadas. Não unir fatos transacionais diretamente.
- [ ] Criar calendário de meses e população elegível. Zero investimento somente se ausência de ação for verificável; ausência de informação permanece nula. Mês sem faturamento pode ser zero apenas com cobertura conhecida.
- [ ] Construir variáveis pré-tratamento: histórico de vendas, tendência, tamanho do cliente, região, sazonalidade, preço, disponibilidade e histórico de ações. Evitar controlar variáveis que a própria ação alterou quando o objetivo é efeito total.
- [ ] Definir indicadores de tratamento, intensidade, duração e outras ações simultâneas. Criar defasagens coerentes com o ciclo comercial.
- [ ] Excluir janelas posteriores incompletas do estudo correspondente (ex.: ação recente sem seis meses maduros).
- [ ] Validar chaves, reconciliação, precisão monetária, cardinalidade e distribuição temporal.

Esqueleto de agregação de faturamento; **`rol_log` e `lucro_bruto` são candidatos, não métricas financeiras validadas**:

```sql
SELECT CAST(date_trunc('MONTH', dt_faturamento) AS DATE) AS mes,
       cod_cliente, cod_canal,
       SUM(rol_log) AS rol_candidata,
       SUM(lucro_bruto) AS lucro_bruto_candidato,
       SUM(CASE WHEN upper(trim(unid_medida)) = 'M2'
                THEN qtd_faturada END) AS volume_m2
FROM gold.pb_marketing.carteira_faturado_v
WHERE dt_faturamento >= DATE '2020-01-01'
  AND dt_faturamento < DATE '2026-12-01'
GROUP BY 1,2,3;
```

Antes de usar: confirmar se valores são aditivos, moeda, filtros contábeis e tratamento de devoluções. Não converter lucro bruto em margem de contribuição sem apuração adequada.

**Gate G3:** painel com granularidade e período definidos; receita/despesa reconciliadas; controles elegíveis identificáveis; completude e cobertura explícitas.

### P2.06 — Análise exploratória e BI descritivo (10–16 h; 3/5)

- [ ] Comparar orçamento vs realizado por canal, filial e ferramenta; despesas por mês, participação, volume de ações e concentração de beneficiários.
- [ ] Avaliar ROL, volume, lucro/margem conforme disponibilidade; comparar períodos equivalentes e mostrar cobertura.
- [ ] Calcular razão de eficiência observada ROL / despesa (se denominador positivo), explicitamente **não causal**.
- [ ] Investigar tendência, sazonalidade, outliers, investimentos repetidos e associação com crescimento; não concluir efeito causal a partir de correlação.
- [ ] Tableau: páginas Executivo, Canal/Ferramenta, Beneficiário/Ação, Temporal e Qualidade. Visualizar custos sem vínculo e excluir métricas comparativas quando não identificáveis.

**Aceite:** BI financeiro utilizável pelos três canais, reconciliado com controles e sem atribuição indevida de receita às ações.

### P2.07 — Inferência causal: desenho e modelos (18–30 h; 5/5)

Primeiro piloto: escolher uma ferramenta de Revenda com beneficiários, data de execução, observações anteriores/posteriores e comparáveis suficientes; não escolher apenas a que parece ter maior retorno. Identificar por que Marketing direcionou investimento a determinadas lojas (alto potencial, problemas de performance, metas etc.). Essa seleção pode gerar endogeneidade e regressão à média.

#### A. Desenho científico

- [ ] Definir estimando: efeito médio incremental da ação sobre clientes/PDVs tratados, horizonte fixo, desfecho e unidade de análise.
- [ ] Identificar grupos elegíveis de comparação no mesmo período. Verificar sobreposição das características anteriores e ações concomitantes.
- [ ] Avaliar tamanho amostral efetivo por unidades independentes, e não número de linhas. Estimar poder/MDE para piloto prospectivo (proposta: 80% de poder e α=5%, a aprovar).
- [ ] Verificar tendências prévias, antecipação da ação, efeitos entre lojas e dados censurados.

#### B. Métodos, em ordem de complexidade

| Método | Uso | Condição para interpretação |
|---|---|---|
| Antes/depois | Diagnóstico exploratório | Não causal; confunde tendência e sazonalidade |
| Regressão com efeitos fixos de beneficiário e período | Associação ajustada e baseline | Controles e tratamento bem definidos; confundimento variável no tempo continua possível |
| DiD / event study com grupos comparáveis | Efeito incremental | Tendências paralelas plausíveis, sem antecipação/interferência material e cobertura válida |
| DiD por coorte/tempo ou episódios empilhados | Ações em datas diferentes, conforme desenho | Evitar TWFE ingênuo com tratamento escalonado e efeitos heterogêneos; ações repetidas exigem desenho próprio |
| Matching/ponderação e análise de sensibilidade | Balancear diferenças observáveis prévias | Sobreposição adequada; não elimina confundidores não observados |
| Experimento aleatorizado por PDV/grupo | Validação prospectiva | Aprovação comercial, cálculo amostral, janela suficiente e controle de contaminação |

Modelo associativo inicial: `Y_it = α_i + γ_t + Σ_k Σ_l β_kl I_i,t-l,k + θX_it + ε_it`, com efeito fixo de beneficiário e mês, investimento por ferramenta e defasagem. Ajustar autocorrelação/agrupamento na unidade de tratamento. Usar intervalos de confiança e reportar resultados inconclusivos; não chamar coeficientes causais sem identificação defensável.

- [ ] Avaliar placebo temporal, tendências anteriores, especificações alternativas, sensibilidade a outliers, efeitos concomitantes e seleção. Em múltiplas ferramentas, pré-definir comparações e ajustar multiplicidade quando aplicável.
- [ ] Estimar efeito em unidades físicas e/ou monetárias, com intervalo de confiança; registrar quantidade de tratados, controles, período e hipóteses.
- [ ] Se faltarem condições, apresentar associação exploratória e propor experimento. Não substituir DiD inválido por XGBoost e chamar a previsão de efeito causal.

**Gate G4:** desenho plausível, suporte comum, diagnóstico de tendências e sensibilidade aceitáveis, incerteza reportada. Resultado sem significância ou sem identificação deve permanecer inconclusivo. Aprovação para experimento em campo se necessário.

### P2.08 — Validação e comunicação (18–28 h; 4/5)

- [ ] Reproduzir o pipeline em execução limpa, com data de corte, versão e testes.
- [ ] Validar valores com Financeiro e ações com Marketing/Comercial.
- [ ] Revisar metodologia com profissional qualificado de estatística/ciência de dados quando possível.
- [ ] Acrescentar página científica ao Tableau: estimativa incremental, intervalo, horizonte, cobertura, tamanho de amostra e nível de evidência (descritivo, associativo, quase-experimental, experimental).
- [ ] Apresentar resultados de Revenda e comparação descritiva dos três canais. Separar ações com evidência suficiente das inconclusivas.
- [ ] Documentar decisões, limitações, riscos e recomendações de experimentos. Validar acesso e publicação; definir atualização manual inicialmente.

**Gate G5:** aceite do BI; relatório científico reproduzível, sem alegações mais fortes que a evidência; decisão de continuar, restringir ou testar prospectivamente.

## 6. Métricas e fórmulas financeiras

| Métrica | Fórmula / interpretação |
|---|---|
| Execução orçamentária | Realizado / orçamento aprovado comparável |
| Eficiência observada | ROL total / custo de Marketing; não mede causalidade |
| Receita incremental | Receita observada ou prevista sob ação − contrafactual sem ação, para o mesmo horizonte |
| Retorno incremental em receita | Receita incremental / custo incremental da ação |
| Margem incremental | Contribuição adicional antes do custo de Marketing, líquida dos custos variáveis pertinentes, apurada com Finanças |
| ROI incremental de Marketing | (Margem incremental antes do custo de Marketing − custo incremental) / custo incremental |
| Retorno marginal | Variação da margem incremental antes do custo / variação do investimento |
| Lucro incremental líquido de Marketing | Margem incremental antes do custo − custo incremental |

Evitar descontar duas vezes benefícios/custos que já estejam refletidos na ROL ou na margem. Se só existir ROL, reportar retorno em receita, não ROI de lucro. Para Exportação, valores em moeda e competência comparáveis; considerar efeitos de câmbio. Razões indefinidas com denominador <=0 devem ficar nulas, com explicação.

## 7. Versão avançada — predição e otimização

| ID | Etapa | Esforço | Dificuldade | Entrega |
|---|---|---:|:---:|---|
| P2.09 | Replicar análise causal em outras ferramentas/canais elegíveis | 20–36 h | 5/5 | Estudos por ação/canal, ou diagnóstico de inviabilidade |
| P2.10 | Baselines, modelo preditivo e backtest | 14–24 h | 4/5 | Previsão de ROL/margem com erro e cobertura |
| P2.11 | Curvas de resposta e sensibilidade | 14–24 h | 5/5 | Retorno médio e marginal por faixa de gasto |
| P2.12 | Otimizador e simulador | 12–20 h | 4/5 | Cenários restritos de orçamento |
| P2.13 | Validação, integração e preparação de produção | 12–20 h | 4/5 | Dashboard, documentação e solicitação à TI se necessária |
| | **Total adicional** | **72–124 h** | | **4–7 semanas dedicadas, além de experimentos** |

### P2.09 — Expansão causal

Reaplicar gates G1–G4 em cada novo canal. Engenharia pode requerer janelas longas por obra; Exportação, mercado/filial e controle de câmbio. Não utilizar Sell Out como resultado universal; comparar ROL/margem financeira em horizontes coerentes. Não extrapolar um efeito de Revenda para Engenharia ou Exportação.

### P2.10 — Previsão de desempenho

- [ ] Separar treino/validação/teste por tempo; considerar validação por grupos de clientes para generalização a novos beneficiários.
- [ ] Comparar baseline sazonal, média histórica e regressão regularizada com gradient boosting (XGBoost, se autorizado).
- [ ] Ajustar encoders/imputação apenas no treino; usar apenas informações disponíveis na data da decisão. Evitar leakage dos campos `ROL M+6` e similares.
- [ ] Avaliar MAE/WAPE quando denominadores válidos, viés, erro por canal e períodos, e intervalos preditivos. Selecionar modelo por robustez, não apenas ajuste in-sample.
- [ ] Explicar previsões (coeficientes/SHAP, se aplicável); explicabilidade de previsão não é causalidade.

### P2.11 — Curvas de resposta

Ajustar funções simples e interpretáveis de retorno com defasagem e saturação somente onde haja variação de investimento e identificação suficiente. Se houver série agregada de frequência adequada e controles confiáveis, considerar Marketing Mix Modeling bayesiano como alternativa/complemento, não como primeira escolha automática. Os cinco anos de registros podem se reduzir a cerca de 60 observações mensais por canal, insuficientes para muitos parâmetros. Validar suporte de gasto, colinearidade e incerteza; não extrapolar além da faixa observada sem cenário explicitamente hipotético.

### P2.12 — Otimização do orçamento

Para cada canal/ferramenta j, definir gasto `b_j`, margem incremental estimada `f_j(b_j)` (antes do custo de Marketing) e orçamento `B`.

```text
Maximizar Σ_j [f_j(b_j) − b_j]
Sujeito a:
  Σ_j b_j <= B
  L_j <= b_j <= U_j
  restrições contratuais, estratégicas e operacionais
  limites de suporte histórico e confiança estatística
```

Se toda a verba for obrigatoriamente utilizada, trocar `<= B` por `= B`; se a função for receita, indicar que maximiza receita, não lucro. Usar SciPy ou outro solver aprovado; testar viabilidade, sensibilidade e comparação com alocação atual. Considerar interações e canibalização quando identificáveis; a soma de curvas independentes é uma hipótese. Maximizar cenário conservador ou apresentar faixas de resultado quando houver incerteza elevada.

**Simulador Tableau/Python:** orçamento disponível, limites por canal, distribuição atual/sugerida, receita e margem previstas, intervalos, retorno marginal, premissas, nível de evidência e alerta de extrapolação. Sem curvas defensáveis, disponibilizar apenas cenário hipotético/parametrizado e não recomendar valores reais.

### P2.13 — Validação de campo e produção

- [ ] Propor experimento por clusters/PDVs elegíveis, com randomização estratificada por tamanho e histórico, se Comercial autorizar. Calcular MDE e tamanho da amostra; acompanhar aderência e perdas.
- [ ] Usar duração determinada pelo ciclo comercial e poder estatístico (possíveis meses adicionais); não prometer prazo de prova científica.
- [ ] Comparar previsto com observado, revisar curvas e controlar efeitos de campanhas simultâneas.
- [ ] Definir monitoramento de drift, novas ferramentas, mapeamentos e qualidade. Solicitar automação governada à TI apenas quando o valor e a necessidade estiverem demonstrados.

## 8. Ferramentas, organização e testes

| Ferramenta | Uso |
|---|---|
| Databricks SQL | SELECT/CTEs, agregação e validação; somente leitura |
| Python, pandas/Polars | Harmonização, mapeamentos e painel |
| statsmodels/linearmodels ou biblioteca causal aprovada | Regressões e inferência; escolher implementação conforme desenho |
| scikit-learn/XGBoost | Baselines e previsão, etapa avançada |
| SciPy | Otimização restrita |
| Tableau | BI e comunicação dos resultados |

```text
marketing_investment_intelligence/
  README.md
  config/                 # parâmetros e regras, sem segredos
  sql/01_auditoria.sql
  sql/02_operacoes.sql
  sql/03_faturamento.sql
  src/01_normalizar.py
  src/02_mapear_beneficiarios.py
  src/03_painel.py
  src/04_eda.py
  src/05_inferencia.py
  src/06_previsao.py       # versão avançada
  src/07_otimizacao.py    # versão avançada
  tests/
  docs/dicionario.md
  docs/regras_financeiras.md
  docs/protocolo_causal.md
  docs/qualidade.md
  docs/homologacao.md
  tableau/
```

Dados e resultados ficam em armazenamento autorizado fora do repositório de código. Versionar configuração, mapas, dependências e seeds de análise; preservar data de corte e trilha de origem. Testar schema, chaves, somas, moedas, unicidade, cobertura, dados futuros e ausência de leakage. Executar atualização manual por script documentado, registrar logs e bloquear publicação se gates de qualidade falharem.

## 9. Principais riscos e responsáveis

| Risco | Mitigação | Responsável |
|---|---|---|
| Investimento sem chave de cliente | Reconstrução a partir das operações; análise em nível correto | Analista + donos das bases |
| Códigos de canais mudam | Mapa histórico validado | Comercial + Finanças |
| Custo duplicado ou mal classificado | Conciliação com contabilidade e regras de status | Finanças + Analista |
| Tratamento endógeno, simultâneo ou repetido | Desenho causal apropriado, controles prévios e experimento | Analista + Marketing |
| Poucas unidades independentes / falta de controles | MDE, restringir escopo, declarar inconclusivo | Analista |
| Câmbio, ciclos e margens diferentes | Indicadores comparáveis e janelas por canal | Finanças + Comercial |
| Sem permissão de processamento/publicação | BI permitido e solicitação pontual à TI | Analista + TI |
| Otimizador extrapola ou ignora restrições | Limites, análise de incerteza e validação humana | Analista + Gestão |

## 10. Planejamento conjunto dos Projetos 1 e 2

Para um analista com 20 horas/semana totais, executar principalmente em sequência, aproveitando o mapa PDV/cliente, auditoria de Sell Out e definições comerciais do Projeto 1. Não somar duas capacidades semanais de 20 h como se estivessem disponíveis simultaneamente.

| Marco | Sequência proposta |
|---|---|
| Semanas 1–5 | MVP Smart Portfolio; aproveitar reuniões para alinhar fontes de investimentos |
| Semanas seguintes (5–8 semanas adicionais) | MVP Investment Intelligence: três canais descritivos e piloto causal Revenda |
| Após os dois MVPs | Escolher versão avançada com gestão; priorizar qualidade e retorno verificável |
| Após validação | Solicitar TI para automação, publicação governada ou correção de bases, se necessário |

Esforço conjunto dos MVPs: **158–250 horas**, equivalente a aproximadamente **8–13 semanas a 20 h/semana**; versões avançadas dos dois projetos acrescentam 122–208 h, totalizando 280–458 h (14–23 semanas de esforço dedicado), sem contar espera por aprovações ou maturação dos experimentos. A divisão semanal é indicativa e pode variar.

## 11. Primeiro dia do Projeto 2

1. Alinhar métrica ROL/margem e definição de realizado com Finanças.
2. Executar auditoria das três views de operações e comparar com planilhas.
3. Investigar correspondência do `cod_cliente` original e do `id_pdv` de Revenda com faturamento/Sell Out, antes de qualquer modelo.
4. Criar relatório de cobertura por valor investido e definir piloto após G2.

## 12. Fontes e limitações

Evidências: `Controle_Engenharia_2026.xlsx` e informação fornecida sobre planilhas equivalentes; metadados `New_Query_2026_12_17_13_22_36 (1).csv`; base consolidada `New_Query_2026_12_17_13_53_56 (1).csv` e resumo `(2).csv`; amostra performance `(3).csv` (cópia `(3)(1).csv` redundante); histórico de faturamento `New_Query_2026_12_17_14_13_13.csv`; amostra faturamento `New_Query_2026_12_17_14_13_28.csv`; contagens `Info.csv`, `Info (3).csv` e `Info (5).csv`; qualidade Sell Out `New_Query_2026_12_17_14_13_55.csv`. Não houve acesso direto ao banco nem inspeção das planilhas originais de Revenda e Exportação. Os nomes de campos foram confrontados com metadados; semântica, permissões e chaves ainda exigem confirmação. Limiares, prazos, ferramentas e estratégia piloto são recomendações propostas, não regras já aprovadas. Nenhuma conclusão sobre retorno causal ou alocação real de orçamento foi calculada neste documento.
