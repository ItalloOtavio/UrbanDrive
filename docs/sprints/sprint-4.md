# Sprint 4 — Abstração, interfaces e consolidação do sistema

## A. Identificação

- **Grupo:** UrbanDrive
- **Integrantes:** Itallo Otavio, Manuela Souza, Alexandre Martins, Wagner Teofilo e Maria Eduarda
- **Número da sprint:** 4
- **Período:** 1 Semana.
- **Responsável pelo acompanhamento geral:** Itallo Otavio.
- **Registro da sprint:** [Issue #45 — Sprint 4](https://github.com/ItalloOtavio/UrbanDrive/issues/45)

## B. Objetivo da sprint

Entregar uma versão integrada do UrbanDrive que permita cadastrar e consultar veículos, comparar aluguéis, registrar manutenções, recarregar veículos elétricos e gerar relatórios pelo console. Ao final da sprint, o grupo deve conseguir executar o sistema e demonstrar como a abstração, as interfaces e o polimorfismo aparecem nessas operações.

## C. Itens selecionados do Product Backlog

As prioridades seguem o [Product Backlog do UrbanDrive](../product-backlog.md).

| ID   | Requisito ou item                                                                 | Prioridade | Justificativa                                                                                                                         |
| ---- | --------------------------------------------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| PB12 | Tornar `Veiculo` abstrata e criar a interface `IImprimivel`.                      | Média      | A hierarquia da Sprint 3 permite trabalhar com veículos concretos e reunir os relatórios das entidades por meio de um contrato comum. |
| PB13 | Criar a interface `IEletrico` e aplicá-la em `Patinete` e `CarroEletrico`.        | Média      | Os dois tipos de veículo possuem bateria e precisam oferecer a operação de recarga.                                                   |
| PB14 | Disponibilizar cadastro, consulta e demonstração dos comportamentos pelo console. | Média      | O menu permite usar e testar em uma mesma aplicação as funcionalidades desenvolvidas ao longo das sprints.                            |
| PB15 | Concluir a documentação de execução, a apresentação e o relatório final.          | Baixa      | O grupo precisa explicar como executar o projeto, demonstrar as funcionalidades e registrar as decisões tomadas.                      |

## D. Planejamento das tarefas

O grupo distribuiu as tarefas nas issues #46 a #55. Não foram feitas estimativas de esforço durante o planejamento da Sprint 4. Por esse motivo, a coluna de estimativa registra “Não estimado” em todas as tarefas.

| ID  | Tarefa                                                                                                                                                                   | Item relacionado       | Responsável no quadro | Estimativa de esforço |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------- | --------------------- | --------------------- |
| T01 | [Tornar `Veiculo` abstrata](https://github.com/ItalloOtavio/UrbanDrive/issues/46) e adaptar os testes que criavam instâncias diretamente.                                | PB12                   | Alexandre Martins     | Não estimado          |
| T02 | [Criar a interface `IImprimivel`](https://github.com/ItalloOtavio/UrbanDrive/issues/47), definir `GerarRelatorio()` e implementar o contrato nas entidades selecionadas. | PB12                   | Alexandre Martins     | Não estimado          |
| T03 | [Criar a interface `IEletrico`](https://github.com/ItalloOtavio/UrbanDrive/issues/48), definir `Recarregar()` e aplicar o contrato em `Patinete`.                        | PB13                   | Manuela Souza         | Não estimado          |
| T04 | [Criar a classe `CarroEletrico`](https://github.com/ItalloOtavio/UrbanDrive/issues/49) com nível de bateria e recarga, usando `Carro` como classe-base.                  | PB13                   | Manuela Souza         | Não estimado          |
| T05 | [Criar o menu do console](https://github.com/ItalloOtavio/UrbanDrive/issues/50) com cadastro, consulta, locação, manutenção, recarga e relatórios.                       | PB14                   | Itallo Otavio         | Não estimado          |
| T06 | [Resolver as pendências das sprints anteriores](https://github.com/ItalloOtavio/UrbanDrive/issues/51).                                                                   | Integração das sprints | Itallo Otavio         | Não estimado          |
| T07 | [Executar os testes finais](https://github.com/ItalloOtavio/UrbanDrive/issues/52) de abstração, interfaces e integração.                                                 | PB12, PB13 e PB14      | Wagner Teofilo        | Não estimado          |
| T08 | [Finalizar o diagrama de classes](https://github.com/ItalloOtavio/UrbanDrive/issues/53) com a classe abstrata, as interfaces e `CarroEletrico`.                          | PB12 e PB13            | Maria Eduarda         | Não estimado          |
| T09 | [Escrever a documentação](https://github.com/ItalloOtavio/UrbanDrive/issues/54) de execução e o relatório final com a evolução das sprints.                              | PB15                   | Wagner Teofilo        | Não estimado          |
| T10 | [Preparar a apresentação](https://github.com/ItalloOtavio/UrbanDrive/issues/55) e o roteiro de demonstração do sistema.                                                  | PB15                   | Maria Eduarda         | Não estimado          |

## E. Critérios de aceitação

| Item                          | Como verificar                                                                                                                                                                                                                  |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PB12 — Abstração              | Conferir que `Veiculo` é abstrata e que a frota reúne objetos concretos, como `Carro` e `Patinete`, em uma coleção de veículos.                                                                                                 |
| PB12 — Relatórios             | Usar a opção 9 do menu e verificar se os relatórios apresentam os dados das entidades que implementam `IImprimivel`.                                                                                                            |
| PB13 — Recarga                | Usar a opção 8 para recarregar um patinete ou carro elétrico com bateria abaixo de 100%. Consultar o veículo e verificar se o nível chegou a 100%.                                                                              |
| PB14 — Cadastro e consulta    | Cadastrar um veículo pela opção 1 e consultar a placa pela opção 2. Conferir se o modelo e a diária correspondem aos valores cadastrados. Tentar repetir a placa e verificar se o sistema informa o problema e retorna ao menu. |
| PB14 — Cálculo polimórfico    | Com os dados iniciais e o seguro de R$ 25,00 por dia, escolher a opção 6 e informar sete dias. O Onix deve custar R$ 1.225,00 e o Patinete Urban deve custar R$ 252,00.                                                         |
| Testes finais                 | Compilar a solução, executar o projeto de testes e conferir se o resumo apresenta zero falhas. Guardar a evidência da execução.                                                                                                 |
| PB15 — Entrega e apresentação | Seguir o README para executar o projeto, conferir o diagrama com o código e demonstrar as principais funcionalidades pelo console.                                                                                              |

## F. Entregáveis previstos

- Código integrado dos projetos de modelos, console e testes.
- Aplicação executável com cadastro, consulta e demonstração das operações.
- Product Backlog atualizado e registro dos resultados da sprint.
- Diagrama final de classes.
- Evidências dos testes finais e da comparação de aluguéis.
- README com instruções de instalação, execução e testes.
- Relatório final com a evolução das sprints, decisões e dificuldades.
- Apresentação e roteiro de demonstração.

## G. Resultado da sprint

A situação abaixo considera o quadro do projeto e a versão dos arquivos revisada pelo grupo. As observações registram os ajustes identificados durante a conferência da entrega.

| Item ou tarefa                                   | Situação                                 | Evidência                                                                                                                                                                                               | Observações                                                                                                                                                                                                                                  |
| ------------------------------------------------ | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Comparar o aluguel da frota por sete dias        | Concluído                                | [Comparação de aluguel](../evidencias/sprint-4/comparacao-aluguel-7-dias.png)                                                                                                                           | Com os dados iniciais, o Onix custou R$ 1.225,00 com seguro. O Patinete Urban custou R$ 252,00 com desconto de 10%.                                                                                                                          |
| Executar os testes finais e registrar a execução | Concluído no quadro                      | [Issue #52](https://github.com/ItalloOtavio/UrbanDrive/issues/52), [resultado dos testes](../evidencias/sprint-4/resultado-testes.png) e [PR #103](https://github.com/ItalloOtavio/UrbanDrive/pull/103) | Wagner ficou responsável pela tarefa de testes. Alexandre registrou as capturas dos testes e da comparação de aluguel, integradas à `main` pelo PR #103.                                                                                     |
| Tornar `Veiculo` abstrata                        | Concluído                                | [Veiculo.cs](../../src/UrbanDrive.Models/Entities/Veiculo.cs)                                                                                                                                           | A frota usa o tipo `Veiculo` e armazena objetos concretos, como `Carro` e `Patinete`.                                                                                                                                                        |
| Gerar relatórios com `IImprimivel`               | Concluído                                | [IImprimivel.cs](../../src/UrbanDrive.Models/IImprimivel.cs) e [Motorista.cs](../../src/UrbanDrive.Models/Entities/Motorista.cs)                                                                        | A interface define `GerarRelatorio()`. A opção 9 reúne os relatórios no console.                                                                                                                                                             |
| Implementar os recursos elétricos                | Concluído                                | [Patinete.cs](../../src/UrbanDrive.Models/Entities/Patinete.cs) e [CarroEletrico.cs](../../src/UrbanDrive.Models/Entities/CarroEletrico.cs)                                                             | As duas classes implementam `IEletrico`. A opção 8 permite recarregar a bateria até 100%.                                                                                                                                                    |
| Cadastrar e consultar veículos pelo console      | Concluído                                | [MenuConsole.cs](../../src/UrbanDrive.App/MenuConsole.cs)                                                                                                                                               | A opção 1 cadastra um veículo, a opção 2 consulta pela placa e a opção 3 lista a frota.                                                                                                                                                      |
| Resolver pendências das sprints anteriores       | Concluído no quadro                      | [Issue #51](https://github.com/ItalloOtavio/UrbanDrive/issues/51) e [registro da Sprint 1](sprint-1.md)                                                                                                 | A tarefa atribuída a Itallo está marcada como `Done`. Falta detalhar no registro quais pendências de revisão de PRs e de padronização dos commits foram resolvidas.                                                                          |
| Finalizar o diagrama de classes                  | Concluído no quadro, com ajuste pendente | [Issue #53](https://github.com/ItalloOtavio/UrbanDrive/issues/53) e [diagrama da Sprint 4](../diagramas/Diagrama%20Sprint%204.png)                                                                      | O diagrama já mostra `CalcularAluguel` como `virtual` e os dados da CNH recebidos pelo construtor de `Motorista`. Falta ajustar `CarroEletrico` para representar o nível de bateria e indicar que o cálculo de aluguel é herdado de `Carro`. |
| Escrever a documentação                          | Concluído                                | [Issue #54](https://github.com/ItalloOtavio/UrbanDrive/issues/54), [README](../../README.md) e [relatório final](../relatorio-final.md)                                                                 | O README informa o pré-requisito do .NET 10 e os comandos para compilar, testar e executar o sistema. O relatório final registra a evolução das quatro sprints, as decisões e as dificuldades do grupo.                                      |
| Preparar a apresentação                          | Concluído                                | [Issue #55](https://github.com/ItalloOtavio/UrbanDrive/issues/55) e [demonstração do aluguel](../evidencias/sprint-4/comparacao-aluguel-7-dias.png)                                                     | Maria Eduarda ficou responsável pela preparação da apresentação. O roteiro foi concluído e inclui a comparação de aluguéis no console.                                                                                                       |

## H. Retrospectiva

### 1. O que funcionou bem?

A opção de comparar os aluguéis permitiu mostrar o polimorfismo usando os veículos da própria frota. Ao informar sete dias, conseguimos observar duas regras na mesma tela: o carro acrescentou o seguro diário e o patinete aplicou o desconto de 10%. Guardamos a captura dessa demonstração junto com a dos testes no PR #103.

### 2. Quais foram as principais dificuldades?

A transformação de `Veiculo` em classe abstrata exigiu adaptar testes das sprints anteriores que criavam essa classe diretamente. Também foi preciso reunir as capturas e vinculá-las às tarefas para que outra pessoa pudesse conferir os resultados no repositório.

### 3. O planejamento foi adequado ao esforço necessário?

A divisão em issues deixou claro quem ficou responsável por cada tarefa. O grupo não estimou o esforço das atividades, por isso não foi possível comparar o tempo previsto com o realizado. No fechamento, usamos o quadro para acompanhar as entregas de cada integrante.

### 4. O que pode ser melhorado?

No próximo projeto, podemos estimar cada tarefa em horas durante o planejamento e revisar essa previsão ao longo da sprint. Também podemos anexar o PR ou a evidência assim que cada tarefa for concluída. Isso facilita a conferência da entrega pelo grupo.
