# AI Development Skill Library

Bem-vindo à biblioteca de Skills para orquestração de desenvolvimento de software (Clean Architecture .NET + Angular).

## 🚀 Guia de Uso (Regra de Ouro)
Sempre inicie qualquer nova tarefa consultando o **[workflow-orchestrator.md](./workflow-orchestrator.md)**. Ele garante que a ordem correta de execução (Infraestrutura -> Core -> Funcional -> Qualidade) seja respeitada.

---

## 📚 Índice de Skills

### 1. Orquestração
| Skill ID | Descrição |
| :--- | :--- |
| `workflow-orchestrator` | O orquestrador central que gerencia o fluxo de trabalho. |

### 2. Infraestrutura e Setup
| Skill ID | Descrição |
| :--- | :--- |
| `init-global` | Estrutura raiz, Git, Docs, CI/CD base. |
| `init-backend` | Boilerplate Clean Architecture (.NET). |
| `init-frontend` | Estrutura Angular (Standalone/Signals). |

### 3. Backend Core
| Skill ID | Descrição |
| :--- | :--- |
| `domain-layer` | DDD, Entidades, Value Objects e Contratos. |
| `application-layer` | Use Cases, MediatR, DTOs e Pipeline Behaviors. |
| `data-layer` | Generic Repository, Unit of Work, EF Core. |
| `identity-auth` | Configuração de JWT, Identity e Policies. |

### 4. Funcionalidades (CRUD/Login)
| Skill ID | Descrição |
| :--- | :--- |
| `crud-users-backend` | Lógica de usuários (CQRS/MediatR) e validação. |
| `crud-users-frontend` | UI de usuários (Rotas, Reactive Forms). |
| `login-frontend` | Fluxo de autenticação e proteção de rotas. |

### 5. Qualidade
| Skill ID | Descrição |
| :--- | :--- |
| `quality-assurance` | Estratégia de testes e critérios de validação. |

---

## ⚙️ Como trabalhar com este sistema
1. **Contextualizar:** Ao iniciar uma sessão, envie o `workflow-orchestrator.md`.
2. **Executar:** Solicite: *"Desejo realizar [tarefa]. Consulte o workflow-orchestrator e siga a hierarquia."*
3. **Validar:** Sempre exija o checklist final da skill executada.