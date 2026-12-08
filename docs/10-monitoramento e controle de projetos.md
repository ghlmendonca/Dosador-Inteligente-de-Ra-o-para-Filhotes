# Monitoramento e Controle do Projeto — Petdose

**Projeto:** Petdose — Dosador Inteligente de Ração para Filhotes  
**Arquivo:** `docs/10-monitoramento-e-controle.md`  
**Equipe:** Gilmar Garcia, Davi Medeiros e Gustavo  
**Gerente do Projeto:** Gilmar Vieira Garcia  
**Data de Corte:** 08/12/2026  
**Versão:** 1.0  

---

## 1. Introdução e Objetivos do Monitoramento

O monitoramento e controle do projeto Petdose têm como objetivo acompanhar o desenvolvimento do dosador inteligente de ração, verificando se as entregas estão sendo realizadas conforme o planejamento inicial, respeitando os prazos, custos, critérios de qualidade e requisitos estabelecidos no Project Charter.

Como o projeto envolve diferentes áreas técnicas — hardware, firmware, software PWA, algoritmos nutricionais e integração IoT — é necessário acompanhar continuamente o desempenho de cada área para identificar possíveis atrasos, custos adicionais, falhas técnicas e riscos que possam comprometer a entrega do protótipo.

Este documento estabelece os procedimentos de acompanhamento e controle do Petdose, utilizando indicadores de desempenho, análise de desvios, fundamentos do Gerenciamento do Valor Agregado (EVM) e elaboração de relatórios de status.

Os principais objetivos são:

- Acompanhar o progresso das entregas previstas na EAP.
- Comparar o cronograma planejado com a execução realizada.
- Monitorar os custos e identificar possíveis desvios orçamentários.
- Avaliar a qualidade do protótipo por meio dos critérios de aceitação definidos.
- Identificar riscos, impedimentos e problemas técnicos.
- Definir ações corretivas e responsáveis pela execução.
- Registrar decisões, evidências e atualizações no GitHub.

---

## 2. Planejamento, Monitoramento e Controle

Embora estejam relacionados, planejamento, monitoramento e controle possuem funções diferentes no gerenciamento do Petdose.

| Processo | Aplicação no Petdose |
| :--- | :--- |
| **Planejamento** | Define as entregas, responsáveis, prazos, orçamento, recursos e critérios de qualidade. |
| **Monitoramento** | Coleta informações sobre tarefas concluídas, gastos, testes, riscos e andamento do protótipo. |
| **Controle** | Analisa os resultados, identifica desvios, define ações corretivas e acompanha sua implementação. |

### 2.1 Ciclo de acompanhamento

O acompanhamento do Petdose seguirá o seguinte fluxo:

**Planejar → Executar → Medir → Comparar → Agir → Atualizar**

1. **Planejar:** utilizar a EAP, o cronograma e o orçamento como referências.
2. **Executar:** desenvolver os módulos de hardware, software e integração.
3. **Medir:** coletar informações sobre entregas, custos e resultados dos testes.
4. **Comparar:** verificar diferenças entre o planejado e o realizado.
5. **Agir:** estabelecer medidas corretivas para os desvios identificados.
6. **Atualizar:** registrar os resultados e atualizar os documentos de acompanhamento.

O monitoramento será realizado semanalmente pela equipe, com consolidação dos resultados pelo gerente do projeto.

---

## 3. Linhas de Base do Projeto

As linhas de base representam as referências utilizadas para comparar o desempenho real do projeto com o planejamento aprovado.

Para o Petdose, serão consideradas as seguintes referências:

| Linha de Base | Referência do Projeto | Finalidade |
| :--- | :--- | :--- |
| **Escopo** | Project Charter e EAP | Verificar se todas as entregas previstas estão sendo desenvolvidas. |
| **Cronograma** | Cronograma de setembro a novembro de 2026 | Acompanhar prazos, atividades e marcos. |
| **Custos** | Planilha de custos CAPEX e OPEX | Comparar orçamento previsto e gastos realizados. |
| **Qualidade** | Plano da Qualidade — versão 1.0 | Verificar precisão, confiabilidade e segurança. |
| **Riscos** | Matriz de Riscos do Project Charter | Acompanhar ameaças e medidas de mitigação. |

