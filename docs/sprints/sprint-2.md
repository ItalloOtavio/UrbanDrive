# Sprint 2 — Relacionamentos entre Objetos e Membros Estáticos

**Período:** Semana 2  
**Status:** Concluída  
**Quadro de Acompanhamento:** [GitHub Projects — UrbanDrive](https://github.com/users/ItalloOtavio/projects/11)

---

## 1. Objetivo da Sprint

Expandir o núcleo do domínio do sistema **UrbanDrive** para suportar o gerenciamento completo de motoristas, habilitações (CNH), frotas corporativas, contratos de locação e configurações globais do sistema, aplicando os diferentes tipos de relacionamento entre objetos e membros estáticos da linguagem C#.

---

## 2. Conceitos de POO Aplicados

- **Composição:** Implementada entre `Motorista` e `CNH`. O objeto `Motorista` instancia e gerencia internamente o ciclo de vida de sua habilitação (`Habilitacao`), garantindo que nenhuma locação seja efetivada caso `Habilitacao.EstaValida()` retorne falso.
- **Agregação:** Implementada entre `Frota` e `Veiculo`. A frota mantém uma lista de veículos existentes (`AdicionarVeiculo`, `RemoverVeiculo`, `BuscarPorPlaca`, `ListarVeiculos`), bloqueando placas duplicadas sem destruir os veículos caso sejam removidos da coleção.
- **Associação:** Implementada em `Locacao`, conectando um `Motorista` válido a um `Veiculo` por uma quantidade positiva de dias (`Dias > 0`).
- **Membros Estáticos (`static`):** Implementados na classe `ConfiguradorSistema` para compartilhar globalmente a `TaxaSeguro` diária e o contador total de veículos instanciados no sistema (`TotalVeiculosCriados` / `RegistrarVeiculoCriado()`).

---

## 3. Entregas Realizadas

| Artefato | Arquivo | Descrição |
|---|---|---|
| Entidade `CNH` | `src/UrbanDrive.Models/Entities/CNH.cs` | Validação de número, categoria e data de validade (`EstaValida()`). |
| Entidade `Motorista` | `src/UrbanDrive.Models/Entities/Motorista.cs` | Encapsulamento de nome, CPF e composição obrigatória com `CNH`. |
| Entidade `Frota` | `src/UrbanDrive.Models/Entities/Frota.cs` | Cadastro, busca por placa, listagem e remoção de veículos sem duplicidade. |
| Entidade `Locacao` | `src/UrbanDrive.Models/Entities/Locacao.cs` | Associação entre `Motorista` e `Veiculo` com bloqueio para CNH vencida ou dias inválidos. |
| Configurações Globais | `src/UrbanDrive.Models/ConfiguradorSistema.cs` | Propriedades e métodos `static` para taxa de seguro e contagem global de veículos. |
| Diagrama UML | `docs/diagramas/Diagrama Sprint 2.png` | Representação visual das associações, agregação, composição e membros estáticos. |
| Testes Automatizados | `src/UrbanDrive.Tests/RelacionamentosTests.cs`<br>`src/UrbanDrive.Tests/ConfiguradorSistemaTests.cs` | Cobertura completa das regras de negócio, exceções de domínio e estado compartilhado. |

---

## 4. Validação e Evidências

- **Testes unitários e de relacionamento:** Validados em `RelacionamentosTests.cs` (9,5 KB) e `ConfiguradorSistemaTests.cs` (3,1 KB) utilizando **xUnit**, garantindo falha rápida (*Fail-Fast*) com `ArgumentNullException`, `ArgumentOutOfRangeException` e `InvalidOperationException` para cenários inválidos.
- **Modelagem:** Diagramas atualizados em `docs/diagramas/Diagrama Sprint 2.png` e `docs/diagramas/Diagrama UML de Frota e Locações (2).png`.

---

## 5. Retrospectiva da Sprint

- **Pontos positivos:**
  - Divisão clara das entidades entre os integrantes da equipe com Pull Requests revisados antes do merge na `main`.
  - Cobertura de testes robusta logo na criação das regras de CNH vencida e duplicidade de placa na frota.
- **Dificuldades e melhorias aplicadas:**
  - Sincronização de estado estático (`ConfiguradorSistema.TaxaSeguro`) entre testes paralelos do xUnit; resolvido definindo explicitamente os valores esperados no início de cada caso de teste.