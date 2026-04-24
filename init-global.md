---
id: init-global
version: 1.0
category: bootstrapping
description: "Inicialização de estrutura base de projetos (Git, Pastas, Configs)"
created_at: 2026-04-24
---

# Skill: init-global

## 1. Contexto e Objetivo
* **Propósito:** Inicializar a estrutura raiz do repositório, garantindo padronização, governança e preparação para o ciclo de vida de desenvolvimento (SDLC).
* **Stack:** Agnostic (Git, Markdown, YAML).
* **Princípios:** SOLID, Clean Code, Secure by Design.

## 2. Quando usar (Guardrails)
* **Utilizar sempre que:**
    * Iniciar um novo sistema ou produto.
    * Planejar uma nova solução corporativa.
    * Houver necessidade de reestruturar um sistema legado.
    * For necessário padronizar projetos entre equipes de desenvolvimento.
* **NÃO utilizar quando:**
    * O projeto já possuir arquitetura consolidada e estável.
    * A demanda for apenas uma funcionalidade pontual.
    * A necessidade for apenas frontend ou backend isolado (usar skills específicas).

## 3. Regras Obrigatórias (Políticas do Projeto)
* **Arquitetura:** Seguir rigorosamente princípios SOLID, Clean Code, evitar acoplamento/duplicação e garantir separação de responsabilidades.
* **Infraestrutura e Segurança:** Autenticação/Autorização, Log estruturado, Tratamento global de erros e Segurança por padrão (Secure by Default) devem ser previstos desde a estrutura.
* **Observabilidade:** Rastreabilidade de operações e logs devem ser considerados na organização das pastas.
* **Qualidade:** Preparação obrigatória para testes automatizados e esteiras de CI/CD.

## 4. Parâmetros de Entrada (Inputs)
* `ProjectName`: Nome do projeto.
* `RepoType`: (GitHub, GitLab, AzureDevOps).
* `LicenseType`: (MIT, Apache, None).

## 5. Algoritmo de Execução
* **Passo 1:** Criar diretório raiz `/ProjectName`.
* **Passo 2:** Inicializar Git (`git init`).
* **Passo 3:** Criar estrutura de diretórios:
    * `/docs`: Documentação técnica (arquitetura, decisões de design - ADRs).
    * `/src`: Código-fonte (subpastas `/backend` e `/frontend`).
    * `/tests`: Testes de integração/E2E globais.
    * `/infra`: Docker, IaC, scripts de DB.
    * `/assets`: Recursos estáticos.
* **Passo 4:** Gerar arquivos de configuração raiz: `.gitignore` (template .NET + Angular), `.editorconfig`, `README.md` (com a seção de "Arquitetura e Princípios"), `LICENSE`.
* **Passo 5:** Criar boilerplate de CI/CD básico em `.github/workflows`.

## 6. Validação (Checklist)
* O repositório está limpo (`git status`)?
* Arquivos de configuração aplicam as regras (ex: `.editorconfig` com regras de indentação)?
* O `README.md` reflete as regras obrigatórias de arquitetura?