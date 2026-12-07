# Metodologias Ágeis e Gestão Híbrida — Projeto PetDose

**Projeto:** PetDose — Dosador Inteligente de Ração para Filhotes  
**Disciplina:** Gestão de Projetos Tecnológicos  
**Aula:** 14 — Metodologias Ágeis e Gestão Híbrida  
**Documento:** `docs/12-metodologias-ageis-e-gestao-hibrida.md`  
**Versão:** 1.0  
**Data de elaboração:** 06/12/2026  
**Status:** Planejamento acadêmico proposto; não representa execução ou testes já realizados.

> **Nota sobre as informações:** o objetivo, o escopo, as entregas, a EAP, os critérios de sucesso, os riscos iniciais e a composição da equipe foram baseados nos documentos existentes do PetDose. As estimativas em horas, a capacidade da iteração, a distribuição provisória de responsáveis e o bloqueio simulado são premissas didáticas para esta atividade. Devem ser confirmados pela equipe antes de serem tratados como compromissos reais.

---

## 1. Objetivo desta atividade

Transformar o planejamento do PetDose, desenvolvido nas aulas anteriores, em um sistema de execução organizado por prioridades, entregas incrementais, acompanhamento visual e decisões rastreáveis.

O PetDose combina hardware, sistema mecânico, firmware, aplicativo, comunicação IoT e lógica de alimentação. Por isso, a abordagem recomendada é **híbrida**: manter planejamento e controles formais nas partes que envolvem segurança, aquisição de componentes, orçamento e critérios de validação, enquanto o desenvolvimento de firmware e aplicativo ocorre em incrementos curtos, com demonstrações e feedback.

A abordagem ágil não substitui o Project Charter, a EAP, o cronograma, o orçamento, o Risk Register, o plano da qualidade, a matriz RACI ou o controle integrado de mudanças. Ela organiza a execução cotidiana e a aprendizagem progressiva, preservando a governança do projeto.

## 2. Diagnóstico do projeto

### 2.1 Visão resumida do PetDose

O PetDose pretende desenvolver um protótipo de dosador inteligente de ração para cães filhotes. O sistema deverá permitir cadastrar o animal, registrar características como idade e peso, configurar horários, estimar porções, dispensar ração automaticamente, medir a quantidade fornecida e consultar o histórico em aplicativo ou dashboard.

A arquitetura prevista contempla:

- ESP32 como unidade de controle;
- célula de carga e módulo HX711 para o sistema de pesagem;
- motor ou servo, calha e mecanismo de controle do fluxo;
- fonte e circuito de alimentação com proteção;
- estrutura física e reservatório com proteção contra o acesso do animal às partes elétricas e móveis;
- aplicação PWA/dashboard;
- comunicação entre aplicativo e ESP32;
- armazenamento do histórico e modo de operação local;
- algoritmo de alimentação, com validação adequada das referências utilizadas;
- testes de precisão, repetibilidade, comunicação, segurança e estabilidade.

A meta inicial descrita no Project Charter é buscar precisão de dosagem de aproximadamente **±5% em condições controladas**. Para uma porção de 100 g, a faixa de referência é de 95 g a 105 g. Essa meta ainda deverá ser comprovada por testes; não deve ser apresentada como resultado já alcançado.

### 2.2 Entregas da EAP ainda pendentes ou a concluir

A tabela abaixo organiza as entregas previstas na EAP em frentes de trabalho. O status “a verificar” significa que este documento não presume que a atividade esteja concluída ou pendente na prática; a equipe deverá atualizar o status real no GitHub Projects.

| EAP | Entrega / pacote de trabalho | Trabalho a organizar no backlog | Abordagem sugerida |
|---|---|---|---|
| 1.0 | Gerenciamento do projeto | Manter cronograma, riscos, orçamento, aquisições, reuniões e registros atualizados | Preditiva com acompanhamento contínuo |
| 2.0 | Interface PWA e sistema de usuário | Autenticação, cadastro do tutor e animal, dashboard, agendamento, notificações e status | Ágil / incremental |
| 3.0 | Hardware e sistema mecânico | ESP32, célula de carga/HX711, motor ou servo, alimentação, estrutura e reservatório | Híbrida |
| 4.0 | Algoritmo nutricional e planejamento de crescimento | Cálculo, conversão para gramas, fracionamento e dados de crescimento | Híbrida |
| 5.0 | Integração IoT e recursos de IA | Comunicação ESP32–PWA, banco de dados, operação local e eventual prova de conceito de IA | Ágil / incremental, com controles formais de segurança e dados |
| 6.0 | Testes, qualidade e validação | Precisão, repetibilidade, entupimento, comunicação, segurança e validação das referências nutricionais | Preditiva nos critérios e protocolos; execução incremental |
| 7.0 | Documentação, implementação e encerramento | Arquitetura, manual, relatório de testes e demonstração final | Híbrida |

### 2.3 Classificação mais detalhada: preditiva, ágil ou híbrida

| Componente | Abordagem | Justificativa |
|---|---|---|
| Project Charter, EAP, orçamento e marcos | Preditiva | São referências de governança e precisam de controle de versão e aprovação. |
| Aquisição de ESP32, célula de carga, HX711, motor/servo e fonte | Preditiva | Depende de disponibilidade, compatibilidade, prazo de fornecedor e orçamento. |
| Dimensionamento elétrico, alimentação e proteção | Preditiva / híbrida | Requisitos de segurança e verificações devem ser definidos antes da energização; ajustes de protótipo podem ocorrer em ciclos. |
| Estrutura física, reservatório e controle de fluxo | Híbrida | Há restrições de segurança e dimensões, mas o desenho mecânico pode precisar de protótipos e ajustes. |
| Firmware do ESP32 | Ágil / incremental | Pode ser implementado e testado por funcionalidades pequenas: leitura, acionamento, agenda, comunicação e recuperação. |
| Aplicativo PWA e dashboard | Ágil / incremental | Interface, navegação e notificações se beneficiam de protótipos e feedback frequente. |
| Integração IoT | Híbrida | A comunicação pode evoluir em incrementos, mas a integração precisa de critérios formais de aceitação e testes. |
| Algoritmo de alimentação | Híbrida | A implementação pode ser evolutiva, mas entradas, referências e limites precisam de validação técnica qualificada. O algoritmo não será tratado como diagnóstico ou prescrição veterinária. |
| IA para análise de padrões | Ágil / experimental, em etapa posterior | É complementar no escopo inicial e depende de dados confiáveis, critérios de validação e revisão humana. |
| Testes e validação | Híbrida | Os testes podem ocorrer progressivamente, mas critérios de qualidade, segurança e aprovação não podem ser flexibilizados informalmente. |
| Documentação e entrega final | Híbrida | Deve ser atualizada continuamente e consolidada formalmente nos marcos do projeto. |

