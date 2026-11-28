# Sprint 3 — Herança, Polimorfismo e Especialização

**Período:** Semana 3  
**Status:** Concluída  
**Quadro de Acompanhamento:** [GitHub Projects — UrbanDrive](https://github.com/users/ItalloOtavio/projects/11)

---

## 1. Objetivo da Sprint

Especializar a hierarquia de veículos do **UrbanDrive** criando tipos concretos (`Carro` e `Patinete`), aplicando cálculo polimórfico de aluguel conforme as regras de cada modal, sobrecarga de métodos para registro de manutenções e restrição de herança com `sealed`.

---

## 2. Conceitos de POO Aplicados

- **Herança (`:`):** `Carro` e `Patinete` herdam atributos, validações e comportamentos base de `Veiculo`, reutilizando seu construtor via `: base(...)`.
- **Polimorfismo por Sobrescrita (`virtual` / `override`):**
  - `Veiculo.CalcularAluguel(int dias)` define o cálculo base (`ValorBaseDiaria * dias`).
  - `Carro.CalcularAluguel(int dias)` sobrescreve o método adicionando a taxa diária de seguro (`base.CalcularAluguel(dias) + ConfiguradorSistema.TaxaSeguro * dias`).
  - `Patinete.CalcularAluguel(int dias)` sobrescreve o método aplicando **10% de desconto** (`total *= 0.90`) para locações de 7 dias ou mais.
- **Classe Selada (`sealed`):** A classe `Patinete` foi definida como `public sealed class Patinete`, impedindo novas derivações na hierarquia.
- **Sobrecarga de Métodos (*Overloading*):** `Veiculo` implementa duas assinaturas para `RealizarManutencao`:
  - `RealizarManutencao()`: registra manutenção preventiva geral.
  - `RealizarManutencao(string pecaSubstituida)`: valida e registra manutenção corretiva detalhando a peça substituída no `HistoricoManutencoes`.

---

## 3. Entregas Realizadas

| Artefato | Arquivo | Descrição |
|---|---|---|
| Subclasse `Carro` | `src/UrbanDrive.Models/Entities/Carro.cs` | Atributo `QuantidadePortas` e cálculo de aluguel com acréscimo de seguro diário. |
| Subclasse `Patinete` | `src/UrbanDrive.Models/Entities/Patinete.cs` | Classe `sealed` com `AutonomiaBateria` e desconto de 10% a partir de 7 dias de locação. |
| Sobrecarga em `Veiculo` | `src/UrbanDrive.Models/Entities/Veiculo.cs` | Métodos `RealizarManutencao()` e `RealizarManutencao(string)` com histórico encapsulado. |
| Diagrama UML | `docs/diagramas/Diagrama Sprint 3.png` | Atualização da hierarquia de herança, métodos virtuais/sobrescritos e estereótipo `sealed`. |
| Testes Automatizados | `src/UrbanDrive.Tests/HerancaPolimorfismoTests.cs` | Testes de cálculo polimórfico via referência `Veiculo`, desconto de 7 dias e sobrecargas de manutenção. |

---

## 4. Validação e Evidências

- **Testes de herança e polimorfismo:** Implementados em `HerancaPolimorfismoTests.cs` (3,8 KB), validando chamadas polimórficas em coleções tipadas como `Veiculo`, precisão decimal nos cálculos de `Carro` e `Patinete` e registro correto no `HistoricoManutencoes`.
- **Modelagem:** Diagrama de classes atualizado em `docs/diagramas/Diagrama Sprint 3.png`.

---

## 5. Retrospectiva da Sprint

- **Pontos positivos:**
  - Aplicação prática e coesa de sobrescrita (`override`) e sobrecarga em cenários reais do domínio.
  - Uso de referências da superclasse (`Veiculo`) na `Frota` e na `Locacao` sem necessidade de condicionais `if/else` por tipo de veículo.
- **Dificuldades e melhorias aplicadas:**
  - Gerenciamento de Pull Requests encadeados (implementação de sobrecarga na classe base seguida de PR exclusivo de testes), exigindo reaprovação após atualização da `main` (*stale review dismissed*).