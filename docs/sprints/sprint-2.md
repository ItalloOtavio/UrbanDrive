# Sprint 2 — Relacionamentos entre Objetos e Membros Estáticos

## A. Identificação

- Grupo: UrbanDrive — Manuela Souza, Alexandre Martins, Itallo Otavio, Wagner Teofilo, Maria Eduarda.
- Período registrado: Semana 2.
- Responsável pelo acompanhamento geral: Alexandre Martins.
- Registro: [issue #28](https://github.com/ItalloOtavio/UrbanDrive/issues/28).

## B. Objetivo da sprint

Expandir o núcleo do domínio do sistema **UrbanDrive** para suportar o gerenciamento completo de motoristas, habilitações (CNH), frotas corporativas, contratos de locação e configurações globais do sistema, aplicando os diferentes tipos de relacionamento entre objetos e membros estáticos da linguagem C#.

## C. Itens selecionados do Product Backlog

| ID   | Item                       | Prioridade | Justificativa                                    |
| ---- | -------------------------- | ---------- | ------------------------------------------------ |
| PB05 | Motorista e CNH            | Alta       | Fornece o motorista autorizado para a locação.   |
| PB06 | Frota                      | Alta       | Agrupa os veículos já modelados.                 |
| PB07 | Configuração compartilhada | Alta       | Centraliza a taxa e o contador.                  |
| PB08 | Locação                    | Média      | Depende da existência do motorista e do veículo. |

## D. Planejamento das tarefas

O grupo distribuiu as tarefas entre os integrantes e não estimou o esforço durante o planejamento desta sprint.

| Issue                                                       | Tarefa                                     | Item    | Responsável       | Estimativa de esforço |
| ----------------------------------------------------------- | ------------------------------------------ | ------- | ----------------- | --------------------- |
| [#29](https://github.com/ItalloOtavio/UrbanDrive/issues/29) | Criar CNH                                  | PB05    | Manuela Souza     | Não estimado          |
| [#30](https://github.com/ItalloOtavio/UrbanDrive/issues/30) | Criar Motorista com composição             | PB05    | Manuela Souza     | Não estimado          |
| [#31](https://github.com/ItalloOtavio/UrbanDrive/issues/31) | Criar Frota com agregação                  | PB06    | Alexandre Martins | Não estimado          |
| [#32](https://github.com/ItalloOtavio/UrbanDrive/issues/32) | Criar ConfiguradorSistema                  | PB07    | Alexandre Martins | Não estimado          |
| [#33](https://github.com/ItalloOtavio/UrbanDrive/issues/33) | Criar Locacao com associação               | PB08    | Itallo Otavio     | Não estimado          |
| [#34](https://github.com/ItalloOtavio/UrbanDrive/issues/34) | Testar relacionamentos e membros estáticos | PB05–08 | Itallo Otavio     | Não estimado          |
| [#35](https://github.com/ItalloOtavio/UrbanDrive/issues/35) | Demonstrar a interação no console          | PB05–08 | Wagner Teofilo    | Não estimado          |
| [#36](https://github.com/ItalloOtavio/UrbanDrive/issues/36) | Atualizar o diagrama de classes            | PB05–08 | Maria Eduarda     | Não estimado          |

## E. Critérios de aceitação

- O motorista criado possui CNH própria. Uma CNH vencida impede a locação.
- Adicionar um veículo permite buscá-lo pela placa. Uma segunda inclusão com a mesma placa é recusada. Remover o veículo da frota preserva o objeto.
- O contador é compartilhado entre frotas. Uma taxa de seguro negativa preserva o valor anterior.
- Uma locação válida associa motorista e veículo. A aplicação rejeita zero dias e períodos negativos.

## F. Entregáveis previstos

Classes do domínio, demonstração das interações no console, testes de relacionamentos e membros estáticos, diagrama atualizado, backlog e registro dos resultados.

## G. Resultado da sprint

O [quadro de tarefas](../evidencias/sprint-2/quadro-tarefas.png) registra 8 de 8 subtarefas concluídas.

| Artefato | Arquivo | Descrição |
|

### Conceitos aplicados

- **Composição:** Implementada entre `Motorista` e `CNH`. O objeto `Motorista` instancia e gerencia internamente o ciclo de vida de sua habilitação (`Habilitacao`), garantindo que nenhuma locação seja efetivada caso `Habilitacao.EstaValida()` retorne falso.
- **Agregação:** Implementada entre `Frota` e `Veiculo`. A frota mantém uma lista de veículos existentes (`AdicionarVeiculo`, `RemoverVeiculo`, `BuscarPorPlaca`, `ListarVeiculos`), bloqueando placas duplicadas sem destruir os veículos caso sejam removidos da coleção.
- **Associação:** Implementada em `Locacao`, conectando um `Motorista` válido a um `Veiculo` por uma quantidade positiva de dias (`Dias > 0`).
- **Membros Estáticos (`static`):** Implementados na classe `ConfiguradorSistema` para compartilhar globalmente a `TaxaSeguro` diária e o contador total de veículos instanciados no sistema (`TotalVeiculosCriados` / `RegistrarVeiculoCriado()`).

### Evidências

- [Demonstração no console — PR #83](https://github.com/ItalloOtavio/UrbanDrive/pull/83)
- [Casos de teste em RelacionamentosTests.cs](../../src/UrbanDrive.Tests/RelacionamentosTests.cs)
- [Casos de teste em ConfiguradorSistemaTests.cs](../../src/UrbanDrive.Tests/ConfiguradorSistemaTests.cs)
- [Diagrama da Sprint 2](../diagramas/Diagrama%20Sprint%202.png)
- [Resultado dos testes de relacionamentos e configuração — 44 aprovados, 0 falhas](../evidencias/sprint-2/resultado-testes.txt)

## H. Retrospectiva

- **Pontos positivos:**
  - Divisão clara das entidades entre os integrantes da equipe com Pull Requests revisados antes do merge na `main`.
  - Cobertura de testes robusta logo na criação das regras de CNH vencida e duplicidade de placa na frota.
- **Dificuldades e melhorias aplicadas:**
  - Sincronização de estado estático (`ConfiguradorSistema.TaxaSeguro`) entre testes paralelos do xUnit; resolvido definindo explicitamente os valores esperados no início de cada caso de teste.

**Planejamento e esforço.** O quadro permite acompanhar as entregas por responsável. Como o grupo não estimou o esforço por tarefa, não foi possível comparar o esforço previsto com o realizado.

**Melhoria proposta.** Vincular a saída da execução dos testes à tarefa correspondente quando ela for encerrada.
