# CMA — Centro Inteligente de Monitoramento de Ativos Rodoviários

**Challenge 2026 — Motiva + FIAP | Sprint 1: pesquisa e documentação**

## Equipe

**Nome da equipe:** `CMA`

| Integrante | RM | Responsabilidade na Sprint 1 |
|---|---|---|
| Julia de Oliveira Silva | [RM] | 
| Maria Eduarda Fernandes Guimarães | [RM] | 
| Maria Fernanda Barbosa Firmo | [RM] | 
| Eduardo Henrique Campos Silva | [RM] | 
| Pedro Henrique Monteiro Scabio | [RM] | 

## 1. Descrição do problema e contexto

A Motiva opera rodovias e sistemas de mobilidade no Brasil que dependem de equipamentos instalados ao longo das vias para manter a segurança dos motoristas e a fluidez do tráfego. Entre os principais ativos estão câmeras de monitoramento (CFTV), painéis de mensagens variáveis (PMV), sistemas de análise de tráfego (SAT), estações meteorológicas (SCA) e telefones de emergência (Callbox).

Esses equipamentos geram registros técnicos, alarmes e históricos de manutenção o tempo todo. O problema é que essas informações costumam ficar espalhadas em sistemas diferentes e planilhas separadas, o que atrapalha a equipe na hora de saber o que realmente precisa de atenção. Com isso, acontecem duas situações problemáticas:

- equipamentos que disparam vários alarmes leves acabam tomando tempo sem oferecer risco real;
- outros, que parecem normais, vão se desgastando aos poucos até parar em um momento crítico.

O **Centro Inteligente de Monitoramento de Ativos (CMA)** entra para reunir esses dados, acompanhar a saúde real de cada ativo e ajudar a definir prioridades de manutenção com base no risco operacional.

**Pergunta central do Challenge:** como transformar dados de condição de ativos rodoviários em decisões de manutenção preditiva, rastreáveis e orientadas por risco?

**Nossa resposta, em uma frase:** cada ativo recebe um Índice de Saúde (0 a 100) calculado a partir de telemetria e histórico; o índice, o estado atual e a criticidade do trecho alimentam uma matriz de decisão que gera uma fila de manutenção ordenada por prioridade (P1 a P4), com todas as decisões registradas para auditoria.

> Esta Sprint é de pesquisa e documentação. Todos os dados apresentados (equipamentos, índices e séries) são **simulados** e servem para testar os critérios propostos.

---

## 2. Frente 1 — Contexto e problema

### 2.1. Equipamentos e sua contribuição para a segurança e a continuidade

| Equipamento | Função na operação |
|---|---|
| **CFTV** (câmeras) | Permite que o Centro de Controle Operacional (CCO) acompanhe a pista em tempo real para identificar acidentes, veículos parados ou obstáculos. |
| **PMV** (painéis de mensagens variáveis) | Exibe avisos aos motoristas sobre obras, congestionamentos, desvios e condições climáticas. |
| **SAT** (análise de tráfego) | Conta veículos, mede a velocidade média e classifica o fluxo para apoiar a gestão da via. |
| **SCA** (estações meteorológicas) | Registra chuva, vento, visibilidade e condições do pavimento para antecipar riscos climáticos. |
| **Callbox** (telefones de emergência) | Garante contato direto do usuário com o socorro, principalmente em trechos sem sinal de celular. |

### 2.2. Falhas, sinais de alerta e impactos

Como ficam expostos o dia inteiro a sol, chuva, poeira, vibração e descargas elétricas (além do risco de furto de cabos ou vandalismo), esses ativos sofrem falhas recorrentes. As mais comuns são perda de comunicação de rede, queda ou oscilação de energia, superaquecimento, desgaste de componentes eletrônicos e descalibração de sensores.

**Sinais que antecedem a parada total:** queda no tempo de operação online, reinicializações frequentes, perda de pacotes na rede, aumento fora do comum na temperatura interna e muito tempo sem inspeção.

**Impactos de uma indisponibilidade:** surgem pontos cegos no trecho, o socorro demora mais para chegar, os motoristas ficam sem avisos na pista e a concessionária perde dados importantes de tráfego e de desempenho contratual.

### 2.3. Manutenção corretiva, preventiva e preditiva

