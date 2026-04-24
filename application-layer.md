---
id: application-layer
version: 1.0
category: backend-core
description: "Estruturação da Camada de Aplicação: Use Cases, DTOs, MediatR e Mapeamentos"
created_at: 2026-04-24
---

# Skill: application-layer

## 1. Contexto e Objetivo
* **Propósito:** Orquestrar o fluxo de dados entre a API e o Domínio. É aqui que os Casos de Uso são implementados.
* **Stack:** .NET 8/9, MediatR (Padrão CQRS), FluentValidation, AutoMapper/Mapster.
* **Objetivo:** Garantir que o Domínio permaneça puro (sem saber de DTOs ou comandos) e que a API não contenha lógica de negócio.

## 2. Anti-padrões Proibidos (Regras de Ouro)
* **Logic Leakage:** Proibido ter regras de negócio cruciais aqui. A regra deve estar no Domínio (Entidade). Aqui apenas orquestramos o fluxo.
* **Domain Exposure:** Proibido retornar entidades do Domínio diretamente para a API. Deve-se usar DTOs.
* **Direct Access:** Proibido acessar o banco de dados diretamente. Deve-se usar os contratos (`Interfaces`) definidos no Domínio e implementados na `Infrastructure`.
* **Fat Handlers:** Proibido Handlers gigantes. Se o Handler ficar muito grande, extraia a lógica para serviços de domínio ou comportamentos do MediatR.

## 3. Estrutura da Camada
* **`/Commands`:** Ações que alteram estado (Criação, Edição, Deleção).
* **`/Queries`:** Ações de leitura de dados.
* **`/DTOs`:** Objetos de transferência de dados (Input/Output).
* **`/Behaviors`:** Middlewares de pipeline (ex: validação automática, logging de performance).
* **`/Mappings`:** Configurações de conversão entre entidades e DTOs.

## 4. Configurações Iniciais Obrigatórias
* **CQRS:** Obrigatoriedade do uso do `MediatR` para separar `Requests` de `Handlers`.
* **Validation:** Usar `FluentValidation` integrado ao pipeline do MediatR (Pipeline Behavior).
* **Dependency Injection:** Registrar todos os Handlers e Validators automaticamente usando `Assembly` scanning.

## 5. Algoritmo de Execução
* **Passo 1:** Criar projeto de classe (`Project.Application`).
* **Passo 2:** Configurar MediatR e FluentValidation no container de DI.
* **Passo 3:** Criar um `ValidationBehavior` para interceptar toda `Command/Query` e validar antes de chegar no Handler.
* **Passo 4:** Criar DTOs para os inputs e outputs dos casos de uso.
* **Passo 5:** Implementar Handlers. O Handler recebe o Command, busca o repositório, invoca o método do Domínio e chama o UnitOfWork para salvar.

## 6. Validação (Checklist)
* O Handler está injetando `IUnitOfWork` e `Repository` apenas?
* Existe um comportamento de validação automática (Pipeline Behavior)?
* DTOs são usados na interface pública, mantendo as Entidades isoladas?
* Não há `if/else` que deveria ser uma regra de negócio dentro da Entidade de Domínio?