### 2.4 Requisitos fixos, incertezas e pontos de validação

| Tipo | Elementos do PetDose |
|---|---|
| Requisitos e limites já definidos no planejamento | Protótipo inicialmente voltado a cães filhotes; ESP32 como unidade de controle; medição de peso; dispensação automática; horários programados; histórico de alimentação por três dias; comunicação com aplicativo/dashboard; segurança física e elétrica; meta inicial de precisão de ±5%. |
| Incertezas técnicas a resolver | Modelo final do motor/servo; geometria da calha e comporta; comportamento do fluxo para os tipos e tamanhos de ração previstos; montagem e calibração da célula de carga; protocolo de comunicação escolhido; detalhes do modo local sem internet; disposição final das telas e notificações. |
| Validações obrigatórias | Compatibilidade elétrica; alimentação e proteção; precisão e repetibilidade da dosagem; ausência de travamentos no mecanismo; segurança da estrutura; comportamento quando a internet falha; qualidade das referências usadas no algoritmo nutricional. |
| Itens complementares/futuros | IA para identificação de padrões de crescimento e alimentação, sem substituir avaliação profissional ou emitir diagnóstico/prescrição veterinária. |

**Conclusão do diagnóstico:** o projeto não deve ser conduzido exclusivamente por uma abordagem preditiva, porque partes do hardware, firmware e aplicativo exigem experimentação. Também não deve ser totalmente ágil, porque segurança, compras, orçamento, validação nutricional e critérios de aceitação precisam de controles formais. A abordagem híbrida é a mais adequada.

---

## 3. Organização do trabalho com Scrum e Kanban

### 3.1 Papéis propostos para o trabalho da equipe

O Project Charter identifica **Gilmar como gerente do projeto** e também registra Davi e Gustavo como integrantes da equipe. Os papéis abaixo são uma proposta de organização da iteração, não uma alteração automática das responsabilidades formais da matriz RACI.

| Papel de trabalho | Responsabilidade | Proposta para o PetDose |
|---|---|---|
| Product Owner | Representar necessidades dos usuários/tutores, ordenar o backlog e esclarecer prioridades do produto | Responsabilidade a designar pela equipe. Deve considerar feedback de usuários/tutores e requisitos aprovados. |
| Scrum Master / facilitador | Facilitar os eventos, tornar impedimentos visíveis e ajudar a equipe a seguir o processo | Responsável a designar pela equipe a cada iteração. |
| Developers | Planejar e executar o trabalho técnico, integrar os incrementos e garantir qualidade | Gilmar |
| Gerente do projeto | Coordenar o planejamento geral, custos, cronograma, riscos, comunicação, mudanças e documentação | Gilmar, conforme Project Charter. |

Em uma equipe acadêmica pequena, uma pessoa pode acumular tarefas de facilitação e desenvolvimento. Isso deve ser combinado pela equipe e não elimina a necessidade de manter a matriz RACI e as aprovações formais.

### 3.2 Eventos de uma iteração

Para uma iteração de duas semanas, propõe-se a seguinte rotina:

| Evento | Frequência / duração proposta | Objetivo | Registro |
|---|---|---|---|
| Sprint Planning | Início da iteração, até 1 hora | Definir objetivo, selecionar itens que cabem na capacidade e identificar dependências | Objetivo da Sprint e Sprint Backlog |
| Check-in / Daily Scrum | 10 a 15 minutos, em dias úteis ou nas reuniões combinadas | Verificar progresso, impedimentos e plano de trabalho | Atualização das Issues e do quadro |
| Sprint Review | Final da iteração, até 45 minutos | Demonstrar o incremento e colher feedback | Evidências, comentários e ajustes no backlog |
| Retrospective | Após a Review, até 30 minutos | Identificar o que funcionou, dificuldades e uma melhoria concreta | Ação de melhoria com responsável |

As durações são propostas para a rotina acadêmica da equipe, não regras obrigatórias. As reuniões devem produzir decisões e registros úteis, evitando burocracia sem resultado.

### 3.3 Artefatos e compromissos

- **Product Backlog / Product Goal:** lista priorizada de funcionalidades e melhorias necessárias para alcançar a visão do PetDose.
- **Sprint Backlog / Sprint Goal:** itens escolhidos para a iteração, objetivo e plano de execução.
- **Incremento / Definition of Done:** resultado integrado que atende aos critérios de aceitação e à definição de pronto.

### 3.4 Definition of Done — Definição de Pronto

Um item do backlog só poderá ser movido para “Concluído” quando:

1. O critério de aceitação da Issue tiver sido atendido.
2. O código, esquema ou documento estiver versionado no repositório.
3. As verificações e os testes aplicáveis tiverem sido executados.
4. As evidências estiverem registradas, como log, fotografia técnica, relatório ou captura de tela.
5. A documentação relacionada estiver atualizada.
6. A integração com a versão principal estiver revisada.
7. Não houver falha de segurança ou requisito obrigatório pendente.
8. A validação tiver sido feita por integrante diferente do autor, quando a natureza da tarefa permitir.

**Regra de qualidade:** código escrito, componente montado ou Issue movimentada no quadro não significam, isoladamente, que a entrega está pronta. Não marcar como aprovado um teste que ainda não foi realizado.

---

## 4. Product Backlog priorizado do PetDose

### 4.1 Método de priorização

Para comparar os itens, foi proposta uma pontuação de 1 a 5 em quatro critérios:

- **Valor (35%):** contribuição para a função central do dosador.
- **Redução de risco (30%):** quanto a atividade reduz incerteza ou risco técnico.
- **Urgência (20%):** quanto a atividade desbloqueia outras entregas ou evita atraso.
- **Viabilidade (15%):** possibilidade de execução com recursos e dependências conhecidos.

**Fórmula:**

`Pontuação = (Valor × 0,35) + (Redução de risco × 0,30) + (Urgência × 0,20) + (Viabilidade × 0,15)`

As notas são estimativas acadêmicas para organizar a discussão. O Product Owner e a equipe devem revisá-las quando houver novas evidências, orçamento, disponibilidade de componentes e feedback dos usuários.

### 4.2 Backlog inicial

As estimativas estão em horas de esforço da equipe, não em duração de calendário. Os responsáveis são sugestões provisórias para distribuir o trabalho entre os três integrantes; a equipe deverá confirmar as competências, a disponibilidade e a atribuição final.

