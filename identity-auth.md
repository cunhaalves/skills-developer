---
id: identity-auth
version: 1.0
category: backend-security
description: "Configuração de Autenticação JWT, Identity, Roles, Claims e Middleware"
created_at: 2026-04-24
---

# Skill: identity-auth

## 1. Contexto e Objetivo
* **Propósito:** Configurar a infraestrutura de segurança do sistema, garantindo autenticação via JWT (JSON Web Token) e controle de acesso via Roles/Claims.
* **Stack:** .NET 8/9, ASP.NET Core Identity, JWT Bearer.
* **Objetivo:** Estabelecer um sistema robusto de identidade que separa a geração do token (Application) da validação (Middleware).

## 2. Anti-padrões Proibidos (Regras de Ouro)
* **Hardcoding:** Proibido armazenar chaves (Secret Keys), tempos de expiração ou algoritmos diretamente no código. Devem estar em variáveis de ambiente ou KeyVault.
* **Token Inseguro:** Proibido o uso de algoritmos fracos (ex: HS256 com chave curta).
* **Validação Incorreta:** Proibido ignorar a validação de `Issuer`, `Audience` ou `Lifetime` no token.
* **Exposição de Dados:** Proibido incluir informações sensíveis (ex: CPF, Senha, Endereço completo) dentro do Payload (Claims) do JWT.
* **Falha de Autorização:** Proibido deixar endpoints sensíveis sem o atributo `[Authorize]`.

## 3. Arquitetura de Segurança
* **Identity:** Utilizar ASP.NET Core Identity para gestão de usuários e papéis (roles).
* **Authentication Middleware:** Configurar `JwtBearerDefaults` no pipeline de requisição.
* **Authorization Policies:** Definir políticas baseadas em `Claims` e `Roles` para granularidade.
* **Services:** Criar `ITokenService` na camada `Application` para abstrair a lógica de geração de tokens.

## 4. Configurações Iniciais Obrigatórias
* **appsettings.json:** Configuração de `JwtSettings` (Secret, Issuer, Audience, Expiration).
* **Dependency Injection:** Registrar serviços de Identity e JWT no container de serviços.
* **Pipeline:** Ordem correta no `Program.cs`: `UseAuthentication()` deve vir antes de `UseAuthorization()`.
* **Middlewares:** Implementar `IAuthorizationHandler` para políticas customizadas se necessário.

## 5. Algoritmo de Execução
* **Passo 1 (Domain/Application):** Definir entidade de `User` (se customizada) e interfaces de contrato para `ITokenService`.
* **Passo 2 (Infrastructure):** Configurar o `ApplicationDbContext` para suportar Identity (se utilizar o padrão Microsoft).
* **Passo 3 (API/Infrastructure):** Configurar `Authentication` em `Program.cs` usando `JwtBearer`.
* **Passo 4 (Policies):** Configurar `Authorization` em `Program.cs` para definir políticas (ex: `RequireAdminRole`, `RequireUserClaim`).
* **Passo 5 (Attributes):** Aplicar `[Authorize(Policy = "...")]` nos Controllers ou Actions.

## 6. Validação (Checklist)
* A chave secreta está protegida e não foi cometida ao repositório?
* A ordem `UseAuthentication` -> `UseAuthorization` foi respeitada no `Program.cs`?
* O tempo de expiração (`Expires`) do token é curto e renovável (`Refresh Token` se necessário)?
* Os endpoints de login/registro estão sendo acessados sem `[Authorize]`?
* As políticas de autorização estão testadas para verificar se negam acesso a usuários não autorizados (403 Forbidden)?