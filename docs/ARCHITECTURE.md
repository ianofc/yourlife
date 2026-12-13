# Arquitetura Técnica — yourlife

> **Versão:** `1.0.0` | **Stack Principal:** `Python`

## 1. Visão Topológica

```mermaid
flowchart TB
    USER["Usuário / Cliente / API"]
    subgraph CORE["yourlife (Python)"]
        core["core (5 arq.)"]
        social["social (78 arq.)"]
        yourlife_config["yourlife_config (4 arq.)"]
    end
    USER --> core
    core --> social
    social --> yourlife_config
    subgraph INFRA["Dados, Mensageria & IA"]
        PG["PostgreSQL / pgvector"]
        SQLITE["SQLite Local Store"]
    end
    yourlife_config -.-> PG
    yourlife_config -.-> SQLITE
```

## 2. Responsabilidade dos Módulos

### `core/`
- **Arquivos mapeados:** 5
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `core`

### `social/`
- **Arquivos mapeados:** 78
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `social`

### `yourlife_config/`
- **Arquivos mapeados:** 4
- **Container próprio (Dockerfile):** Não
- **Propósito identificado:** Módulo `yourlife_config`

## 3. Superfícies de Integração

- **Rotas HTTP mapeadas:** 1
- **Subcomandos CLI mapeados:** 0
- **Variáveis de ambiente detectadas:** 0

*Mantido pelo Agente CLIO (`Pantheon IO · penta-spec-cli`).*
