---
id: quality-assurance
version: 1.0
category: quality-engineering
description: "Estratégia de Testes (Unit, Integration, E2E) e critérios de aceitação"
created_at: 2026-04-24
---

# Skill: quality-assurance

## 1. Contexto e Objetivo
* **Propósito:** Definir o padrão de qualidade, estratégia de testes e critérios de validação para todo o ciclo de desenvolvimento.
* **Stack:** .NET (xUnit, Moq, FluentAssertions), Angular (Jasmine/Jest, Cypress/Playwright).
* **Objetivo:** Garantir a entrega de um software resiliente, mantendo a Pirâmide de Testes (Muitos testes unitários, testes de integração balanceados, poucos E2E).

## 2. Anti-padrões Proibidos (Regras de Ouro)
* **Untestable Code:** Proibido código com dependências estáticas ocultas ou acoplamento forte que impeça o isolamento (mocking).
* **Testing Implementation:** Proibido testar detalhes internos de implementação (ex: nomes de métodos privados); foque no comportamento esperado.
* **Over-mocking:** Proibido mockar tudo. Use objetos reais para testes de integração e mocks apenas para dependências externas complexas.
* **Fragilidade:** Proibido testes que quebram por mudanças irrelevantes na UI ou no código.
* **Ignorância:** Proibido aceitar Pull Requests sem cobertura de testes para novas funcionalidades ou correções de bugs.

## 3. Estratégia de Testes (Pirâmide)
* **Unit Tests (Camada Application/Domain):** Foco em lógica de negócio, validações, regras de domínio. (Isolation, Fast Execution).
* **Integration Tests (Camada Infrastructure/API):** Foco em fluxos de ponta a ponta dentro do backend, validação de persistência (In-Memory ou Docker Container DB), e endpoints da API.
* **E2E Tests (Frontend + Backend):** Foco em jornadas críticas do usuário (Login, Fluxo de CRUD).

## 4. Configurações Iniciais Obrigatórias
* **Naming Convention:** Testes devem seguir o padrão: `Given_[Scenario]_When_[Action]_Then_[ExpectedResult]`.
* **Assertions:** Utilizar `FluentAssertions` para tornar a leitura dos erros clara e humana.
* **Mocking:** Utilizar bibliotecas de mock modernas (ex: `Moq` ou `NSubstitute`) com injeção de dependência.
* **CI Integration:** Todo teste deve rodar automaticamente no pipeline (CI/CD) e falhar o build caso a cobertura caia ou algum teste falhe.

## 5. Algoritmo de Execução (Ciclo TDD)
* **Passo 1 (Red):** Criar o teste que define o comportamento esperado (ainda sem o código implementado).
* **Passo 2 (Green):** Escrever o código mínimo necessário para passar no teste.
* **Passo 3 (Refactor):** Melhorar o código sem alterar o comportamento, garantindo que o teste continue passando.
* **Passo 4 (Coverage):** Validar se o novo código aumentou ou manteve a cobertura mínima exigida (ex: 80%).

## 6. Validação (Checklist)
* O teste possui uma única responsabilidade (Single Assert/Scenario)?
* O teste é independente de outros (não depende de estado deixado por outro teste)?
* O teste roda em ambiente de CI sem depender de recursos externos reais (banco de produção, APIs terceiras)?
* Em casos de erro, a mensagem de falha do teste é clara o suficiente para identificar a causa sem depuração extensa?