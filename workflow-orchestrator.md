---
id: workflow-orchestrator
version: 1.1
category: system-orchestration
description: "Orquestrador de estado e fluxo de execução das Skills"
created_at: 2026-04-24
---

# Skill: workflow-orchestrator

## 1. Contexto e Objetivo
* **Propósito:** Centralizar a execução das Skills e validar pré-requisitos antes de gerar qualquer código.
* **Função:** Garantir que o sistema de desenvolvimento siga a ordem correta de arquitetura (Setup -> Core -> Funcional -> Qualidade).

## 2. Hierarquia de Execução (Ordem Lógica)
A execução deve seguir estritamente esta ordem de dependência:
1. **Infraestrutura:** `init-global`
2. **Setup Base:** `init-backend` ou `init-frontend`
3. **Núcleo:** `domain-layer` -> `application-layer` -> `data-layer`
4. **Funcionalidades:** `crud-users-backend` -> `crud-users-frontend`
5. **Segurança:** `identity-auth` -> `login-frontend`
6. **Qualidade:** `quality-assurance` (deve rodar após toda nova funcionalidade)

## 3. Matriz de Dependências
* **Para rodar CRUD:** Precisa ter `domain-layer`, `application-layer` e `data-layer` configurados.
* **Para rodar Backend Core:** Precisa seguir a ordem: Domínio -> Aplicação -> Infraestrutura.
* **Para rodar Segurança:** Precisa ter `init-backend` e `init-frontend` configurados.
* **Para rodar Qualidade:** Precisa ter pelo menos um módulo funcional (`crud-users`) criado.

## 4. Regras de Bloqueio (Regras de Estado)
* **Bloqueio de Setup:** É proibido executar skills funcionais (ex: `crud-users`) se a arquitetura core (`domain`, `application`, `data`) não existir.
* **Bloqueio de Segurança:** É proibido criar rotas protegidas se `identity-auth` não estiver configurado.
* **Bloqueio de Entrega:** É proibido finalizar uma tarefa se os critérios da skill `quality-assurance` não forem atendidos.

## 5. Algoritmo de Decisão
1. **Verificar Intenção:** O usuário solicitou uma skill.
2. **Validar Dependências:** Verifique se as skills anteriores na "Hierarquia de Execução" (Seção 2) foram aplicadas.
3. **Ação Condicional:**
   - Se OK: Execute a skill solicitada.
   - Se faltar pré-requisito: Interrompa e pergunte: "Para executar [Skill solicitada], preciso primeiro configurar [Pré-requisito]. Podemos iniciar por ela?"
4. **Finalizar:** Após a execução, exiba o checklist de validação da skill específica.

## 6. Validação (Checklist)
* [ ] A ordem de execução respeita a hierarquia definida?
* [ ] As dependências foram verificadas antes da execução?
* [ ] O usuário foi consultado antes de pular etapas fundamentais?
* [ ] O estado atual do projeto foi respeitado?