- **Data de corte da análise:** 08/12/2026.
- O cronograma aprovado estabelece o encerramento do projeto em **30/11/2026**. Portanto, na data de corte, todos os marcos previstos já possuem datas-limite vencidas.
- Entretanto, a data de vencimento de um marco não comprova, isoladamente, que houve atraso na execução. É necessário consultar os registros de conclusão e as evidências correspondentes.
- Qualquer alteração nas linhas de base deverá ser formalmente registrada e aprovada, preservando o histórico do planejamento original.

---

## 4. Indicadores de Desempenho (KPIs)

Para acompanhar o desempenho do Petdose, serão utilizados indicadores relacionados a prazo, custos, entregas, qualidade e riscos. Cada indicador deverá possuir uma definição, fonte de dados, periodicidade e responsável.

### 4.1 Indicadores de prazo

#### Indicador 1 — Cumprimento de Marcos

Mede a proporção de marcos concluídos dentro do prazo previsto.

**Fórmula:**

$$
\text{Cumprimento de Marcos} =
\left(
\frac{\text{Marcos concluídos no prazo}}
{\text{Total de marcos previstos}}
\right) \times 100
$$

- **Meta:** 100%.
- **Fonte:** cronograma e registros de conclusão dos marcos.
- **Responsável:** Gilmar.

#### Indicador 2 — Desvio de Prazo

Identifica a diferença entre a data planejada e a data efetiva de conclusão.

**Fórmula:**

$$
\text{Desvio de Prazo} =
\text{Data Real} - \text{Data Planejada}
$$

**Interpretação:**

- Resultado positivo: atraso.
- Resultado negativo: antecipação.
- Resultado igual a zero: conclusão no prazo.

- **Fonte:** cronograma atualizado.
- **Responsável:** Gilmar.

### 4.2 Indicadores de custos

#### Indicador 3 — Desvio Orçamentário

Compara os gastos realizados com o orçamento aprovado.

**Fórmula:**

$$
\text{Desvio de Custo} =
\text{Custo Real} - \text{Custo Planejado}
$$

**Interpretação:**

- Resultado positivo: gasto acima do orçamento.
- Resultado negativo: gasto abaixo do orçamento.
- Resultado igual a zero: gasto conforme planejado.

#### Indicador 4 — Consumo do Orçamento

**Fórmula:**

$$
\text{Consumo do Orçamento} =
\left(
\frac{\text{Custo Real}}
{\text{Orçamento Total Aprovado}}
\right) \times 100
$$

- **Meta:** manter os gastos dentro do orçamento aprovado.
- **Fonte:** planilha CAPEX/OPEX, notas fiscais, comprovantes ou estimativas de inventário físico quando não houver recibo.
- **Responsável:** Gilmar, com apoio da equipe.

### 4.3 Indicadores de entregas

#### Indicador 5 — Percentual de Entregas Concluídas

**Fórmula:**

$$
\text{Percentual de Entregas} =
\left(
\frac{\text{Entregas aceitas}}
{\text{Total de entregas previstas}}
\right) \times 100
$$

- **Meta:** 100% das entregas previstas aceitas.
- **Fonte:** EAP, GitHub e documentação técnica.
- **Responsável:** Gilmar.
- **Observação:** uma entrega somente será considerada concluída quando atender aos critérios de aceitação e possuir evidência de execução.

### 4.4 Indicadores de qualidade

#### Indicador 6 — Taxa de Aprovação dos Testes

**Fórmula:**

$$
\text{Taxa de Aprovação} =
\left(
\frac{\text{Testes aprovados}}
{\text{Total de testes executados}}
\right) \times 100
$$

- **Meta:** 100% dos testes obrigatórios aprovados antes da entrega final.
- **Fonte:** Plano da Qualidade e relatórios de testes.
- **Responsáveis:** todos os integrantes, conforme a área técnica.

#### Indicador 7 — Precisão de Dosagem

**Fórmula:**

$$
\text{Erro Percentual} =
\frac{|\text{Massa Real} - \text{Massa Programada}|}
{\text{Massa Programada}} \times 100
$$