| Tipo | Quando age | Vantagem | Limitação |
|---|---|---|---|
| **Corretiva** | Só depois que o equipamento quebrou. | Não exige planejamento prévio. | Gera gastos maiores com deslocamento emergencial e deixa a via descoberta de surpresa. |
| **Preventiva** | Segue um calendário fixo (revisões periódicas). | Ajuda a evitar algumas panes. | Pode desperdiçar tempo revisando ativos saudáveis ou chegar tarde em um equipamento que se desgastou mais rápido. |
| **Preditiva** | Usa dados reais de funcionamento para agir antes da falha. | Acompanha a degradação de perto, reduz paradas inesperadas e envia as equipes primeiro aos pontos de maior risco. | Exige organização e monitoramento constante. |

O CMA adota a abordagem **preditiva**: o acompanhamento contínuo das condições dos ativos substitui o calendário rígido por decisões baseadas em evidência.

### 2.4. Opção A — Análise detalhada de três equipamentos (CFTV, PMV e SAT)

Os três equipamentos se complementam: cobrem a visualização da pista, a comunicação com quem está dirigindo e a medição do fluxo de veículos.

#### CFTV (câmeras de monitoramento)

- **Função:** monitorar pontos estratégicos (acessos, viadutos, praças de pedágio e trechos com mais ocorrências), ajudando o CCO a acionar guinchos e ambulâncias mais rápido.
- **Problemas frequentes:** queda de sinal de vídeo ou rede, falha na fonte de energia, travamento do movimento da câmera, sujeira ou condensação na lente e superaquecimento.
- **Dados a monitorar:** percentual de tempo online, perda de pacotes de rede, quantidade de reinicializações, temperatura interna e tempo desde a última revisão.
- **Consequência da falha:** o trecho vira um ponto cego, o que atrasa o atendimento a acidentes e aumenta a chance de novas colisões.

#### PMV (painel de mensagens variáveis)

- **Função:** orientar os motoristas em tempo real sobre filas, obras, neblina ou desvios.
- **Problemas frequentes:** queima de módulos de LED (texto ilegível), perda de conexão com o CCO (painel travado com mensagem antiga), superaquecimento do gabinete e quedas de energia.
- **Dados a monitorar:** status de comunicação, integridade dos módulos de LED, temperatura interna, tensão elétrica e registros de erro ao atualizar mensagens.
- **Consequência da falha:** os condutores não conseguem reduzir a velocidade a tempo, aumentando o risco de colisões traseiras e congestionamentos maiores.

#### SAT (sistema de análise de tráfego)

- **Função:** contabilizar veículos, identificar categorias (leves e pesados) e medir a velocidade média do fluxo.
- **Problemas frequentes:** desgaste ou rompimento dos laços indutivos no asfalto, descalibração dos sensores, falhas na fonte de energia e interrupção no envio de dados ao servidor.
- **Dados a monitorar:** taxa de leituras válidas por hora, quedas bruscas ou contagem zerada fora do padrão, falhas de envio, alarmes de leitura incorreta e tempo desde a última calibração.
- **Consequência da falha:** prejudica a detecção de lentidão na via, o planejamento em feriados ou horários de pico e o fechamento dos relatórios exigidos na concessão.

---

## 3. Frente 2 — Base técnica e organização dos dados

### 3.1. Cadastro e histórico dos equipamentos

O CMA estrutura cada equipamento como um registro único (objeto/dicionário), reunindo dados cadastrais estáticos e variáveis dinâmicas de telemetria e histórico.

| Categoria | Atributo | Tipo de dado | Descrição e finalidade no CMA |
|---|---|---|---|
| Identificação | `id_ativo` | String | Código único patrimonial/operacional (ex.: `CFTV-SP01-042`). |
| Identificação | `tipo` | String | Categoria do equipamento (`CFTV`, `PMV`, `SAT`, `SCA`, `Callbox`). |
| Localização | `rodovia_km` | String | Rodovia, quilômetro exato e sentido da via (ex.: `BR-116 KM 234 Norte`). |
| Localização | `coordenadas` | Tupla (Float) | Latitude e longitude para visualização no mapa do painel. |
| Criticidade | `peso_criticidade` | Int (1 a 3) | Impacto operacional do ponto: 1 (Baixa), 2 (Média) ou 3 (Alta — túneis, serras, pedágios). |
| Condição | `status_operacional` | String | Estado atual reportado pelo equipamento (`Online`, `Degradado`, `Offline`). |
| Telemetria | `uptime_30d` | Float (%) | Disponibilidade online nos últimos 30 dias. |
| Telemetria | `temp_interna` | Float (°C) | Temperatura interna atual medida no gabinete ou câmera. |
| Telemetria | `alarmes_leves_7d` | Int | Alertas não impeditivos (oscilação breve, perda pontual de pacotes) em 7 dias. |
| Telemetria | `alarmes_criticos_7d` | Int | Falhas graves (perda de vídeo, falha de módulo LED, leitura zerada) em 7 dias. |
| Histórico | `dias_sem_manutencao` | Int | Dias corridos desde a última inspeção preventiva ou calibração. |
| Histórico | `historico_ocorrencias` | Lista [Dict] | Registro cronológico de falhas anteriores, peças substituídas e equipes técnicas. |
| Indicador | `indice_saude` | Float (0–100) | Nota calculada pelo modelo matemático do CMA. |

