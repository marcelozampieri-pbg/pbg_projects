# PBG Partner Intelligence | Pipeline do piloto

[Visão geral e cronograma](../README.md#pbg-partner-intelligence) · [Fontes e chaves](#fontes) · [Extração SQL](#sql) · [Preparação](#preparacao) · [01 Benchmark](#benchmark) · [02 Oportunidades](#oportunidades) · [03 Produtos](#produtos) · [Validação](#validacao)

**Decisão do piloto.** Escolher, para um parceiro, uma categoria a desenvolver e até três produtos para testar. A PBG compara o parceiro com operações semelhantes, verifica quais diferenças persistem e consulta o catálogo e a exposição observada em outros PDVs para justificar as sugestões.

**Primeira aplicação.** Uma loja de Revenda, uma família de produtos e doze meses fechados. O piloto usa SQL de leitura na Gold, Python com pandas em ambiente corporativo autorizado e Tableau para a entrega. A Silver serve para conferências permitidas. Mudanças em tabelas, ingestão na Bronze e automação no Databricks passam pela TI. Nenhuma etapa exige saldo de estoque.

| Análise | Preparação | Análise | Validação e entrega | Total | Complexidade | Impacto |
|---|---:|---:|---:|---:|:---:|:---:|
| 01 · Benchmark de desempenho | 12–18 h | 10–16 h | 6–10 h | 28–44 h | 3/5 | 5/5 |
| 02 · Identificação de oportunidades comerciais | 4–6 h | 6–10 h | 4–6 h | 14–22 h | 3/5 | 5/5 |
| 03 · Recomendação personalizada de produtos | 8–12 h | 14–22 h | 8–12 h | 30–46 h | 4/5 | 5/5 |
| **Piloto** | **24–36 h** | **30–48 h** | **18–28 h** | **72–112 h** | | |

São cerca de **4–6 semanas a 20 h por semana**. O prazo inclui a preparação compartilhada uma única vez. O acompanhamento das vendas após o teste, aprovações externas e a expansão para outros canais têm calendário próprio.

## 1. Antes de executar

1. Escolha o PDV-alvo, o conjunto de produtos, a unidade e a última competência reconciliada. Registre a data de extração, o responsável pelas regras e a versão do catálogo.
2. Execute a consulta de diagnóstico. Verifique se o giro é movimento, fechamento mensal, acumulado ou reprocessamento. Só some movimentos aditivos ou fechamentos únicos confirmados. Se houver versões, obtenha a regra de vigência com o dono da fonte. A data de giro sozinha não identifica a versão correta.
3. Extraia os três conjuntos descritos nas seções 3.2 a 3.4. Prepare a relação de PDVs e confirme com Comercial os produtos que podem ser oferecidos ao alvo. Mantenha os arquivos fora do Git.
4. Execute os blocos Python na ordem apresentada, na mesma sessão. Altere a pasta, o PDV e a janela de exemplo. Cada execução produz uma análise para um alvo. Recalcule os pares para cada novo alvo.
5. Entregue apenas os resultados agregados autorizados. Se a cobertura de exposição for insuficiente, entregue as análises 01 e 02 e registre a pendência da 03.

> **Parâmetros iniciais para testar.** As datas, os cortes de volume, a quantidade mínima de pares e os critérios de classificação abaixo são propostas para calibração com Comercial e Governança. Os campos vêm do dicionário disponível. Confirme os valores, permissões e vínculos na Gold antes do uso operacional.

<a name="fontes"></a>

## 2. Fontes e chaves de cruzamento

Todas as fontes desta seção pertencem a `gold.pb_marketing`. As letras V, P e E identificam as fontes ao longo do roteiro.

| Fonte | Campos a consultar | Uso |
|---|---|---|
| `rel_sellout` · V | `data_giro`, `cod_pdv`, `cod_cliente`, `cod_portobello`, `canal_pdv`, `perfil_pdv`, `tipo_pdv`, `rede`, `bandeira`, `unidade_medida`, `venda_m2` | Identificar operação, competência, produto e volume líquido. Fonte única de vendas nas três análises. |
| `rel_sellout` · atributos | `categoria_1`, `categoria_2`, `categoria_3`, `formato_nominal`, `formato_acabamento`, `material`, `cor` | Definir o universo e decompor o mix. No exemplo, a família é `categoria_1` e o segmento é `categoria_2 × formato_nominal`. |
| `produtos_geral` · P | `cod_produto`, `org`, `produto`, `unidade`, `linha`, `formato_nom`, `formato_acabamento`, `aplicacao_tecnica`, `fase_vida`, `mercado`, `revenda`, `exportacao`, `engenharia` | Selecionar o cadastro autorizado para o destino e validar o uso técnico dos candidatos. |
| `vw_inventarios_exposicao_produto_ora` · E | `cod_pdv`, `codigo_produto`, `data_inventario`, `quant`, `unidade`, `local_aplicacao`, `estado_conservacao` | Evidência de exposição física no mês da visita. Uma observação não garante oferta durante todo o mês. |

### Contrato das junções

| Cruzamento | Chaves e cardinalidade esperada | Como evitar erro |
|---|---|---|
| V → cadastro de parceiros validado | `V.cod_pdv = pdvs.pdv` · muitos para um | Validar a associação de PDV, cliente e grupo econômico. Várias filiais do mesmo grupo não podem contar como parceiros independentes. |
| V → P | `V.cod_portobello = P.cod_produto` · muitos para um após selecionar a organização | Verificar `org`, canal, mercado e fase de vida. Manter um único registro aprovado por código para o alvo. O catálogo atual filtra candidatos, sem apagar vendas históricas de itens descontinuados. |
| E → V | `E.cod_pdv = V.cod_pdv`, `E.codigo_produto = V.cod_portobello`, mesmo mês · um para um após agregar ambos | Partir de E e fazer `LEFT JOIN` com V. Assim, uma exposição com venda zero permanece no denominador. Só completar zero em um PDV-mês de coleta completa. |
| Pares → indicadores | `pdv` no grupo congelado, depois `periodo × segmento` | Calcular a participação de cada PDV antes da mediana. Excluir o grupo do alvo. Nunca cruzar vendas brutas de duas lojas entre si. |

**Normalização.** Em V, `cod_pdv` é numérico e `cod_cliente` e `cod_portobello` são texto. Em E, os dois códigos são texto. Converter o PDV para texto e remover espaços nas pontas. Preservar zeros, letras e sufixos de produto. Se o inventário trouxer um PDV como `00042` e V como `42`, validar a correspondência e manter um mapa explícito. Nunca casar por nome, endereço ou semelhança de descrição.

### Fontes complementares e limites

| Fonte | Como relacionar | Quando usar |
|---|---|---|
| `vw_involves_relatorio_pdv` | Testar `id_dim_pdv` e `codigo_pdv` separadamente contra o PDV de V. Conferir cliente e bandeira em amostra. | Recuperar `perfil_pdv` ou `tipo_pdv` ausente. Escolher uma chave homologada antes de juntar. |
| `vw_esqueleto_cluster` | Validar a equivalência entre `loja_giro` e PDV, usando `cliente_giro` como conferência. Consultar `insertion_at` e `pk_historic` para resolver vigência. | Testar `cluster` e `padrao_de_loja` como alternativas ao agrupamento. Não assumir que `id` identifica o PDV do sell-out. |
| `vw_portfolio_ciclos` | Comparar a cobertura de `cod` e `cod_sufixo` contra o SKU de P em testes separados. Resolver ciclo e vigência antes de anexar `fv`, `revenda`, `eng`, `exp` e `acab_superficie`. | Revisar elegibilidade e transição de linha. Conferir o significado e o formato de `data_dp` e `data_de` antes de usar essas datas textuais. |
| `vw_mapeamento_pdv_exportacao` | Testar `cod_cliente` contra V após validar a conversão de inteiro para texto. Um cliente pode ter vários PDVs. | Confirmar `pais`, `perfil`, `tipo_loja` e `cliente_agrupado`. Usar mapa de operação se o código do cliente não for único. |

<a name="sql"></a>

## 3. Extração no Databricks SQL

Os exemplos usam os doze meses de dezembro de 2025 a novembro de 2026. Substitua as duas datas em **todas** as consultas temporais e ajuste o início no Python. A data final é exclusiva. Use o mesmo fuso do fechamento comercial.

### 3.1 Conferir cobertura e aditividade

Execute antes dos filtros do piloto. Verifique como os canais e unidades estão escritos, inclusive valores nulos. Compare o total por PDV e mês com o fechamento oficial da mesma população.

```sql
SELECT CAST(DATE_TRUNC('MONTH', data_giro) AS DATE) AS mes,
       canal_pdv, unidade_medida,
       COUNT(*) AS linhas,
       COUNT(DISTINCT cod_pdv) AS pdvs,
       COUNT(DISTINCT CAST(data_giro AS DATE)) AS dias_com_dados,
       COUNT_IF(cod_pdv IS NULL OR NULLIF(TRIM(cod_portobello), '') IS NULL) AS sem_chave,
       COUNT_IF(venda_m2 IS NULL) AS sem_volume,
       COUNT_IF(venda_m2 < 0) AS negativas,
       SUM(CAST(venda_m2 AS DECIMAL(24,6))) AS liquido_m2
FROM gold.pb_marketing.rel_sellout
WHERE data_giro >= DATE '2025-12-01' AND data_giro < DATE '2026-12-01'
GROUP BY CAST(DATE_TRUNC('MONTH', data_giro) AS DATE), canal_pdv, unidade_medida
ORDER BY mes, canal_pdv, unidade_medida;
```

Investigue repetições com a consulta abaixo. Duas linhas na mesma data podem ser movimentos legítimos. Se a fonte for acumulada, solicite a regra de fechamento e valide uma competência antes de adaptar a consulta 3.2. Filtrar o último dia do mês ou eliminar linhas iguais sem entender a origem pode distorcer o total.

```sql
SELECT data_giro, cod_pdv, cod_portobello, unidade_medida,
       COUNT(*) AS n, COUNT(DISTINCT cod_cliente) AS clientes,
       MIN(venda_m2) AS menor_m2, MAX(venda_m2) AS maior_m2
FROM gold.pb_marketing.rel_sellout
WHERE data_giro >= DATE '2025-12-01' AND data_giro < DATE '2026-12-01'
GROUP BY data_giro, cod_pdv, cod_portobello, unidade_medida
HAVING COUNT(*) > 1
ORDER BY n DESC
LIMIT 100;
```

### 3.2 Vendas da família → `vendas.csv`

Confirme os rótulos do canal, da família e da unidade. O cálculo pressupõe que valores negativos sejam devoluções ou ajustes válidos já registrados com sinal. Não subtraia devoluções duas vezes. Se houver códigos de outra unidade, trate a conversão em separado.

```sql
WITH movimentos AS (
  SELECT CAST(DATE_TRUNC('MONTH', data_giro) AS DATE) AS mes,
         CAST(cod_pdv AS STRING) AS pdv, TRIM(cod_cliente) AS cliente,
         TRIM(cod_portobello) AS sku, perfil_pdv, rede, bandeira,
         UPPER(TRIM(categoria_2)) AS categoria,
         UPPER(TRIM(formato_nominal)) AS formato,
         UPPER(TRIM(material)) AS material,
         UPPER(TRIM(formato_acabamento)) AS acabamento,
         CAST(venda_m2 AS DECIMAL(24,6)) AS volume_m2
  FROM gold.pb_marketing.rel_sellout
  WHERE data_giro >= DATE '2025-12-01' AND data_giro < DATE '2026-12-01'
    AND UPPER(TRIM(canal_pdv)) = 'REVENDA'
    AND UPPER(TRIM(unidade_medida)) IN ('M2', 'M²')
    AND UPPER(TRIM(categoria_1)) = 'REVESTIMENTO'
)
SELECT mes, pdv, cliente, sku, perfil_pdv, rede, bandeira,
       categoria, formato, material, acabamento,
       SUM(volume_m2) AS m2, COUNT(*) AS linhas,
       COUNT_IF(volume_m2 IS NULL) AS nulos,
       COUNT_IF(volume_m2 <> 0) AS movimentos_reais
FROM movimentos
GROUP BY mes, pdv, cliente, sku, perfil_pdv, rede, bandeira,
         categoria, formato, material, acabamento;
```

Compare a soma de `m2` por PDV e mês com a referência filtrada da mesma forma. Investigue diferenças antes de prosseguir. Um mês com alguma venda pode estar incompleto. Confira também o recebimento de todos os arquivos previstos para a competência.

### 3.3 Cadastro de candidatos → `catalogo.csv`

```sql
SELECT TRIM(cod_produto) AS sku, org, produto, unidade, linha,
       formato_nom, formato_acabamento, aplicacao_tecnica, fase_vida,
       mercado, revenda, exportacao, engenharia
FROM gold.pb_marketing.produtos_geral
WHERE NULLIF(TRIM(cod_produto), '') IS NOT NULL;
```

Conserve o extrato bruto. Na cópia de trabalho, filtre os códigos vendidos pelos pares e revise as combinações de `org`, `unidade`, `mercado`, `fase_vida` e indicador do canal. Acrescente a coluna local `aprovado` e marque `1` somente na linha liberada para o alvo. Valide o significado dos indicadores com Produto. Se duas organizações forem possíveis, resolva com o responsável pelo cadastro. Faça essa marcação depois de formar os pares e antes de executar a análise 03. O código da seção 7 rejeita aprovações duplicadas.

### 3.4 Exposições observadas → `exposicao.csv`

Confirme se `quant > 0` representa presença em exposição. Se o campo tiver outra semântica, ajuste o filtro com Trade. A consulta reduz várias posições e visitas a uma evidência por PDV, SKU e mês. Os campos de venda embutidos na visão de exposição ficam fora da apuração.

```sql
SELECT CAST(DATE_TRUNC('MONTH', data_inventario) AS DATE) AS mes,
       TRIM(cod_pdv) AS pdv, TRIM(codigo_produto) AS sku,
       MAX(data_inventario) AS ultima_evidencia
FROM gold.pb_marketing.vw_inventarios_exposicao_produto_ora
WHERE data_inventario >= DATE '2025-12-01' AND data_inventario < DATE '2026-12-01'
  AND quant > 0
GROUP BY CAST(DATE_TRUNC('MONTH', data_inventario) AS DATE),
         TRIM(cod_pdv), TRIM(codigo_produto);
```

### 3.5 Controle do piloto → `pdvs.csv`

Monte o controle em uma pasta corporativa com uma linha por PDV. É um arquivo local derivado de 3.2 e revisado com Comercial. Não requer criar tabelas. Selecione somente operações com os doze fechamentos reconciliados, envio completo e identidade estável. Guarde à parte as exclusões e seus motivos.

| Coluna local | Como preencher |
|---|---|
| `pdv` | Código textual de 3.2. Verificar a relação com `cliente` em cada competência e investigar mudanças de titularidade. |
| `grupo` | Identificador interno do grupo econômico confirmado a partir de cliente, rede e bandeira. Não tratar PDVs de uma rede como grupos diferentes. |
| `perfil` | Perfil comparável validado com `perfil_pdv` e, quando necessário, com o cadastro de lojas. Não inferir pelo nome da loja. |

### 3.6 Medir a cobertura do cruzamento entre vendas e cadastro

Rode a consulta abaixo sobre o mesmo recorte da seção 3.2. A agregação de P antes do `LEFT JOIN` impede que um SKU com várias organizações multiplique os m². O volume absoluto evita que devoluções ocultem o tamanho de uma pendência.

```sql
WITH vendas_sku AS (
  SELECT NULLIF(TRIM(cod_portobello), '') AS sku,
         SUM(ABS(CAST(venda_m2 AS DECIMAL(24,6)))) AS m2_abs
  FROM gold.pb_marketing.rel_sellout
  WHERE data_giro >= DATE '2025-12-01' AND data_giro < DATE '2026-12-01'
    AND UPPER(TRIM(canal_pdv)) = 'REVENDA'
    AND UPPER(TRIM(unidade_medida)) IN ('M2', 'M²')
    AND UPPER(TRIM(categoria_1)) = 'REVESTIMENTO'
  GROUP BY NULLIF(TRIM(cod_portobello), '')
), cadastro_sku AS (
  SELECT TRIM(cod_produto) AS sku, COUNT(*) AS qtd_linhas,
         COUNT(DISTINCT org) AS qtd_orgs
  FROM gold.pb_marketing.produtos_geral
  WHERE NULLIF(TRIM(cod_produto), '') IS NOT NULL
  GROUP BY TRIM(cod_produto)
), resultado AS (
  SELECT v.sku, v.m2_abs,
         CASE WHEN v.sku IS NULL THEN 'sem_codigo'
              WHEN p.sku IS NULL THEN 'sem_cadastro'
              WHEN p.qtd_orgs > 1 THEN 'varias_organizacoes'
              WHEN p.qtd_orgs = 0 OR p.qtd_linhas > 1 THEN 'revisar_cadastro'
              ELSE 'chave_unica' END AS situacao
  FROM vendas_sku v
  LEFT JOIN cadastro_sku p ON p.sku = v.sku
)
SELECT situacao, COUNT(sku) AS skus, SUM(m2_abs) AS volume_absoluto_m2
FROM resultado
GROUP BY situacao
ORDER BY situacao;
```

Para listar as pendências, substitua o último `SELECT` por `SELECT * FROM resultado WHERE situacao <> 'chave_unica' ORDER BY m2_abs DESC`. O grupo sem código pode ter volume e zero SKUs identificáveis. Uma chave única ainda precisa passar pelas regras comerciais. Registre a parcela coberta em códigos e em m² antes e depois da resolução dos conflitos.

<a name="preparacao"></a>

## 4. Preparação em Python

Execute o exemplo com pandas 2.2 e NumPy. Os CSVs usam UTF-8, vírgula como separador, ponto decimal e datas ISO. Configure a importação dos códigos como texto também no Excel. Os registros de exemplo no documento são fictícios. Substitua `'101'` pelo PDV escolhido.

### 4.1 Validar a granularidade e o painel

```python
from pathlib import Path
import numpy as np
import pandas as pd

PASTA = Path("dados_piloto")
ALVO = "101"
MESES = pd.date_range("2025-12-01", periods=12, freq="MS")
BASE, ATUAL = MESES[:6], MESES[6:]
MIN_PARES, MAX_PARES = 5, 15
CHAVE = ["mes", "pdv", "sku"]

def ler(nome):
    df = pd.read_csv(PASTA / nome, dtype="string", keep_default_na=False)
    df.columns = df.columns.str.strip().str.lower()
    for col in df:
        df[col] = df[col].str.strip().replace(
            {"": pd.NA, "NULL": pd.NA, "null": pd.NA, "nan": pd.NA}
        )
    if "mes" in df:
        df["mes"] = pd.to_datetime(df["mes"], errors="raise")
    return df

def exigir(condicao, motivo):
    if not condicao:
        raise ValueError(motivo)

def chave_unica(df, chaves):
    exigir(df[chaves].notna().all().all(), f"Chave vazia em {chaves}")
    exigir(not df.duplicated(chaves).any(), f"Chave repetida em {chaves}")

lojas = ler("pdvs.csv")
chave_unica(lojas, ["pdv"])
exigir(lojas[["grupo", "perfil"]].notna().all().all(), "Revisar grupo e perfil")
exigir(ALVO in lojas.pdv.values, "Alvo ausente do controle")
v = ler("vendas.csv")
exigir(v[["mes", "pdv"]].notna().all().all(), "Revisar vendas sem mês ou PDV")
v = v[v.mes.isin(MESES) & v.pdv.isin(lojas.pdv)].copy()
exigir(v.sku.notna().all(), "Revisar vendas sem SKU no piloto")
v["m2"] = pd.to_numeric(v.m2, errors="raise").astype(float)
exigir(np.isfinite(v.m2).all() and pd.to_numeric(v.nulos).eq(0).all(),
       "Resolver volume ausente antes de somar")
exigir(v[["cliente", "categoria", "formato"]].notna().all().all(),
       "Revisar cliente ou classificação")
exigir(v.groupby("pdv").cliente.nunique().eq(1).all(),
       "Validar PDV com mais de um cliente")
exigir(not v.empty, "Painel sem vendas")
v["movimentos_reais"] = pd.to_numeric(v.movimentos_reais, errors="raise")
vinculos = v[["pdv", "cliente"]].drop_duplicates().merge(
    lojas[["pdv", "grupo"]], on="pdv", validate="many_to_one"
)
exigir(vinculos.groupby("cliente").grupo.nunique().eq(1).all(),
       "O mesmo cliente aparece em grupos diferentes")
v["segmento"] = v.categoria + " | " + v.formato
atrib = v[["sku", "segmento", "material", "acabamento"]].drop_duplicates()
chave_unica(atrib, ["sku"])
f = v.groupby(CHAVE, as_index=False).m2.sum()
chave_unica(f, CHAVE)
antes = v.groupby(["pdv", "mes"]).m2.sum().sort_index()
f = f.merge(lojas[["pdv", "grupo", "perfil"]], on="pdv", how="left",
            validate="many_to_one").merge(atrib, on="sku", how="left",
                                          validate="many_to_one")
depois = f.groupby(["pdv", "mes"]).m2.sum().sort_index()
pd.testing.assert_series_equal(antes, depois)
calendario = depois.unstack().reindex(index=lojas.pdv, columns=MESES)
exigir(calendario.notna().all().all() and calendario.gt(0).all().all(),
       "Falta mês ou há mês sem base positiva para comparar")
```

**O que fazer se o bloco parar.** Se o mesmo SKU mudar de segmento, validar uma taxonomia comum para o período ou usar um mapa com vigência por mês. Se o PDV mudar de cliente, separar as operações ou retirá-lo da rodada. O piloto adota um painel estrito de PDVs com volume mensal positivo na família. Mantenha os casos de venda zero nos controles de qualidade e registre a cobertura perdida. Esse recorte reduz a representação de operações esporádicas.

### 4.2 Separar os períodos

Use os seis primeiros meses para escolher os pares. Nos seis meses seguintes, compare o desempenho em duas janelas de três meses. A apuração usa o mesmo grupo ao longo de toda a avaliação. O exemplo compara semestres consecutivos.

```python
def mix(meses):
    fatia = f[f.mes.isin(meses)]
    m = (fatia.groupby(["pdv", "segmento"]).m2.sum()
         .unstack(fill_value=0).reindex(index=lojas.pdv,
                                       columns=sorted(f.segmento.unique()), fill_value=0))
    exigir(m.ge(0).all().all(), "Segmento líquido negativo. Revisar devoluções")
    total = m.sum(axis=1)
    exigir(total.gt(0).all(), "Denominador inválido")
    return total, m.div(total, axis=0)

vol0, mix0 = mix(BASE)
vol1, mix1 = mix(ATUAL)
_, tri1 = mix(ATUAL[:3])
_, tri2 = mix(ATUAL[3:])
```

O preenchimento com zero acontece **após** validar o painel. Ele representa ausência de venda observada daquele segmento dentro de uma competência coberta. Não autoriza concluir que o produto foi ofertado ou rejeitado. Se houver sazonalidade forte, repetir a comparação com períodos equivalentes de anos diferentes antes de interpretar o crescimento.

<a name="benchmark"></a>

## 5. Análise 01 · Benchmark de desempenho

**Pergunta.** Como o alvo evoluiu em relação a operações de mesmo perfil e porte, considerando apenas a carteira observada pela PBG?

1. Excluir o grupo econômico do alvo. Manter o mesmo perfil e volume inicial entre metade e duas vezes o volume do alvo.
2. Medir a distância de mix pela metade da soma das diferenças absolutas das participações. O resultado varia de 0, para mix igual, a 1, para mix sem categorias em comum.
3. Selecionar o PDV mais próximo de cada grupo e limitar a 15 grupos. Guardar a seleção internamente. Não escolher pares com base no crescimento que será avaliado.
4. Comparar crescimento e participação do alvo com mediana e quartis dos pares. Cada grupo tem o mesmo peso.

```python
cad = lojas.set_index("pdv")[["grupo", "perfil"]].copy()
alvo = cad.loc[ALVO]
cad["razao"] = vol0 / vol0.loc[ALVO]
cad["distancia"] = mix0.sub(mix0.loc[ALVO]).abs().sum(axis=1) / 2
elegivel = (cad.grupo.ne(alvo.grupo) & cad.perfil.eq(alvo.perfil)
            & cad.razao.between(0.5, 2.0))
pares = (cad[elegivel].reset_index().sort_values(["distancia", "pdv"])
         .drop_duplicates("grupo").head(MAX_PARES).pdv.tolist())
exigir(len(pares) >= MIN_PARES, "Grupo insuficiente para comparação externa")
exigir(alvo.grupo not in cad.loc[pares, "grupo"].values
       and cad.loc[pares, "grupo"].nunique() == len(pares), "Revisar grupos")
exigir(np.allclose(mix1.sum(axis=1), 1), "Participações não fecham em 100%")
crescimento = 100 * (vol1 / vol0 - 1)
indicadores = pd.concat([
    crescimento.rename("crescimento_pct"),
    (100 * mix1).add_prefix("participacao_pct | ")
], axis=1)
ref = indicadores.loc[pares]
benchmark = pd.DataFrame({
    "alvo_pct": indicadores.loc[ALVO],
    "p25_pct": ref.quantile(0.25),
    "mediana_pct": ref.median(),
    "p75_pct": ref.quantile(0.75)
})
benchmark["diferenca_pp"] = benchmark.alvo_pct - benchmark.mediana_pct
benchmark["n_grupos"] = len(pares)
```

**Entrega e aceite.** Mostrar indicador, janela, resultado do parceiro, mediana, intervalo entre os quartis e quantidade de grupos autorizada. Conferir se as participações de cada operação somam 100%. Recalcular sem o par mais próximo e testar outra faixa de porte para verificar estabilidade. Se o sinal mudar, identificar o resultado como sensível à composição do grupo.

O mínimo de cinco grupos é um ponto de partida analítico. O indicador é relativo à carteira PBG e não representa participação de mercado. Antes da divulgação, aplicar também as regras internas de confidencialidade. Se faltarem pares, ampliar o período ou rever a segmentação com Comercial. Se a comparação continuar frágil, suspendê-la.

<a name="oportunidades"></a>

## 6. Análise 02 · Identificação de oportunidades comerciais

**Pergunta.** Em quais segmentos a participação do alvo ficou persistentemente abaixo da referência?

Calcule a diferença entre mediana e alvo em pontos percentuais (p.p.). Aqui o sinal é invertido em relação à coluna `diferenca_pp` do benchmark para ordenar primeiro as lacunas positivas. Considere inicialmente uma diferença de pelo menos 3 p.p. no semestre e sinal positivo nos dois trimestres. Exija venda positiva em pelo menos cinco grupos no semestre.

```python
def lacuna(tabela):
    return 100 * (tabela.loc[pares].median() - tabela.loc[ALVO])

oportunidades = pd.DataFrame({
    "alvo_pct": 100 * mix1.loc[ALVO],
    "mediana_pct": 100 * mix1.loc[pares].median(),
    "gap_pp": lacuna(mix1),
    "tri1_pp": lacuna(tri1),
    "tri2_pp": lacuna(tri2),
    "grupos_com_venda": mix1.loc[pares].gt(0).sum()
})
oportunidades["equivalente_m2"] = (
    oportunidades.gap_pp.clip(lower=0) * vol1.loc[ALVO] / 100
)
prioridades = oportunidades[
    oportunidades.gap_pp.round(8).ge(3) & oportunidades.tri1_pp.gt(0)
    & oportunidades.tri2_pp.gt(0)
    & oportunidades.grupos_com_venda.ge(MIN_PARES)
].sort_values("gap_pp", ascending=False)
```

**Exemplo fictício.** Em 1.000 m² vendidos na família, um formato representa 12% no alvo e 21% na mediana. A diferença de 9 p.p. equivale a 90 m² se o total ficar constante. É uma referência de composição do mix. Não some as diferenças como receita adicional ou previsão de demanda. As medianas de segmentos diferentes podem vir de grupos distintos.

**Entrega e aceite.** Revisar com o parceiro restrições de uso, posicionamento e histórico de oferta. Se o formato nunca foi apresentado, organizar um teste. Se já foi apresentado, investigar execução e adequação antes de ampliar. Se não houver diferença persistente, registrar o resultado e encerrar a rodada sem forçar recomendações. Para inspecionar os resultados, consulte `benchmark.round(2)` e `prioridades.round(2)` na sessão Python.

<a name="produtos"></a>

## 7. Análise 03 · Recomendação personalizada de produtos

**Pergunta.** Dentro das oportunidades validadas, quais SKUs ativos, compatíveis com o destino e sem movimentação recente no alvo merecem um teste?

### 7.1 Cruzar exposição e vendas dos pares

Considere somente os meses do período atual em que o par teve exposição observada. Atribua a cada grupo um único voto por SKU. O indicador é a proporção de grupos expostos com saldo líquido de vendas positivo nos meses observados. A visita pode ocorrer depois da venda. A taxa é descritiva e não permite atribuir a venda à exposição.

```python
p = ler("catalogo.csv")
e = ler("exposicao.csv")
exigir("aprovado" in p, "Marcar a coluna local aprovado na cópia do catálogo")
liberados = p[p.aprovado.eq("1")].copy()
chave_unica(liberados, ["sku"])
exigir(liberados[["org", "produto"]].notna().all().all(), "Cadastro incompleto")

e = e[e.mes.isin(ATUAL) & e.pdv.isin([ALVO] + pares)].copy()
chave_unica(e, CHAVE)
# Limitar a exposição aos SKUs identificados na família em análise.
sem_vinculo = e.loc[~e.sku.isin(atrib.sku), ["pdv", "sku"]].drop_duplicates()
e = e[e.sku.isin(atrib.sku)].copy()
observados = e[e.pdv.isin(pares)].copy()
exigir(not observados.empty, "Sem exposição dos pares. Suspender análise 03")
base_exp = observados.merge(f[CHAVE + ["m2"]], on=CHAVE, how="left",
                            validate="one_to_one", indicator=True)
exigir(len(base_exp) == len(observados), "Exposição multiplicada")
auditoria = base_exp["_merge"].value_counts()
base_exp["m2"] = base_exp.m2.fillna(0)
por_par = base_exp.groupby(["sku", "pdv"], as_index=False).agg(
    liquido=("m2", "sum"), meses_observados=("mes", "nunique")
)
por_par["vendeu"] = por_par.liquido.gt(0)
aceitacao = por_par.groupby("sku", as_index=False).agg(
    n_expostos=("pdv", "nunique"), n_positivos=("vendeu", "sum"),
    meses_medianos=("meses_observados", "median")
)
aceitacao["taxa"] = aceitacao.n_positivos / aceitacao.n_expostos
```

Revise `sem_vinculo` e as linhas de `base_exp` classificadas como `left_only` antes de seguir para 7.2. O resumo das contagens fica em `auditoria`. Confira o mapa de PDV e SKU, a família e os arquivos recebidos. Uma exposição fora da família não entra na seleção. Uma falha de chave exige corrigir o mapa e repetir o cruzamento. Um SKU exposto sem venda em nenhum PDV não terá perfil de venda para o ranking. Compare também a duração da observação entre SKUs. Se variar muito, refaça o teste com a mesma janela de acompanhamento.

### 7.2 Priorizar produtos e separar casos de revisão

A primeira versão usa uma regra explicável. **60%** da nota vêm da proporção de pares expostos com venda positiva. **40%** vêm da afinidade do material e do acabamento com o histórico do alvo. A afinidade é a metade da soma das participações desses dois atributos nas vendas do alvo no semestre inicial. Os pesos são hipóteses. Uma nota de 80 pontos não significa 80% de probabilidade de venda.

```python
historico = f[f.pdv.eq(ALVO) & f.mes.isin(BASE)].copy()
movimentados = v.loc[v.pdv.eq(ALVO) & v.movimentos_reais.gt(0), "sku"]
vistos = e.loc[e.pdv.eq(ALVO), "sku"]
# Retire de segmentos aqueles recusados na revisão comercial da etapa 02.
segmentos = prioridades.index
candidatos = (aceitacao[aceitacao.n_expostos.ge(MIN_PARES)
                        & aceitacao.n_positivos.gt(0)]
              .merge(atrib, on="sku", validate="one_to_one")
              .merge(liberados[["sku", "produto", "org", "aplicacao_tecnica"]],
                     on="sku", validate="one_to_one"))
candidatos = candidatos[
    candidatos.segmento.isin(segmentos) & ~candidatos.sku.isin(movimentados)
].copy()

def afinidade(col):
    volumes = historico.groupby(col, dropna=False).m2.sum()
    exigir(volumes.ge(0).all(), f"Revisar ajustes em {col}")
    fatias = volumes / vol0.loc[ALVO]
    return candidatos[col].map(fatias.dropna()).fillna(0)

candidatos = candidatos.dropna(subset=["material", "acabamento"]).copy()
exigir(historico[["material", "acabamento"]].notna().all().all(),
       "Completar atributos do alvo antes do ranking")
candidatos["afinidade"] = (afinidade("material") + afinidade("acabamento")) / 2
candidatos["nota"] = 100 * (0.60 * candidatos.taxa + 0.40 * candidatos.afinidade)
candidatos["situacao"] = np.where(candidatos.sku.isin(vistos),
    "Revisar exposição existente", "Confirmar oferta com o parceiro")
candidatos = candidatos.sort_values(
    ["nota", "n_expostos", "sku"], ascending=[False, False, True]
)
revisar = candidatos[candidatos.sku.isin(vistos)].copy()
sugestoes = candidatos[~candidatos.sku.isin(vistos)].head(3).copy()
```

**Exemplo fictício.** Com venda em 6 de 8 grupos expostos, a taxa é 0,75. Se material e acabamento representam 60% e 40% do mix inicial, a afinidade é 0,50. A nota é `100 × (0,60 × 0,75 + 0,40 × 0,50) = 65`. Antes de propor o teste, valide aplicação, restrições comerciais e histórico de oferta no alvo.

**Decisão.** Um SKU com exposição recente e sem venda vai para revisão da apresentação. Para os demais, perguntar se já houve oferta antes de propor inclusão. Se nenhum candidato cumprir os critérios, manter a lista vazia. Sem inventário de exposição, aceitar apenas um registro equivalente com PDV, produto e período de oferta confirmados. Vendas ou remessas isoladas não fornecem o denominador de exposição.

<a name="validacao"></a>

## 8. Validação, Tableau e rotina de entrega

### Testes mínimos antes de publicar

Os exemplos SQL foram verificados localmente com dados sintéticos em DuckDB e analisados com o dialeto Databricks do SQLGlot. Os blocos Python foram testados em sequência com pandas. Falta validar o ambiente Databricks, as chaves e as regras comerciais nos dados reais.

| Teste | Resultado esperado |
|---|---|
| Duas filiais da mesma empresa e outra filial do alvo | Um voto por grupo independente. Nenhuma filial do alvo entre os pares. |
| Duas organizações aprovadas para o mesmo SKU | Interromper a análise 03 até resolver a ambiguidade. As vendas das etapas anteriores devem permanecer iguais. |
| Duas visitas com várias posições para o mesmo SKU no mês | Uma linha de exposição por PDV, mês e produto. O volume do mês entra uma vez. |
| Exposição com venda zero e coleta completa | O grupo entra no denominador. Só entra no numerador se o volume líquido observado for positivo. |
| Arquivo mensal ausente, data inválida ou remessa parcial | Corrigir a competência ou excluir a operação antes de recalcular os pares. Não completar a lacuna com zero. |
| Venda de 100 m² e devolução de 20 m² | Total líquido de 80 m² antes e depois das junções. |
| Grupo pequeno ou combinação que identifica terceiros | Suprimir a referência externa, inclusive filtros e detalhes que permitam reconstruir o resultado. |

**Validação temporal.** Repita o cálculo em cortes passados com o catálogo, o grupo e a informação de oferta conhecidos na data da decisão. Reserve os três meses seguintes para avaliar os SKUs efetivamente testados. Compare a parcela dos indicados com venda positiva com uma regra simples que ordena apenas por aceitação entre pares. Registre quantos foram testados, tempo de exposição e evolução dos m² da família. Uma sugestão nunca ofertada fica sem avaliação. Sem histórico de vigência confiável, valide prospectivamente e mantenha os pesos como experimentais.

### Entrega sem expor outras operações

| Saída interna | Grão | O que exibir no Tableau |
|---|---|---|
| `benchmark` | Alvo × corte × indicador | Valor próprio, mediana e intervalo agregado autorizado. |
| `oportunidades` e `prioridades` | Alvo × corte × segmento | Participações, diferença em p.p., persistência e ação recomendada. |
| `sugestoes` e `revisar` | Alvo × corte × SKU | Referência, motivo, situação de oferta e decisão a confirmar. A nota é para priorização interna. |

1. Grave a competência, o código interno do alvo e a versão das regras em cada saída. Use `reset_index()` para preservar os nomes dos indicadores e segmentos. Mantenha os três conjuntos separados para não repetir totais por SKU. Em arquivos CSV aprovados para uso interno, preserve o código do PDV e do produto como texto e relacione as saídas no Tableau por alvo e competência, acrescentando o segmento apenas nas duas visões que o contêm.
2. Para o primeiro teste, entregue uma página mensal revisada por Comercial. Exporte apenas o recorte do destinatário, sem identificadores de pares, vendas de terceiros ou acesso à base completa. Confira a visualização como destinatário antes de liberar.
3. Registre produto, decisão, data de início da oferta, janela de avaliação e volume da família. Recalcule mensalmente. Só solicite informação semanal se houver uma decisão que possa mudar a tempo.

## 9. Adaptação aos outros canais

| Canal | Unidade e cruzamento | Limite para avançar |
|---|---|---|
| **Exportação** | Substituir o PDV por importador ou operação. Mapear SKU local para `cod_produto` e a operação para o cadastro de exportação. Agregar o sell-out usado no cálculo uma única vez por operação, produto e mês. Filtrar catálogo por `exportacao` e destino. | Comparar por mix, porte e perfil. Não exigir concorrentes nem outra loja na cidade. Com poucos parceiros independentes, suspender o benchmark. Sem prova de oferta, suspender a taxa da análise 03. |
| **Engenharia** | Se houver venda ao consumidor, validar o vínculo da operação. Para aplicação direta, usar obra, etapa e volume aplicado ou especificado em séries separadas. Conferir `cliente`, `obra`, `m2_obra`, `inicio_execucao` e `fim_execucao` em `vw_orcamento_mkt_engenharia_arquitetura`. Filtrar catálogo por `engenharia`. | A área da obra não mede m² vendidos. Exigir um identificador de obra validado, SKU, etapa e quantidade comparável. Substituir a evidência de exposição por oferta técnica registrada. Não inferir consumo a partir do faturamento da PBG. |

A versão executável cobre Revenda. Para os demais canais, valide fontes, granularidade e elegibilidade antes de adaptar os cálculos. Se um parceiro enviar apenas compras feitas à PBG, classifique a informação como sell-in e mantenha-a separada do sell-out.

[Voltar ao PBG Partner Intelligence](../README.md#pbg-partner-intelligence)
