# PBG | Marketing Intelligence Projects

**Responsável** · Marcelo Zampieri Pereira da Silva

**Status** · Planejamento dos dez projetos de inteligência de marketing da Portobello Group

## Visão geral

[Ordem de implementação](#ordem) · [PBG Partner Intelligence](#pbg-partner-intelligence) · [Planejamento](#planejamento) · [Arquitetura e governança](#metodo)

<a name="ordem"></a>

## Ordem de implementação

Selecione um projeto para ver o objetivo, as etapas e a entrega da primeira versão utilizável (MVP). As notas vão de 1 a 5. **Complexidade** considera integração, dificuldade analítica e validação da solução completa. **Impacto** indica o potencial de melhorar vendas, margem ou uso do orçamento. São estimativas de planejamento.

| Ordem | Projeto | Decisão apoiada | MVP | Complexidade | Impacto |
|:---:|---|---|---:|:---:|:---:|
| 01 | [Smart Portfolio Intelligence](#p01) | Escolher o mix por loja | 60–92 h | 4/5 | 5/5 |
| 02 | [Marketing Investment Intelligence](#p03) | Alocar a próxima parcela do orçamento | 98–158 h | 5/5 | 5/5 |
| 03 | [Eficiência de amostras](#p03) | Escolher amostras e destinatários | 48–76 h | 4/5 | 4/5 |
| 04 | [Eficiência de reformas](#p04) | Avaliar a recuperação do investimento | 56–92 h | 4/5 | 4/5 |
| 05 | [Otimização de showroom](#p05) | Distribuir o espaço de exposição | 40–64 h | 3/5 | 4/5 |
| 06 | [Previsão de demanda e ruptura de estoque](#p06) | Antecipar a reposição | 76–124 h | 5/5 | 5/5 |
| 07 | [Otimização de preços](#p07) | Proteger a margem ao revisar preços | 80–136 h | 5/5 | 5/5 |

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

<a name="p01"></a>

### 02. Marketing Investment Intelligence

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

<a name="p02"></a>

### 03. Eficiência de amostras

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

<a name="p03"></a>

### 04. Eficiência de reformas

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

<a name="p04"></a>

### 05. Otimização de showroom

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

<a name="p05"></a>

### 06. Previsão de demanda e ruptura de estoque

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

<a name="p06"></a>

### 07. Otimização de preços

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

## PBG Exporação?


**O que o parceiro ganha ao compartilhar o sell-out?** Indicações de quais categorias desenvolver, quais produtos testar e quando rever uma decisão. A PBG cruza as vendas do parceiro com o desempenho agregado de operações comparáveis, o ciclo das coleções e o histórico de exposição, especificação e fornecimento. Com os resultados dos testes, a PBG pode ajustar o portfólio, os lançamentos e os investimentos de cada canal.

> **Exemplo fictício de entrega.** Os grandes formatos representam 12% dos m² vendidos pelo parceiro e 21% no grupo comparável. Duas referências elegíveis para o canal têm boa aceitação nesse grupo. Confirmar se já foram oferecidas, testar uma delas e acompanhar o volume da família inteira para verificar se houve crescimento ou apenas troca entre produtos.

[Voltar à ordem de implementação](#ordem)