**Legenda da pontuação:** V = valor; R = redução de risco; U = urgência; F = viabilidade. A pontuação é calculada com os pesos definidos na seção anterior. A sequência abaixo considera também as dependências técnicas; por isso, um item com pontuação elevada pode ser executado depois de suas predecessoras.

| ID | Item do backlog | EAP | Valor esperado / objetivo | Pontuação (V/R/U/F) | Estimativa | Responsável sugerido | Dependências | Critério de aceitação verificável |
|---|---|---|---|---:|---:|---|---|---|
| PB-01 | Definir interfaces elétricas, alimentação e mapa de I/O | 3.1 e 3.4 | Reduzir erro de ligação e permitir integração do ESP32 | Alta — 4,65 (4/5/5/5) | 3 h | Davi (a confirmar) | Requisitos e componentes selecionados | Diagrama de ligações, mapa de pinos, alimentação e proteções documentados e revisados antes da energização. |
| PB-02 | Configurar ESP32 e firmware básico | 3.1 | Estabelecer a base do controle embarcado | Alta — 4,55 (5/4/5/4) | 4 h | Davi (a confirmar) | PB-01 | Firmware compila, grava no ESP32 e executa a rotina básica prevista; versão e evidência de execução registradas. |
| PB-03 | Integrar célula de carga e HX711 | 3.2 | Obter leitura de peso pelo sistema embarcado | Alta — 4,70 (5/5/5/3) | 6 h | Gustavo (a confirmar) | PB-01 e PB-02 | O ESP32 recebe leituras do HX711; conexões, unidade, configuração e procedimento de leitura ficam documentados. A precisão final ainda depende de PB-06 e PB-12. |
| PB-04 | Desenvolver mecanismo de dispensação e controle de fluxo | 3.3 | Liberar porções de forma controlada | Alta — 4,50 (5/5/4/3) | 8 h | Gustavo (a confirmar) | Definição do atuador e desenho mecânico | O mecanismo realiza ciclos de abertura/fechamento em bancada, sem travamento observado nos ciclos de teste registrados. |
| PB-05 | Construir estrutura, reservatório e proteção física | 3.5 | Sustentar o conjunto e reduzir acesso do animal a partes perigosas | Alta — 4,15 (4/5/4/3) | 8 h | Davi (a confirmar) | Dimensões e arranjo do hardware | Estrutura montada e inspecionada; componentes elétricos e partes móveis ficam protegidos conforme o projeto e os critérios de segurança definidos. |
| PB-06 | Calibrar a célula de carga e verificar a precisão | 3.2 e 6.1 | Aproximar a dosagem da meta inicial de ±5% | Alta — 3,95 (4/5/3/3) | 4 h | Gilmar / responsável de hardware (a confirmar) | PB-03 e instrumento de referência adequado | Calibração registrada; em ensaio controlado, porção de 100 g deve ficar na faixa de 95 g a 105 g, conforme a meta inicial do Charter. |
| PB-07 | Implementar comunicação ESP32–PWA | 5.1 | Permitir envio de dados e recebimento de comandos | Alta — 4,20 (5/4/4/3) | 8 h | Davi / responsável de software (a confirmar) | PB-02 e estrutura mínima da PWA | Um comando de teste enviado pela PWA é recebido pelo ESP32 e a resposta fica registrada; protocolo e condições do ensaio documentados. |
| PB-08 | Implementar cadastro do tutor e do animal | 2.1 e 2.2 | Guardar o perfil necessário para configurar a alimentação | Média/alta — 3,65 (4/3/3/5) | 8 h | Davi / responsável de software (a confirmar) | Definição dos campos e persistência | Usuário consegue cadastrar e consultar tutor e animal com os campos definidos no escopo; dados permanecem disponíveis após recarregar a aplicação. |
| PB-09 | Criar configuração de horários e frequência | 2.4 | Permitir programar a alimentação | Média/alta — 3,70 (4/3/4/4) | 6 h | Davi / responsável de software (a confirmar) | PB-08 e integração definida | Usuário consegue cadastrar, visualizar e alterar horários; entradas inválidas são recusadas e a configuração é registrada. |
| PB-10 | Implementar lógica de cálculo e fracionamento alimentar | 4.1–4.4 | Converter parâmetros validados em porções e horários | Média/alta — 3,80 (4/5/3/2) | 10 h | Gilmar / equipe (a confirmar) | Dados de entrada, referências técnicas e validação qualificada | Cálculo e divisão diária são documentados, reproduzíveis e revisados. Nenhuma recomendação nutricional é tratada como prescrição veterinária sem validação profissional. |
| PB-11 | Armazenar e exibir histórico dos últimos três dias | 2.3 e 5.2 | Permitir acompanhamento das alimentações | Média — 3,15 (3/3/3/4) | 7 h | Davi / responsável de software (a confirmar) | PB-07 e modelo de dados | Registros de alimentação ficam associados a data e hora e podem ser consultados no período de três dias previsto no escopo. |
| PB-12 | Executar testes integrados de qualidade e segurança | 6.1–6.5 | Comprovar precisão, repetibilidade, comunicação, segurança e estabilidade | Alta — 4,70 (5/5/5/3) | 12 h | Equipe; Gilmar coordena | PB-03 a PB-11 conforme o teste | Plano de testes executado; cada resultado possui condição, evidência e status. A meta de ±5% é aprovada somente se os ensaios correspondentes a comprovarem. |
| PB-14 | Implementar operação local e recuperação sem internet | 5.3 | Evitar perda da programação quando a conexão cair | Média/alta — 3,95 (4/5/3/3) | 5 h | Gustavo / firmware (a confirmar) | PB-02 e PB-09 | Em teste controlado sem internet, a rotina local definida continua operando e os eventos pendentes são tratados conforme política documentada. |
| PB-13A | Documentar mapa de ligações, configuração e procedimento de bancada | 7.1 | Preservar rastreabilidade do incremento de hardware | Média — 3,40 (3/3/4/5) | 3 h | Gilmar (coordenação; equipe contribui) | PB-01 a PB-03 | Diagrama, configuração, procedimento e limitações da bancada estão documentados e versionados. Não inclui resultados de testes que ainda não ocorreram. |
| PB-13 | Elaborar documentação técnica, manual e demonstração final | 7.1–7.4 | Tornar o protótipo compreensível, reproduzível e apresentável | Média/baixa — 2,80 (3/2/2/5) | 5 h | Gilmar (coordenação; equipe contribui) | Resultados e decisões das demais entregas | Arquitetura, instruções, limitações, evidências reais e recomendações de evolução são consolidadas; resultados não executados são identificados como pendentes. |
| PB-15 | Preparar roteiro de teste e formulário de evidências do sensor | 6.1 e 6.2 | Padronizar a verificação da pesagem | Alta — 4,30 (4/5/4/4) | 2 h | Gilmar / equipe (a confirmar) | Critério de precisão do Charter | Roteiro define porções de referência, instrumento utilizado, procedimento, cálculo do erro e campos para registro dos resultados. |
| PB-16 | Explorar IA para análise de padrões, como evolução futura | 5.4 | Avaliar uma possível funcionalidade complementar | Baixa / futura — não pontuada nesta fase | 10 h | Equipe; responsável a definir | Dados suficientes e confiáveis, critérios de privacidade e validação | Prova de conceito documentada e revisada; não diagnostica, não prescreve e não altera automaticamente a quantidade de ração. |

