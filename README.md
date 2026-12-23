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

## Exportação · benefícios por importador

**Proposta de piloto para os projetos 01, 04 e 05.** Quando a compra se concentra em uma empresa, a unidade de decisão é o **importador × família de produtos × ciclo de compra**. O objetivo é facilitar a especificação, o primeiro pedido e a reposição. Os testes dispensam preços de concorrentes e comparações entre lojas da mesma cidade.

| Necessidade do parceiro | Benefício a testar | O que combinar com o importador | Como acompanhar |
|---|---|---|---|
| Apresentar a coleção | Kit digital no idioma do parceiro, com fichas técnicas, imagens de aplicação e catálogo editável com a marca da loja | Selecionar uma família, adaptar o material e registrar o início do uso | Produtos publicados e pedidos de orçamento da família |
| Capacitar uma equipe pequena | Treinamento remoto curto, gravado, com roteiro de venda e respostas a dúvidas técnicas | Levar dúvidas recorrentes e aplicar o roteiro em atendimentos reais | Orçamentos por atendimento e principais objeções, se disponíveis |
| Evitar estoque parado no lançamento | Curadoria de um lote piloto com poucas referências complementares e amostras compactas no próximo embarque, se viável | Escolher as referências e registrar recebimento e exposição | Tempo até o primeiro pedido pago e até a primeira reposição |
| Disputar uma obra | Apoio a uma especificação real com paginação, simulação de ambiente e alternativas de acabamento | Compartilhar o perfil do projeto, o prazo e o desfecho da proposta, sem dados pessoais | Propostas convertidas, prazo de resposta e margem do pedido |
| Planejar a próxima importação | Sugestão de reposição por família e simulação de carga mista com Logística | Informar o saldo disponível ou a cobertura aproximada e a próxima janela de embarque | Intervalo de recompra e custo logístico por m² |
| Divulgar uma linha com risco limitado | Campanha conjunta com materiais locais e teto de apoio aprovado antes do teste | Definir uma ação, uma data, o custo e um identificador para as consultas geradas | Consultas qualificadas, pedidos associados e custo por consulta |

### Como escolher o benefício com o parceiro

Antes de oferecer uma ação, fazer três perguntas ao importador. Registrar as respostas no controle comercial interno a cada ciclo.

1. **Qual linha os clientes pediram e você teve dificuldade de vender?** Registrar a aplicação, o formato e o acabamento mais citados.
2. **Onde a venda travou?** Se faltou material, testar o kit. Se faltou segurança técnica, priorizar treinamento ou apoio à obra. Se o obstáculo foi o tamanho da compra, estudar o lote piloto ou a carga mista.
3. **O que precisa acontecer para incluir a linha no próximo pedido?** Combinar uma meta verificável e a data de revisão. Se a barreira for preço, registrar a objeção e avaliar a margem antes de propor um incentivo.

### Primeiro teste sugerido

Se a dificuldade for apresentar a coleção, começar pelo **kit digital no idioma do importador** para uma família já comprada. O parceiro recebe uma ferramenta de venda sem precisar importar material adicional. Testar um benefício por vez ajuda a entender o que vale repetir.

| Etapa | Ação | Esforço do analista |
|---|---|---:|
| Escolha | Identificar uma dificuldade do parceiro e registrar o histórico de pedidos e a duração típica de um ciclo. | 3–5 h |
| Preparação | Selecionar os materiais existentes, definir o custo máximo, a meta e a data de ativação. | 4–6 h |
| Acompanhamento | Confirmar uso e reunir um retorno curto do parceiro sobre a linha apoiada. | 2–4 h |
| Decisão | Revisar recompra, margem e custo com Exportação e decidir entre repetir, ajustar ou encerrar. | 3–5 h |
| **Total do teste** | **Estimativa separada para um importador e uma família.** | **12–20 h** |

**Medição.** Usar a entrega da mercadoria e a ativação do material como marcos distintos. Observar pelo menos um ciclo completo a partir da ativação com produto disponível. Comparar com ciclos anteriores da mesma família, registrando diferenças de estoque, câmbio, frete e tamanho do lote. Se houver uma segunda família comparável, escalonar a ativação e observar as duas antes e depois. Se houver uma única família, tratar a variação como sinal descritivo.

**Dados mínimos.** Registrar código interno do parceiro, família, benefício, datas, custo de execução, data e volume do próximo pedido pago. Se o parceiro puder compartilhar dados agregados, acrescentar consultas, orçamentos, vendas locais e saldo. Uma compra do importador é *sell-in*. O *sell-out* depende de vendas ao consumidor informadas pelo parceiro.

**Exemplo ilustrativo.** Se os três intervalos anteriores entre pedidos pagos da família foram 82, 90 e 104 dias, a mediana é 90 dias. Uma nova compra em 78 dias representa uma antecipação de 12 dias. Conferir também o volume e a margem no ciclo completo, pois antecipar um pedido pode apenas mudar a data do faturamento.

**Decisão.** Antes do teste, combinar a meta de recompra, a margem mínima e o teto de custo. Repetir em outra família se o material foi usado e as metas foram atingidas. Ajustar se houve uso, mas o resultado ficou aquém da meta. Suspender se o custo ultrapassar o limite. Marcar como inconclusivo se o ciclo ainda estiver aberto ou se faltarem dados. Uma recompra isolada não comprova retorno incremental.

O piloto depende de adesão do parceiro e validação comercial. Tradução, produção criativa, amostras, frete, incentivos e tempo de mercado ficam fora da estimativa de horas do analista. Os benefícios são opções para avaliação, sem compromisso de concessão.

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
