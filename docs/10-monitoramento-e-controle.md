# Plano de Contingência e Resposta à Crise — PetDose

**Projeto:** Dosador Inteligente de Ração para Filhotes — PetDose  
**Disciplina:** Gestão de Projetos Tecnológicos  
**Tema:** Contingências e Simulação de Crise  
**Documento:** `11-contingencias-e-crise.md`

> **Nota sobre o cenário:** esta atividade utiliza uma crise hipotética para fins acadêmicos. Os valores de teste, custos adicionais e prazos apresentados como parte da simulação não representam medições reais do protótipo nem cotações comerciais.

## 1. Identificação do evento e diagnóstico

### 1.1 Contextualização do projeto

O PetDose é um projeto de desenvolvimento de um dosador inteligente de ração para filhotes, utilizando tecnologias de Internet das Coisas (IoT).

O sistema tem como objetivo automatizar a alimentação dos animais, permitindo cadastrar informações como peso e idade, calcular as quantidades de alimento, programar horários e realizar a dispensação automática da ração.

A arquitetura prevista utiliza um ESP32 como unidade de controle, uma célula de carga associada ao módulo HX711 para medição do peso, um mecanismo de acionamento e um aplicativo ou dashboard para acompanhamento das informações.

### 1.2 Descrição da crise simulada

Durante os testes de integração e validação do protótipo, a equipe identifica instabilidade nas medições realizadas pela célula de carga.

O problema provoca divergências entre a quantidade de ração programada e a quantidade efetivamente dispensada pelo equipamento.

Para esta simulação, considerando uma porção programada de 100 gramas, alguns testes hipotéticos apresentam os seguintes resultados: 92 g, 106 g e 108 g.

Essa variação ultrapassa a meta de precisão inicialmente estabelecida no Project Charter, que prevê uma tolerância de aproximadamente ±5%.

A falha compromete uma das principais funcionalidades do PetDose: garantir o fornecimento controlado e preciso das porções de ração.

**Classificação do evento:** incidente técnico de alta severidade, com potencial de se tornar uma crise para o projeto, pois compromete um requisito essencial para a aceitação do protótipo.

**Importante:** os resultados apresentados são dados hipotéticos para a simulação acadêmica, não medições reais do protótipo.

### 1.3 Fatos confirmados e hipóteses

**Fatos considerados no cenário:**

- O PetDose utiliza ESP32 como unidade de controle.
- O projeto prevê uma célula de carga e um módulo HX711 para medição do peso.
- A precisão da dosagem é um critério de sucesso do projeto.
- A meta inicial é trabalhar com uma tolerância de ±5%.
- O sistema precisa passar por testes de precisão e repetibilidade.

**Hipóteses sobre as possíveis causas:**

- Fixação inadequada da célula de carga.
- Vibrações provocadas pelo mecanismo de dispensação.
- Interferências nas conexões elétricas.
- Alimentação elétrica instável.
- Calibração incorreta do sensor.
- Defeito na própria célula de carga ou no módulo HX711.

Essas hipóteses deverão ser verificadas antes da substituição de componentes.

### 1.4 Medidas imediatas de contenção

Diante da ocorrência, a equipe deverá:

1. Suspender os testes de alimentação automática até identificar a causa da falha.
2. Registrar os valores medidos e as condições em que ocorreram.
3. Verificar as conexões elétricas e a fixação mecânica da célula de carga.
4. Preservar os componentes para realização de novos testes.
5. Manter a alimentação dos animais por meios convencionais, sem depender do funcionamento do protótipo.
6. Comunicar a equipe de desenvolvimento e o responsável pelo projeto.

Os testes deverão ocorrer em ambiente controlado, sem deixar um animal depender do funcionamento do protótipo.

## 2. Análise dos impactos no projeto

### 2.1 Impactos no escopo e nas entregas da EAP

A falha afeta principalmente as seguintes entregas:

