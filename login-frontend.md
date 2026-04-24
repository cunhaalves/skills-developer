---
id: login-frontend
version: 1.0
category: frontend-functional
description: "Implementação da página de Login, fluxo de Autenticação e proteção de rotas"
created_at: 2026-04-24
---

# Skill: login-frontend

## 1. Contexto e Objetivo
* **Propósito:** Implementar a funcionalidade de autenticação no frontend, integrando com o endpoint de login do backend.
* **Stack:** Angular 17+, RxJS, Reactive Forms, Signals, JWT.
* **Objetivo:** Garantir uma autenticação segura, persistência de sessão e proteção de rotas privadas através de Guards e Interceptors.

## 2. Anti-padrões Proibidos (Regras de Ouro)
* **Segurança:** Proibido armazenar credenciais ou tokens de forma insegura (ex: `localStorage` sem considerar riscos de XSS; idealmente usar Cookie `HttpOnly` ou armazenamento seguro).
* **Fluxo:** Proibido deixar a rota privada acessível antes da autenticação.
* **UX:** Proibido redirecionar para a home sem feedback de erro caso o login falhe.
* **Código:** Proibido lógica de autenticação dentro do `Component`. Tudo deve estar no `AuthService`.

## 3. Estrutura de Camadas (Angular)
* **`/core/services/auth.service.ts`:** Responsável por login, logout, refresh token e gestão de estado do usuário (Signals).
* **`/core/interceptors/auth.interceptor.ts`:** Injeção automática do Bearer Token em todas as chamadas HTTP.
* **`/core/guards/auth.guard.ts`:** Proteção de rotas privadas.
* **`/features/auth/login`:** Componente de formulário de Login.

## 4. Configurações Iniciais Obrigatórias
* **Auth Interceptor:** Interceptor deve capturar o token armazenado e injetar no header `Authorization: Bearer <token>`.
* **Auth Guard:** Implementar `CanActivate` que verifica se o usuário está autenticado; caso contrário, redireciona para `/login`.
* **Login Form:** Uso de `ReactiveFormsModule` com validação de campos obrigatórios e formato de email.
* **Persistência:** Implementar lógica para manter o estado do usuário (ex: `userSignal` que reage ao status de login).

## 5. Algoritmo de Execução
* **Passo 1 (Service):** Criar `AuthService`. Deve conter métodos `login(credentials)`, `logout()`, e `isAuthenticated()`.
* **Passo 2 (Interceptor):** Criar `AuthInterceptor` para anexar o token às requisições. Registrar no `app.config.ts`.
* **Passo 3 (Component):** Criar `LoginComponent`. Deve consumir o `AuthService`. Deve exibir estados de `Loading` e tratar erros (ex: "Usuário/Senha incorretos" ou "Servidor indisponível").
* **Passo 4 (Guard):** Criar `AuthGuard` para restringir acesso às rotas da feature de usuários criada anteriormente.
* **Passo 5 (Routing):** Configurar `app.routes.ts`. As rotas de CRUD devem ter o `canActivate: [authGuard]`.

## 6. Validação (Checklist)
* O token é anexado automaticamente em todas as chamadas HTTP pelo Interceptor?
* O Guard impede o acesso não autorizado às rotas do CRUD de usuários?
* O formulário limpa os campos ou exibe erro claro ao falhar a autenticação?
* O botão de "Entrar" fica desabilitado enquanto a requisição de login está em processamento (evitando múltiplas chamadas)?
* O estado do login (`isAuthenticated`) é um `Signal` ou `Observable` reativo que reflete na UI (ex: esconder/mostrar menu)?