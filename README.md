# PBG | Marketing Intelligence Projects

**Responsável** · Marcelo Zampieri Pereira da Silva

**Status** · Planejamento dos dez projetos de inteligência de marketing da Portobello Group

## Visão geral

Os três primeiros projetos ajudam a escolher o mix de cada loja, entender as vendas perdidas e priorizar novos mercados. Os seguintes usam essas informações para avaliar investimentos, testar lançamentos, planejar reposições e revisar preços.

[Ordem de implementação](#ordem) · [Benefícios para Exportação](#exportacao) · [Planejamento](#planejamento) · [Arquitetura e governança](#metodo)

<a name="ordem"></a>

## Ordem de implementação

Selecione um projeto para ver o objetivo, as etapas e a entrega da primeira versão utilizável (MVP). As notas vão de 1 a 5. **Complexidade** considera integração, dificuldade analítica e validação da solução completa. **Impacto** indica o potencial de melhorar vendas, margem ou uso do orçamento. São estimativas de planejamento.

| Ordem | Projeto | Decisão apoiada | MVP | Complexidade | Impacto |
|:---:|---|---|---:|:---:|:---:|
| 01 | [Smart Portfolio Intelligence](#p01) | Escolher o mix por loja | 60–92 h | 4/5 | 5/5 |
| 02 | [Análise de vendas perdidas](#p02) | Corrigir gargalos de conversão | 28–44 h | 2/5 | 3/5 |
| 03 | [Expansão de mercado](#p03) | Priorizar mercados para prospecção | 40–64 h | 3/5 | 4/5 |
| 04 | [Marketing Investment Intelligence](#p04) | Alocar a próxima parcela do orçamento | 98–158 h | 5/5 | 5/5 |
| 05 | [Eficiência de amostras](#p05) | Escolher amostras e destinatários | 48–76 h | 4/5 | 4/5 |
| 06 | [Eficiência de reformas](#p06) | Avaliar a recuperação do investimento | 56–92 h | 4/5 | 4/5 |
| 07 | [Otimização de showroom](#p07) | Distribuir o espaço de exposição | 40–64 h | 3/5 | 4/5 |
| 08 | [Inteligência de lançamentos](#p08) | Escolher onde estrear uma coleção | 54–88 h | 4/5 | 4/5 |
| 09 | [Previsão de demanda e ruptura de estoque](#p09) | Antecipar a reposição | 76–124 h | 5/5 | 5/5 |
| 10 | [Otimização de preços](#p10) | Proteger a margem ao revisar preços | 80–136 h | 5/5 | 5/5 |

**Dez MVPs · 580–938 h · 29–47 semanas** para um analista com 20 h semanais, em sequência. O [piloto de benefícios para Exportação](#exportacao) pode começar assim que a família de produtos for escolhida no projeto 01.

A numeração indica a ordem de execução. As duas pastas originais mantêm os nomes anteriores para preservar os links. O estudo de investimentos, documentado na pasta 02, ocupa a posição 04 neste plano.

## Projetos

<a name="p01"></a>

### 01. Smart Portfolio Intelligence

Identificar quais faixas de preço e formatos têm saída em cada ponto de venda (PDV) e em quais lojas vale testar um produto premium. Uma loja sem histórico de oferta do produto precisa de um teste antes de se concluir que a demanda é baixa.

| Etapa | Trabalho previsto | Esforço |
|---|---|---:|
| Escopo | Definir categorias comparáveis, períodos e critérios de preço por m². | 3–5 h |
| Qualidade | Conferir vendas ao consumidor, devoluções, preços e evidências de exposição. | 20–30 h |
| Integração | Relacionar produto, loja e mês. Calcular o mix por faixa e a cobertura de preços. | 16–23 h |
| Painel | Comparar a loja com pares de perfil e porte semelhantes no Tableau. | 12–18 h |
| Validação | Revisar recomendações com Comercial e documentar a atualização. | 9–16 h |
| **Total do MVP** | Complexidade 4/5 · Impacto 5/5 | **60–92 h** |

**Entrega.** Painel por PDV com produtos para manter, ampliar ou testar. Exibir a parcela do volume com preço válido e sinalizar quando a oferta for desconhecida.

[Escopo original](./01%20-%20Smart%20Portfolio/README.md) · [Pipeline detalhado](./01%20-%20Smart%20Portfolio/Pipeline.md)

**Evolução opcional · 50–84 h adicionais.** Preparar perfis de lojas (16–26 h), treinar e avaliar recomendações (24–40 h) e integrar o piloto ao painel (10–18 h).

[Voltar à ordem de implementação](#ordem)

<a name="p02"></a>

### 02. Análise de vendas perdidas

Descobrir em quais lojas os atendimentos deixam de virar vendas e separar os motivos que exigem ações diferentes, como preço, falta de produto ou ausência de determinada linha.

| Etapa | Trabalho previsto | Esforço |
|---|---|---:|
| Definições | Distinguir atendimento, orçamento, venda concluída e perda declarada. | 4–6 h |
| Qualidade | Conferir cobertura das respostas e separar dias sem coleta de dias sem vendas. | 6–10 h |
| Classificação | Agrupar motivos equivalentes e tratar respostas com mais de um motivo. | 6–10 h |
| Painel | Medir conversão e frequência de cada motivo por loja e período. | 8–12 h |
| Validação | Conferir os motivos com a equipe de campo e definir a primeira ação corretiva. | 4–6 h |
| **Total do MVP** | Complexidade 2/5 · Impacto 3/5 | **28–44 h** |

**Entrega.** Lista de barreiras por PDV com uma ação proposta para cada uma. Mostrar atendimentos e taxa de resposta ao lado da conversão.

[Voltar à ordem de implementação](#ordem)

<a name="p03"></a>

### 03. Expansão de mercado

Selecionar municípios com potencial de consumo e baixa presença comercial. Para Exportação, priorizar oportunidades na carteira de cada importador quando faltarem referências locais comparáveis.

| Etapa | Trabalho previsto | Esforço |
|---|---|---:|
| Escopo | Definir mercado elegível, unidade geográfica e cobertura comercial atual. | 6–10 h |
| Integração | Cruzar cadastros de lojas, vendas e indicadores de consumo com vigência conhecida. | 10–16 h |
| Priorização | Comparar mercados semelhantes e separar ausência de operação de falhas de coleta. | 10–18 h |
| Visualização | Montar mapa de cobertura e lista de oportunidades com justificativa. | 8–12 h |
| Validação | Verificar viabilidade logística e comercial com os responsáveis pelos mercados. | 6–8 h |
| **Total do MVP** | Complexidade 3/5 · Impacto 4/5 | **40–64 h** |

**Entrega.** Lista de localidades para prospecção e, na carteira externa, famílias de produtos a apresentar ao parceiro. Mostrar quais hipóteses ainda precisam de confirmação local.

[Voltar à ordem de implementação](#ordem)

<a name="p04"></a>

### 04. Marketing Investment Intelligence

Comparar ações de Revenda, Engenharia e Exportação e estimar, quando os dados permitirem, a margem adicional gerada por cada ação. Começar por um piloto de Revenda e respeitar o ciclo de compra de cada canal.

| Etapa | Trabalho previsto | Esforço |
|---|---|---:|
| Hipóteses | Definir resultado financeiro, janela de avaliação e unidade beneficiada. | 4–6 h |
| Auditoria | Conciliar despesas realizadas, descontos e estornos por canal e competência. | 22–34 h |
| Integração | Ligar cada ação ao beneficiário e ao faturamento, evitando repetir custos ou receitas. | 26–44 h |
| Painel | Exibir gasto, receita, margem e parcela da verba com beneficiário identificado. | 10–16 h |
| Avaliação | Verificar grupos comparáveis e tendências anteriores. Estimar efeito e incerteza quando possível. | 18–30 h |
| Entrega | Revisar resultados com Finanças e Marketing e indicar quais testes faltam. | 18–28 h |
| **Total do MVP** | Complexidade 5/5 · Impacto 5/5 | **98–158 h** |

**Entrega.** Painel dos três canais e parecer sobre o retorno adicional por ferramenta. Uma relação entre receita total e despesa serve para acompanhamento. A redistribuição da verba exige evidência do retorno do gasto adicional.

[Escopo original](./02%20-%20MKT%20Investiment/README.md) · [Pipeline detalhado](./02%20-%20MKT%20Investiment/Pipeline.md) · [Piloto de Exportação](#exportacao)

**Evolução opcional · 72–124 h adicionais.** Replicar estudos elegíveis (20–36 h), estimar curvas de retorno (28–48 h), simular orçamentos (12–20 h) e validar a implantação (12–20 h).

[Voltar à ordem de implementação](#ordem)

<a name="p05"></a>

### 05. Eficiência de amostras

Identificar quais amostras chegam ao cliente, geram especificações e precedem pedidos ou recompras que justificam o custo de produto e frete.

| Etapa | Trabalho previsto | Esforço |
|---|---|---:|
| Escopo | Definir o que conta como entrega, primeiro pedido e recompra por canal. | 6–10 h |
| Rastreio | Vincular remessas, destinatários, produtos, datas de recebimento e custos. | 12–18 h |
| Conversão | Localizar pedidos pagos posteriores e separar quem já comprava a linha. | 10–16 h |
| Avaliação | Comparar grupos elegíveis e controlar o tempo de acompanhamento de cada envio. | 12–20 h |
| Entrega | Validar kits prioritários com Comercial e criar um painel de acompanhamento. | 8–12 h |
| **Total do MVP** | Complexidade 4/5 · Impacto 4/5 | **48–76 h** |

**Entrega.** Conversão de amostra em pedido, prazo até a compra e custo por conversão observada. Diferenciar envio sem entrega confirmada de amostra entregue sem pedido.

[Voltar à ordem de implementação](#ordem)

<a name="p06"></a>

### 06. Eficiência de reformas

Verificar se o resultado adicional após uma reforma, abertura ou atualização de showroom cobre o custo da intervenção. Analisar aberturas separadamente por não terem histórico próprio anterior.

| Etapa | Trabalho previsto | Esforço |
|---|---|---:|
| Cadastro | Confirmar custo, tipo da obra, interrupção do atendimento e reabertura efetiva. | 8–12 h |
| Histórico | Montar séries de vendas e margem antes e depois da intervenção. | 12–20 h |
| Comparação | Selecionar lojas com trajetória anterior semelhante e verificar campanhas simultâneas. | 14–24 h |
| Retorno | Estimar margem adicional acumulada e prazo de recuperação quando houver comparação válida. | 14–24 h |
| Revisão | Validar exceções e separar obras ainda sem acompanhamento suficiente. | 8–12 h |
| **Total do MVP** | Complexidade 4/5 · Impacto 4/5 | **56–92 h** |

**Entrega.** Relatório por intervenção com prazo de recuperação observado ou estimado. Identificar obras cujo retorno ainda é inconclusivo.

[Voltar à ordem de implementação](#ordem)

<a name="p07"></a>

### 07. Otimização de showroom

Selecionar o que manter, substituir ou testar em cada espaço de exposição, considerando margem, giro e a variedade mínima de formatos, materiais e faixas de preço.

| Etapa | Trabalho previsto | Esforço |
|---|---|---:|
| Inventário | Mapear posições, dimensões, produtos expostos e datas das visitas. | 6–10 h |
| Integração | Relacionar a exposição válida às vendas do período e à disponibilidade conhecida. | 8–14 h |
| Indicadores | Calcular desempenho por posição ou por m² de exposição com unidades consistentes. | 10–16 h |
| Proposta | Simular trocas respeitando capacidade, variedade e produtos obrigatórios. | 10–16 h |
| Piloto | Conferir viabilidade com a loja e preparar a medição antes e depois da troca. | 6–8 h |
| **Total do MVP** | Complexidade 3/5 · Impacto 4/5 | **40–64 h** |

**Entrega.** Plano de troca por espaço e produto. Verificar também a margem da categoria inteira para identificar se um item apenas deslocou as vendas de outro.

[Voltar à ordem de implementação](#ordem)

<a name="p08"></a>

### 08. Inteligência de lançamentos

Usar o desempenho de coleções semelhantes para selecionar os primeiros PDVs ou importadores de um lançamento e dimensionar um lote de teste.

| Etapa | Trabalho previsto | Esforço |
|---|---|---:|
| Definição | Escolher o horizonte de adoção e a data em que o produto ficou disponível. | 8–12 h |
| Histórico | Reunir atributos conhecidos na estreia e o histórico de oferta de coleções anteriores. | 12–20 h |
| Estimativa | Comparar uma regra por similaridade com um modelo de previsão por perfil de cliente. | 14–24 h |
| Teste | Simular lançamentos passados sem usar informações posteriores à data de decisão. | 12–20 h |
| Entrega | Propor carteira inicial, lote de teste e critério para ampliar a oferta. | 8–12 h |
| **Total do MVP** | Complexidade 4/5 · Impacto 4/5 | **54–88 h** |

**Entrega.** Lista de clientes para o lançamento, com estimativa de adoção e incerteza. Acompanhar pedidos iniciais e recompra em separado.

[Voltar à ordem de implementação](#ordem)

<a name="p09"></a>

### 09. Previsão de demanda e ruptura de estoque

Estimar a demanda por produto e local durante o prazo de reposição. Só emitir alertas de ruptura quando houver saldo, entradas previstas e prazo de entrega confiáveis no mesmo local.

| Etapa | Trabalho previsto | Esforço |
|---|---|---:|
| Definição | Escolher frequência, horizonte de compra e custo dos erros de previsão. | 10–16 h |
| Séries | Organizar histórico de vendas, devoluções, calendário de coleta e disponibilidade. | 14–22 h |
| Previsão | Comparar histórico sazonal e modelos por perfil de giro, inclusive vendas esporádicas. | 18–30 h |
| Validação | Simular previsões em datas passadas e medir se o modelo tende a superestimar ou subestimar a demanda. | 14–24 h |
| Reposição | Cruzar demanda no prazo de entrega com saldo e entradas confirmadas. | 12–18 h |
| Piloto | Revisar alertas e ajustar a frequência com o time de abastecimento. | 8–14 h |
| **Total do MVP** | Complexidade 5/5 · Impacto 5/5 | **76–124 h** |

**Entrega.** Previsão com faixa de incerteza e fila de reposição onde houver dados de estoque. Com apenas pedidos do importador, estimar a próxima compra e identificar a previsão como tal.

[Voltar à ordem de implementação](#ordem)

<a name="p10"></a>

### 10. Otimização de preços

Estimar como o volume e a margem podem mudar diante de uma alteração de preço. Separar preço ao consumidor, preço anunciado e preço de faturamento para o parceiro.

| Etapa | Trabalho previsto | Esforço |
|---|---|---:|
| Escopo | Definir produtos comparáveis, canal, unidade, moeda e limites comerciais. | 10–16 h |
| Histórico | Alinhar preços vigentes, descontos, promoções, disponibilidade e volume no mesmo período. | 14–24 h |
| Diagnóstico | Localizar variações de preço suficientes e identificar mudanças simultâneas de mix ou oferta. | 16–26 h |
| Estimativa | Avaliar a sensibilidade do volume ao preço e testar a estabilidade das estimativas. | 18–32 h |
| Cenários | Simular volume e margem em faixas de preço sustentadas pelo histórico. | 14–24 h |
| Validação | Revisar com Pricing e preparar teste controlado antes de qualquer mudança comercial. | 8–14 h |
| **Total do MVP** | Complexidade 5/5 · Impacto 5/5 | **80–136 h** |

**Entrega.** Simulador de cenários com faixas de incerteza. Sem variação de preço suficiente, apresentar apenas o histórico e a proposta de teste.

[Voltar à ordem de implementação](#ordem)

<a name="exportacao"></a>

## Exportação · análises em troca do sell-out

**O que o importador recebe?** Antes de fechar a próxima compra, o parceiro recebe uma página com os produtos que merecem atenção, a ação sugerida, o motivo e o prazo para decidir. A recomendação pode ser antecipar um item, adiar uma compra ou manter um pedido já em trânsito.

A PBG cruza as vendas locais informadas pelo parceiro (*sell-out*) com o catálogo, as mudanças de coleção e, quando disponíveis, os prazos de produção e entrega. O piloto combina os projetos [01](#p01), [08](#p08) e [09](#p09). Cada importador recebe apenas a análise da própria operação, por produto e família. A comparação usa o histórico dele e dispensa dados de concorrentes ou de outras lojas na região.

### Análises propostas

| Análise | Decisão do importador | Ganho para a PBG |
|---|---|---|
| Ritmo de venda | Identificar itens que aceleraram ou desaceleraram em m² por semana. Conferir se houve um pico isolado, como uma venda para uma obra, antes de repetir o lote. | Separar vendas recorrentes de pedidos excepcionais na previsão de demanda. |
| Composição do mix | Ver quais formatos, acabamentos e linhas ganham participação nas vendas. Selecionar produtos do catálogo com características semelhantes para testar. | Direcionar a oferta ao perfil de compra observado. |
| Troca de coleção | Se uma saída de linha estiver confirmada, medir a parcela das vendas afetada e avaliar alternativas de mesma aplicação, formato e acabamento antes da mudança. | Planejar a transição e preservar vendas da família. |
| Desempenho de lançamentos | Comparar as primeiras semanas de oferta com as de lançamentos semelhantes do próprio parceiro. Ver se o volume total da família cresceu ou se as vendas mudaram de item. | Avaliar a aceitação local e ajustar os próximos lotes. |
| Recebimentos e vendas | Conferir, em vários ciclos, se o volume recebido supera o vendido e revisar o tamanho do lote antes da recompra. | Distinguir abastecimento inicial de consumo recorrente. |
| Cobertura e risco de falta | Com saldo e entradas datadas, identificar quais produtos podem acabar antes da próxima entrega e até quando é possível intervir. | Priorizar a produção e a expedição dos itens críticos. |
| Próximo embarque | Simular o que incluir, reduzir ou adiar, considerando a previsão de vendas, os pedidos em trânsito, o limite de carga e as embalagens. | Consolidar pedidos com antecedência e reduzir ajustes urgentes. |

### Frequência e dados necessários

- **Mensal por padrão.** Entregar a revisão do mix, dos lançamentos e das mudanças de coleção antes do próximo pedido. Quando possível, um único arquivo mensal com vendas por semana preserva o detalhe e reduz o trabalho de envio.
- **Semanal quando ainda for possível agir.** Se o giro ou a previsão de chegada mudar a decisão sobre uma carga em aberto, enviar um alerta apenas para os itens afetados, antes do prazo de alteração. Se o pedido já estiver fechado, combinar a próxima revisão útil com o comprador.
- **Arquivo mínimo.** Período, código do produto, unidade e volume vendido líquido de devoluções. Mapear o código local para o da PBG uma vez. Distinguir venda zero de período sem informação. Dispensar dados pessoais de consumidores. Para comparar lançamentos, confirmar a data em que cada produto ficou disponível.
- **Para recomendar quantidade e data.** Confirmar o saldo disponível na data de corte, os recebimentos e as entradas previstas, sem contar a mesma carga duas vezes. A PBG complementa com pedidos em aberto, previsão de chegada ao parceiro, prazos de alteração e múltiplos de embalagem.
- **Limites.** Uma queda nas vendas pode refletir indisponibilidade. Sem saldo validado, indicar tendências e itens a revisar. A diferença entre remessas e vendas, isoladamente, não mede estoque. Para itens de giro irregular, ampliar a janela de análise e sinalizar a incerteza.

### Dois exemplos de retorno ao comprador

**Com vendas e catálogo.** Uma linha com descontinuação confirmada respondeu por 120 dos 600 m² vendidos na família no trimestre. Antes da mudança, vale testar uma alternativa tecnicamente adequada para os itens que concentram esses 20% do volume. A participação indica quanto está exposto à transição, sem pressupor perda de vendas.

**Com saldo e prazos de entrega.** Um item tem 360 m² disponíveis e vende 60 m² por semana. O saldo cobre seis semanas. A carga em aberto chega em cinco semanas e a seguinte em nove. Esperar pela segunda deixa três semanas de demanda potencialmente descoberta, ou 180 m². Avaliar a inclusão na carga atual antes do fechamento.

Os exemplos são fictícios. O segundo supõe ritmo estável e nenhuma outra entrada. Os 180 m² representam a demanda projetada no intervalo descoberto. A quantidade final também depende da cobertura desejada após a entrega, da margem de segurança e da embalagem.

### Primeiro teste sugerido

Um importador, uma família de produtos e uma decisão real de compra. Usar o arquivo que o parceiro já consegue exportar e devolver uma página que ele possa consultar sem acesso ao Tableau da PBG.

| Etapa | Ação | Esforço do analista |
|---|---|---:|
| Acordo de dados | Definir a decisão, o prazo para alterar o pedido, os campos disponíveis e o canal de troca. | 3–5 h |
| Integração | Relacionar produtos, períodos e unidades. Conferir recebimentos, pedidos em aberto e saldos disponíveis. | 4–6 h |
| Análise | Entregar prioridades, justificativas e prazos. Indicar os dados que o comprador precisa confirmar. | 2–4 h |
| Revisão | Registrar a decisão do comprador e verificar o resultado no ciclo seguinte. | 3–5 h |
| **Total do teste** | **Estimativa adicional para o piloto manual, sem automação ou tempo de observação.** | **12–20 h** |

**Como avaliar.** Confirmar se o relatório chegou a tempo e quais decisões o comprador tomou com ele. Acompanhar dias sem estoque e itens com cobertura acima da meta acordada, quando houver dados. Para a PBG, comparar o erro de previsão do próximo pedido com e sem sell-out, nos mesmos produtos e períodos futuros, usando apenas dados disponíveis na data de cada previsão. Um ciclo permite avaliar a utilidade do relatório. A medição de impacto exige acompanhar mais ciclos.

[Voltar à ordem de implementação](#ordem)

## Planejamento

| Sequência | Entregas | Esforço dos MVPs |
|---|---|---:|
| 01–03 | Mix de produtos, perdas de venda e expansão | 128–200 h |
| 04–07 | Investimentos, amostras, reformas e exposição | 242–390 h |
| 08–10 | Lançamentos, demanda, reposição e preços | 210–348 h |
| **01–10** | **Total** | **580–938 h** |

Os projetos 01 e 04 mantêm as estimativas originais. Os demais prazos são preliminares e pressupõem o reaproveitamento dos cadastros e das validações anteriores. As horas medem trabalho do analista. O calendário pode se estender durante aprovações, coleta de dados, testes comerciais e implantação pela TI.

As evoluções dos projetos 01 e 04 somam **122–208 h adicionais**. Antes de programá-las, revisar as tarefas compartilhadas com os projetos de lançamentos, demanda e preços. O piloto de Exportação tem orçamento de horas próprio.

<a name="metodo"></a>

## Arquitetura e governança

```mermaid
flowchart TD
    A["Gold e consultas autorizadas à Silver"] --> B["Consultas SQL de leitura"]
    B --> C{"Cobertura e totais validados?"}
    C -->|Não| D["Revisar chaves, origem e período"]
    D --> B
    C -->|Sim| E["Indicadores no Tableau"]
    C -->|Sim| F["Análises em Python, quando necessárias"]
    F --> E
    E --> G["Validação comercial e decisão"]
```

- **Tecnologias.** SQL para integrar as fontes, Tableau para os painéis, Python para estatística e aprendizado de máquina, Git e GitHub para versionar a documentação.
- **Dados.** Os MVPs usam consultas de leitura no Databricks. A TI participa quando forem necessárias novas permissões, mudanças estruturais, automação ou implantação em produção.
- **Qualidade.** Conferir unidade, período e totais antes e depois dos cruzamentos. Separar falhas de coleta de valores efetivamente iguais a zero.
- **Evidência.** Validar indicadores com as áreas responsáveis e comparar previsões com referências simples. Reservar conclusões causais para situações com comparação defensável.
- **Publicação.** Versionar documentação e exemplos sintéticos no GitHub. Manter dados comerciais, identificadores, credenciais e resultados por cliente em ambientes corporativos autorizados.

[Voltar à ordem de implementação](#ordem)
