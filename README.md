# PBG | Marketing Intelligence Projects

**Responsável** · Marcelo Zampieri Pereira da Silva

**Status** · Planejamento dos dez projetos de inteligência de marketing da Portobello Group

## Visão geral

Os três primeiros projetos ajudam a escolher o mix de cada loja, entender as vendas perdidas e priorizar novos mercados. Os seguintes usam essas informações para avaliar investimentos, testar lançamentos, planejar reposições e revisar preços.

[Ordem de implementação](#ordem) · [PBG Partner Intelligence](#pbg-partner-intelligence) · [Planejamento](#planejamento) · [Arquitetura e governança](#metodo)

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

**Dez MVPs · 580–938 h · 29–47 semanas** para um analista com 20 h semanais, em sequência. O [PBG Partner Intelligence](#pbg-partner-intelligence) tem cronograma próprio e pode reaproveitar a base de produtos e parceiros do projeto 01.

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

[Escopo original](./02%20-%20MKT%20Investiment/README.md) · [Pipeline detalhado](./02%20-%20MKT%20Investiment/Pipeline.md) · [Análises para parceiros](#pbg-partner-intelligence)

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

## PBG Partner Intelligence

[Pipeline detalhado das análises 01 a 03](./PBG%20Partner%20Intelligence/Pipeline.md)

**O que o parceiro ganha ao compartilhar o sell-out?** Indicações de quais categorias desenvolver, quais produtos testar e quando rever uma decisão. A PBG cruza as vendas do parceiro com o desempenho agregado de operações comparáveis, o ciclo das coleções e o histórico de exposição, especificação e fornecimento. Com os resultados dos testes, a PBG pode ajustar o portfólio, os lançamentos e os investimentos de cada canal.

**Nenhuma das dez análises exige dados de estoque.** O parceiro informa período, código do produto, unidade e volume líquido de devoluções por ponto de venda (PDV) ou operação. Quando a construtora aplica o material na obra, a referência passa a ser a especificação ou o consumo por projeto, com cada medida identificada separadamente.

> **Exemplo fictício de entrega.** Os grandes formatos representam 12% dos m² vendidos pelo parceiro e 21% no grupo comparável. Duas referências elegíveis para o canal têm boa aceitação nesse grupo. Confirmar se já foram oferecidas, testar uma delas e acompanhar o volume da família inteira para verificar se houve crescimento ou apenas troca entre produtos.

### Ordem de implementação e aplicabilidade

O piloto começa pela comparação entre parceiros para localizar oportunidades por categoria e escolher produtos para testar. Tendências e campanhas ficam por último porque exigem históricos e validações mais extensos.

**Alta** indica aplicação direta quando há dados suficientes. **Cond.** indica que o uso depende do perfil da operação ou de registros adicionais. As notas vão de 1 a 5 e representam a complexidade de implantação e o impacto comercial potencial. A numeração é própria do Partner Intelligence.

| Ordem | Análise | Revenda | Exportação | Engenharia | MVP (h) | Complexidade | Impacto |
|:---:|---|:---:|:---:|:---:|---:|:---:|:---:|
| 01 | Benchmark de desempenho | Alta | Alta | Cond. | 28–44 | 3/5 | 5/5 |
| 02 | Identificação de oportunidades comerciais | Alta | Alta | Cond. | 14–22 | 3/5 | 5/5 |
| 03 | Recomendação personalizada de produtos | Alta | Alta | Alta | 30–46 | 4/5 | 5/5 |
| 04 | Inteligência de descontinuação | Alta | Alta | Alta | 14–22 | 2/5 | 4/5 |
| 05 | Inteligência de lançamentos | Alta | Alta | Alta | 22–36 | 4/5 | 5/5 |
| 06 | Otimização de showroom | Alta | Alta | Cond. | 24–38 | 3/5 | 5/5 |
| 07 | Previsibilidade de fornecimento | Cond. | Alta | Alta | 18–30 | 3/5 | 4/5 |
| 08 | Inteligência de especificação | Cond. | Cond. | Alta | 28–44 | 4/5 | 4/5 |
| 09 | Antecipação de tendências | Alta | Alta | Alta | 34–52 | 4/5 | 5/5 |
| 10 | Eficiência de campanhas | Alta | Cond. | Cond. | 40–64 | 5/5 | 4/5 |

- **Revenda.** Comparar PDVs de porte e perfil semelhantes. Para avaliar exposição, confirmar o produto e o período em que esteve em mostruário. Para fornecimento ou especificação, verificar se o pedido ou projeto pode ser ligado ao PDV.
- **Exportação.** Comparar importadores por mix, porte e tipo de operação, mesmo em cidades ou países diferentes. Verificar a elegibilidade do produto no destino. Campanhas e especificações exigem vínculo com a operação atendida. O piloto dispensa dados da concorrência local.
- **Engenharia.** Comparar obras de finalidade, porte e etapa semelhantes. Avaliar showroom apenas onde houver exposição. Para medir campanhas, identificar as obras atendidas e respeitar o ciclo de decisão de cada projeto.

### Pipeline e esforço por análise

Cada linha descreve a primeira versão utilizável em um canal piloto. A preparação da análise 01 inclui a base comum. As demais reaproveitam os cadastros, os períodos validados e os grupos de comparação.

| Análise | Preparar dados | Analisar | Validar e entregar ao parceiro |
|---|---|---|---|
| **01 · Benchmark** | Conciliar parceiro, produto, unidade e período. Distinguir venda zero de falha de coleta. **12–18 h** | Formar grupos por perfil, porte e mix anterior. Comparar crescimento e participação com a mediana dos demais parceiros. **10–16 h** | Verificar a estabilidade do grupo e entregar a comparação com a faixa de resultados observados. **6–10 h** |
| **02 · Oportunidades** | Selecionar categorias elegíveis e períodos comparáveis. **4–6 h** | Medir diferenças persistentes de participação em pontos percentuais. **6–10 h** | Conferir o histórico de oferta e priorizar categorias para investigação. **4–6 h** |
| **03 · Produtos** | Cruzar o mix do parceiro com o catálogo vigente por canal e destino. **8–12 h** | Ordenar produtos pela afinidade com o parceiro e pela aceitação entre pares que os ofereceram. **14–22 h** | Testar em períodos posteriores e propor até três referências, com justificativa e critério de sucesso. **8–12 h** |
| **04 · Descontinuação** | Vincular vendas às saídas de linha confirmadas pela PBG. **4–6 h** | Calcular a parcela do volume afetada e buscar substitutos por aplicação, formato e acabamento. **6–10 h** | Validar compatibilidade técnica e propor alternativas com prazo para transição. **4–6 h** |
| **05 · Lançamentos** | Reunir atributos da nova coleção e datas de oferta de lançamentos semelhantes. **6–10 h** | Comparar a adoção inicial por perfil e estimar afinidade com o mix local. **10–16 h** | Simular estreias passadas usando apenas dados conhecidos na época e selecionar itens para teste. **6–10 h** |
| **06 · Showroom** | Relacionar produto, posição e período de exposição às vendas. **8–12 h** | Comparar desempenho em espaços semelhantes da rede e identificar alternativas para a mesma posição. **10–16 h** | Propor uma troca e definir como acompanhar o volume total da categoria. **6–10 h** |
| **07 · Fornecimento** | Relacionar os itens mais vendidos aos prazos previstos e realizados da PBG. **6–10 h** | Medir atrasos e variação dos prazos por produto e rota comparável. **8–12 h** | Conferir a cobertura do histórico e indicar os itens que exigem maior antecedência na negociação. **4–8 h** |
| **08 · Especificação** | Vincular amostras, especificações e pedidos às obras identificadas. **10–16 h** | Comparar a adoção de soluções por aplicação e tipo de empreendimento. **10–16 h** | Confirmar requisitos técnicos e apresentar opções usadas em projetos semelhantes. **8–12 h** |
| **09 · Tendências** | Construir séries de participação por formato, material e acabamento. **8–12 h** | Medir se mudanças em outros grupos costumam anteceder as do parceiro. **16–24 h** | Testar em meses posteriores que ficaram fora do ajuste e emitir alertas apenas se superarem uma previsão sazonal simples. **10–16 h** |
| **10 · Campanhas** | Relacionar ação, custo, beneficiário, datas e resultado observado. **12–18 h** | Comparar operações com histórico semelhante antes e depois da ação, considerando campanhas simultâneas. **18–30 h** | Avaliar a incerteza e recomendar o próximo teste. Sem comparação válida, apresentar apenas a evolução observada. **10–16 h** |

### Cronograma e critérios do piloto

| Etapa | Entrega | Esforço do analista |
|---|---|---:|
| **01–03 · Piloto** | Comparação com pares, oportunidades por categoria e produtos para teste | **72–112 h** |
| 04–07 · Portfólio e operação | Transições de coleção, lançamentos, exposição e prazos de fornecimento | 78–126 h |
| 08–10 · Projetos e ações comerciais | Especificações, tendências e avaliação de campanhas | 102–160 h |
| **01–10 · Total** | **Dez análises em sequência** | **252–398 h** |

Com **20 h semanais** de um analista, o piloto leva cerca de **4–6 semanas** e o conjunto completo, **13–20 semanas**, incluindo o piloto. As estimativas pressupõem fontes acessíveis e uma primeira aplicação por análise. A expansão para os demais canais, a automação, as demandas à TI e o tempo de observação dos resultados ficam fora da conta.

**Primeiro teste.** Começar com uma família de produtos e um parceiro de Revenda com histórico consistente e pares suficientes. Fazer consultas de leitura na Gold, usar a Silver para conferências autorizadas e montar a análise em Python ou Tableau. Validar os vínculos entre produto, parceiro e período antes de estender a análise a outro canal.

**Devolutiva.** Entregar mensalmente uma página com a oportunidade, a evidência, a decisão recomendada e o indicador de acompanhamento. Pedir dados semanais apenas quando a análise puder mudar uma decisão antes do próximo fechamento. A cada trimestre, revisar com o parceiro as sugestões adotadas e a evolução das famílias testadas.

**Confidencialidade e limites.** Exibir dados individuais apenas ao próprio parceiro. Usar referências agregadas da carteira PBG e omitir comparações quando houver poucos participantes ou risco de identificação. Nesse caso, priorizar análises de ciclo de produto e fornecimento. A participação na carteira observada não representa participação de mercado. Ausência de venda pode refletir falta de oferta.

**Critério para avançar.** Registrar quais recomendações o parceiro testou e comparar a evolução do volume da família com o histórico e os pares. Para a PBG, acompanhar quantos produtos testados ganharam vendas recorrentes. Definir a janela de avaliação com o parceiro antes do teste.

[Voltar à ordem de implementação dos projetos](#ordem)

## Planejamento

| Sequência | Entregas | Esforço dos MVPs |
|---|---|---:|
| 01–03 | Mix de produtos, perdas de venda e expansão | 128–200 h |
| 04–07 | Investimentos, amostras, reformas e exposição | 242–390 h |
| 08–10 | Lançamentos, demanda, reposição e preços | 210–348 h |
| **01–10** | **Total** | **580–938 h** |

Os projetos 01 e 04 mantêm as estimativas originais. Os demais prazos são preliminares e pressupõem o reaproveitamento dos cadastros e das validações anteriores. As horas medem trabalho do analista. O calendário pode se estender durante aprovações, coleta de dados, testes comerciais e implantação pela TI.

As evoluções dos projetos 01 e 04 somam **122–208 h adicionais**. Antes de programá-las, revisar as tarefas compartilhadas com os projetos de lançamentos, demanda e preços. O [PBG Partner Intelligence](#pbg-partner-intelligence) tem estimativa separada de **252–398 h**. Para montar um cronograma conjunto, descontar as atividades já cobertas pelos projetos 01, 04, 05, 07 e 08.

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