### 3.2. Organização, busca e ordenação

| Necessidade | Estrutura / algoritmo | Complexidade | Justificativa |
|---|---|---|---|
| Acessar um ativo pelo identificador | Tabela hash (dicionário) com `id_ativo` como chave | O(1) | Acesso direto quando chega telemetria ou quando o operador consulta um ativo, sem percorrer toda a base. |
| Filtrar (ex.: todos os PMVs de um trecho; ativos de criticidade alta) | Listas com varredura sequencial e filtros condicionais | O(n) | Gera sublistas dinâmicas para o painel. |
| Montar a fila de manutenção | Ordenação eficiente em múltiplos níveis | O(n log n) | Ver critério completo abaixo. |

**Critério de ordenação da fila (versão consolidada):** primeiro pela **prioridade** (P1 antes de P2, P3 e P4, definida na seção 6); em seguida pelo **menor Índice de Saúde**; em caso de empate, pela **maior criticidade**; empates restantes, pela ordem de registro. Casos sem dados válidos vão para uma fila de verificação separada.

> Nota de integração: a versão original da Frente 2 ordenava apenas por índice e criticidade. Atualizamos o critério para incluir a prioridade como primeiro nível, conforme proposto na Frente 3.

### 3.3. Algoritmos, condicionais, repetições e funções

- **Laços (`for`/`while`)** percorrem os ativos a cada janela de leitura.
- **Condicionais (`if/elif/else`)** avaliam limites físicos (por exemplo, superaquecimento acima de 55 °C em CFTV ou leitura zerada em horário de pico no SAT) e separam ruído de alarmes leves de falhas reais.
- **Funções modulares** isolam cada etapa: validar registro, calcular penalidades, calcular o índice, classificar, priorizar e ordenar.

### 3.4. Opção C — Modelagem do Índice de Saúde (IS)

O IS traduz várias variáveis técnicas em uma métrica única e comparável entre CFTV, PMV e SAT, em escala de 0 a 100 (100 = operação ideal; 0 = falha total). O cálculo parte de 100 pontos e subtrai quatro penalidades, multiplicadas pelo Fator de Criticidade (FC).

| Penalidade | Peso (máx.) | Fórmula |
|---|---|---|
| Indisponibilidade (P_uptime) | 35 pts | `(100 − uptime_30d) × 0,35` |
| Severidade de alarmes (P_alarmes) | 30 pts | `mín(30; alarmes_leves_7d × 0,5 + alarmes_criticos_7d × 6,0)` |
| Estresse térmico (P_temp) | 20 pts | Sem penalidade até 40 °C; acima disso: `mín(20; ((T − 40) / 25) × 20)` |
| Tempo sem manutenção (P_manut) | 15 pts | Sem penalidade até 180 dias; acima disso: `mín(15; ((D − 180) / 180) × 15)` |

```
P_total = P_uptime + P_alarmes + P_temp + P_manut
IS = máx(0; 100 − (P_total × FC))
```

**Fator de Criticidade (FC):** 1,00 (baixa), 1,10 (média) e 1,20 (alta).

**Por que essas escolhas:** alarmes críticos pesam 12 vezes mais que os leves (6,0 contra 0,5) para que ruído operacional não domine o índice; a penalidade térmica e a de manutenção só começam após limites razoáveis (40 °C e 180 dias), evitando punir ativos em condição normal; o FC faz um mesmo desgaste pesar mais em pontos de maior impacto (serra, túnel, pedágio). Os pesos e limites são propostas iniciais para a simulação e serão calibrados na Sprint 02.

#### Aplicação em três equipamentos simulados