| Entrega | Descrição | Impacto |
|---|---|---|
| 2 | Projeto eletrônico | Necessidade de verificar o sensor de peso e suas conexões. |
| 3 | Sistema mecânico | Possível necessidade de corrigir a fixação da célula de carga. |
| 8 | Protótipo funcional | Integração comprometida pela instabilidade da medição. |
| 9 | Testes e validação | Testes de precisão e repetibilidade precisam ser refeitos. |

A falha não exige necessariamente alterações no escopo geral do projeto, mas pode exigir modificações no sistema de pesagem e na estrutura mecânica.

### 2.2 Impactos no cronograma

Considerando que a validação da dosagem é uma atividade necessária para a conclusão do protótipo, o problema pode atrasar as etapas posteriores.

Para esta simulação, serão consideradas três possibilidades:

| Situação | Atraso estimado |
|---|---:|
| Repetir calibração sem alterar o hardware | 2 dias |
| Corrigir a montagem e recalibrar o sistema | 3 dias |
| Substituir a célula de carga e o módulo HX711 | 5 dias |

A estimativa considera que a validação está no caminho crítico e não possui folga disponível.

O cronograma deverá ser atualizado conforme a alternativa aprovada e as dependências reais das atividades.

### 2.3 Impactos financeiros

O orçamento preliminar do PetDose apresenta os seguintes valores:

| Categoria | Valor mínimo | Valor máximo |
|---|---:|---:|
| Equipamentos e materiais (CAPEX) | R$ 455,00 | R$ 1.155,00 |
| Despesas operacionais (OPEX) | R$ 325,00 | R$ 1.125,00 |
| **Subtotal** | **R$ 780,00** | **R$ 2.280,00** |
| Reserva de contingência (15%) | R$ 117,00 | R$ 342,00 |
| **Orçamento total** | **R$ 897,00** | **R$ 2.622,00** |

A ocorrência poderá gerar custos adicionais relacionados à substituição de componentes, aquisição de materiais e ajustes mecânicos.

A equipe deverá priorizar o uso da reserva de contingência, respeitando as autorizações necessárias.

### 2.4 Impactos na qualidade e segurança

A precisão da dosagem é fundamental para o funcionamento adequado do equipamento.

Uma quantidade excessiva ou insuficiente de ração pode comprometer a finalidade do projeto. Além disso, a instabilidade do sensor pode provocar registros incorretos no histórico de alimentação.

Portanto, antes da liberação do protótipo, será necessário comprovar:

- Precisão de dosagem dentro da tolerância estabelecida.
- Repetibilidade das medições.
- Funcionamento correto do mecanismo de dispensação.
- Comunicação adequada entre ESP32 e aplicativo.
- Segurança da estrutura física e dos componentes elétricos.

As recomendações nutricionais também deverão permanecer sujeitas à validação de profissionais qualificados, conforme previsto no escopo do projeto.

## 3. Alternativas e tomada de decisão

### 3.1 Alternativas avaliadas

#### Alternativa A — Manter o sistema atual e repetir a calibração

Consiste em realizar novamente a calibração da célula de carga, sem substituir componentes ou modificar a estrutura mecânica.

- **Custo adicional estimado:** R$ 0,00.
- **Prazo estimado:** 2 dias.
- **Vantagem:** não exige novos investimentos.
- **Limitação:** não resolve possíveis problemas mecânicos ou defeitos físicos do sensor.
- **Risco:** a instabilidade pode continuar ocorrendo.

Essa alternativa somente será aceita caso os testes comprovem que a falha estava relacionada exclusivamente à calibração.

#### Alternativa B — Corrigir a montagem mecânica e recalibrar o sistema

Consiste em revisar a fixação da célula de carga, eliminar possíveis interferências mecânicas, verificar as conexões e realizar uma nova calibração.

- **Custo adicional estimado:** R$ 60,00.
- **Prazo estimado:** 3 dias.
- **Vantagem:** permite corrigir possíveis problemas de instalação sem substituir os principais componentes.
- **Limitação:** depende da confirmação de que o sensor não apresenta defeito físico.
- **Risco:** caso o problema esteja no próprio sensor, a intervenção poderá não resolver a falha.