**Observações sobre a priorização:**

- A pontuação não substitui dependências técnicas. Por exemplo, o teste de integração PB-12 depende da disponibilidade e integração dos componentes.
- As pontuações entre parênteses apresentam as notas V/R/U/F e permitem refazer o cálculo. PB-13A é uma documentação parcial do incremento da primeira iteração; PB-13 continua sendo a documentação final do projeto.
- PB-03, PB-01 e PB-02 são importantes para reduzir incertezas do hardware antes de avançar para a integração.
- PB-12 é obrigatório para a aceitação técnica, mesmo que sua execução ocorra depois da construção dos componentes.
- PB-16 fica para etapa posterior, pois a IA é complementar e depende de dados confiáveis.
- As estimativas devem ser revisadas após a primeira iteração, com base no esforço observado.

---

## 5. Planejamento de uma iteração de duas semanas

### 5.1 Objetivo da iteração

**Sprint Goal:** integrar o ESP32 ao conjunto célula de carga/HX711 em bancada, obter e registrar leituras do sensor e deixar preparado o procedimento de calibração e validação.

O incremento desta iteração não será considerado um dosador pronto para uso com animais. A aprovação da precisão de ±5%, da dispensação completa e da segurança dependerá de testes posteriores.

### 5.2 Capacidade da equipe

Para esta simulação, são consideradas três pessoas, cada uma com seis horas efetivas disponíveis por semana para o projeto, durante duas semanas.

| Cálculo | Resultado |
|---|---:|
| Integrantes | 3 |
| Horas por integrante por semana | 6 h |
| Duração da iteração | 2 semanas |
| Capacidade bruta = 3 × 6 × 2 | 36 h |
| Reserva para reuniões, integração e imprevistos (20%) | 7,2 h |
| **Capacidade disponível para itens planejados** | **28,8 h** |

A reserva de 20% é uma premissa didática. A disponibilidade real deverá ser confirmada com cada integrante. Se a equipe tiver outras disciplinas, estágio, trabalho ou restrições de laboratório, a capacidade deverá ser recalculada.

### 5.3 Itens selecionados para a iteração

| ID | Atividade selecionada | Estimativa | Responsável sugerido | Dependência |
|---|---|---:|---|---|
| PB-01 | Definir interfaces elétricas, alimentação e mapa de I/O | 3 h | Davi | Requisitos e componentes definidos |
| PB-02 | Configurar ESP32 e firmware básico | 4 h | Davi | PB-01 |
| PB-03 | Integrar célula de carga e HX711 | 6 h | Gustavo | PB-01 e PB-02 |
| PB-06 | Calibrar célula de carga e verificar precisão | 4 h | Gilmar / responsável de hardware | PB-03 e instrumento de referência |
| PB-15 | Preparar roteiro de teste e formulário de evidências | 2 h | Gilmar | Critérios de aceitação definidos |
| PB-13A | Documentar mapa de ligações, configuração e procedimento de bancada | 3 h | Gilmar, com revisão da equipe | PB-01 a PB-03 |
| **Total planejado** |  | **22 h** |  |  |

A carga planejada de 22 h cabe na capacidade disponível de 28,8 h, deixando 6,8 h de margem para integração, correções e imprevistos. A documentação PB-13 nesta iteração cobre somente os itens de hardware e bancada efetivamente desenvolvidos; não representa a documentação final do projeto.

**Distribuição provisória de esforço por integrante:**

| Integrante | Atividades sugeridas | Esforço estimado |
|---|---|---:|
| Davi | PB-01 e PB-02 | 7 h |
| Gustavo | PB-03 | 6 h |
| Gilmar | PB-06, PB-15 e parte de PB-13 | 9 h |
| **Total** |  | **22 h** |

Esta distribuição é uma proposta, não uma afirmação sobre especialidades individuais. A equipe deverá confirmar se as competências e a disponibilidade permitem a divisão indicada; o trabalho de integração e revisão é compartilhado.

### 5.4 Dependências e sequência de execução

1. Revisar requisitos, componentes e alimentação.
2. Elaborar mapa de I/O e ligações.
3. Configurar o ambiente e o firmware básico do ESP32.
4. Integrar a célula de carga e o módulo HX711.
5. Capturar e registrar leituras.
6. Preparar e executar a calibração, desde que haja instrumento de referência adequado.
7. Atualizar a documentação e registrar evidências.

### 5.5 Definition of Done da iteração

A iteração será considerada concluída quando:

- O ESP32 estiver programado e executando o firmware de bancada.
- A célula de carga e o HX711 estiverem conectados conforme o esquema revisado.
- As leituras do sensor puderem ser observadas e registradas.
- O procedimento de teste estiver documentado.
- A calibração tiver evidências válidas, caso o instrumento de referência esteja disponível.
- Os arquivos de código e documentação estiverem versionados.
- As limitações e os testes ainda pendentes estiverem registrados.

Se a calibração não puder ser executada, PB-06 permanecerá bloqueado ou incompleto. A equipe não deverá declarar a precisão de ±5% aprovada.

---

## 6. Kanban do PetDose e política WIP

### 6.1 Estrutura do quadro GitHub Projects

Criar um GitHub Project vinculado ao repositório do PetDose com as seguintes colunas:

| Coluna | Significado | Política de movimentação |
|---|---|---|
| Backlog | Todos os itens ainda não selecionados | Ordenar por prioridade e dependência |
| A fazer / Ready | Item refinado e apto para iniciar | Deve ter objetivo, responsável, estimativa, dependências e critério de aceitação |
| Em andamento | Trabalho iniciado | **Limite WIP = 2 itens** para a equipe inteira |
| Em validação | Implementação concluída, aguardando teste/revisão | Só entra com evidência ou instrução clara para validação |
| Bloqueado | Item impedido por dependência, equipamento, acesso ou decisão | Deve registrar motivo, responsável por remover o impedimento e data de revisão |
| Concluído | Critério de aceitação e Definition of Done atendidos | Deve conter evidência e link para o artefato |

