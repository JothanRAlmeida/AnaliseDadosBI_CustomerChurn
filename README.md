# 📊 Análise de Churn de Clientes — Telecomunicações

Projeto de análise de dados desenvolvido com **Power BI**, com o objetivo de investigar o comportamento de cancelamento (*Customer Churn*) em uma empresa de telecomunicações, identificar segmentos mais vulneráveis e levantar oportunidades para estratégias de retenção.

O projeto contempla o tratamento e a transformação dos dados com Power Query e linguagem M, criação de medidas utilizando DAX e desenvolvimento de um dashboard interativo para análise dos principais indicadores de negócio.

## 🎯 Objetivos do Projeto

Desenvolver uma solução de Business Intelligence capaz de transformar uma base de dados bruta em informações estratégicas para apoiar a tomada de decisão das áreas de Operações e Retenção.

A análise busca responder às seguintes perguntas:

- Qual é a taxa de churn da empresa?
- Quantos clientes cancelaram e quantos permanecem ativos?
- Quais tipos de contrato apresentam maiores taxas de cancelamento?
- Como o tempo de relacionamento influencia o comportamento de churn?
- Existe diferença na taxa de cancelamento entre clientes que possuem ou não suporte técnico?
- Quais serviços de internet apresentam maiores taxas de churn?
- Quais métodos de pagamento estão associados às maiores taxas de cancelamento?
- Como a faixa de mensalidade está relacionada ao comportamento de cancelamento?

## 🛠️ Tecnologias e Ferramentas

| **Tecnologia** | **Aplicação** |
|---|---|
| Power BI | Desenvolvimento do dashboard e visualização dos indicadores |
| Power Query | Extração, transformação e preparação dos dados |
| Linguagem M | Criação de colunas personalizadas e transformação dos dados |
| DAX | Criação de medidas e cálculos dos indicadores de negócio |

## 🔄 Etapas do Projeto

### 1. Preparação e transformação dos dados

A preparação dos dados foi realizada utilizando Power Query e linguagem M, com o objetivo de organizar as informações e criar novas variáveis que facilitassem a análise do comportamento dos clientes.

Foram criadas colunas personalizadas para segmentar os clientes em diferentes categorias:

**Faixa de Mensalidade**

Classificação dos clientes de acordo com o valor da mensalidade:

- 0 a 30
- 31 a 60
- 61 a 90
- 91 a 120

**Tipo de Serviço**

Segmentação dos clientes conforme os serviços contratados:

- Somente Telefone
- Somente Internet
- Telefone + Internet

**Tempo de Relacionamento**

Segmentação dos clientes conforme o tempo de permanência:

- 0 a 6 meses
- 7 a 12 meses
- 13 a 24 meses
- 25 a 48 meses
- 49 a 72 meses

Essas transformações permitiram criar agrupamentos que facilitam a comparação entre diferentes perfis de clientes e suas respectivas taxas de cancelamento.

### 2. Criação de medidas DAX

Foram desenvolvidas medidas utilizando DAX para calcular os principais indicadores de desempenho e permitir análises dinâmicas no dashboard.

**Indicadores de clientes e churn:**

- `Total de Clientes`: quantidade total de clientes distintos.
- `Clientes Cancelados`: quantidade de clientes que cancelaram os serviços.
- `Clientes Ativos`: quantidade de clientes que permanecem na base.
- `Taxa de Churn`: percentual de clientes cancelados em relação ao total de clientes.

As medidas foram utilizadas para construir os indicadores e gráficos, permitindo que as análises sejam atualizadas conforme as interações e os filtros aplicados no relatório.

### 3. Desenvolvimento do Dashboard

Foi desenvolvido um dashboard interativo no Power BI, com foco na apresentação dos principais indicadores de churn e na identificação dos segmentos de clientes com maiores taxas de cancelamento.

#### Página 1 — Visão Geral do Churn

A página inicial apresenta uma visão executiva do cenário de cancelamentos, permitindo acompanhar os principais indicadores e comparar o comportamento de churn entre diferentes características dos clientes.

**Indicadores (KPIs):**

- Total de Clientes
- Total de Clientes Cancelados
- Total de Clientes Ativos
- Taxa de Churn

**Gráficos e análises:**

| **Visualização** | **Objetivo** |
|---|---|
| Taxa de Churn por Tipo de Contrato | Comparar as taxas de cancelamento entre contratos mensal, anual e bienal. |
| Taxa de Churn por Tempo de Permanência | Analisar a relação entre o tempo de relacionamento e o cancelamento. |
| Taxa de Churn por Presença de Suporte Técnico | Comparar o comportamento de cancelamento entre clientes com e sem suporte técnico. |
| Taxa de Churn por Tipo de Serviço de Internet | Identificar diferenças entre os serviços de internet contratados. |
| Taxa de Churn por Método de Pagamento | Avaliar as taxas de cancelamento de acordo com o método de pagamento. |
| Taxa de Churn por Faixa de Mensalidade | Investigar o comportamento de cancelamento conforme o valor da mensalidade. |

**Recursos de interatividade:**

- Filtro por tipo de serviço.
- Segmentação por faixa de tempo de permanência.
- Botão para limpar os filtros aplicados.
- Tooltips personalizados para detalhamento dos indicadores por categoria.
- Interação entre os gráficos para exploração dos dados.

## 📈 Principais Resultados e Insights

A análise contemplou uma base de **7.043 clientes**, dos quais **1.869 cancelaram seus serviços**, enquanto **5.174 permanecem ativos**.

<text>**Indicadores gerais:**</text>

| **Indicador** | **Resultado** |
|---|---:|
| Total de Clientes | 7.043 |
| Clientes Cancelados | 1.869 |
| Clientes Ativos | 5.174 |
| Taxa de Churn | **26,54%** |