| Dado | CFTV-014 | PMV-008 | SAT-021 |
|---|---:|---:|---:|
| Criticidade (FC) | Baixa (1,00) | Alta (1,20) | Alta (1,20) |
| `uptime_30d` | 99,0 % | 94,0 % | 70,0 % |
| Alarmes leves / críticos (7 dias) | 6 / 0 | 4 / 1 | 8 / 4 |
| Temperatura interna | 38 °C | 50 °C | 60 °C |
| Dias sem manutenção | 90 | 240 | 300 |
| P_uptime | 0,35 | 2,10 | 10,50 |
| P_alarmes | 3,00 | 8,00 | 28,00 |
| P_temp | 0,00 | 8,00 | 16,00 |
| P_manut | 0,00 | 5,00 | 10,00 |
| **P_total** | **3,35** | **23,10** | **64,50** |
| **IS final** | **96,65** | **72,28** | **22,60** |

- **CFTV-014** (acesso secundário): mesmo com 6 alertas leves, o ativo segue saudável e evita deslocamento desnecessário.
- **PMV-008** (trecho de serra com neblina): degradação silenciosa; o índice permite agendar revisão antes do apagão do painel. Cálculo: 100 − 23,10 × 1,20 = 72,28.
- **SAT-021** (entroncamento de alto fluxo): condição crítica; 100 − 64,50 × 1,20 = 22,60, e o equipamento assume o topo da fila.

---

## 4. Frente 3 — Arquitetura e inteligência de decisão

### 4.1. Camadas e funcionalidades do CMA

O CMA é estruturado em cinco camadas para transformar dados brutos de campo em decisões rastreáveis:

1. **Coleta e aquisição de dados:** recebe telemetria, logs de status, alarmes e registros de manutenção de CFTV, PMV, SAT, SCA e Callbox, além de cadastros e ordens de serviço legadas.
2. **Ingestão e padronização:** valida formatos, trata campos ausentes ou inconsistentes, normaliza unidades (°C, %, timestamps, coordenadas) e associa cada leitura ao `id_ativo`.
3. **Armazenamento e estruturação:** mantém o cadastro do ativo, as séries temporais de telemetria e o histórico de ocorrências e intervenções.
4. **Diagnóstico, inteligência e priorização:** calcula o Índice de Saúde, aplica as regras de classificação e risco, estima tendências de degradação e ordena a fila de manutenção.
5. **Apresentação e decisão (painel operacional):** exibe a visão consolidada para gestores e operadores do CCO.

### 4.2. Como o CMA combina condição, risco de falha e criticidade

| Dimensão | O que representa | Como é medida |
|---|---|---|
| **Condição atual** | Estado presente do ativo | Status operacional, Índice de Saúde e sinais físicos/de rede (temperatura, alarmes, tempo sem manutenção). |
| **Risco de falha** | Probabilidade e velocidade de degradação | Recorrência de ocorrências, proximidade de limites críticos e inclinação de queda do índice ao longo do tempo. |
| **Criticidade operacional** | Impacto de uma indisponibilidade | Contexto da via (túneis, serras, pedágios, neblina, alto volume de tráfego). |

**Lógica resultante:** um PMV em degradação moderada em trecho de serra com neblina sobe de prioridade antes de um equipamento de baixa criticidade com alarmes leves pontuais. A recomendação depende do impacto real que uma indisponibilidade causaria, e não de um alarme isolado.

### 4.3. Opção C — Arquitetura da solução

![Arquitetura em cinco camadas do CMA](images/arquitetura_cma.png)

*Figura 1 — Arquitetura em cinco camadas do CMA (arquivo: `images/arquitetura_cma.png`).*

| Componente / camada | Responsabilidade | Entradas e saídas |
|---|---|---|
| **Fontes de dados em campo e sistemas legados** | Gerar telemetria, alarmes, registros de disponibilidade e históricos de manutenção. | **Entrada:** leituras de sensores, eventos de rede e ordens de serviço. **Saída:** pacotes de telemetria e registros históricos. |
| **Ingestão e normalização** | Padronizar formatos, validar tipos, filtrar ruídos óbvios de comunicação e enriquecer registros com metadados do ativo. | **Entrada:** dados brutos heterogêneos. **Saída:** eventos padronizados prontos para persistência e análise. |
| **Repositório estruturado de ativos e histórico** | Armazenar cadastro, medições recentes e histórico de manutenções. | **Entrada:** registros normalizados e atualizações de status/OS. **Saída:** consultas por ID, filtros por trecho/tipo e séries históricas. |
| **Motor de saúde, risco e tendências** | Calcular o IS, avaliar regras de classificação, projetar tendências e gerar a fila priorizada. | **Entrada:** telemetria, histórico e criticidade. **Saída:** pontuação de saúde, nível de severidade e ação recomendada. |
| **Painel operacional (CCO / gestão)** | Visualizar a malha, acompanhar tendências, comparar ativos e apoiar o despacho de equipes. | **Entrada:** indicadores calculados, alertas e geolocalização. **Saída:** decisões de inspeção, manutenção preventiva ou intervenção urgente. |

