# PBG | Marketing Intelligence Projects

**Empresa:** Portobello Group  
**Área:** Marketing (MKT)  
**Responsável:** Marcelo Zampieri Pereira da Silva

## Visão geral

Este repositório reúne iniciativas de inteligência de marketing voltadas à transformação de dados comerciais e estratégicos em soluções de apoio à tomada de decisão na Portobello Group.

Os projetos possuem duas frentes complementares: compreender quais produtos possuem maior potencial comercial para cada perfil de cliente e região, e avaliar como os investimentos em marketing se relacionam com os resultados comerciais.

A proposta é integrar engenharia de dados, inteligência de negócios, estatística e inteligência artificial para desenvolver soluções analíticas escaláveis, contribuindo para uma atuação de marketing cada vez mais orientada por dados.

| Projeto | Pergunta de negócio |
| --- | --- |
| Smart Portfolio Intelligence | Quais produtos devemos direcionar para cada cliente e região? |
| Marketing Investment Intelligence | Onde e como devemos investir os recursos de marketing para melhorar os resultados? |

## Objetivo

Desenvolver soluções analíticas que transformem dados em informações acionáveis, apoiando:

- A identificação de oportunidades comerciais.
- A personalização do portfólio por perfil de cliente.
- O direcionamento estratégico de lançamentos e produtos premium.
- A avaliação da efetividade dos investimentos em marketing.
- A otimização da distribuição dos recursos disponíveis.
- A redução da dependência de análises manuais.
- A tomada de decisão baseada em evidências.

## Projetos

### 01 — [Smart Portfolio Intelligence](./01%20-%20Smart%20Portfolio/)

Desenvolvimento de uma solução para análise do perfil comercial dos pontos de venda (PDVs), considerando sell-out, estoque, portfólio, faixas de preço e características regionais.

O projeto busca apoiar a definição do mix de produtos, a identificação de oportunidades comerciais e o direcionamento de produtos premium e lançamentos, permitindo compreender quais produtos apresentam maior potencial para cada perfil de cliente.

**Entregável principal:** dashboard analítico em Tableau, com possibilidade de evolução para modelos de recomendação baseados em machine learning.

### 02 — [Marketing Investment Intelligence](./02%20-%20MKT%20Investiment/)

Desenvolvimento de uma solução para análise dos investimentos em marketing nos canais de Exportação, Revenda e Engenharia, relacionando ações realizadas, recursos investidos e resultados comerciais.

O projeto busca avaliar a efetividade dos investimentos, identificar oportunidades de melhoria, estimar o retorno incremental quando os dados e o desenho analítico permitirem e apoiar a distribuição estratégica do orçamento.

**Entregável principal:** solução analítica com indicadores, dashboards e modelos estatísticos para avaliação dos investimentos.

## Arquitetura e metodologia

Os projetos seguem uma abordagem incremental, priorizando a qualidade dos dados, a rastreabilidade das análises e a validação dos resultados junto às áreas de negócio.

```mermaid
flowchart TD
    A[Fontes de dados] --> B[Ingestão - Bronze]
    B --> C[Tratamento e integração - Silver]
    C --> D[Indicadores e bases analíticas - Gold]
    D --> E[Análises e modelagem]
    E --> F[Dashboards e insights]
    F --> G[Validação e melhoria contínua]
```

A arquitetura representa o fluxo de referência proposto, sujeito à disponibilidade das fontes e às definições técnicas de cada projeto.

## Tecnologias previstas

| Tecnologia | Aplicação |
| --- | --- |
| Databricks | Processamento, integração e organização dos dados |
| SQL | Consulta, transformação e validação de dados |
| Python | Análise exploratória, automação e modelagem |
| Tableau | Visualização de dados e dashboards |
| Machine Learning e Estatística | Modelagem, recomendações e avaliação de resultados |
| Git e GitHub | Versionamento e documentação |

## Planejamento

| Projeto | MVP | Evolução | Esforço total |
| --- | ---: | ---: | ---: |
| Smart Portfolio Intelligence | 60–92 h | 50–84 h | 110–176 h |
| Marketing Investment Intelligence | 98–158 h | 72–124 h | 170–282 h |
| **Total** | **158–250 h** | **122–208 h** | **280–458 h** |

Considerando uma dedicação aproximada de 20 horas semanais e execução sequencial, a estimativa consolidada é de 8–13 semanas para os MVPs (produtos mínimos viáveis) e 14–23 semanas para o escopo completo, incluindo as evoluções previstas.

Os prazos são indicativos e podem variar conforme a disponibilidade e qualidade dos dados, as dependências técnicas e as validações de negócio.

## Estrutura do repositório

```text
pbg_projects/
├── 01 - Smart Portfolio/
│   ├── README.md
│   └── Projeto_1_Smart_Portfolio_Pipeline.md
├── 02 - MKT Investiment/
│   ├── README.md
│   └── Projeto_2_Marketing_Investment_Intelligence_Pipeline.md
└── README.md
```

Cada projeto possui documentação própria, contemplando objetivos, escopo, etapas de desenvolvimento, estimativas e especificações técnicas do pipeline.

## Governança e qualidade

- Validação da integridade, consistência e granularidade das informações.
- Padronização de indicadores e regras de negócio.
- Rastreabilidade das transformações e versionamento da documentação.
- Validação dos resultados com as áreas responsáveis antes da disponibilização.
- Respeito às políticas corporativas de segurança e acesso aos dados.

## Status

Os projetos estão em fase de planejamento e estruturação. A implementação será conduzida de forma incremental, com priorização dos MVPs e evolução conforme a maturidade dos dados e as necessidades de negócio.
