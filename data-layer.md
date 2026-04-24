---
id: data-layer
version: 1.0
category: backend-infrastructure
description: "Configuração da camada de persistência: Generic Repository, Unit of Work e DbContext"
created_at: 2026-04-24
---

# Skill: data-layer

## 1. Contexto e Objetivo
* **Propósito:** Implementar a camada de infraestrutura de persistência de dados.
* **Stack:** .NET 8/9, Entity Framework Core.
* **Objetivo:** Isolar o acesso ao banco de dados, garantir transacionalidade e permitir que a camada de `Application` trabalhe com abstrações (Repositories e Unit of Work).

## 2. Anti-padrões Proibidos (Regras de Ouro)
* **Leakage:** É proibido expor `IQueryable` ou `DbSet` diretamente para a camada de `Application`. Use `IEnumerable` ou `List` após a execução da query (ex: `ToListAsync`).
* **Acoplamento:** É proibido instanciar `DbContext` diretamente em Services ou Controllers.
* **Transação:** É proibido chamar `_context.SaveChangesAsync()` dentro dos métodos do repositório. Isso deve ser responsabilidade exclusiva do `IUnitOfWork`.
* **N+1:** Proibido carregar coleções sem `Include` ou `ThenInclude` quando necessário.

## 3. Arquitetura da Camada
* **`ApplicationDbContext`:** Configuração das entidades (Fluent API), interceptadores de auditoria.
* **`IRepository<T>`:** Interface genérica com métodos básicos (Add, GetById, GetAll, Update, Delete).
* **`Repository<T>`:** Implementação genérica usando `DbContext`.
* **`IUnitOfWork`:** Interface de controle de transação (método `CommitAsync`).
* **`UnitOfWork`:** Implementação que gerencia o estado do `DbContext`.

## 4. Configurações Iniciais Obrigatórias
* **Injeção de Dependência:** Registrar `DbContext`, `IUnitOfWork` (Scoped) e `IRepository` no container de DI.
* **Async/Await:** Todos os métodos de IO (banco de dados) devem ser obrigatoriamente assíncronos.
* **Migrations:** Configurar o `DbContext` para ser compatível com ferramentas de migração (ex: `dotnet ef migrations add`).
* **Auditoria:** Configurar `ChangeTracker` para preencher automaticamente campos `CreatedAt` e `UpdatedAt`.

## 5. Algoritmo de Execução
* **Passo 1 (DbContext):** Criar `ApplicationDbContext` herdando de `DbContext`.
* **Passo 2 (Abstração):** Criar `IRepository<T>` e `Repository<T>`.
* **Passo 3 (UoW):** Criar `IUnitOfWork` e `UnitOfWork` (este deve injetar o `ApplicationDbContext`).
* **Passo 4 (DI):** Criar `InfrastructureDependencyInjection` para registrar todos os componentes no container.
* **Passo 5 (Migrations):** Validar se o projeto de infraestrutura está configurado para o comando de migração.

## 6. Validação (Checklist)
* O `IUnitOfWork` é a única classe que chama `SaveChangesAsync`?
* O `IRepository<T>` não expõe métodos de `SaveChanges`?
* Existe um método de extensão no `Infrastructure` para o registro de DI?
* Os métodos de consulta estão utilizando `.AsNoTracking()` quando apropriado para performance?