**Fluxo ponta a ponta:** equipamentos e sistemas enviam dados → a ingestão valida e padroniza → o armazenamento centraliza cadastro, telemetria e ocorrências → o motor calcula saúde, risco e prioridade → o painel exibe os resultados aos gestores.

**Justificativas técnicas:**

- *Camadas desacopladas:* separar coleta, armazenamento, diagnóstico e visualização permite incluir novos sensores ou modelos preditivos na Sprint 02 sem reestruturar a interface.
- *Mapa + tendências + ranking juntos:* um mapa isolado esconde a velocidade de degradação; um gráfico isolado dificulta localizar o trecho. Combinados, mostram onde está o problema, como ele evolui e qual ativo atender primeiro.
- *Rastreabilidade:* toda recomendação pode ser auditada até a telemetria, a criticidade e o histórico que originaram a pontuação.

---

## 5. Dados e indicadores de acompanhamento

**Dados (por ativo):** identificação, tipo, localização e coordenadas, criticidade, status operacional, disponibilidade em 30 dias, temperatura interna, alarmes leves e críticos em 7 dias, dias sem manutenção e histórico de ocorrências (detalhados na seção 3.1).

**Indicadores principais:**

| Indicador | Definição | Uso |
|---|---|---|
| **Índice de Saúde (IS)** | Nota de 0 a 100 (seção 3.4). | Classificar a condição e comparar ativos. |
| **Condição** | Normal, Atenção ou Crítico (seção 6.1). | Sinalização no painel. |
| **Prioridade** | P1 a P4 (seção 6.2). | Ordenar a fila de manutenção. |
| **Tendência do IS** | Inclinação (pontos por semana) da regressão linear (seção 8.2). | Antecipar a entrada em condição crítica. |
| **Disponibilidade, temperatura, alarmes** | Variáveis de telemetria que compõem o IS. | Diagnosticar a causa da degradação. |

---

## 6. Regras de diagnóstico, classificação e priorização

*(Frente 3, Opção A.)* O IS já incorpora o Fator de Criticidade; por isso, **não é multiplicado novamente** por ele. A criticidade volta a atuar apenas na matriz, para escolher a urgência da resposta: o índice ajusta a sensibilidade do diagnóstico e a matriz ajusta a urgência. Essa dupla influência é intencional e deverá ser avaliada na validação.

### 6.1. Classificação da condição

| Índice de Saúde | Condição | Interpretação |
|---|---|---|
| 80 ≤ IS ≤ 100 | **Normal** | Condição satisfatória, sem evidência relevante de degradação. |
| 50 ≤ IS < 80 | **Atenção** | Sinais de degradação que justificam investigação. |
| 0 ≤ IS < 50 | **Crítico** | Degradação elevada, exigindo intervenção prioritária. |

Os limites de 80 e 50 são **critérios iniciais propostos para a simulação, não parâmetros oficiais da Motiva**. Eles separam os três cenários simulados e serão calibrados com históricos de falhas e avaliação técnica na Sprint 02.

**Verificações antes da classificação:**

- O sistema confere a validade e a atualidade dos dados (IS entre 0 e 100, criticidade entre 1 e 3, estado operacional reconhecido). Dados ausentes, inválidos ou desatualizados geram **alerta de verificação**, sem atribuir artificialmente a condição Normal.
- **Falha grave atual confirmada ou estado Offline confirmado** determina condição Crítica e atendimento imediato (P1), independentemente do IS.
- **Estado Degradado confirmado** eleva uma condição Normal para Atenção, sem reduzir uma condição Crítica.
- Alarmes críticos *históricos*, isoladamente, não acionam a exceção, pois já compõem o IS.

### 6.2. Matriz de priorização (condição × criticidade)

| Condição | Baixa (1) | Média (2) | Alta (3) |
|---|---|---|---|
| Normal | P4 — Monitorar | P4 — Monitorar | P4 — Monitorar |
| Atenção | P3 — Inspecionar | P2 — Programar manutenção | P2 — Programar manutenção |
| Crítico | P2 — Programar manutenção urgente | P1 — Priorizar atendimento | P1 — Priorizar atendimento |

P1 é a maior urgência; P4, a menor.