#### Alternativa C — Substituir a célula de carga e o módulo HX711

Consiste em adquirir novos componentes, realizar a substituição, ajustar as conexões e executar novamente os procedimentos de calibração.

- **Custo adicional estimado:** R$ 100,00.
- **Prazo estimado:** 5 dias.
- **Vantagem:** elimina a possibilidade de continuar utilizando componentes defeituosos.
- **Limitação:** exige novas aquisições e testes de integração.
- **Risco:** pode haver necessidade de novos ajustes mecânicos e eletrônicos.

Os valores são estimativas didáticas para a simulação, não cotações comerciais.

### 3.2 Matriz de decisão

Para escolher a melhor alternativa, serão utilizados três critérios:

| Critério | Peso |
|---|---:|
| Confiabilidade técnica | 50% |
| Prazo de execução | 30% |
| Custo financeiro | 20% |
| **Total** | **100%** |

As alternativas receberão notas de 1 a 5, sendo 1 a pior avaliação e 5 a melhor.

| Alternativa | Confiabilidade (50%) | Prazo (30%) | Custo (20%) | Pontuação |
|---|---:|---:|---:|---:|
| A — Recalibração | 2 | 5 | 5 | 3,5 |
| B — Correção mecânica | 4 | 4 | 4 | 4,0 |
| C — Substituição dos componentes | 5 | 2 | 3 | 3,7 |

**Exemplo de cálculo da alternativa B:**

```text
Pontuação = (4 × 0,50) + (4 × 0,30) + (4 × 0,20)
Pontuação = 2,0 + 1,2 + 0,8
Pontuação final = 4,0
```

### 3.3 Decisão final

A equipe recomenda inicialmente a **Alternativa B — Corrigir a montagem mecânica e recalibrar o sistema**.

Essa alternativa apresenta o melhor equilíbrio entre confiabilidade, prazo e custo financeiro. Além disso, permite aproveitar os componentes já adquiridos e evitar gastos desnecessários.

Entretanto, antes da intervenção, deverá ser realizada uma verificação técnica para identificar a origem da instabilidade.

Caso seja constatado defeito físico na célula de carga ou no módulo HX711, a equipe deverá utilizar a Alternativa C como plano de fallback.

A decisão também deverá ser registrada e aprovada pelo responsável competente, especialmente quando envolver utilização da reserva financeira ou alteração do cronograma aprovado.

## 4. Plano de ação e acompanhamento

### 4.1 Ações necessárias

| Ação | Responsável | Prazo estimado | Evidência |
|---|---|---:|---|
| Registrar a ocorrência e interromper os testes automáticos | Gerente do projeto | Imediato | Registro da ocorrência |
| Verificar conexões e alimentação do sensor | Responsável pelo hardware | 1 dia | Relatório de inspeção |
| Inspecionar a fixação mecânica da célula de carga | Responsável pelo sistema mecânico | 1 dia | Registro da inspeção |
| Corrigir a montagem e eliminar interferências | Equipe de desenvolvimento | 2 dias | Registro das alterações |
| Recalibrar o sensor e realizar novos testes | Responsável pelo hardware | 1 dia | Resultados de calibração |
| Validar a precisão e repetibilidade | Equipe de testes | 1 dia | Relatório de validação |
| Atualizar os documentos do projeto | Gerente do projeto | Após aprovação | Documentação atualizada |

Os prazos representam estimativas de execução e poderão ocorrer parcialmente em paralelo.

### 4.2 Critérios para comprovar a solução

Para considerar o problema resolvido, serão realizados testes controlados.

Considerando uma porção programada de 100 gramas, os resultados deverão permanecer entre 95 e 105 gramas.

A equipe deverá:

1. Realizar pelo menos 10 ciclos consecutivos de dosagem.
2. Registrar a quantidade programada e a quantidade efetivamente dispensada.
3. Calcular o erro percentual de cada medição.
4. Verificar se todas as medições atendem à tolerância de ±5%.
5. Repetir os testes para verificar a estabilidade do sistema.

