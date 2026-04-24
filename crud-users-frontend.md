---
id: crud-users-frontend
version: 1.1
category: frontend-functional
description: "CRUD de usuários (Listagem/Formulário) utilizando rotas dedicadas e Reactive Forms, com foco em resiliência"
created_at: 2026-04-24
---

# Skill: crud-users-frontend

## 1. Contexto e Objetivo
* **Propósito:** Implementar a interface de CRUD de usuários, integrando-a com o backend, priorizando a experiência do usuário e a resiliência da aplicação.
* **Stack:** Angular 17+, RxJS, Reactive Forms, Signals.
* **Objetivo:** Interface intuitiva, navegável via rotas e resiliente a falhas de rede ou instabilidades do backend.

## 2. Anti-padrões Proibidos (Regras de Ouro)
* **Modal/Pop-up:** Proibido o uso de modais para inclusão ou edição.
* **Lógica no Componente:** Proibido processamento de dados no `.ts` do componente.
* **Estado de Carregamento:** Proibido deixar o usuário sem feedback visual durante requisições assíncronas.
* **Resiliência:** Proibido retentativas (retries) infinitas ou sem estratégia de espera (backoff). Proibido não tratar timeouts de requisição.
* **Forms:** Proibido uso de `ngModel` (Template Driven Forms).

## 3. Estrutura de Camadas (Angular)
* **`/core/services/user.service.ts`:** Chamadas HTTP, mapeamento, lógica de retry e timeout.
* **`/core/interceptors/error.interceptor.ts`:** Tratamento centralizado de erros globais.
* **`/features/users/user-list`:** Listagem com estados de "Loading", "Error" e "Empty".
* **`/features/users/user-form`:** Formulário resiliente com validação e proteção contra duplo clique (envio múltiplo).

## 4. Configurações Iniciais Obrigatórias
* **Resiliência de Rede:** Implementar `retry` com *exponential backoff* para erros transientes (ex: 503, 504) e `timeout` em todas as chamadas HTTP.
* **Estados de UI:** Utilizar Signals para gerenciar `loading`, `error` e `data`.
* **Proteção de Envio:** Desabilitar botões de envio (`submit`) após o clique até que a operação seja finalizada ou erro ocorra.
* **Paginação:** Sincronizar parâmetros de paginação (`page`, `pageSize`) com a URL via `QueryParams`.
* **Formulário:** Implementar `ReactiveFormsModule`.
* **Feedback:** Utilizar sistema de notificações (Toasts) global para sucesso/erro.

## 5. Algoritmo de Execução
* **Passo 1 (Service):** Criar `UserService` usando `pipe(retry({ count: 3, delay: 1000 }), timeout(10000))` em chamadas HTTP.
* **Passo 2 (List):** Criar `UserList` component. Deve tratar estados de: `Loading` (Skeleton ou Spinner), `Error` (Mensagem de falha com botão de tentar novamente) e `Empty` (Feedback de que não há dados).
* **Passo 3 (Form):** Criar `UserForm`. Implementar desabilitação do botão de `Submit` durante o processo de salvamento para evitar duplicidade.
* **Passo 4 (Routing):** Configurar rotas: `/users`, `/users/create`, `/users/edit/:id`.
* **Passo 5 (Sync):** Garantir que, após o sucesso, o sistema navegue para a lista com mensagem confirmando a operação.

## 6. Validação (Checklist)
* O botão de "Salvar" é desabilitado enquanto a requisição está em trânsito (evitando duplo post)?
* Existem estratégias de `retry` e `timeout` configuradas no `UserService`?
* A tela possui tratamento de erro de API que permita ao usuário tentar novamente sem recarregar a página?
* O formulário é `ReactiveForm`?
* A paginação reflete na URL?