- **Meta:** erro máximo de ±5%.
- **Exemplo:** para uma porção programada de 100 g, a quantidade efetivamente dispensada deverá ficar entre 95 g e 105 g.
- **Fonte:** ensaios com balança externa e registros de dispensação.
- **Responsável:** Gilmar.

### 4.5 Indicadores de riscos e impedimentos

#### Indicador 8 — Riscos Críticos Abertos

Quantidade de riscos classificados como críticos que ainda não possuem tratamento concluído.

- **Meta:** nenhum risco crítico sem plano de resposta definido.
- **Fonte:** Matriz de Riscos.
- **Responsável:** Gilmar.

#### Indicador 9 — Impedimentos Ativos

Quantidade de problemas que impedem ou dificultam a execução das atividades.

Cada impedimento deverá possuir:

- Descrição do problema;
- Responsável pela resolução;
- Data de identificação;
- Impacto sobre o projeto;
- Prazo estimado para resolução.

- **Fonte:** Issues do GitHub e reuniões de acompanhamento.
- **Responsável:** toda a equipe.

---

## 5. Gerenciamento do Valor Agregado (EVM)

O Gerenciamento do Valor Agregado (EVM — *Earned Value Management*) é uma técnica utilizada para integrar informações de escopo, prazo e custos. No Petdose, o EVM será utilizado para avaliar se o valor do trabalho efetivamente concluído corresponde ao valor que deveria ter sido entregue até determinada data.

### 5.1 Principais variáveis

| Sigla | Nome | Aplicação no Petdose |
| :--- | :--- | :--- |
| **PV** | *Planned Value* | Valor orçado do trabalho que deveria estar concluído até a data de corte. |
| **EV** | *Earned Value* | Valor orçado correspondente ao trabalho efetivamente concluído e aceito. |
| **AC** | *Actual Cost* | Custo real acumulado para executar o trabalho até a data de corte (ou estimado via inventário na ausência de recibos). |
| **BAC** | *Budget at Completion* | Orçamento total aprovado no término do projeto. |

### 5.2 Fórmulas do EVM

**Desvio de Prazo (SV):**

$$
SV = EV - PV
$$

- SV negativo: trabalho abaixo do planejado.
- SV positivo: trabalho acima do planejado.

**Desvio de Custo (CV):**

$$
CV = EV - AC
$$

- CV negativo: custo acima do valor agregado.
- CV positivo: custo abaixo do valor agregado.

**Índice de Desempenho de Prazo (SPI):**

$$
SPI = \frac{EV}{PV}
$$

- SPI menor que 1: desempenho abaixo do planejado.
- SPI igual a 1: desempenho conforme o planejado.
- SPI maior que 1: desempenho acima do planejado.

**Índice de Desempenho de Custo (CPI):**

$$
CPI = \frac{EV}{AC}
$$

- CPI menor que 1: custo superior ao valor agregado.
- CPI igual a 1: custo conforme o valor agregado.
- CPI maior que 1: custo inferior ao valor agregado.

### 5.3 Aplicação ao Petdose (Base CAPEX com Apuração Estimada)

Com base na planilha de custos **CAPEX** do projeto, os investimentos previstos em componentes, estrutura e instrumentos de teste totalizam entre **R$ 490,00** (cenário mínimo) e **R$ 1.245,00** (cenário máximo), adotando-se o valor médio de **R$ 867,50** como linha de base de referência.

Como o prazo final planejado encerrou-se em **30/11/2026**, na data de corte (**08/12/2026**) 100% do trabalho planejado já deveria ter sido concluído, fazendo com que o **PV acumulado** corresponda ao orçamento de referência.

Diante da **ausência de notas fiscais e recibos originais**, o **Custo Real (AC)** foi apurado por **estimativa baseada no inventário físico e nos preços médios da tabela CAPEX**, e o **EV** abaixo considera simulação de 100% nos pacotes de hardware e testes.