### 6.2 Política WIP

O limite proposto é **WIP = 2** na coluna “Em andamento”.

Com três integrantes, limitar o trabalho simultâneo ajuda a evitar que todos iniciem várias tarefas sem concluir as anteriores. Quando duas atividades estiverem em andamento, a equipe deve priorizar terminar, revisar ou remover bloqueios antes de puxar outro item.

Políticas adicionais:

- Não mover para “Concluído” apenas porque o código foi escrito.
- Toda tarefa bloqueada deve ter causa e próxima ação registradas.
- Tarefas em validação devem ter critério objetivo e pessoa responsável pela verificação.
- Alterações de prioridade podem ocorrer dentro do backlog, desde que não modifiquem compromissos aprovados sem autorização.
- O limite WIP deve ser revisto retrospectivamente com base no fluxo real.

### 6.3 Campos e labels recomendados

**Campos do GitHub Projects:**

- Status;
- Priority;
- EAP;
- Estimate (h);
- Assignee;
- Iteration;
- Due date;
- Blocked / Dependency;
- Evidence link.

**Labels sugeridas:**

- `hardware`
- `firmware`
- `software`
- `mecanica`
- `iot`
- `nutricao`
- `testes`
- `documentacao`
- `prioridade-alta`
- `bloqueado`
- `validacao`
- `melhoria`

**Link do quadro:** `[Inserir aqui o link real do GitHub Projects do PetDose]`

Não foi criado um quadro dentro da conta GitHub da equipe. O link acima deve ser substituído pelo endereço real depois que o Project for criado.

### 6.4 Modelo de Issue para o backlog

```markdown
## Objetivo
Integrar a célula de carga ao ESP32 por meio do módulo HX711.

## Origem na EAP
EAP: 3.2 — Sistema de Pesagem
Backlog: PB-03

## Valor esperado
Disponibilizar leitura de peso para o controle da quantidade dispensada.

## Critérios de aceitação
- ESP32 recebe leituras do HX711.
- Ligações e configuração ficam documentadas.
- Leituras de bancada são registradas como evidência.
- A precisão final não será declarada antes da calibração e dos testes PB-06/PB-12.

## Dependências
- PB-01 — Mapa de I/O e interfaces elétricas.
- PB-02 — Firmware básico do ESP32.

## Estimativa e responsável
6 horas | Responsável sugerido: Gustavo (a confirmar).

## Evidências de conclusão
- Código versionado.
- Esquema de ligações.
- Log ou registro das leituras.
- Resultado de revisão técnica.
```

---

## 7. Simulação de bloqueio e decisão

### 7.1 Evento simulado

Na metade da iteração, a balança de referência do laboratório fica indisponível por cinco dias úteis. A calibração e a verificação de precisão da célula de carga dependem de uma referência de massa adequada.

**Classificação:** impedimento de execução que bloqueia a atividade PB-06. É um cenário hipotético para a atividade, não uma ocorrência real informada pela equipe.

### 7.2 Impactos

| Área | Impacto esperado no cenário |
|---|---|
| Backlog | PB-06 muda para “Bloqueado”; itens não dependentes podem continuar. |
| Sprint Goal | A integração e a captura de leituras podem ser demonstradas, mas a precisão não poderá ser aprovada sem calibração válida. |
| Prazo | A calibração pode passar para a próxima janela de disponibilidade. O impacto no prazo global depende do caminho crítico e das folgas do cronograma oficial. |
| Custo | Não há custo adicional confirmado se a equipe apenas aguardar. Empréstimo, aluguel ou compra exigem consulta de disponibilidade e cotação. |
| Qualidade | Não se pode afirmar que a dosagem atende à tolerância de ±5%. |
| Segurança | O protótipo não deve ser liberado para alimentar animais com base em leitura ainda não validada. |
| Comunicação | Informar a equipe, o gerente do projeto e o orientador quando o bloqueio ameaçar um marco ou entrega acadêmica. |

### 7.3 Alternativas para tratar o bloqueio

| Alternativa | Prazo | Custo | Vantagens | Riscos / premissas |
|---|---|---|---|---|
| A — Aguardar a balança voltar a ficar disponível | Até a disponibilidade informada pelo laboratório | Sem custo direto de aquisição previsto | Não exige novo recurso nem mudança técnica | Pode adiar PB-06 e a validação; depende da confirmação da data de retorno |
| B — Solicitar empréstimo de instrumento de referência a outro laboratório | Depende da disponibilidade e autorização | A confirmar; pode haver apenas custo de deslocamento | Pode reduzir o tempo de bloqueio | Instrumento precisa ser adequado, confiável e ter condição de uso conhecida |
| C — Alugar ou comprar instrumento de referência | Depende de cotação e entrega | Não estimado; exige cotação e aprovação | Maior controle sobre disponibilidade | Pode exceder orçamento, exigir prazo de aquisição e aprovação formal |

### 7.4 Decisão simulada

**Recomendação condicional:** priorizar a Alternativa B, desde que outro laboratório disponibilize instrumento adequado dentro do prazo e que a equipe confirme a confiabilidade da referência. Se não houver instrumento disponível, manter a Alternativa A e reprogramar a calibração.

A Alternativa C não deve ser adotada sem cotação, justificativa e aprovação de orçamento.

Enquanto PB-06 estiver bloqueado, a equipe pode concluir tarefas que não dependem da balança, como firmware básico, integração elétrica, captura de leituras sem declarar precisão e atualização da documentação de bancada.

### 7.5 A mudança exige controle formal?

- **Apenas reordenar tarefas do backlog**, mantendo escopo, critérios de aceitação, orçamento e marcos aprovados: pode ser tratado como ajuste operacional dentro da autoridade da equipe.
- **Usar instrumento emprestado sem custo e sem alterar requisito ou marco:** registrar o empréstimo, verificar a adequação técnica e atualizar a Issue; seguir as regras institucionais.
- **Alugar ou comprar instrumento, aumentar orçamento, alterar prazo de marco aprovado ou modificar critério de aceitação:** abrir solicitação formal de mudança conforme o processo definido na Aula 11.
- **Reduzir a exigência de precisão ou dispensar teste obrigatório:** não pode ser decidido informalmente; exige análise e aprovação de autoridade competente e não deve comprometer a segurança ou o requisito essencial.

### 7.6 Registro do impacto nos indicadores

Os indicadores devem ser atualizados com dados reais do quadro. Para demonstrar a simulação, considera-se que PB-06 permaneceu bloqueado até o encerramento da iteração.

