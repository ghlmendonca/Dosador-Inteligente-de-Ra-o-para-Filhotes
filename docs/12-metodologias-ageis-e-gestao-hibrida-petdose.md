# Plano de Execução Híbrida — PetDose

**Projeto:** PetDose — Dosador Inteligente de Ração para Filhotes  
**Versão:** 2.0  
**Data de atualização:** 06/12/2026  
**Repositório:** [Dosador Inteligente de Ração para Filhotes](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes)  
**Gestão do trabalho:** [PetDose — GitHub Projects](https://github.com/users/GilmarGarcia-186/projects/1)

---

## 1. Finalidade e estratégia de execução

Este documento define como o desenvolvimento do PetDose será organizado, priorizado e acompanhado. O projeto reúne hardware, sistema mecânico, firmware, aplicação digital, comunicação IoT e lógica de alimentação. Esses componentes possuem níveis diferentes de previsibilidade e incerteza, por isso será utilizada uma abordagem híbrida.

As atividades com requisitos físicos, dependências de aquisição, segurança elétrica e critérios de validação terão planejamento e aprovação formais. O firmware, a aplicação e as integrações serão desenvolvidos em incrementos, com testes frequentes e revisão das prioridades a partir dos resultados obtidos.

A execução incremental não altera os compromissos aprovados de escopo, orçamento, segurança ou qualidade. Mudanças que afetem esses compromissos devem seguir o processo de controle de mudanças do projeto.

### 1.1 Aplicação da abordagem por componente

| Componente | Abordagem | Justificativa e forma de controle |
|---|---|---|
| Gerenciamento, EAP, orçamento e marcos | Preditiva | Mantém referências, responsabilidades, custos e aprovações controlados. O acompanhamento ocorre durante todo o desenvolvimento. |
| Aquisição de ESP32, célula de carga, HX711, motor/servo e fonte | Preditiva | Depende de disponibilidade, compatibilidade, prazo de fornecimento e orçamento. A especificação deve ser verificada antes da compra. |
| Dimensionamento elétrico, alimentação e proteção | Preditiva com ajustes controlados | Ligações, proteções e condições seguras devem ser verificadas antes da energização. Ajustes de protótipo são documentados e inspecionados. |
| Estrutura física, reservatório e mecanismo de dispensação | Híbrida | Requisitos de segurança e dimensões são definidos previamente; geometria, fluxo e acionamento podem exigir prototipagem e refinamento. |
| Firmware do ESP32 | Ágil e incremental | Permite desenvolver e testar separadamente leitura de sensores, acionamento, programação de horários, comunicação e recuperação. |
| Aplicativo PWA e dashboard | Ágil e incremental | Telas, cadastro, agendamento, histórico e notificações podem ser avaliados com usuários e aperfeiçoados por iteração. |
| Integração IoT e banco de dados | Híbrida | A implementação progride em pequenas entregas, mas a comunicação, integridade dos dados e comportamento em falhas precisam de testes definidos. |
| Algoritmo de alimentação | Híbrida | A implementação pode evoluir, mas dados de entrada, referências e limites devem ser tecnicamente validados. O sistema não substitui diagnóstico ou prescrição veterinária. |
| Recursos de inteligência artificial | Evolutiva, em etapa posterior | São complementares ao funcionamento inicial e dependem de dados confiáveis, finalidade definida, privacidade e validação humana. |
| Testes, qualidade e segurança | Híbrida | Os testes podem ocorrer progressivamente, mas critérios de aceitação e requisitos de segurança não podem ser dispensados informalmente. |
| Documentação e entrega | Híbrida | A documentação acompanha cada incremento e é consolidada nos marcos de integração e encerramento. |

### 1.2 Requisitos, incertezas e validações

**Requisitos estabelecidos:** protótipo inicialmente destinado a cães filhotes; controle por ESP32; medição de peso; dispensação automática; programação de horários; histórico de alimentação por três dias; comunicação com aplicativo ou dashboard; proteção contra acesso do animal a partes elétricas e móveis.

**Meta de desempenho:** o Project Charter estabelece como referência inicial uma precisão de dosagem de aproximadamente ±5% em condições controladas. Para uma porção programada de 100 g, isso corresponde à faixa de 95 g a 105 g. A meta só poderá ser declarada atendida depois de calibração e testes documentados.

**Incertezas técnicas a resolver:** escolha final do atuador; geometria da calha e da comporta; comportamento do fluxo para os tipos de ração considerados; montagem e calibração da célula de carga; protocolo de comunicação; comportamento do equipamento sem internet; organização final das telas e notificações.

**Validações necessárias:** compatibilidade elétrica; alimentação e proteções; precisão e repetibilidade; ausência de travamentos relevantes; segurança da estrutura; operação local em falha de internet; adequação das referências utilizadas no algoritmo de alimentação.

---

## 2. Product Backlog

O backlog está vinculado à EAP e às Issues do repositório. As estimativas representam esforço de equipe em horas, não duração de calendário. As prioridades e os responsáveis são referências de planejamento e devem ser reavaliados quando houver novos dados de disponibilidade, dependências ou capacidade.

| ID / Issue | Entrega da EAP | Item e resultado esperado | Prioridade | Estimativa | Responsável atual no Projects | Dependências | Critério de aceitação |
|---|---|---|---|---:|---|---|---|
| [PB-01 · #3](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/3) | 3.1 / 3.4 | Definir interfaces elétricas, alimentação e mapa de I/O | Alta | 3 h | Davi | Requisitos e componentes selecionados | Diagrama de ligações e mapa de pinos documentados; alimentação e proteções identificadas e revisadas antes da energização. |
| [PB-02 · #4](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/4) | 3.1 | Configurar ESP32 e firmware básico | Alta | 4 h | Davi | PB-01 | Ambiente configurado; firmware compila, é gravado no ESP32 e executa a rotina básica prevista, com evidência registrada. |
| [PB-03 · #5](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/5) | 3.2 | Integrar célula de carga e módulo HX711 | Alta | 6 h | Gustavo (`ghlmendonca`) | PB-01 e PB-02; componentes disponíveis | ESP32 recebe leituras do HX711; ligações, configuração e registros de leitura documentados. A precisão final depende de calibração e testes. |
| [PB-04 · #6](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/6) | 3.3 | Desenvolver mecanismo de dispensação e controle de fluxo | Alta | 8 h | A definir | Definição do atuador e projeto mecânico | Mecanismo executa ciclos de abertura e fechamento em bancada; ocorrências de travamento são registradas e tratadas. |
| [PB-05 · #7](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/7) | 3.5 | Construir estrutura, reservatório e proteção física | Alta | 8 h | A definir | Dimensões e arranjo do hardware | Estrutura montada e inspecionada; partes elétricas e móveis protegidas conforme os requisitos de segurança definidos. |
| [PB-06 · #8](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/8) | 3.2 / 6.1 | Calibrar a célula de carga e verificar a precisão | Alta | 4 h | Gustavo (`ghlmendonca`) | PB-03 e instrumento de referência adequado | Procedimento e fator de calibração registrados; ensaio controlado de porção de 100 g avalia a faixa de 95 g a 105 g. Resultado só é aprovado com evidências. |
| [PB-07 · #9](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/9) | 5.1 | Implementar comunicação ESP32–PWA | Alta | 8 h | A definir | PB-02 e estrutura mínima da PWA | Comando de teste enviado pela PWA é recebido pelo ESP32 e a resposta fica registrada; protocolo e condições do ensaio documentados. |
| [PB-08 · #10](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/10) | 2.1 / 2.2 | Implementar cadastro do tutor e do animal | Média/alta | 8 h | A definir | Definição dos campos e persistência | Usuário cadastra e consulta tutor e animal com os campos definidos; os dados permanecem disponíveis após recarregar a aplicação. |
| [PB-09 · #11](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/11) | 2.4 | Criar configuração de horários e frequência | Média/alta | 6 h | A definir | PB-08 e integração definida | Usuário cadastra, visualiza e altera horários; entradas inválidas são recusadas e a configuração é armazenada. |
| [PB-10 · #12](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/12) | 4.1–4.4 | Implementar lógica de cálculo e fracionamento alimentar | Média/alta | 10 h | A definir | Dados de entrada e referências técnicas validadas | Cálculos e divisão diária são documentados, reproduzíveis e revisados; não são apresentados como prescrição veterinária. |
| [PB-11 · #13](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/13) | 2.3 / 5.2 | Armazenar e exibir histórico dos últimos três dias | Média | 7 h | A definir | PB-07 e modelo de dados | Registros de alimentação associados a data e hora podem ser consultados no período de três dias definido no escopo. |
| [PB-12 · #14](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/14) | 6.1–6.5 | Executar testes integrados de qualidade e segurança | Alta | 12 h | Equipe; coordenação de Gilmar | Componentes e funcionalidades integrados | Plano de testes executado; cada resultado contém condições, evidência e situação. A precisão de ±5% só é aprovada se os ensaios a comprovarem. |
| [PB-13 · #15](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/15) | 7.1–7.4 | Consolidar documentação técnica, manual e demonstração final | Média | 8 h | Gilmar | Entregas técnicas, decisões e resultados disponíveis | Arquitetura, ligações, configuração, instruções, limitações, evidências reais e recomendações de evolução consolidadas e versionadas. |
| [PB-14 · #16](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/16) | 5.3 | Implementar operação local e recuperação sem internet | Média/alta | 5 h | A definir | PB-02 e PB-09 | Em teste controlado sem internet, a rotina local definida continua operando e os eventos pendentes são tratados conforme política documentada. |
| [PB-15 · #17](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/17) | 6.1 / 6.2 | Preparar roteiro de teste e formulário de evidências do sensor | Alta | 2 h | Gilmar | Critérios de precisão definidos | Roteiro identifica porções de referência, instrumento, procedimento, cálculo do erro e campos para registrar os resultados. |
| [PB-16 · #18](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/18) | 5.4 | Explorar IA para análise de padrões, como evolução futura | Futura | 10 h | A definir | Dados suficientes e confiáveis; critérios de privacidade e validação | Prova de conceito documentada e revisada; não diagnostica, não prescreve e não altera automaticamente a quantidade de ração. |

**Esforço total estimado do backlog:** 109 horas.

A ordenação considera valor para o produto, redução de risco, urgência, viabilidade e dependências técnicas. As tarefas de hardware e pesagem são prioritárias porque habilitam a integração e a validação do dosador. A análise com IA permanece como evolução posterior, pois depende de dados confiáveis.

---

## 3. Planejamento da Sprint 1

**Período configurado no GitHub Projects:** 06/12/2026 a 19/12/2026.  
**Duração:** duas semanas.

### 3.1 Objetivo da Sprint

Integrar progressivamente o ESP32 ao sistema de pesagem, preparar a leitura da célula de carga e do HX711, estruturar o procedimento de calibração e documentar as configurações de bancada.

O incremento planejado não representa um dosador liberado para uso com animais. A precisão, a dispensação completa e a segurança dependem de validações posteriores.

### 3.2 Capacidade da equipe

A capacidade foi calculada considerando três integrantes com disponibilidade estimada de seis horas por semana durante duas semanas.

| Parâmetro | Cálculo | Resultado |
|---|---:|---:|
| Capacidade bruta | 3 × 6 h × 2 semanas | 36 h |
| Reserva de 20% para integração e imprevistos | 36 h × 0,20 | 7,2 h |
| Capacidade disponível para planejamento | 36 h − 7,2 h | **28,8 h** |
| Esforço selecionado para a Sprint | Soma dos itens abaixo | **22 h** |
| Margem restante | 28,8 h − 22 h | **6,8 h** |

A disponibilidade individual é uma premissa e deve ser confirmada com a equipe. As estimativas são de esforço; não representam horas já trabalhadas.

### 3.3 Itens selecionados e distribuição

| ID | Atividade | Esforço previsto nesta Sprint | Responsável atribuído no Projects | Situação atual no quadro |
|---|---|---:|---|---|
| PB-01 | Interfaces elétricas e mapa de I/O | 3 h | Davi (`davirodriguesme`) | Em andamento |
| PB-02 | Configuração do ESP32 e firmware básico | 4 h | Davi (`davirodriguesme`) | A fazer |
| PB-03 | Integração da célula de carga e HX711 | 6 h | Gustavo (`ghlmendonca`) | Bloqueado — cenário de indisponibilidade de componentes |
| PB-06 | Calibração da célula de carga e verificação da precisão | 4 h | Gustavo (`ghlmendonca`) | Bloqueado — depende da PB-03 |
| PB-15 | Roteiro de teste e formulário de evidências | 2 h | Gilmar (`GilmarGarcia-186`) | Em andamento |
| PB-13 | Documentação técnica — escopo parcial de bancada | 3 h de 8 h totais | Gilmar (`GilmarGarcia-186`) | A fazer |
| **Total** |  | **22 h** |  |  |

A estimativa total da PB-13 é de oito horas. Nesta Sprint estão previstas três horas para documentar interfaces, mapa de ligações, configuração e procedimento de bancada. A consolidação do manual, dos resultados e da demonstração final permanece para etapa posterior.

**Distribuição de esforço por integrante:** Davi: 7 h; Gustavo: 10 h; Gilmar: 5 h. Cada integrante possui até 12 horas brutas estimadas no período. A distribuição deve ser reavaliada caso a disponibilidade real seja diferente.

### 3.4 Dependências e sequência de execução

1. Definir e revisar interfaces elétricas, alimentação e mapa de I/O (PB-01).
2. Configurar o ESP32 e executar o firmware básico (PB-02), após a definição das interfaces.
3. Integrar a célula de carga e o HX711 (PB-03), após a configuração e a disponibilidade dos componentes.
4. Calibrar e verificar a precisão (PB-06), após a integração e com instrumento de referência adequado.
5. Preparar o procedimento de ensaio e o formulário de evidências (PB-15), em paralelo às atividades de hardware.
6. Registrar as ligações e configurações produzidas na documentação técnica (PB-13), conforme as informações efetivamente disponíveis.

### 3.5 Critério de conclusão do incremento

Um item somente será concluído quando seu critério de aceitação tiver sido atendido, o artefato estiver versionado, os testes aplicáveis tiverem evidências registradas e a documentação estiver atualizada. Para itens de hardware, as evidências podem incluir esquema de ligação, fotografia técnica, parâmetros de configuração e registros de bancada. Para firmware, incluem código versionado, instruções de gravação e logs de execução.

A calibração não será considerada aprovada sem instrumento de referência adequado e resultados registrados. A meta de ±5% não pode ser declarada atendida por estimativa ou por leitura não validada.

---

## 4. Gestão do fluxo no GitHub Projects

O acompanhamento das atividades é realizado no [GitHub Projects — PetDose](https://github.com/users/GilmarGarcia-186/projects/1), com uma visualização Kanban e uma visualização em tabela para planejamento das iterações.

### 4.1 Estados e critérios de movimentação

| Status | Utilização |
|---|---|
| Backlog | Itens identificados, ainda não selecionados para execução. |
| A fazer | Itens priorizados e prontos para iniciar, com objetivo, responsável, dependências e critério de aceitação definidos. |
| Em andamento | Itens cujo trabalho foi iniciado pela equipe. |
| Em validação | Itens implementados que aguardam teste ou revisão. |
| Bloqueado | Itens impedidos por falta de componente, equipamento, acesso, informação ou decisão. O motivo e a próxima ação devem estar registrados na Issue. |
| Concluído | Itens que atenderam aos critérios de aceitação e possuem evidências. |

### 4.2 Política de trabalho em andamento (WIP)

O limite da coluna **Em andamento é de dois itens para a equipe inteira**. Quando duas atividades estiverem nessa coluna, a equipe deve priorizar sua conclusão, validação ou remoção de impedimentos antes de iniciar uma terceira.

A coluna Bloqueado não deve ser usada para esconder tarefas sem atualização: cada item bloqueado precisa indicar a causa, o responsável pela próxima ação e a condição para retomada. Mover uma Issue para Concluído sem evidência não atende à definição de pronto.

### 4.3 Organização das visualizações

- **View 1 — Kanban:** acompanhamento do fluxo por status.
- **Planejamento das Sprints — Table:** consulta de tarefas, status, iteração e responsáveis.
- **Campo Sprint:** identifica a iteração associada a cada item.
- **Issues do repositório:** preservam descrição, critérios de aceitação, comentários, decisões e histórico de cada atividade.

---

## 5. Registro de impedimento e decisão de replanejamento

### 5.1 Cenário considerado

Foi registrado no Projects um cenário de indisponibilidade temporária da célula de carga e do módulo HX711, com duração estimada de três dias. Trata-se de uma hipótese de planejamento; não representa confirmação de falha ou falta real dos componentes.

O impedimento afeta diretamente a integração do sistema de pesagem (PB-03). A calibração (PB-06) também fica bloqueada porque depende da conclusão da integração.

**Registro relacionado:** [PB-03 — Issue #5](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/5).  
**Atividade dependente:** [PB-06 — Issue #8](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes/issues/8).

### 5.2 Impactos no plano

| Área | Impacto e tratamento |
|---|---|
| Escopo | O objetivo e as entregas permanecem inalterados. Não se propõe retirar a pesagem ou reduzir o requisito de precisão. |
| Sprint | PB-03 e PB-06 permanecem bloqueadas até a disponibilidade dos componentes. Atividades independentes podem continuar, respeitando o WIP. |
| Prazo | A previsão local é de três dias de impedimento. O impacto na data final depende das folgas e do caminho crítico do cronograma aprovado; não se presume atraso global automático. |
| Custo | Não há custo adicional confirmado. Empréstimo, locação ou compra exigem verificação de disponibilidade, compatibilidade, cotação e autorização aplicável. |
| Qualidade | A precisão não pode ser aprovada enquanto integração e calibração não forem realizadas e documentadas. |
| Segurança | O protótipo não deve ser usado para alimentar animais antes da validação da dosagem e da inspeção de segurança. |
| Comunicação | A equipe e o gerente do projeto devem acompanhar a previsão de disponibilidade e registrar atualizações nas Issues. O responsável pela aprovação deve ser comunicado se um marco aprovado estiver ameaçado. |

### 5.3 Alternativas avaliadas

| Alternativa | Prazo | Custo | Condições e riscos |
|---|---|---|---|
| A — Aguardar a disponibilidade dos componentes previstos | Conforme previsão de três dias | Sem custo direto adicional previsto | Preserva compatibilidade e orçamento, mas mantém PB-03 e PB-06 bloqueadas durante a indisponibilidade. |
| B — Obter componentes equivalentes emprestados | Depende de disponibilidade e autorização | A confirmar | Pode reduzir o bloqueio, desde que especificações, pinagem, capacidade, montagem e compatibilidade sejam verificadas antes da integração. |
| C — Comprar componentes substitutos | Depende de cotação e prazo de entrega | Não estimado | Exige análise técnica, cotação, autorização de orçamento e atualização dos registros de aquisição. Pode gerar custo e retrabalho. |

### 5.4 Decisão operacional

A resposta inicial é manter o escopo e priorizar atividades que não dependem do conjunto de pesagem. A equipe verifica primeiro a disponibilidade de componentes equivalentes emprestados. Se não houver alternativa compatível dentro do prazo, aguarda a disponibilidade dos componentes previstos e reprograma a integração e a calibração.

Não será realizada compra ou locação sem cotação, justificativa técnica e aprovação. A reordenação de atividades dentro das linhas de base não exige, por si só, mudança formal. Uma alteração de orçamento, marco aprovado, escopo ou critério de aceitação deve seguir o processo de controle de mudanças do projeto.

### 5.5 Reflexo no Kanban e indicadores

Na configuração atual do Projects, PB-03 e PB-06 estão em **Bloqueado**; PB-01 e PB-15 estão em **Em andamento**; PB-02 e PB-13 permanecem em **A fazer**. As outras dez atividades estão no Backlog. O limite WIP de dois itens está sendo respeitado.

Não há conclusão técnica registrada para os itens da Sprint no quadro consultado. Portanto, throughput, lead time, cycle time, percentual real de conclusão e variação de custo ainda não podem ser calculados como resultados efetivos. Esses indicadores deverão ser atualizados a partir das datas e evidências registradas nas Issues e dos controles financeiros do projeto.

---

## 6. Revisão da iteração e melhoria do processo

### 6.1 Situação de acompanhamento da Sprint 1

A Sprint 1 permanece em andamento no período configurado. A revisão intermediária deve considerar o estado real do quadro e não declarar como entregue uma funcionalidade que ainda não tenha sido testada.

| Item | Situação registrada | Evidência a apresentar no encerramento |
|---|---|---|
| PB-01 | Em andamento | Diagrama elétrico, mapa de I/O e revisão das ligações. |
| PB-02 | A fazer | Firmware gravado no ESP32 e log da rotina básica. |
| PB-03 | Bloqueado | Disponibilidade do conjunto, esquema de conexão e registros de leitura. |
| PB-06 | Bloqueado | Procedimento de calibração e resultados medidos com instrumento de referência. |
| PB-15 | Em andamento | Roteiro e formulário de registro dos ensaios. |
| PB-13 | A fazer | Documentação parcial das ligações e configuração, conforme entregas efetivamente realizadas. |

A demonstração disponível neste momento é a organização do backlog, responsáveis, iteração, status e impedimentos no GitHub Projects. Não há evidência de integração física, calibração ou precisão aprovada anexada a este registro.

### 6.2 Revisão ao final da iteração

No encerramento da Sprint, a equipe deve apresentar o incremento realmente produzido: esquema de ligações, firmware disponível, leituras registradas, procedimento de calibração e documentação parcial. Cada resultado deve ser acompanhado de evidência. Caso uma atividade continue bloqueada ou incompleta, ela retorna ao backlog ou é replanejada para a próxima iteração, sem ser marcada como concluída.

O feedback sobre a aplicação, os horários, os alertas, o histórico, a confiabilidade da dosagem e a facilidade de limpeza deve gerar ajustes priorizados no backlog. Alterações que afetem escopo, orçamento, marcos ou requisitos aprovados seguem o controle formal de mudanças.

### 6.3 Melhoria do processo

A principal melhoria identificada é confirmar a disponibilidade de componentes, instrumentos e bancada antes de incluir tarefas dependentes no plano de execução. A verificação deve ser registrada na Issue, com responsável e data prevista de disponibilidade. Os bloqueios devem ser revistos periodicamente até sua remoção.

---

## 7. Uso de inteligência artificial no planejamento

A inteligência artificial foi utilizada como apoio para estruturar alternativas, revisar dependências, identificar lacunas no backlog e verificar a coerência entre capacidade, entregas e riscos. A ferramenta não substitui a análise técnica, a aprovação gerencial ou os testes do protótipo.

### 7.1 Solicitação utilizada

```text
Analise o projeto PetDose com base no Project Charter, na EAP,
no cronograma, no orçamento, na matriz de responsabilidades e nos
critérios de qualidade disponíveis.

O projeto envolve ESP32, célula de carga, HX711, mecanismo de
dispensação, estrutura física, PWA, comunicação IoT, algoritmo
de alimentação e documentação.

Organize um backlog rastreável à EAP, com prioridade, esforço,
responsável, dependências e critérios de aceitação verificáveis.
Planeje uma iteração de duas semanas considerando três integrantes,
seis horas semanais por integrante e reserva de capacidade de 20%.
Proponha política Kanban e limite WIP. Analise o impedimento de
indisponibilidade temporária da célula de carga e do HX711, separando
fatos documentados de hipóteses. Compare alternativas e indique
quais mudanças exigem aprovação formal.

Não invente disponibilidade de pessoas ou equipamentos, preços,
resultados de teste, aprovações ou evidências. Identifique premissas
que precisam ser confirmadas pela equipe.
```

### 7.2 Avaliação das recomendações

Foram aproveitadas as recomendações de decompor as entregas em Issues, explicitar dependências, limitar o trabalho em andamento, registrar critérios verificáveis e manter atividades independentes em execução durante um bloqueio.

As estimativas de esforço, a reserva de 20%, a disponibilidade semanal e a distribuição dos responsáveis são premissas de planejamento e precisam ser confirmadas pelos integrantes. Alternativas de empréstimo, locação ou compra dependem de consulta real de disponibilidade, compatibilidade, cotação e aprovação.

Não são aceitas recomendações que declarem precisão sem ensaio, dispensem requisitos de segurança, alterem informalmente orçamento ou escopo, ou tratem a lógica de alimentação como prescrição veterinária. A equipe permanece responsável pela validação elétrica, mecânica, de software, nutricional e de segurança.

---

## 8. Referências de gestão do projeto

- [Repositório do PetDose](https://github.com/ghlmendonca/Dosador-Inteligente-de-Ra-o-para-Filhotes)
- [GitHub Projects — PetDose](https://github.com/users/GilmarGarcia-186/projects/1)
- [Project Charter](01-project_charter.md)
- [Escopo e EAP](02-escopo_e_eap.md)
- [Cronograma do projeto](03-cronograma_do_projeto_petdose.md)
- [Controle de mudanças](09-controle-de-mudancas.md)
- [Contingências e resposta a impedimentos](11-contingencias-e-crise.md)