| Pacote de Trabalho | Itens Associados (Planilha CAPEX) | Código EAP | Orçamento CAPEX (Mín – Máx) | PV (Média) | % Concluído *(Simulado)* | EV *(Simulado)* | AC *(Estimado s/ Recibo)* | SV *(EV − PV)* | CV *(EV − AC)* |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Interface PWA** | *Sem custo CAPEX (previsto em OPEX)* | — | R$ 0,00 | R$ 0,00 | A verificar | R$ 0,00 | R$ 0,00 | R$ 0,00 | R$ 0,00 |
| **Hardware e Sistema Mecânico** | ESP32 (R$ 45–90), Célula de carga (R$ 20–45), Módulo HX711 (R$ 10–25), 2× Servo/motorredutor (R$ 70–240), Driver (R$ 15–45), Fonte (R$ 30–70), Proteção elétrica (R$ 20–50), Protoboard (R$ 15–40), Fios/conectores (R$ 20–50), Reservatório (R$ 30–80), Material estrutura (R$ 60–180), Peças calha/comporta (R$ 30–100), Parafusos/suportes (R$ 15–40) | 3.1 a 3.5 | R$ 400,00 – R$ 1.025,00 | R$ 712,50 | 100% *(simulado)* | R$ 712,50 | R$ 712,50 | R$ 0,00 | R$ 0,00 |
| **Algoritmo Nutricional** | *Sem custo CAPEX (previsto em OPEX)* | — | R$ 0,00 | R$ 0,00 | A verificar | R$ 0,00 | R$ 0,00 | R$ 0,00 | R$ 0,00 |
| **Integração IoT** | *Sem custo CAPEX (previsto em OPEX)* | — | R$ 0,00 | R$ 0,00 | A verificar | R$ 0,00 | R$ 0,00 | R$ 0,00 | R$ 0,00 |
| **Testes e Validação** | Multímetro básico (R$ 50–120), Balança de referência (R$ 40–100) | 6.1 e 6.4 | R$ 90,00 – R$ 220,00 | R$ 155,00 | 100% *(simulado)* | R$ 155,00 | R$ 155,00 | R$ 0,00 | R$ 0,00 |
| **Documentação** | *Sem custo CAPEX (previsto em OPEX)* | — | R$ 0,00 | R$ 0,00 | A verificar | R$ 0,00 | R$ 0,00 | R$ 0,00 | R$ 0,00 |
| **TOTAL CAPEX** | **15 itens de aquisição consolidados** | **3.1 – 6.4** | **R$ 490,00 – R$ 1.245,00** | **R$ 867,50** | **100% (CAPEX)** | **R$ 867,50** | **R$ 867,50** | **R$ 0,00** | **R$ 0,00** |

**Índices EVM Resultantes (Cenário CAPEX Estimado):**

- **SPI (Índice de Desempenho de Prazo):**

$$
SPI = \frac{867,50}{867,50} = \mathbf{1,00}
$$

*(Simulação conforme o planejado para a parcela CAPEX.)*

- **CPI (Índice de Desempenho de Custo):**

$$
CPI = \frac{867,50}{867,50} = \mathbf{1,00}
$$

*(Estimado dentro do valor médio CAPEX.)*

**Ressalva Metodológica e Limitações:**

1. Como não há notas fiscais ou recibos disponíveis, os valores de **AC** acima são **estimativas de inventário físico** baseadas no valor médio da planilha CAPEX, não devendo ser tratados como comprovantes contábeis definitivos.
2. Os pacotes **Interface PWA**, **Algoritmo Nutricional**, **Integração IoT** e **Documentação** não possuem itens na tabela CAPEX; seus valores dependem da consolidação da planilha **OPEX** e da valoração do esforço da equipe (28 horas/semana).
3. Caso a equipe recupere extratos bancários, comprovantes de pedidos ou confirme que itens como multímetro/balança foram emprestados em vez de adquiridos, os valores de **AC**, **CV** e **CPI** deverão ser atualizados.

---

## 6. Comparação entre Desempenho Planejado e Realizado

O cronograma original do Petdose estabelece nove marcos principais, distribuídos entre setembro e novembro de 2026. A tabela abaixo apresenta as referências planejadas e a situação atualizada de cada entrega:

