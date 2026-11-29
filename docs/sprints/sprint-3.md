# Sprint 3 — Herança, Polimorfismo e Especialização

## A. Identificação

- Grupo: UrbanDrive — Manuela Souza, Alexandre Martins, Itallo Otavio, Wagner Teofilo, Maria Eduarda.
- Período registrado: Semana 3.
- Responsável pelo acompanhamento geral: Wagner Teofilo.
- Registro: [issue #37](https://github.com/ItalloOtavio/UrbanDrive/issues/37).

## B. Objetivo da sprint

Especializar a hierarquia de veículos do **UrbanDrive** criando tipos concretos (`Carro` e `Patinete`), aplicando cálculo polimórfico de aluguel conforme as regras de cada modal, sobrecarga de métodos para registro de manutenções e restrição de herança com `sealed`.

## C. Itens selecionados do Product Backlog

| ID   | Item                       | Prioridade | Justificativa                                              |
| ---- | -------------------------- | ---------- | ---------------------------------------------------------- |
| PB09 | Especialização de veículos | Média      | Define os tipos concretos que usarão regras próprias.      |
| PB10 | Cálculo polimórfico        | Média      | Usa a hierarquia para calcular o aluguel de cada veículo.  |
| PB11 | Manutenção com sobrecarga  | Média      | Permite registrar manutenção geral e substituição de peça. |

## D. Planejamento das tarefas

O grupo distribuiu as tarefas entre os integrantes e não estimou o esforço durante o planejamento desta sprint.

| Issue                                                       | Tarefa                                   | Item    | Responsável       | Estimativa de esforço |
| ----------------------------------------------------------- | ---------------------------------------- | ------- | ----------------- | --------------------- |
| [#38](https://github.com/ItalloOtavio/UrbanDrive/issues/38) | Criar Carro                              | PB09    | Maria Eduarda     | Não estimado          |
| [#39](https://github.com/ItalloOtavio/UrbanDrive/issues/39) | Criar Patinete                           | PB09    | Itallo Otavio     | Não estimado          |
| [#40](https://github.com/ItalloOtavio/UrbanDrive/issues/40) | Implementar o cálculo de aluguel         | PB10    | Alexandre Martins | Não estimado          |
| [#41](https://github.com/ItalloOtavio/UrbanDrive/issues/41) | Implementar manutenção com sobrecarga    | PB11    | Wagner Teofilo    | Não estimado          |
| [#42](https://github.com/ItalloOtavio/UrbanDrive/issues/42) | Testar herança, sobrescrita e sobrecarga | PB09–11 | Wagner Teofilo    | Não estimado          |
| [#43](https://github.com/ItalloOtavio/UrbanDrive/issues/43) | Demonstrar o polimorfismo no console     | PB10    | Manuela Souza     | Não estimado          |
| [#44](https://github.com/ItalloOtavio/UrbanDrive/issues/44) | Atualizar o diagrama de classes          | PB09–11 | Maria Eduarda     | Não estimado          |

## E. Critérios de aceitação

- Carro rejeita quantidade de portas inválida e Patinete rejeita autonomia inválida. Patinete é sealed.
- Uma referência Veiculo usa a regra do tipo concreto. O carro soma o seguro por dia e o patinete aplica 10% de desconto a partir do sétimo dia.
- As duas versões de RealizarManutencao registram o serviço no histórico. A versão com peça identifica a peça substituída.

## F. Entregáveis previstos

Hierarquia de veículos, demonstração dos cálculos e da manutenção no console, testes dos comportamentos especializados, diagrama atualizado, backlog e registro dos resultados.

## G. Resultado da sprint

O [quadro de tarefas](../evidencias/sprint-3/quadro-tarefas.png) registra 7 de 7 subtarefas concluídas.

| Artefato | Arquivo | Descrição |
|

### Conceitos aplicados

- **Herança (`:`):** `Carro` e `Patinete` herdam atributos, validações e comportamentos base de `Veiculo`, reutilizando seu construtor via `: base(...)`.
- **Polimorfismo por Sobrescrita (`virtual` / `override`):**
  - `Veiculo.CalcularAluguel(int dias)` define o cálculo base (`ValorBaseDiaria * dias`).
  - `Carro.CalcularAluguel(int dias)` sobrescreve o método adicionando a taxa diária de seguro (`base.CalcularAluguel(dias) + ConfiguradorSistema.TaxaSeguro * dias`).
  - `Patinete.CalcularAluguel(int dias)` sobrescreve o método aplicando **10% de desconto** (`total *= 0.90`) para locações de 7 dias ou mais.
- **Classe Selada (`sealed`):** A classe `Patinete` foi definida como `public sealed class Patinete`, impedindo novas derivações na hierarquia.
- **Sobrecarga de Métodos (_Overloading_):** `Veiculo` implementa duas assinaturas para `RealizarManutencao`:
  - `RealizarManutencao()`: registra manutenção preventiva geral.
  - `RealizarManutencao(string pecaSubstituida)`: valida e registra manutenção corretiva detalhando a peça substituída no `HistoricoManutencoes`.

### Evidências

- [Manutenção com sobrecarga — PR #88](https://github.com/ItalloOtavio/UrbanDrive/pull/88)
- [Testes dos comportamentos especializados — PR #89](https://github.com/ItalloOtavio/UrbanDrive/pull/89)
- [Casos de teste em HerancaPolimorfismoTests.cs](../../src/UrbanDrive.Tests/HerancaPolimorfismoTests.cs)
- [Diagrama da Sprint 3](../diagramas/Diagrama%20Sprint%203.png)
- [Resultado dos testes de herança e polimorfismo — 10 aprovados, 0 falhas](../evidencias/sprint-3/resultado-testes.txt)

## H. Retrospectiva

- **Pontos positivos:**
  - Aplicação prática e coesa de sobrescrita (`override`) e sobrecarga em cenários reais do domínio.
  - Uso de referências da superclasse (`Veiculo`) na `Frota` e na `Locacao` sem necessidade de condicionais `if/else` por tipo de veículo.
- **Dificuldades e melhorias aplicadas:**
  - Gerenciamento de Pull Requests encadeados (implementação de sobrecarga na classe base seguida de PR exclusivo de testes), exigindo reaprovação após atualização da `main` (_stale review dismissed_).

**Planejamento e esforço.** O quadro permite acompanhar as entregas por responsável. Como o grupo não estimou o esforço por tarefa, não foi possível comparar o esforço previsto com o realizado.

**Melhoria proposta.** Vincular a saída da execução dos testes à tarefa correspondente quando ela for encerrada.
