---
id: init-frontend
version: 1.0
category: frontend-bootstrapping
description: "Estruturação de projeto Angular (Standalone, Signals, Clean Architecture)"
created_at: 2026-04-24
---

# Skill: init-frontend

## 1. Contexto e Objetivo
* **Propósito:** Inicializar um projeto Angular (v17+) seguindo princípios de Clean Architecture, alta performance e manutenibilidade.
* **Objetivo:** Estabelecer um ambiente onde o Frontend seja um cliente leve e robusto, comunicando-se de forma consistente com o Backend.

## 2. Anti-padrões Proibidos (Regras de Ouro)
*O não cumprimento destas regras invalida a saída:*
* **Lógica de Negócio:** Proibido em Components. Componentes devem ser apenas "Presentational" (UI + Signals). Regras ficam em Services ou Stores.
* **Consumo de API:** Proibido `HttpClient` dentro de Components. Obrigatório o uso de Services especializados.
* **Gerenciamento de Estado:** Proibido estado global "bagunçado". Usar `Signals` ou `NgRx` (se a complexidade justificar).
* **Memory Leaks:** Proibido subscribes sem destruição (usar `takeUntilDestroyed` ou Async Pipe).
* **URLs:** Proibido hardcode de URLs de API (usar `environment.ts`).
* **UI/UX:** Proibido CSS inline ou estilo duplicado.

## 3. Estrutura de Pastas (Clean Architecture Frontend)
* `/core`: Guards, Interceptors, Services globais, Modelos base.
* `/shared`: Componentes UI reutilizáveis (botões, inputs, tabelas), Directives, Pipes.
* `/features`: Módulos funcionais (ex: `login`, `admin`, `dashboard`).
* `/layout`: Componentes estruturais (header, sidebar, footer).
* `/environments`: Configurações de ambiente.

## 4. Configurações Iniciais Obrigatórias
* **Global Error Interceptor:** Implementar `HttpInterceptor` para capturar erros de rede/API e disparar Toasts globais.
* **Auth Interceptor:** Implementar interceptor para injetar JWT nos headers automaticamente.
* **Standalone:** Utilizar estritamente `Standalone Components`.
* **DI:** Utilizar a função `inject()` em vez de injeção no construtor.
* **Signals:** Utilizar `Signals` para reatividade sempre que possível.

## 5. Algoritmo de Execução
* **Passo 1:** Criar workspace Angular (`ng new`).
* **Passo 2:** Configurar `proxy.conf.json` para evitar problemas de CORS no desenvolvimento.
* **Passo 3:** Instalar e configurar framework de UI (ex: PrimeNG, Angular Material).
* **Passo 4:** Criar a estrutura de pastas (`core`, `shared`, `features`, `layout`).
* **Passo 5:** Criar `BaseService` para padronizar chamadas HTTP (`GET`, `POST`, etc).
* **Passo 6:** Configurar `app.config.ts` com os providers essenciais (provideHttpClient, interceptors).

## 6. Validação (Checklist)
* A pasta `/core` contém o interceptor de erros?
* As rotas estão utilizando Lazy Loading?
* A configuração de ambiente (`environment.ts`) está presente?
* O projeto compila sem erros de lint (`ng lint`)?