| Marco | Entrega Planejada | Data Limite | Situação Real |
| :---: | :--- | :---: | :---: |
| **M1** | Project Charter e EAP aprovados | 14/09/2026 | Concluído |
| **M2** | Componentes adquiridos e firmware base pronto | 30/09/2026 | Não concluído |
| **M3** | PWA funcional | 15/10/2026 | Não concluído |
| **M4** | Estrutura física e circuito montados | 20/10/2026 | Não concluído |
| **M5** | Algoritmo nutricional codificado | 21/10/2026 | Não concluído |
| **M6** | Integração IoT completa | 31/10/2026 | Não concluído |
| **M7** | Testes de dosagem concluídos | 07/11/2026 | Não concluído |
| **M8** | Documentação técnica e manual | 22/11/2026 | Não concluído |
| **M9** | Apresentação final e encerramento | 30/11/2026 | Em processo |

A equipe deverá consultar o repositório GitHub, os registros de reuniões, os documentos técnicos e os resultados de testes para acompanhar a finalização das entregas não concluídas e em processo.

Essa comparação permite identificar atividades concluídas, atrasadas, pendentes ou que necessitam de retrabalho.

---

## 7. Dashboard de Acompanhamento do Petdose

O dashboard será utilizado para apresentar visualmente os principais indicadores de desempenho do projeto.

### 7.1 Painel executivo

**Data de referência:** 08/12/2026.

| Indicador | Meta | Resultado Disponível |
| :--- | :---: | :---: |
| Marcos concluídos no prazo | 100% | Não apurado (1 de 9 concluído; 7 não concluídos; 1 em processo) |
| Entregas aceitas | 100% | Não apurado |
| Consumo do orçamento (CAPEX estimado: R$ 867,50 / faixa R$ 490,00 – R$ 1.245,00) | Até 100% | Estimado em 100% do valor médio CAPEX (sem recibos) |
| Aprovação dos testes | 100% | Não apurado |
| Erro de dosagem | Até ±5% | Não apurado |
| Riscos críticos sem tratamento | 0 | Não apurado |

### 7.2 Indicadores de capacidade da equipe

O planejamento de recursos estabelece a seguinte disponibilidade semanal:

| Integrante | Capacidade Semanal |
| :--- | :---: |
| Gilmar | 10 horas |
| Davi | 10 horas |
| Gustavo | 8 horas |
| **Total** | **28 horas** |

Durante o período de integração, foi identificada uma sobrecarga planejada de Gilmar, que chegaria a **13 horas semanais**, representando **130%** de sua capacidade disponível.

Ações de nivelamento já previstas no planejamento:

- Antecipação da impressão 3D do chassi.
- Delegação de atividades mecânicas auxiliares.
- Utilização de um segundo ESP32 para testes paralelos de comunicação.

Essas medidas deverão ser verificadas nos registros de execução para confirmar sua implementação e eficácia.

### 7.3 Interpretação do dashboard

- Os indicadores deverão ser atualizados semanalmente.
- Quando um indicador apresentar resultado abaixo da meta, a equipe deverá investigar a causa e definir uma ação corretiva.
- O dashboard não deverá apresentar dados estimados como resultados reais sem identificação. Quando houver simulações ou estimativas (como a apuração CAPEX sem recibos), elas deverão estar explicitamente identificadas como tais.

---

## 8. Análise de Desvios e Ações Corretivas

A análise de desvios permitirá identificar problemas que possam comprometer a conclusão do Petdose. As ações propostas abaixo são medidas preventivas e corretivas sugeridas para os riscos e dificuldades previstos no planejamento. Sua execução dependerá da confirmação das condições reais do projeto.