**Integração com a Aula 12:** o arquivo específico de monitoramento/controle da equipe não foi disponibilizado junto com o material desta aula. Portanto, esta seção apresenta uma proposta de atualização (progresso planejado versus concluído, prazo, esforço, custo, qualidade e bloqueios) e as métricas de fluxo desta aula (WIP, throughput, lead time e cycle time). Ao integrar ao repositório, manter os mesmos nomes, fórmulas e linhas de base já adotados em `docs/10-monitoramento-e-controle.md`; não substituir indicadores oficiais por métricas novas sem registrar a decisão.

| Indicador | Resultado do cenário simulado | Interpretação |
|---|---:|---|
| Itens planejados na iteração | 6 itens | PB-01, PB-02, PB-03, PB-06, PB-15 e PB-13A |
| Itens concluídos sem o teste de calibração | 5 itens | PB-06 permanece bloqueado; PB-13A cobre somente o mapa de ligações e o procedimento de bancada |
| Conclusão por quantidade | 5 ÷ 6 = 83,3% | Percentual ilustrativo do cenário, não dado real do projeto |
| Esforço planejado | 22 h | Estimativa da iteração |
| Esforço estimado associado aos itens não bloqueados | 18 h | 18 ÷ 22 = 81,8% do esforço estimado; não representa horas efetivamente trabalhadas |
| Throughput | 5 itens / iteração | Quantidade hipotética de Issues concluídas no cenário |
| WIP máximo | 2 | Política proposta para a coluna “Em andamento” |
| Lead time / Cycle time | A medir | Não há datas reais de criação, início e conclusão das Issues neste planejamento |
| Variação de custo | Não calculável ainda | Não há compra, locação ou custo real informado; atualizar se houver gasto |
| Critério de precisão ±5% | Não aprovado | Depende de calibração e evidência com instrumento de referência |

**Atenção à interpretação:** 83,3% é uma razão didática de itens concluídos no cenário (5 de 6), não uma medição de desempenho já ocorrida. O throughput real, lead time, cycle time e custo deverão ser extraídos das Issues, do Projects e dos registros financeiros.

---

## 8. Uso de IA e auditoria crítica

### 8.1 Prompt utilizado

```text
Atue como consultor de gestão de projetos tecnológicos e analise o projeto PetDose,
um dosador inteligente de ração para filhotes.

Considere o Project Charter e a EAP existentes:
- PWA e cadastro do tutor/animal;
- ESP32, célula de carga e HX711;
- mecanismo de dispensação e estrutura física;
- algoritmo de alimentação;
- comunicação IoT, banco de dados e modo local;
- testes, qualidade, documentação e demonstração.

A equipe possui três integrantes. Para esta simulação, considere seis horas
disponíveis por integrante por semana, durante uma iteração de duas semanas,
com reserva de 20% para integração e imprevistos.

1. Classifique cada componente como preditivo, ágil ou híbrido e justifique.
2. Crie um backlog com pelo menos oito itens vinculados à EAP.
3. Para cada item, indique valor, prioridade, estimativa, responsável,
   dependências e critério de aceitação verificável.
4. Planeje uma iteração sem exceder a capacidade calculada.
5. Defina um quadro Kanban e um limite WIP justificável.
6. Simule a indisponibilidade da balança de referência durante a iteração.
7. Apresente alternativas, impactos e condições para exigir uma mudança formal.
8. Indique quais métricas de fluxo e de acompanhamento devem ser atualizadas.

Não invente resultados de teste, cotações, disponibilidade de laboratório,
competências dos integrantes ou aprovações. Identifique todas as premissas
e indique o que precisa ser validado pela equipe.
```

### 8.2 Auditoria crítica da resposta

| Pergunta de auditoria | Resultado desta análise |
|---|---|
| A capacidade foi respeitada? | Sim, no planejamento hipotético: 22 h planejadas frente a 28,8 h disponíveis. A disponibilidade individual ainda precisa ser confirmada. |
| As dependências foram consideradas? | Sim. O mapa de I/O antecede a configuração e a integração do sensor; a calibração depende do sensor integrado e do instrumento de referência. |
| Os critérios de aceitação são verificáveis? | Foram descritos de modo observável. Os limites finais de teste e as condições de bancada precisam ser confirmados pela equipe. |
| A segurança foi preservada? | Sim. Não se propõe energizar ou liberar o equipamento sem inspeção e validação aplicáveis. |
| Foram inventadas competências dos integrantes? | Não devem ser tratadas como conhecidas. As atribuições nominais são provisórias e precisam ser aprovadas pela equipe. |
| Foram inventados custos ou resultados de testes? | Não. A indisponibilidade e o desempenho de Sprint são simulações; custos de empréstimo, locação ou compra permanecem a cotar. |
| O controle formal foi preservado? | Sim. Reordenação operacional pode ocorrer dentro da autoridade; alterações em orçamento, marcos e critérios aprovados exigem solicitação formal. |

### 8.3 Sugestões aceitas, condicionadas ou rejeitadas

- **Aceitas:** organizar o trabalho em backlog; limitar WIP; usar critérios de aceitação; demonstrar incrementos; registrar impedimentos e evidências.
- **Condicionadas:** capacidade de 6 h por integrante por semana, reserva de 20%, estimativas e divisão de responsáveis. Dependem de confirmação da equipe.
- **Condicionadas:** usar instrumento emprestado. Só será opção se o instrumento for adequado e estiver disponível.
- **Rejeitadas:** declarar a dosagem aprovada sem ensaio; reduzir a tolerância informalmente; tratar a IA como prescrição veterinária; marcar uma Issue como concluída sem evidência.

### 8.4 Revisão humana

A IA foi utilizada para organizar alternativas e identificar lacunas. Os integrantes devem validar a compatibilidade elétrica, os componentes, a mecânica, o orçamento, as dependências, as condições do laboratório e os critérios de teste. A aprovação técnica e gerencial permanece com as pessoas responsáveis pelo projeto.

---

## 9. Sprint Review e retrospectiva

### 9.1 Demonstração do incremento planejado

Ao final da iteração, a equipe deverá demonstrar, em bancada ou por simulação identificada:

1. Firmware básico carregado no ESP32.
2. Integração elétrica do HX711 e da célula de carga.
3. Leitura do sensor exibida e registrada.
4. Mapa de ligações e configuração documentados.
5. Procedimento de calibração preparado.

Se o teste não tiver sido realizado, a apresentação deve mostrar a tela, o código, o esquema ou o procedimento como **material de planejamento**, e não como evidência de execução.

A precisão de ±5% só poderá ser mostrada como aprovada se houver medições reais, instrumento de referência identificado, condições do teste e resultados registrados.

### 9.2 Feedback esperado

O Product Owner ou representante dos usuários/tutores deverá avaliar:

- Clareza do fluxo de cadastro e configuração;
- facilidade para programar os horários;
- compreensão dos alertas e do estado de conexão;
- clareza do histórico de alimentação;
- confiança na quantidade dispensada;
- facilidade de limpeza e segurança física do equipamento.

O feedback deverá gerar novas Issues ou alterar a prioridade de itens existentes, sem modificar informalmente o escopo aprovado.

### 9.3 Retrospectiva — pontos propostos para registrar

| Tema | Registro proposto |
|---|---|
| O que funcionou | Itens pequenos com critérios de aceitação facilitaram a compreensão do que precisa ser demonstrado. |
| O que pode dificultar | Dependência de laboratório, instrumento de referência e integração entre hardware e firmware. |
| O que precisa melhorar | Confirmar disponibilidade de bancada e instrumentos antes de comprometer tarefas dependentes. |
| Melhoria concreta | Adicionar uma checagem de disponibilidade de laboratório e instrumentos ao Sprint Planning e registrar o resultado na Issue. |
| Responsável pela melhoria | Gerente do projeto e responsável pela atividade técnica, a definir pela equipe. |
| Como verificar | Na próxima iteração, conferir se as tarefas com dependência de laboratório têm local, equipamento e janela de uso confirmados antes de entrarem em “A fazer / Ready”. |

Os itens acima são uma retrospectiva-modelo para a atividade. A equipe deverá substituir ou complementar os registros com o feedback e as dificuldades que realmente ocorrerem.

---

## 10. Estrutura e atualização no GitHub

### 10.1 Local do arquivo

Publicar este documento no caminho solicitado pela aula:

```text
projeto/
├── README.md
├── docs/
│   ├── 01-project-charter.md
│   ├── 02-escopo-e-eap.md
│   ├── 03-cronograma.md
│   ├── 04-custos/
│   ├── 05-risk-register/
│   ├── 06-comunicacao-stakeholders.md
│   ├── 07-plano-da-qualidade.md
│   ├── 08-recursos-e-responsabilidades.md
│   ├── 09-controle-de-mudancas.md
│   ├── 10-monitoramento-e-controle.md
│   ├── 11-contingencias-e-crise.md
│   └── 12-metodologias-ageis-e-gestao-hibrida.md
└── evidencias/
    ├── testes/
    └── demonstracoes/
```

### 10.2 Fluxo recomendado de trabalho

1. Revisar a EAP e confirmar os itens ainda pendentes.
2. Criar uma GitHub Issue para cada item do backlog.
3. Preencher na Issue a EAP, prioridade, estimativa, responsável, dependências e critérios de aceitação.
4. Criar um GitHub Project e adicionar as Issues.
5. Configurar as colunas, campos e política WIP.
6. Criar uma iteração de duas semanas e selecionar os itens que cabem na capacidade.
7. Registrar bloqueios, decisões e evidências nas Issues.
8. Vincular commits e Pull Requests quando houver código.
9. Atualizar cronograma, riscos, custos, qualidade e controle de mudanças quando necessário.
10. Registrar Review e Retrospective e atualizar o backlog.

### 10.3 Texto para adicionar ao README.md

Depois de publicar o arquivo, acrescentar ao README:

```markdown
## Metodologias Ágeis e Gestão Híbrida

- [Plano de execução híbrida, Product Backlog, Sprint e Kanban](docs/12-metodologias-ageis-e-gestao-hibrida.md)
- [Quadro de acompanhamento no GitHub Projects](INSERIR_LINK_REAL_DO_GITHUB_PROJECTS)
```

Substituir `INSERIR_LINK_REAL_DO_GITHUB_PROJECTS` pelo endereço efetivo do quadro.

---

## 11. Checklist de entrega da Aula 14

- [x] Diagnóstico das entregas da EAP e classificação preditiva, ágil ou híbrida.
- [x] Requisitos fixos, incertezas e pontos de validação identificados.
- [x] Backlog com mais de oito itens vinculados à EAP.
- [x] Valor, prioridade, estimativa, responsável sugerido, dependências e critérios de aceitação descritos.
- [x] Objetivo de uma iteração de duas semanas definido.
- [x] Capacidade e reserva calculadas com premissas explícitas.
- [x] Itens selecionados dentro da capacidade planejada.
- [x] Definition of Done e plano de validação incluídos.
- [x] Quadro Kanban e política WIP definidos.
- [x] Bloqueio simulado, alternativas e decisão condicional registrados.
- [x] Impacto nos indicadores de fluxo e acompanhamento explicado.
- [x] Review, feedback e retrospectiva propostos.
- [x] Prompt de IA, auditoria crítica e validação humana registrados.
- [ ] GitHub Project criado e link real inserido.
- [ ] Issues criadas e vinculadas ao quadro.
- [ ] Responsáveis e capacidade confirmados pela equipe.
- [ ] Evidências reais adicionadas conforme os testes forem realizados.
- [ ] Arquivo publicado e linkado no README do repositório.

---

## 12. Roteiro sugerido para apresentação

**Tempo máximo sugerido: 5 minutos.**

**1. Diagnóstico e escolha híbrida — 40 segundos**

“Nosso projeto possui hardware, sistema mecânico, firmware, aplicativo e integração IoT. Por isso, escolhemos uma abordagem híbrida. As partes de segurança, aquisição e validação são controladas de forma mais preditiva, enquanto firmware e aplicativo podem evoluir em ciclos curtos.”

**2. Backlog — 1 minuto**

“Transformamos a EAP em itens de backlog. Cada item está ligado a uma entrega, possui prioridade, estimativa, responsável, dependências e critérios de aceitação. As primeiras prioridades são a integração do ESP32 e do sistema de pesagem, porque desbloqueiam a validação do dosador.”

**3. Iteração e capacidade — 1 minuto**

“Planejamos uma iteração de duas semanas. Consideramos três integrantes com seis horas semanais cada, totalizando 36 horas brutas. Reservamos 20% para reuniões e imprevistos, chegando a 28,8 horas disponíveis. O conjunto de atividades selecionadas soma 22 horas e, portanto, cabe na capacidade planejada.”

**4. Kanban e bloqueio — 1 minuto**

“Propomos um quadro no GitHub Projects com Backlog, A fazer, Em andamento, Em validação, Bloqueado e Concluído. O limite WIP é dois itens em andamento. Simulamos a indisponibilidade da balança de referência: a calibração fica bloqueada, mas as atividades que não dependem dela continuam. Não declaramos a precisão aprovada sem o teste.”

**5. Decisão, IA e retrospectiva — 1 minuto e 20 segundos**