| Ação | Significado |
|---|---|
| Monitorar | Acompanhar a telemetria. |
| Inspecionar | Investigar a causa da degradação. |
| Programar manutenção | Reservar recursos e definir uma janela de intervenção. |
| Priorizar atendimento | Encaminhar imediatamente o caso à equipe operacional. |

Os prazos e as medidas de segurança de cada caso são definidos pela equipe técnica.

### 6.3. Exemplos de aplicação

| Ativo | IS | Criticidade | Condição | Recomendação |
|---|---:|---|---|---|
| CFTV-014 | 96,65 | Baixa | Normal | P4 — Monitorar continuamente |
| PMV-008 | 72,28 | Alta | Atenção | P2 — Programar manutenção |
| SAT-021 | 22,60 | Alta | Crítico | P1 — Priorizar atendimento |

- **CFTV-014:** disponibilidade de 99 % e seis alarmes leves, sem críticos; monitorar é mais adequado que deslocar equipe.
- **PMV-008:** falha parcial de LED no histórico, 50 °C e 240 dias sem manutenção; revisar módulos, ventilação e funcionamento do painel no trecho de serra.
- **SAT-021:** disponibilidade de 70 %, quatro alarmes críticos, 60 °C e 300 dias sem calibração; investigar sensores e comunicação com prioridade.

**Ordem da fila resultante:** SAT-021 → PMV-008 → CFTV-014. Os estados operacionais atuais não foram definidos nos exemplos; a tabela assume ausência de exceção operacional confirmada.

### 6.4. Fluxograma de decisão

![Fluxograma de diagnóstico e priorização do CMA](images/fluxograma_decisao.png)

*Figura 2 — Fluxograma de diagnóstico e priorização (arquivo: `images/fluxograma_decisao.png`).*

Para garantir rastreabilidade, cada decisão armazena: identificação do ativo, data e hora, valores de entrada, IS, criticidade, regra aplicada, versão dos critérios e ação recomendada.

---

## 7. Painel operacional: funcionalidades e visualizações

O painel é pensado para leitura rápida no CCO e para acompanhamento gerencial, integrando visão espacial, evolução temporal e priorização.

| Visualização | O que mostra | Para que serve |
|---|---|---|
| **Mapa georreferenciado da rodovia** | Ativos plotados por latitude/longitude e quilometragem; cores por condição (verde = Normal, âmbar = Atenção, vermelho = Crítico) e ícones por tipo (CFTV, PMV, SAT, SCA, Callbox). Ao selecionar um ponto: `id_ativo`, IS atual, último alarme, dias sem manutenção e ação recomendada. | Localizar rapidamente onde estão os problemas. |
| **Gráficos de tendências** | Evolução do IS e de variáveis críticas (temperatura, disponibilidade, recorrência de alarmes) ao longo de dias e semanas. | Identificar degradação gradual antes da parada total. |
| **Comparação de índices de saúde** | Barras e rankings entre ativos da mesma categoria (ex.: PMVs) e entre trechos de criticidades diferentes. | Destacar os ativos mais distantes do ideal (100). |
| **Fila lateral de prioridades** | Ativos ordenados por prioridade, menor IS e maior criticidade, com a ação recomendada (monitorar, inspecionar, programar manutenção ou atendimento imediato). | Agilizar o despacho das equipes de campo. |

---

## 8. Análise computacional e Inteligência Artificial

### 8.1. Papel da análise computacional

A análise computacional automatiza a validação dos registros, o cálculo do IS, a classificação e a ordenação dos ativos. Funções separam cada etapa; condicionais aplicam as regras; laços percorrem os equipamentos; dicionários permitem consultar ativos pelo identificador; listas organizam históricos e recomendações. Essa abordagem baseada em regras é **determinística e explicável**, mas não constitui, por si só, um modelo de aprendizado de máquina.

### 8.2. Regressão linear simples na manutenção preditiva

Como evolução para a Sprint 02, a regressão linear simples estimará a tendência do IS ao longo do tempo:

- **x** (variável independente): semanas desde o início do acompanhamento;
- **y** (variável dependente): IS observado;
- **modelo:** reta ŷ = a + b·x ajustada por mínimos quadrados, em que *a* é o intercepto e *b* é a variação estimada do índice por semana.

**Exemplo didático (simulado) para o PMV-008**, com a última observação igual ao índice da Frente 2:

| Semana (x) | IS observado (y) |
|---:|---:|
| 0 | 88,28 |
| 1 | 84,28 |
| 2 | 80,28 |
| 3 | 76,28 |
| 4 | 72,28 |