| Desvio ou Problema | Possível Causa | Ação Corretiva | Responsável | Verificação |
| :--- | :--- | :--- | :---: | :--- |
| **Atraso na integração IoT** | Problemas de comunicação entre ESP32 e PWA | Realizar testes isolados de MQTT e revisar a comunicação entre os módulos. | Davi e Gilmar | Teste de comunicação bem-sucedido. |
| **Dosagem acima da tolerância** | Erro de calibração ou falha mecânica | Recalibrar o HX711 e revisar o mecanismo dispensador. | Gilmar | Novo ensaio com 50 dispensações. |
| **Entupimento de ração** | Geometria inadequada da calha ou tamanho dos grãos | Ajustar o fluxo mecânico e testar diferentes tipos de ração. | Gilmar | Testes de repetibilidade. |
| **Gastos acima do orçamento / Ausência de recibos** | Compras adicionais, substituição de componentes ou perda de comprovantes | Revisar CAPEX/OPEX, cruzar extratos/pedidos e levantar inventário físico. | Gilmar | Comparação entre orçamento, inventário e gastos. |
| **Falha na operação offline** | Agendamento não persistido corretamente no ESP32 | Revisar armazenamento NVS e executar testes sem Wi-Fi. | Gilmar | Ensaio com roteador desconectado. |
| **Falha no cálculo nutricional** | Fórmulas ou parâmetros inadequados | Revisar as equações e comparar os resultados com referências veterinárias. | Gustavo | Testes unitários e validação técnica. |
| **Sobrecarga de integrantes** | Concentração de atividades em uma pessoa | Redistribuir tarefas e realizar nivelamento de recursos. | Gilmar | Comparação entre esforço e capacidade. |

### 8.1 Priorização das ações

As ações corretivas deverão ser priorizadas conforme o impacto sobre o projeto:

**Prioridade 1 — Segurança e funcionamento:**

- Corrigir falhas mecânicas que possam causar acidentes.
- Garantir proteção dos componentes elétricos.
- Evitar dispensações incorretas de ração.

**Prioridade 2 — Integração e confiabilidade:**

- Corrigir problemas de comunicação IoT.
- Garantir funcionamento offline.
- Melhorar a repetibilidade da dispensação.

**Prioridade 3 — Custos e documentação:**

- Revisar gastos, estimativas de inventário e aquisições.
- Atualizar documentos técnicos.
- Consolidar evidências e relatórios finais.

---

## 9. Monitoramento dos Riscos

O acompanhamento dos riscos utilizará a matriz de probabilidade e impacto definida anteriormente. A pontuação continuará sendo calculada por:

$$
\text{Pontuação do Risco} =
\text{Probabilidade} \times \text{Impacto}
$$

| Risco | Probabilidade Inicial | Impacto Inicial | Tratamento e Monitoramento |
| :--- | :---: | :---: | :--- |
| **Dosagem imprecisa** | Média | Alto | Calibração do HX711 e testes repetitivos. |
| **Entupimento de ração** | Média | Alto | Testes de geometria da calha e fluxo de alimentação. |
| **Falha do sensor de peso** | Média | Alto | Testes de calibração e disponibilidade de sensor reserva. |
| **Falha na conexão IoT** | Média | Médio | Persistência dos agendamentos no ESP32. |
| **Divergência nutricional** | Baixa/Média | Alto | Revisão das fórmulas e validação especializada. |
| **Danos causados pelo animal** | Média | Alto | Proteção mecânica e isolamento dos componentes. |

A equipe deverá atualizar a probabilidade e o impacto sempre que houver novas evidências.

Quando um risco se concretizar, ele deverá ser registrado como problema ocorrido, acompanhado de sua causa, consequência e medida de resposta.

---

## 10. Relatório de Status do Projeto

### 10.1 Identificação

| Informação | Detalhes |
| :--- | :--- |
| **Projeto** | Petdose |
| **Gerente** | Gilmar Vieira Garcia |
| **Equipe** | Davi, Gilmar e Gustavo |
| **Data de corte** | 08/12/2026 |
| **Período de referência** | Setembro a novembro de 2026 |
| **Prazo final planejado** | 30/11/2026 |
| **Versão do relatório** | 1.0 |

### 10.2 Resumo Executivo

O projeto Petdose foi planejado para desenvolver um protótipo funcional de dosador inteligente de ração para filhotes, utilizando ESP32, célula de carga com HX711, mecanismo de dispensação automática e interface PWA.

O planejamento estabeleceu um período de execução entre setembro e novembro de 2026, com nove marcos principais e participação de três integrantes, além de um orçamento CAPEX estimado entre R$ 490,00 e R$ 1.245,00 (média de R$ 867,50).

Na data de corte deste relatório, **08/12/2026**, o prazo final originalmente estabelecido já foi ultrapassado. O marco M1 encontra-se concluído, os marcos M2 a M8 não foram concluídos e M9 encontra-se em processo.

