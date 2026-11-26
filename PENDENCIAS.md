# PENDÊNCIAS — Estudo-SOLID-Principio-Substituicao-Liskov-Java

Este documento rastreia o status de validação, o backlog técnico e os requisitos de compilação do projeto comparativo sobre o Princípio da Substituição de Liskov (LSP).

---

## 1. ✅ Escopo Validado e Concluído
- **Comparativo Arquitetural Completo:**
  - Módulo `before`: Demonstração da violação do LSP onde a classe `Boleto` herda de um contrato amplo `MeioDePagamento` (que define `pagar()` e `estornar()`), mas quebra o contrato ao lançar `UnsupportedOperationException` no método de estorno, forçando o cliente a checagens defensivas via `instanceof`.
  - Módulo `after`: Aplicação do LSP via segregação de interfaces (`MeioDePagamento` apenas com `pagar()` e `Estornavel` com `estornar()`). Meios que suportam estorno (Cartão, Pix) implementam ambos; meios irreversíveis (Boleto) implementam apenas o pagamento. O cliente decide pelo contrato, sem `instanceof`.
- **Testes de Aceitação & Equivalência:**
  - Suíte `acceptance-test` com **25 testes parametrizados** comparando o comportamento entre *before* e *after*.
- **Suíte Total de Testes:** **51/51 testes aprovados** no JUnit 5 (9 no *before*, 17 no *after* e 25 no *acceptance-test*).
- **Compatibilidade Multi-JDK:** Configurado o plugin compilador para `<release>17</release>`, garantindo compilação limpa em JDK 17 e JDK 21.
- **Esteira de CI/CD Completa:** Workflow do GitHub Actions configurado (`.github/workflows/ci.yml`) validando o build e todos os testes a cada push.

---

## 2. 📋 Backlog de Engenharia (Próximas Melhorias Opcionais)
- [ ] Adicionar simulação assíncrona de webhook bancário para compensação de boleto.

---

## 3. ⚙️ Infraestrutura e Dependências Externas (Requer Ação do Desenvolvedor)
- **Compilador e Ferramental:** JDK 17 ou superior e Apache Maven 3.9+ configurados no ambiente.