A reta ajustada é **ŷ = 88,28 − 4x**: queda estimada de 4 pontos por semana. Na semana 5, a previsão é 68,28; na semana 10, 48,28, abaixo do limite crítico de 50. O cruzamento teórico ocorre em x = (88,28 − 50)/4 ≈ 9,57 semanas desde o início, ou cerca de 5,57 semanas após a última observação. Isso permite recomendar revisão **antes** da entrada em condição Crítica, sem esperar a falha.

> A série foi construída apenas para demonstrar o cálculo; não representa histórico real nem comprova a capacidade preditiva do modelo.

### 8.3. Limitações e validação

- A regressão estima tendências, **não** a probabilidade de falha nem a data exata de uma pane.
- Mudanças de ambiente, manutenções e falhas súbitas podem invalidar a tendência linear.
- Previsões fora da escala de 0 a 100 não devem ser interpretadas literalmente.
- Na Sprint 02: coletar séries suficientes, separar treino e avaliação em ordem temporal, medir erros (por exemplo, erro absoluto médio), comparar com uma previsão simples de referência e reavaliar o modelo após intervenções.
- **Alertas atuais e avaliação humana prevalecem sobre previsões.** A IA é apoio à decisão, não autorização automática de intervenção.

---

## 9. Plano para a Sprint 02

### 9.1. Objetivo

Transformar a proposta documentada em um **protótipo funcional do CMA** que rode sobre dados simulados: cadastrar ativos, calcular o IS, classificar, priorizar, prever tendências e exibir tudo em um painel.

### 9.2. Funcionalidades a desenvolver

| # | Funcionalidade | Descrição | Origem na Sprint 1 |
|---|---|---|---|
| F1 | **Gerador de dados simulados** | Cria ao menos 30 ativos (CFTV, PMV, SAT, SCA, Callbox) em cenários normal, de atenção e crítico, com 12 semanas de histórico. | Frente 2 |
| F2 | **Cadastro e consulta de ativos** | Estrutura de registros com busca por `id_ativo`, filtros por tipo/trecho/criticidade e atualização de telemetria. | Seção 3.1–3.2 |
| F3 | **Validação dos dados** | Verifica faixas, tipos e atualidade; envia registros inválidos à fila de verificação. | Seção 6.1 |
| F4 | **Cálculo do Índice de Saúde** | Implementa a fórmula do IS e valida contra os três exemplos (96,65 / 72,28 / 22,60). | Seção 3.4 |
| F5 | **Classificação e priorização** | Condição (Normal/Atenção/Crítico), exceções de falha grave/Offline, matriz P1–P4 e fila ordenada. | Seção 6 |
| F6 | **Registro de decisões (rastreabilidade)** | Grava ativo, data/hora, entradas, IS, regra aplicada, versão dos critérios e ação. | Seção 6.4 |
| F7 | **Tendência por regressão linear** | Calcula inclinação do IS, previsão e semanas até o limite de 50; mede erro. | Seção 8.2–8.3 |
| F8 | **Painel operacional** | Mapa com cores por condição, gráficos de tendência, ranking de IS e fila de prioridades. | Seção 7 |
| F9 | **Testes e validação** | Testes automatizados das regras; calibração dos limites de 80/50 e dos pesos do IS com os dados simulados. | Seções 3.4, 6.1 |

### 9.3. Sequência de implementação

| Etapa | Entregas | Dependências |
|---|---|---|
| **1. Base de dados** | F1 (gerador) e F2 (cadastro/consulta) | — |
| **2. Núcleo de cálculo** | F3 (validação) e F4 (IS), com testes dos três exemplos | Etapa 1 |
| **3. Decisão** | F5 (classificação e matriz) e F6 (registro de decisões) | Etapa 2 |
| **4. Análise preditiva** | F7 (regressão linear e métricas de erro) | Etapas 1 e 2 |
| **5. Painel** | F8 (mapa, gráficos, ranking e fila) | Etapas 3 e 4 |
| **6. Validação e documentação** | F9, calibração, README atualizado e demonstração | Todas |

A ordem prioriza o que os demais itens consomem: sem dados e sem IS correto, as regras e o painel não podem ser testados. O painel vem por último porque depende de todas as saídas calculadas.

### 9.4. Tecnologias escolhidas