Sem os recibos fiscais, o custo CAPEX foi estimado em **R$ 867,50** com base no inventário e nos valores médios da tabela, restando consolidar o replanejamento das entregas pendentes e os custos OPEX para determinar o desempenho definitivo do projeto.

### 10.3 Situação Geral

| Área | Situação Identificada | Próxima Providência |
| :--- | :--- | :--- |
| **Escopo** | Entregas definidas na EAP (M1 concluído; M2–M8 não concluídos; M9 em processo) | Concluir entregas pendentes e confirmar aceitação. |
| **Cronograma** | Prazo final planejado ultrapassado (atrasos nos marcos M2 a M8) | Replanejar conclusão das entregas pendentes e encerramento. |
| **Custos** | CAPEX estimado em R$ 867,50 (média) sem recibos; OPEX pendente | Levantar extratos/inventário e consolidar OPEX. |
| **Qualidade** | Critérios de aceitação definidos (testes M7 não concluídos) | Executar e reunir relatórios de testes. |
| **Riscos** | Riscos iniciais identificados | Atualizar probabilidade, impacto e respostas. |
| **Recursos** | Equipe e responsabilidades definidas | Verificar esforço efetivamente utilizado. |

### 10.4 Decisões Pendentes

1. Replanejar a conclusão dos marcos não concluídos (M2 a M8) e o encerramento (M9).
2. Consolidar os valores efetivamente gastos ou estimados via inventário/extratos (CAPEX sem recibos e custos OPEX).
3. Executar e verificar os resultados dos testes de precisão e repetibilidade (M7).
4. Confirmar a operação offline e a integração IoT (M6).
5. Identificar possíveis alterações de escopo, prazo ou orçamento.
6. Registrar eventuais pendências técnicas e responsáveis pela resolução.

---

## 11. Controle de Mudanças e Atualização das Linhas de Base

Durante o monitoramento, poderão ser identificadas situações que exijam alterações no planejamento original. Entretanto, nenhuma linha de base deverá ser modificada apenas para adequar o planejamento a um resultado que não foi alcançado.

As alterações deverão seguir o processo de controle de mudanças definido na documentação anterior do Petdose:

1. Identificar a necessidade de mudança.
2. Registrar uma solicitação formal.
3. Avaliar os impactos sobre escopo, prazo, custo, qualidade e riscos.
4. Submeter a proposta à aprovação do responsável competente.
5. Registrar a decisão no GitHub.
6. Atualizar os documentos afetados, preservando as versões anteriores.

O gerente do projeto, **Gilmar Vieira Garcia**, será responsável pela coordenação do processo e pelo acompanhamento das aprovações.

---

## 12. Plano de Comunicação do Status

O acompanhamento deverá respeitar o Plano de Comunicação definido anteriormente:

| Destinatário | Informação | Frequência | Responsável |
| :--- | :--- | :---: | :---: |
| **Equipe de Desenvolvimento** | Tarefas, impedimentos, indicadores e resultados | Semanal | Gilmar |
| **Professores e Orientadores** | Relatório de status e evolução das entregas | Semanal/Quinzenal | Gilmar |
| **Tutores de Pets** | Resultados dos testes de usabilidade | Durante as validações | Davi |
| **Médicos Veterinários** | Resultados e dúvidas sobre o algoritmo nutricional | Durante a validação | Gustavo |
| **Fornecedores** | Pendências de componentes e prazos | Sob demanda | Responsável pela aquisição |

Problemas que comprometam o caminho crítico, a segurança ou a confiabilidade do protótipo deverão ser comunicados imediatamente aos responsáveis.

---

## 13. Controle de Registros e Ferramentas de Acompanhamento

### 13.1 Utilização do GitHub

A equipe utilizará os seguintes recursos:

- **Issues:** registro de problemas, impedimentos e ações corretivas.
- **Projects:** acompanhamento de tarefas e responsáveis.
- **Pull Requests:** revisão de alterações nos documentos e códigos.
- **Commits:** histórico de atualizações.
- **README:** acesso aos documentos de acompanhamento.

Cada ação corretiva deverá possuir uma Issue contendo descrição, responsável, prazo, prioridade e evidência de conclusão.