“Comparamos aguardar a balança, solicitar empréstimo ou alugar/comprar um instrumento. A recomendação é buscar primeiro um instrumento emprestado adequado; caso não esteja disponível, aguardamos e replanejamos. Compra ou aluguel exigem cotação e aprovação. A IA ajudou a organizar o backlog e encontrar lacunas, mas as decisões técnicas, os testes e a aprovação continuam sob responsabilidade da equipe.”

---

## 13. Conclusão

A abordagem híbrida permite que o PetDose mantenha controle sobre orçamento, cronograma, segurança e critérios de aceitação sem impedir que o hardware, firmware e aplicativo evoluam por incrementos.

O backlog torna as entregas rastreáveis à EAP; o planejamento da iteração relaciona as atividades à capacidade real da equipe; e o Kanban evidencia o trabalho em andamento e os bloqueios.

A indisponibilidade simulada da balança demonstra que a equipe pode adaptar a ordem de execução sem mascarar uma falha de validação. A calibração permanece pendente até que exista instrumento de referência adequado, e qualquer alteração em orçamento, marcos ou requisitos aprovados deve seguir o processo formal de mudanças.

---

# 12. Sprint Review e Retrospectiva — PetDose

## 12.1 Sprint Review — Sprint 1

**Período planejado:** 06/12/2026 a 19/12/2026.

**Objetivo da Sprint:**

Integrar o ESP32 ao sistema de pesagem composto pela célula de carga e pelo módulo HX711, preparando a leitura e a calibração da quantidade de ração.

### Situação das atividades

| ID | Atividade | Responsável | Status |
|---|---|---|---|
| PB-01 | Definir interfaces elétricas e mapa de I/O | Davi | Em andamento |
| PB-02 | Configurar ESP32 e firmware básico | Davi | A fazer |
| PB-03 | Integrar célula de carga e HX711 | Gustavo | Bloqueado |
| PB-06 | Calibrar célula de carga | Gustavo | Bloqueado |
| PB-15 | Preparar roteiro de testes | Gilmar | Em andamento |
| PB-13 | Documentação técnica e manual | Gilmar | A fazer |

### Demonstração do incremento

Foi realizada uma demonstração da organização do projeto no GitHub Projects, incluindo:

- Organização das atividades no backlog.
- Definição dos responsáveis.
- Priorização das tarefas.
- Planejamento da Sprint de duas semanas.
- Controle de atividades simultâneas com WIP = 2.
- Identificação e registro de impedimentos.

Não foram apresentados resultados de testes físicos, pois as atividades de integração e calibração ainda não foram concluídas.

### Dificuldades identificadas

- Dependência de componentes eletrônicos para integração.
- Necessidade de sincronizar atividades de hardware e firmware.
- Dependência entre integração do sensor e calibração.
- Indisponibilidade simulada da célula de carga e do HX711.

### Decisões tomadas

- Manter o escopo inicialmente aprovado.
- Priorizar atividades independentes do sistema de pesagem.
- Manter o limite WIP de duas atividades.
- Reavaliar as atividades bloqueadas após a disponibilidade dos componentes.

**Classificação:** revisão simulada para fins acadêmicos. A Sprint permanece em andamento.

## 12.2 Simulação de bloqueio e mudança

**Evento simulado:** indisponibilidade temporária da célula de carga e do módulo HX711.

**Duração estimada:** três dias.

### Impactos

| Atividade | Impacto |
|---|---|
| PB-01 | Pode continuar normalmente. |
| PB-02 | Pode avançar conforme as interfaces definidas. |
| PB-03 | Bloqueada temporariamente. |
| PB-06 | Bloqueada temporariamente. |
| PB-13 | Pode continuar normalmente. |
| PB-15 | Pode continuar normalmente. |

### Resposta adotada

A equipe decidiu reorganizar temporariamente a execução, priorizando as atividades que não dependem do conjunto de pesagem.

Medidas propostas:

1. Registrar o bloqueio na Issue PB-03.
2. Verificar a disponibilidade de componentes reserva.
3. Conferir a compatibilidade de eventuais substitutos.
4. Avançar nas atividades independentes.
5. Replanejar a integração e a calibração.

### Análise de mudanças

Neste cenário, não foi identificada necessidade imediata de alteração do escopo ou orçamento.

Entretanto, caso o bloqueio ultrapasse a previsão e comprometa a data de conclusão aprovada, deverá ser aberta uma solicitação formal de mudança.

**Classificação:** simulação acadêmica. Não representa uma indisponibilidade real de componentes.

## 12.3 Sprint Retrospective — PetDose

A retrospectiva tem como finalidade avaliar o processo de trabalho da equipe, identificar dificuldades e estabelecer melhorias para as próximas iterações.

### Pontos positivos

- Organização das tarefas no GitHub Projects.
- Definição de responsáveis para as atividades.
- Identificação das dependências entre hardware e software.
- Utilização do limite WIP para controlar atividades simultâneas.
- Registro dos impedimentos e das decisões tomadas.

### Pontos que precisam melhorar

- Antecipar a aquisição e disponibilidade dos componentes.
- Melhorar o planejamento das atividades que dependem de hardware.
- Acompanhar os bloqueios com maior frequência.
- Fortalecer a comunicação entre os integrantes.
- Registrar evidências durante o desenvolvimento das atividades.

### Ação de melhoria para a próxima Sprint

Implementar uma verificação da disponibilidade dos componentes antes do início de cada atividade que dependa de hardware.

Também deverá ser realizado um acompanhamento periódico das atividades bloqueadas, com registro dos responsáveis e das providências necessárias.

### Resultado esperado

Melhorar a organização da equipe, reduzir impedimentos inesperados, aproveitar melhor a capacidade disponível e aumentar a previsibilidade das entregas.

**Classificação:** retrospectiva simulada para fins acadêmicos.

## 12.4 Lições aprendidas

A aplicação da gestão híbrida no PetDose demonstra a importância de combinar planejamento antecipado com adaptação durante o desenvolvimento.

O uso do GitHub Projects permitiu visualizar as atividades, acompanhar responsáveis, organizar prioridades e identificar bloqueios.

A limitação WIP contribui para evitar o excesso de tarefas simultâneas, enquanto o planejamento por Sprints permite dividir o desenvolvimento em entregas menores e verificáveis.

Conclui-se que a gestão híbrida é adequada ao PetDose porque o projeto possui atividades de hardware e segurança que exigem planejamento e validação formal, enquanto firmware, aplicativo e integração podem evoluir de maneira incremental.

Os resultados técnicos deverão ser confirmados por testes reais antes da conclusão do protótipo.

Assim, o PetDose passa a ter uma proposta de execução progressiva, transparente e verificável, preservando a governança e a responsabilidade técnica do projeto.