| Necessidade | Tecnologia | Justificativa |
|---|---|---|
| Linguagem | **Python 3** | Indicada nas referências técnicas do Challenge e adequada a dados, regras e regressão. |
| Manipulação de dados | **pandas** e **NumPy** | Filtros, agrupamentos, ordenação e séries temporais com pouco código. |
| Regressão linear | **scikit-learn** (ou NumPy `polyfit`) | Ajuste e métricas (como erro absoluto médio) prontos, com resultado verificável contra o exemplo manual. |
| Persistência | **SQLite** (alternativa: arquivos CSV/JSON) | Banco leve, sem servidor, com histórico consultável. |
| Painel | **Streamlit** + **Plotly** + **Folium/pydeck** (mapa) | Painel interativo em Python, sem desenvolver front-end separado. |
| Testes | **pytest** | Garante que as regras e o IS sigam os exemplos documentados. |
| Versionamento | **Git/GitHub** | Repositório da equipe, com histórico de contribuições. |

> As tecnologias são propostas iniciais e podem ser ajustadas conforme o conteúdo visto em aula e a experiência da equipe.

### 9.5. Divisão de trabalho sugerida

| Integrante | Foco na Sprint 02 |
|---|---|
| Pessoa 1 | F1 — gerador de dados simulados e cenários |
| Pessoa 2 | F2, F3 e F4 — cadastro, validação e Índice de Saúde |
| Pessoa 3 | F5 e F6 — regras, matriz e registro de decisões |
| Pessoa 4 | F8 — painel (mapa, gráficos, ranking e fila) |
| Pessoa 5 | F7 e F9 — regressão, testes, integração e documentação |

### 9.6. Riscos e como tratá-los

| Risco | Tratamento |
|---|---|
| Limites e pesos propostos não refletirem a realidade da Motiva | Tratá-los como parâmetros configuráveis e calibrá-los em F9. |
| Dados simulados pouco realistas | Gerar cenários coerentes com cada tipo de equipamento e revisar com a equipe. |
| Regressão linear não descrever falhas súbitas | Manter alertas atuais prevalecendo sobre previsões (seção 8.3). |
| Prazo | Priorizar F1–F5 e F8 como núcleo; F7 e F9 entram à medida que o núcleo estiver estável. |

---

## 10. Opções de aprofundamento escolhidas

| Frente | Opção | Onde está no documento |
|---|---|---|
| Frente 1 | **A** — Análise de equipamentos rodoviários | Seção 2.4 |
| Frente 2 | **C** — Modelagem de indicadores (Índice de Saúde) | Seção 3.4 |
| Frente 3 | **A** — Regras de diagnóstico e priorização | Seção 6 |
| Frente 3 | **B** — Tendências e previsão (regressão linear), como complemento | Seção 8.2–8.3 |
| Frente 3 | **C** — Arquitetura da solução | Seção 4.3 |

---

## 11. Uso de Inteligência Artificial neste trabalho

Ferramentas de IA foram usadas como apoio para estruturar o raciocínio, propor critérios e revisar textos, conforme permitido pelo enunciado. As propostas (limites, matriz, pesos do índice e série de regressão) são **critérios iniciais para discussão e validação pela equipe**, e nenhum limite é apresentado como norma oficial da Motiva. Os integrantes devem ser capazes de explicar e justificar cada decisão.

---

## 12. Fontes consultadas

> **Atenção, equipe:** antes da entrega, conferir cada referência abaixo (edição, ano, título completo e, quando houver, link de acesso). Os documentos da DNIT e da ANTT foram citados nas partes individuais sem título exato nem endereço; é necessário localizá-los e completá-los.

- FIAP; MOTIVA. *Challenge 2026 — Motiva + FIAP: enunciado da Sprint 1.* Material fornecido à equipe, 2026.
- ABNT. *NBR 5462: Confiabilidade e mantenabilidade.* Rio de Janeiro: ABNT, 1994.
- ISO. *ISO 17359: Condition monitoring and diagnostics of machines — General guidelines.* Genebra: ISO, 2018.
- DNIT. *Diretrizes técnicas de Sistemas Inteligentes de Transporte (ITS) em rodovias.* Brasília: DNIT. `[completar título oficial, ano e link]`
- ANTT. *Parâmetros de desempenho e infraestrutura operacional de rodovias federais concedidas.* Brasília: ANTT. `[completar título oficial, ano e link]`
- CORMEN, Thomas H. et al. *Algoritmos: Teoria e Prática.* 3. ed. Rio de Janeiro: Elsevier, 2012.
- DOWNEY, Allen B. *Pense em Python: Pense Como um Cientista da Computação.* São Paulo: Novatec, 2016.