A análise dos indicadores permitiu identificar os seguintes padrões:

### 1. Tempo de relacionamento e retenção

Clientes com menor tempo de relacionamento apresentam maiores taxas de cancelamento, com uma tendência de redução do churn conforme aumenta o tempo de permanência.

Esse comportamento sugere que os primeiros meses da jornada representam um período crítico para a retenção, levantando oportunidades de melhoria no processo de onboarding e no acompanhamento pós-venda.

### 2. Tipo de contrato

| **Tipo de contrato** | **Taxa de Churn** |
|---|---:|
| Mensal | **42,71%** |
| Anual | 11,27% |
| Bienal | 2,83% |

Clientes com contratos mensais apresentam uma taxa de cancelamento significativamente superior à dos contratos de maior duração.

Esse resultado evidencia a maior vulnerabilidade dos clientes com menor compromisso contratual e reforça a importância de estratégias de fidelização e retenção.

### 3. Suporte técnico

| **Disponibilidade de suporte** | **Taxa de Churn** |
|---|---:|
| Sem suporte técnico | **41,64%** |
| Com suporte técnico | 15,17% |

Clientes sem suporte técnico apresentam uma taxa de cancelamento consideravelmente maior.

Esse resultado levanta a hipótese de que a disponibilidade de assistência pode ter um papel importante na experiência e na permanência dos clientes, sendo relevante investigar a qualidade do atendimento e a resolução de problemas técnicos.

### 4. Serviço de internet

| **Serviço de internet** | **Taxa de Churn** |
|---|---:|
| Fibra óptica | **41,89%** |
| DSL | 18,96% |

Clientes de fibra óptica apresentam uma taxa de cancelamento superior à dos clientes DSL.

Esse comportamento merece investigação, especialmente em relação à qualidade percebida, estabilidade da conexão e expectativas dos consumidores.

### 5. Método de pagamento

O cheque eletrônico apresenta a maior taxa de churn entre os métodos de pagamento analisados, com **45,29%**.

Esse resultado representa uma oportunidade para investigar possíveis dificuldades relacionadas ao processo de pagamento, perfil dos clientes e experiência de cobrança.

### 6. Faixa de mensalidade

| **Faixa de mensalidade** | **Taxa de Churn** |
|---|---:|
| 61 a 90 | **33,91%** |
| 91 a 120 | 32,78% |

As maiores taxas de cancelamento estão concentradas nas faixas superiores de mensalidade.

Esse cenário pode indicar oportunidades para investigar a relação entre preço, percepção de valor e satisfação dos clientes.

## 💡 Conclusões e Oportunidades de Negócio

Os resultados apontam para uma possível fragilidade na retenção durante os primeiros meses de relacionamento, especialmente entre clientes com contratos mensais e sem suporte técnico.

A combinação desses fatores representa uma oportunidade para desenvolver estratégias de retenção mais segmentadas e preventivas, priorizando clientes com características associadas a maiores taxas de cancelamento.

Entre as principais oportunidades identificadas, destacam-se:

- **Melhoria do onboarding:** implementar ações de acompanhamento nos primeiros meses para identificar dificuldades e insatisfações.
- **Estratégias de fidelização:** avaliar benefícios e incentivos para aumentar a permanência dos clientes, especialmente aqueles com contratos mensais.
- **Acompanhamento preventivo:** identificar clientes com problemas recorrentes e direcionar ações de suporte antes que ocorra o cancelamento.
- **Investigação da experiência:** aprofundar a análise dos clientes de fibra óptica e das faixas de mensalidade com maiores taxas de churn.
- **Segmentação da retenção:** cruzar características dos clientes para identificar perfis com maior concentração de cancelamentos e direcionar ações específicas.

### Limitações da Análise

A disponibilidade limitada de informações restringiu algumas análises mais aprofundadas.

Dados como datas de contratação e cancelamento, histórico de promoções, adesão a programas de fidelização, motivos de cancelamento e histórico de atendimento permitiriam compreender melhor a jornada dos clientes, investigar os fatores associados à saída e avaliar a efetividade das estratégias de retenção.

Essas informações também possibilitariam análises temporais, identificação de padrões de cancelamento e avaliação mais precisa do impacto das ações de relacionamento.

É importante destacar que os resultados representam associações observadas na base analisada e não comprovam, isoladamente, relações de causa e efeito.

## 🚀 Possíveis Melhorias e Evoluções

Como evolução do projeto, algumas análises podem ser incorporadas:

- Cruzamento de variáveis para identificação de perfis com maior concentração de churn.
- Análise da participação de cada segmento no volume total de cancelamentos.
- Análise de Pareto para identificar as categorias que concentram a maior parte das perdas.
- Análise de mensalidade e tempo de permanência por meio de gráficos de dispersão.
- Inclusão de dados históricos para acompanhar a evolução do churn ao longo do tempo.
- Incorporação de informações sobre motivos de cancelamento, reclamações e histórico de atendimento.
- Avaliação da efetividade de promoções e programas de fidelização.
- Desenvolvimento de modelos preditivos para identificação de clientes com maior probabilidade de cancelamento.

## 📝 Considerações Finais

O projeto demonstra como ferramentas de Business Intelligence podem transformar dados operacionais em informações relevantes para a tomada de decisão.

Além da construção de indicadores e visualizações, a análise permitiu identificar padrões de cancelamento, levantar hipóteses sobre o comportamento dos clientes e apontar oportunidades de melhoria nas estratégias de retenção.

O trabalho reforçou a importância de uma análise orientada ao negócio, na qual os dados não apenas apresentam resultados, mas também ajudam a direcionar investigações e decisões estratégicas.