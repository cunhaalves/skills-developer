---
id: crud-users-backend
version: 1.0
category: backend-functional
description: "Implementação de CRUD de Usuários com validações complexas e paginação"
created_at: 2026-04-24
---

# Skill: crud-users-backend

## 1. Contexto e Objetivo
* **Propósito:** Criar toda a estrutura de CRUD de usuários, garantindo integridade dos dados, segurança e padrões de arquitetura.
* **Stack:** .NET 8/9, EF Core, FluentValidation, MediatR.
* **Campos:** CPF, Nome, Email, Perfil, Senha.

## 2. Regras de Negócio Obrigatórias
* **CPF:** Deve ser validado (formato) e único na base.
* **Email:** Deve ter formato válido e ser único na base.
* **Nome e Perfil:** Obrigatórios (não nulos/vazios).
* **Senha:** Deve exigir complexidade mínima (ex: mínimo 8 caracteres, números, caracteres especiais, maiúsculas/minúsculas). Deve ser armazenada com HASH (ex: BCrypt).
* **Paginação:** Todos os métodos de listagem (Get) devem suportar paginação (`pageNumber`, `pageSize`).

## 3. Estrutura de Erros e Respostas
* **Padrão:** Seguir RFC 7807 (Problem Details).
* **Códigos de Retorno:**
    * `400 Bad Request`: Erros de validação (FluentValidation).
    * `409 Conflict`: CPF ou Email já existentes.
    * `404 Not Found`: Usuário inexistente.
    * `201 Created`: Sucesso na criação.

## 4. Algoritmo de Execução
* **Passo 1 (Domain):** Definir entidade `User`. Criar `UserDomainException` para regras de negócio críticas.
* **Passo 2 (Application/Validations):** Implementar `CreateUserCommandValidator` e `UpdateUserCommandValidator` utilizando `FluentValidation`.
* **Passo 3 (Application/Features):** Implementar:
    * `CreateUserCommand` (inclui hashing de senha).
    * `GetUserByIdQuery`.
    * `GetUsersQuery` (com paginação).
    * `UpdateUserCommand`.
    * `DeleteUserCommand`.
* **Passo 4 (Infrastructure):** Configurar `DbContext` (Unique indexes para CPF/Email) e `UserRepository`.
* **Passo 5 (API):** Criar `UsersController` injetando `IMediator`. O controller deve ser magro, apenas delegando para o MediatR.

## 5. Exemplo de Estrutura de Resposta de Erro
* O LLM deve garantir que a resposta seja:
```json
{
  "type": "[https://tools.ietf.org/html/rfc7807](https://tools.ietf.org/html/rfc7807)",
  "title": "Validation Error",
  "status": 400,
  "errors": {
    "Cpf": ["O CPF informado é inválido."],
    "Email": ["O email já está cadastrado."]
  }
}

## 6. Validação (Checklist)
* A validação de CPF e Email está sendo feita tanto no FluentValidation quanto verificando unicidade no banco?
* A senha está sendo salva apenas em Hash?
* O método de GetUsers retorna um objeto paginado (ex: PagedList<UserDto>)?
* Há lógica de negócio no Controller? (Se sim, reprove).