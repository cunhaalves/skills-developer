---
id: init-backend
version: 1.0
category: backend-bootstrapping
description: "Configuração de Clean Architecture (.NET) e padrões de projeto"
created_at: 2026-04-24
---

# Skill: init-backend

## 1. Contexto e Objetivo
* **Propósito:** Configurar a estrutura do backend seguindo Clean Architecture (Domain, Application, Infrastructure, API) no stack .NET 8/9+.
* **Objetivo:** Estabelecer um ambiente de alta coesão, baixo acoplamento e prontidão para testes e produção.

## 2. Anti-padrões Proibidos (Regras de Ouro)
*O não cumprimento destas regras invalida a saída:*
* **Lógica de Negócio:** Proibido em Controllers (devem apenas receber requisições e devolver respostas).
* **Acoplamento:** Proibido código acoplado entre frontend e backend (comunicação via contrato/API).
* **Persistência:** Proibido acesso direto ao banco de dados fora da camada de `Infrastructure`.
* **Tratamento de Erro:** Proibido `try/catch` aleatório. Obrigatório usar `GlobalExceptionHandler` (Middleware).
* **Segurança:** Proibido hardcode de segredos (usar `UserSecrets`, `Azure KeyVault` ou `Environment Variables`).
* **Arquitetura:** Proibido "Big Ball of Mud" (arquitetura improvisada).
* **Microserviços:** Proibido (a menos que explicitamente solicitado por requisito de escalabilidade).
* **Qualidade:** Proibido código sem unit tests, sem logs estruturados ou sem auditoria básica.

## 3. Estrutura de Camadas (Clean Architecture)
* **/src/Domain:** Entidades, Value Objects, Interfaces de Repositório (sem dependência externa).
* **/src/Application:** Use Cases, DTOs, Mapeamentos (AutoMapper/Mapster), Behaviors (MediatR).
* **/src/Infrastructure:** Implementação de EF Core, Migrations, Repositories, Clientes de API, Identity.
* **/src/API:** Controllers, Middlewares de Error Handling, Configuração de Auth (JWT/Identity), Injeção de Dependência (DI).

## 4. Configurações Iniciais Obrigatórias
* **Dependency Injection:** Organizar em classes de extensão (`DependencyInjection.cs`) por projeto.
* **Logging:** Configurar `Serilog` como provedor padrão, enviando logs para console/arquivos com contexto estruturado.
* **Global Error Handler:** Implementar Middleware que intercepta exceções e converte para `ProblemDetails` (RFC 7807).
* **Auditoria:** Configurar `SaveChanges` interceptor ou comportamento no EF Core para `CreatedBy`, `CreatedAt`, `LastModifiedBy`.
* **AppSettings:** Separar configurações sensíveis. Usar `appsettings.Development.json` e `appsettings.json`.

## 5. Algoritmo de Execução
* **Passo 1:** Criar Solution (.sln).
* **Passo 2:** Criar projetos (`Domain`, `Application`, `Infrastructure`, `API`) e configurar referências (Domain não referencia ninguém, API referencia tudo).
* **Passo 3:** Instalar pacotes base (MediatR, AutoMapper, EF Core, FluentValidation).
* **Passo 4:** Configurar `Program.cs` para registrar as DI e Middlewares.
* **Passo 5:** Criar estrutura de pastas padrão dentro de cada projeto.

## 6. Validação (Checklist)
* O `Application` não tem dependência do `Infrastructure`?
* Existe um Middleware global de exceção?
* O projeto `Domain` está puro (POCO)?
* A string de conexão e segredos estão fora do código (`appsettings`)?
* Há um projeto de testes configurado?