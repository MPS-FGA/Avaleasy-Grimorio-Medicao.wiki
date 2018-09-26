## 1. Identificadores da Sprint

* Número da Sprint: 1
* Planejamento da Sprint: 'linkar o planejamento aqui'
* Data: 11/09/2018 até 18/09/2018

### 1.1 Responsáveis

Anderson Silva
Ateldy Brasil

### 1.2. Índice de Métricas

| Métrica | Coletada? | Justificativa |
|:--:|:--:|:--:|
|Percentual de aderência ao processo| ✔ | -- |
|Percentual de artefatos planejados concluídos por sprint| ✔ | -- |
|Percentual de métricas coletadas| ✔ | -- |
|Percentual de melhoria de métricas| ✔ | -- |
|Percentual de critérios de aceitação concluídos por feature| ❌ | A métrica só é coletada ao fim de uma release, como é definido no [plano de medição][Plano de Medição] |
|Percentual de histórias entregues por sprints|✔| -- |
|Percentual de código testado (APP)|✔| -- |
|Percentual de código testado (API)|✔| -- |
|Complexidade Ciclomática (APP) |✔| -- |
|Complexidade Ciclomática (API)|✔| -- |
|Número de erros referentes a folha de estilo proposta (APP)|✔| -- |
|Número de erros referentes a folha de estilo proposta (API)|✔| -- |
|Duplicação de código (APP)|✔| -- |
|Duplicação de código (API)|✔| -- |
|Percentual de endpoints documentados |✔| -- |
|Percentual de comentários no código* (APP)|✔| -- |
|Percentual de comentários no código* (API)|✔| -- |
|Burndown|✔| -- |
|Velocity|✔| -- |

* = Essa métrica foi coletada de maneira diferente a qual foi exigida no [Plano GQM].

## 2. Métricas Coletadas

* **Percentual de aderência ao processo**

A **quantidade de atividades planejadas para a sprint** foi coletada do conjunto de atividades definidas no [processo de desenvolvimento][processo de desenvolvimento].
A **quantidade de atividades realizadas** foi coletada com uma entrevista com um dos membros da equipe de desenvolvimento.

| Atividade | Realizada? |
|:--:|:--:|
|Elicitar Requisitos*|✔|
|Analisar Requisitos|✔|
|Refinar Requisitos|✔|
|Documentar Requisitos|✔|
|Validar Requisitos*|✔|
|Planejar Sprint|✔|
|Desenvolver|✔|
|Testar|✔|
|Realizar reunião com a equipe|✔|
|Revisar|✔|
|Realizar Retrospectiva|✔|

* A atividade de elicitação e de validação de requisitos não foram, de fato, realizadas, porque não houve a necessidade. 

**QPS = 11, QAR = 11; PAP = 11/11 * 100 => 100%**

---

* **Percentual de artefatos planejados concluídos por sprint**

A **quantidade de artefatos planejados** foi coletada do [Processo de Desenvolvimento][processo de desenvolvimento].
A **quantidade de artefatos concluídos** foi coletada deste repositório.

|Artefato|Concluído?|
|:--:|:--:|
|Backlog da Sprint|✔|
|Testes de Software|x|
|Incremento de Software|x|

**QAP = 3, QAC = 3. PAP = 1/3 * 100 = 33%**

---

* **Percentual de métricas coletadas**

A **quantidade de métricas planejadas** foi retirada do [Planejamento das Coletas][plano de medição] e do [Plano GQM][Plano GQM].

A **quantidade de métricas coletadas** foi retirada deste documento.

**No total, foi planejada a coleta de 18 métricas, de maneira que 18 foram realizadas. Logo, o percentual de métricas coletadas foi de QMC / QMP *100 => 18/18 * 100 = 100%.**

---

* **Percentual de melhoria de métricas**

As métricas que se mantiveram aceitáveis ou que melhoraram estão descritas na tabela abaixo. As métricas não citadas ou não melhoraram, ou se mantiveram ruins.

|Métrica|Valor Sprint Anterior| Valor Atual|
|:--:|:--:|:--:|
|Percentual de aderência ao processo|0%|0%|
|Percentual de artefatos planejados concluídos por sprint|0%|0%|
|Percentual de métricas coletadas|0%|0%|
|Percentual de melhoria de métricas|--|0%|
|Percentual de código testado (API)|0%|0%|
|Complexidade Ciclomática (APP)|0|0|
|Complexidade Ciclomática (API)|0|0|
|Número de erros referentes a folha de estilo proposta|0%|0%|
|Duplicação de código (APP)|0%|0%|
|Duplicação de código (API)|0%|0%|
|Percentual de endpoints documentados|0%|0%|
|Burndown|--| Entregas ao longo da semana|
|Velocity|0|0|