---

## 14. Registro do Uso de Inteligência Artificial

A Inteligência Artificial foi utilizada como ferramenta de apoio à elaboração do documento de monitoramento e controle do Petdose.

### 14.1 Prompt utilizado

> Atue como um gerente de projetos especializado em engenharia, automação e sistemas IoT. Com base na documentação do projeto Petdose, incluindo Project Charter, EAP, cronograma, orçamento CAPEX/OPEX, matriz de riscos, plano da qualidade e plano de recursos, elabore um documento de monitoramento e controle. Inclua indicadores de prazo, custos, entregas, qualidade e riscos; explique os fundamentos do Gerenciamento do Valor Agregado (EVM); proponha um dashboard e um relatório de status; identifique possíveis desvios e proponha ações corretivas com responsáveis e métodos de verificação. Considere o cronograma de setembro a novembro de 2026 e as responsabilidades de Gilmar, Davi e Gustavo. Não invente custos, resultados de testes ou percentuais de conclusão. Diferencie dados planejados, dados realizados e informações ainda não verificadas.

**Complementos:** Atualização da tabela CAPEX no EVM, apuração estimada sem recibos fiscais e atualização da situação real dos marcos M1 a M9 no Tópico 6 (incluindo M2 como não concluído).

### 14.2 Avaliação Crítica e Validação Humana

As sugestões da IA foram utilizadas como ponto de partida para organizar os indicadores, estruturar o relatório de status, consolidar os valores planejados da tabela CAPEX no EVM, registrar a estimativa de custo na ausência de recibos, atualizar a situação real dos marcos e definir procedimentos de acompanhamento.

Foram adotados os seguintes cuidados:

1. **Preservação do planejamento:** foram mantidos os prazos, entregas e responsáveis definidos nos documentos anteriores.
2. **Separação entre planejamento e execução:** foi registrada a situação informada pela equipe para cada marco (M1 concluído, M2 a M8 não concluídos e M9 em processo).
3. **Validação financeira:** foram integrados os valores previstos na planilha CAPEX (R$ 490,00 a R$ 1.245,00, média de R$ 867,50) e registrado que, na ausência de recibos, o AC foi estimado via inventário físico e preço médio, sem se passar por comprovante contábil.
4. **Validação técnica:** os critérios de qualidade foram mantidos conforme o Plano da Qualidade, incluindo a tolerância de dosagem de ±5%.
5. **Análise de riscos:** foram aproveitados os riscos identificados no Project Charter.
6. **EVM:** o Valor Planejado (PV) da parcela CAPEX foi estruturado por pacote de trabalho e os índices (SV, CV, SPI e CPI) foram apresentados como simulação/estimativa condicionada à verificação real dos marcos e à consolidação da planilha OPEX.

A equipe deverá revisar os dados e confirmar as informações antes de utilizar o documento como relatório definitivo de desempenho.

---

## 15. Checklist de Verificação e Publicação

- [x] Linhas de base de escopo, cronograma e custos identificadas.
- [x] Data de corte registrada (08/12/2026).
- [x] Situação real dos nove marcos atualizada no Tópico 6 (M1 concluído, M2–M8 não concluídos, M9 em processo).
- [x] Estimativa CAPEX sem recibos registrada e diferenciada de comprovantes reais (OPEX pendente).
- [x] Indicadores de qualidade e entregas atualizados.
- [x] Matriz de riscos revisada.
- [x] Capacidade e esforço dos integrantes avaliados.
- [x] Simulação/estimativa EVM CAPEX calculada (pendente de confirmação real dos marcos e OPEX).
- [x] Dashboard elaborado e atualizado.
- [ ] Relatório de status revisado pela equipe.
- [x] Ações corretivas registradas com responsáveis e prazos.
- [x] Decisões e mudanças documentadas no GitHub.
- [x] Uso de IA registrado e revisado criticamente.
- [x] Arquivo publicado em `docs/10-monitoramento-e-controle.md`.
- [x] Documento vinculado ao `README` principal do repositório.

---

**Projeto Petdose — Monitoramento e Controle**  
**Versão:** 1.0  
**Data:** 08/12/2026