O critério de 10 ciclos consecutivos é uma proposta de validação para esta atividade.

Somente após a aprovação dos testes o sistema poderá avançar para a próxima etapa de validação funcional.

### 4.3 Indicadores de acompanhamento

| Indicador | Meta |
|---|---|
| Precisão da dosagem | ±5% |
| Repetibilidade | 10 ciclos consecutivos aprovados |
| Falhas de dispensação | Nenhuma falha nos ciclos de validação |
| Comunicação ESP32/aplicativo | Funcionamento adequado |
| Segurança do protótipo | Nenhuma condição insegura identificada |

### 4.4 Atualização dos documentos

Após a aprovação da solução, deverão ser atualizados:

- Registro de riscos (Risk Register).
- Cronograma do projeto.
- Orçamento e controle da reserva de contingência.
- Documentação do sistema eletrônico e mecânico.
- Plano de testes e validação.
- Registro de decisões e alterações.
- Documento de contingências e resposta à crise no GitHub.

As alterações deverão preservar o histórico das decisões anteriores.

### 4.5 Riscos residuais

Mesmo após a correção, alguns riscos poderão permanecer:

| Risco residual | Medida preventiva |
|---|---|
| Instabilidade futura do sensor | Realizar calibrações periódicas. |
| Travamento do mecanismo de dispensação | Realizar testes com diferentes porções e tipos de ração previstos no escopo. |
| Falha de comunicação Wi-Fi | Implementar procedimentos de recuperação e sinalização de falhas. |
| Alterações na precisão com o uso | Monitorar os resultados e realizar testes periódicos. |

## 5. Utilização da Inteligência Artificial

A inteligência artificial foi utilizada como ferramenta de apoio para estruturar o diagnóstico da ocorrência, identificar possíveis causas e comparar alternativas de solução.

Foi considerado o seguinte comando:

> Atue como analista de gestão de projetos tecnológicos. Analise uma ocorrência no projeto PetDose, um dosador inteligente de ração para filhotes que utiliza ESP32, célula de carga, módulo HX711 e mecanismo automático de dispensação.
>
> Durante os testes de validação, o sensor de peso apresenta instabilidade, provocando erros superiores à tolerância de ±5%.
>
> Identifique os possíveis impactos no cronograma, orçamento, escopo e qualidade. Apresente três alternativas de solução, considerando custos, prazos, vantagens e riscos. Elabore uma matriz de decisão e proponha um plano de ação.
>
> Não invente resultados de testes ou cotações. Diferencie os dados hipotéticos das informações confirmadas do projeto.

### 5.1 Validação humana

As sugestões da IA foram utilizadas como apoio à análise, mas a decisão final deverá ser avaliada pela equipe de desenvolvimento.

Deverão ser verificados:

- Compatibilidade dos componentes.
- Condições reais de funcionamento do sensor.
- Custos de aquisição e substituição.
- Viabilidade das modificações mecânicas.
- Resultados dos testes de precisão.

A equipe continuará responsável pelas decisões técnicas e gerenciais.

## 6. Conclusão

A ocorrência simulada demonstra que uma falha aparentemente localizada no sistema de pesagem pode comprometer uma das principais funcionalidades do PetDose.

A instabilidade da célula de carga afeta diretamente a precisão da dosagem, a confiabilidade do equipamento e a validação do protótipo.

A análise das alternativas demonstrou que a correção da montagem mecânica, seguida de uma nova calibração, representa inicialmente a solução mais equilibrada para o projeto.

Entretanto, caso seja identificado defeito nos componentes eletrônicos, a substituição da célula de carga e do módulo HX711 deverá ser considerada.

Conclui-se que a gestão adequada de contingências permite reduzir os impactos de eventos inesperados, preservar os recursos financeiros e garantir que as entregas do projeto atendam aos requisitos estabelecidos.

No caso do PetDose, a prioridade deve ser garantir a precisão, a confiabilidade e a segurança do sistema antes de sua utilização.
