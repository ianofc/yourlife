# yourlife

> *Integrante do ecossistema **MultiVerso IO · IO Santos Group** — documentação técnica mantida pelo **Agente CLIO** (`Pantheon IO · penta-spec-cli`).*

<div align="center">

**Projeto de software yourlife estruturado e documentado automaticamente pelo Agente CLIO.**

![Version](https://img.shields.io/badge/version-1.0.0-4f46e5)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-334155?logo=flask&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2023-F7DF1E?logo=javascript&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-v2-E92063?logo=pydantic&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-Tested-0A9EDC?logo=pytest&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![CLIO](https://img.shields.io/badge/CLIO_Docs-Pantheon_IO-059669)

</div>

---

## 📖 Sumário

- [Visão Geral](#-visão-geral)
- [Arquitetura & Fluxo](#-arquitetura--fluxo)
- [Stack & Tecnologias Reais](#-stack--tecnologias-reais)
- [Estrutura de Pastas](#-estrutura-de-pastas)
- [Endpoints HTTP Detectados](#-endpoints-http-detectados)
- [Documentação Completa (`docs/`)](#-documentação-completa-docs)
- [Como Executar Localmente](#-como-executar-localmente)
- [Testes & Qualidade](#-testes--qualidade)

---

## 🌟 Visão Geral

Projeto de software yourlife estruturado e documentado automaticamente pelo Agente CLIO.

| Dimensão | Estado Mapeado no Repositório |
| :--- | :--- |
| **Stack Principal** | `Python` |
| **Versão** | `1.0.0` |
| **Base de Código** | `91` arquivo(s)-fonte · `0` arquivo(s) de teste |
| **Containerização** | Execução local nativa |
| **Endpoints / Scripts** | `1` rota(s) HTTP · `0` script(s) · `0` comando(s) CLI |

---

## 🏗️ Arquitetura & Fluxo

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

---

## 🛠️ Stack & Tecnologias Reais

| Categoria / Tecnologia | Status no Repositório |
| :--- | :--- |
| **Django** | Detectado nos manifestos e código-fonte real |
| **FastAPI** | Detectado nos manifestos e código-fonte real |
| **Flask** | Detectado nos manifestos e código-fonte real |
| **HTML5** | Detectado nos manifestos e código-fonte real |
| **JavaScript** | Detectado nos manifestos e código-fonte real |
| **PostgreSQL** | Detectado nos manifestos e código-fonte real |
| **Pydantic** | Detectado nos manifestos e código-fonte real |
| **Pytest** | Detectado nos manifestos e código-fonte real |
| **Python** | Detectado nos manifestos e código-fonte real |
| **SQLite** | Detectado nos manifestos e código-fonte real |

---

## 📁 Estrutura de Pastas

| Módulo | Caminho | Arquivos | Docker | Papel Identificado |
| :--- | :--- | :---: | :---: | :--- |
| **core** | `core/` | 5 | Não | Módulo `core` |
| **social** | `social/` | 78 | Não | Módulo `social` |
| **yourlife_config** | `yourlife_config/` | 4 | Não | Módulo `yourlife_config` |

```text
yourlife/
├── core/
│   ├── services/
│   ├── utils/
│   ├── __init__.py
│   ├── apps.py
│   └── utils.py
├── social/
│   ├── migrations/
│   ├── services/
│   ├── static/
│   ├── templates/
│   ├── utils/
│   ├── views/
│   ├── __init__.py
│   ├── apps.py
│   ├── consumers.py
│   ├── models.py
│   ├── routing.py
│   ├── signals.py
│   ├── urls.py
│   └── urls_public.py
├── static/
├── yourlife_config/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   └── views_api.py
├── .gitignore
├── __init__.py
├── a.py
├── db.sqlite3
├── manage.py
├── requirements.txt
└── tailwind.config.js
```

---

## 🔌 Endpoints HTTP Detectados

| Método | Rota | Arquivo |
| :---: | :--- | :--- |
| `GET` | `/api/v1/social/identity/{user_id}` | `social/apps.py` |

---

## 📚 Documentação Completa (`docs/`)

| Guia | Descrição |
| :--- | :--- |
| [**docs/ARCHITECTURE.md**](docs/ARCHITECTURE.md) | Topologia do sistema, diagrama Mermaid, responsabilidades dos módulos e superfícies de integração. |
| [**docs/CONTRIBUTING.md**](docs/CONTRIBUTING.md) | Fluxo de contribuição, padrões de commit e checklist de validação Zero-Trust. |

---

## 💻 Como Executar Localmente

### Python

```bash
# 1. Crie e ative o ambiente virtual
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1 | Linux/macOS: source .venv/bin/activate

# 2. Instale as dependências
pip install -r requirements.txt  # ou pip install -e .
```

---

## ✅ Testes & Qualidade

```bash
pytest -v
penta-spec doctor -p .
```

---

<div align="center">
Desenvolvido por <b>IO Santos Group / MultiVerso IO</b> · Documentado pelo <b>Agente CLIO (Pantheon IO)</b> em 2026-12-13 23:17 UTC
</div>