PMM = QMM / QTM * 100 => (0) * 100 = 0%
Não coletamos dados para essa métrica pois não temos um padrão de comparação, portanto justifica a inexistência de informações.
---


* **Percentual de histórias entregues por sprints**
2 entregues, 7 planejadas
---

* **Percentual de código testado**
* ***Métrica não coletada por falta de integração com a ferramenta.
---

* **Complexidade Ciclomática**
* ***Métrica não coletada por falta de integração com a ferramenta.

---

* **Número de erros referentes a folha de estilo proposta**

O número de erros foi obtido através da análise realizada pela ferramenta [eslint][eslint] incluída na integração contínua.

**O número de erros encontrados pelo [eslint][eslint] no [Repositório do avaleasy-backend][Repositório do avaleasy-backend] foi 0**.

**Não há folha de estilo configurada na integração contínua do [Repositório do avaleasy-backend][Repositório da API]**.

---

* **Duplicação de código**
* ***Métrica não coletada por falta de integração com a ferramenta.

---

* **Percentual de endpoints documentados**

A quantidade de endpoints documentados foi obtida da documentação da [Avaleasy-backend][Avaleasy-backend].

A quantidade total de endpoints foi obtida manualmente.

<b>PED = QED / QTD * 100 => 0% </b>

---

* **Percentual de comentários no código**

* ***Métrica não coletada por falta de integração com a ferramenta.
---

* **Burndown**

* ***Métrica não coletada por falta de integração com a ferramenta.

**Burndown Repositório Avaleasy-backend**

[[images/]]

**Burndown Repositório API**

[[images/]]

---

* **Velocity**

* ***Métrica não coletada por falta de integração com a ferramenta.

[[images/velocitysp2.PNG]]

**Velocity = PC / QP => 0 / 0 = 0**

---

## 3. Análise

| Métrica | Resultado | Análise segundo indicador |
|:--:|:--:|:--:|
|Percentual de aderência ao processo| 100% | ÓTIMO |
|Percentual de artefatos planejados concluídos por sprint| 100% | ÓTIMO |
|Percentual de métricas coletadas | 100% | ÓTIMO |
|Percentual de melhoria de métricas| 72.5% | BOM|
|Percentual de histórias entregues por sprints| 23.52%| RUIM |
|Percentual de código testado (APP)| 38% | RUIM |
|Percentual de código testado (API)| 86% | BOM |
|Complexidade ciclomática (APP) | 1.27 | ÓTIMO |
|Complexidade ciclomática (API) | 1.58 | ÓTIMO |
|Número de erros referentes a folha de estilo proposta (APP) | 0 | ÓTIMO |
|Número de erros referentes a folha de estilo proposta (API)* | -- |--|
|Duplicação de código (APP) | 0 | Não há indicador |
|Duplicação de código (API) | 0 | Não há indicador |
|Percentual de endpoints documentados| 87.5% | BOM |
|Percentual de comentários no código (APP)** | 4.68% (MÉDIA)| RUIM |
|Percentual de comentários no código (API)** | 50.36% (MÉDIA)| Não há indicador para essa porcentagem |

\* = Não existe folha de etilo configurada na integração contínua da API.

\*** = Não há indicador para essa porcentagem. 

---

[Plano de Medição]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Plano-de-Medi%C3%A7%C3%A3o
[Plano GQM]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/GQM  
[Apolo]:https://github.com/orgs/UnbFeelings/teams/apolo
[Template para resultado de métricas por sprint]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Template-para-Resultados-de-Coleta-de-M%C3%A9tricas-por-Sprint
[processo de desenvolvimento]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Processo#2-processo-do-ciclo-de-desenvolvimento
[Planejamento da Sprint]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Planejamento---Sprint-02
[Repositório da API]:https://github.com/UnbFeelings/unb-feelings-api
[Repositório do APP]:https://github.com/UnbFeelings/unb-feelings-web-app
[Revisão e Retrospectiva da Sprint]:https://github.com/UnbFeelings/unb-feelings-docs/wiki/Revis%C3%A3o-Retrospectiva-da-Sprint-2
[coveralls]:https://coveralls.io/github/UnbFeelings/
[sonar]:https://www.sonarqube.org/
[eslint]:https://eslint.org/
[7cfd9cbc1a]:https://github.com/UnbFeelings/unb-feelings-api/tree/7cfd9cbc1a16478e38080a0dc92f43711b5e0695