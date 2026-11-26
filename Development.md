# Guia de Desenvolvimento

## Setup do Ambiente

### Pré-requisitos
- Python 3.10+
- Git
- Windows 10/11 (para testes completos de registry)

### Instalação
```bash
git clone https://github.com/EnzoVieira3012/PathPilot
cd PathPilot
pip install -e ".[dev]"
```

### Verificação
```bash
# Testes
pytest tests/ -v

# Lint
ruff check src/ tests/
ruff format --check src/ tests/

# Types
mypy src/pathpilot

# CLI funciona
pathpilot --help
pathpilot db-stats
```

---

## Estrutura de Pastas

```
PathPilot/
├── .github/workflows/     # CI/CD
├── docs/                  # MkDocs documentation
│   ├── api/
│   ├── dev/
│   ├── usage/
│   ├── architecture.md
│   ├── config.md
│   ├── install.md
│   └── security.md
├── exports/               # Arquivos exportados (gitignored)
├── src/pathpilot/         # Código fonte
├── tests/                 # 163 testes
├── .env.example           # Template config
├── .gitignore
├── LICENSE
├── mkdocs.yml             # Config MkDocs
├── pathpilot.1            # Man page Unix
├── pathpilot.bat          # Entry point Windows
├── pathpilot_completion.ps1  # PowerShell completion
├── pyproject.toml         # Config projeto + deps
└── README.md
```

---

## Comandos de Desenvolvimento

### Testes
```bash
# Todos
pytest tests/ -v

# Com coverage
pytest tests/ --cov=pathpilot --cov-report=term-missing

# Apenas unitários (rápido)
pytest tests/test_models.py tests/test_utils.py tests/test_crypto.py \
       tests/test_db.py tests/test_repositories.py tests/test_core.py \
       tests/test_migrations.py tests/test_windows_api.py tests/test_config.py -v

# CLI tests (mais lentos)
pytest tests/test_cli.py -v

# Um teste específico
pytest tests/test_core.py::TestPathService::test_add_path -v
```

### Linting & Formatting
```bash
# Check
ruff check src/ tests/

# Auto-fix
ruff check --fix src/ tests/

# Format
ruff format src/ tests/
```

### Type Checking
```bash
mypy src/pathpilot
```

### Documentação (MkDocs)
```bash
# Servir localmente
mkdocs serve

# Build estático
mkdocs build
# Output em site/
```

### Pre-commit (se configurado)
```bash
pre-commit run --all-files
```

---

## Debugging

### Logs Detalhados
```bash
# Variável de ambiente para debug
PATHPILOT_DEBUG=1 pathpilot <comando>
```

### Database Inspection
```bash
# Abrir SQLite CLI
sqlite3 %USERPROFILE%\.pathpilot\pathpilot.db

# Queries úteis
.tables
SELECT * FROM path_entry;
SELECT * FROM env_var;
SELECT * FROM operation_log;
SELECT * FROM schema_version;
PRAGMA table_info(path_entry);
```

### Registry Inspection (Windows)
```powershell
# User PATH
Get-ItemProperty "HKCU:\Environment" -Name Path

# System PATH
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Environment" -Name Path
```

---

## Adicionando Nova Funcionalidade

### 1. Model (se novo dado)
```python
# src/pathpilot/models.py
@dataclass
class NovaEntidade:
    id: int
    campo: str
    created_at: datetime
```

### 2. Repository
```python
# src/pathpilot/repositories.py
class NovaEntidadeRepository:
    def __init__(self, db: Database):
        self.db = db
    
    def create(self, entidade: NovaEntidade) -> int: ...
    def get(self, id: int) -> Optional[NovaEntidade]: ...
    def list_all(self) -> List[NovaEntidade]: ...
    def update(self, id: int, data: dict) -> bool: ...
    def delete(self, id: int) -> bool: ...
```

### 3. Migration
```python
# src/pathpilot/migrations.py
MIGRATIONS = [
    # ... existentes ...
    Migration(
        version=6,
        name="add_nova_entidade",
        up_sql="""
            CREATE TABLE nova_entidade (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                campo TEXT NOT NULL,
                created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            );
        """,
        down_sql="DROP TABLE nova_entidade;"
    )
]
```

### 4. Service (lógica de negócio)
```python
# src/pathpilot/core.py
class NovaService:
    def __init__(self):
        self.repo = NovaEntidadeRepository(Database())
    
    def fazer_algo(self, param: str) -> Resultado: ...
```

### 5. CLI Command
```python
# src/pathpilot/cli.py
@app.command()
def novo_comando(
    param: str = typer.Argument(..., help="Descrição"),
    scope: Scope = typer.Option(Scope.USER, help="Escopo")
):
    """Descrição do comando."""
    service = NovaService()
    result = service.fazer_algo(param)
    console.print(result)
```

### 6. Testes
```python
# tests/test_nova_entidade.py
def test_nova_entidade_crud(mock_db):
    repo = NovaEntidadeRepository(Database())
    # ...
```

### 7. Documentação
- Atualizar `docs/` correspondente
- Adicionar exemplos em `docs/usage/`
- Atualizar `README.md` se relevante

---

## Release Checklist

- [ ] Todos os testes passam (`pytest tests/ -v`)
- [ ] Coverage >= 80% (`pytest --cov=pathpilot`)
- [ ] Lint limpo (`ruff check src/ tests/`)
- [ ] Types ok (`mypy src/pathpilot`)
- [ ] Docs buildam (`mkdocs build`)
- [ ] CHANGELOG.md atualizado
- [ ] Versão bumpada em `pyproject.toml`
- [ ] Tag criada (`git tag v1.x.x`)
- [ ] Release no GitHub com notas
- [ ] Publicar no PyPI (se configurado)

---

## Recursos Úteis

- [Typer Docs](https://typer.tiangolo.com/)
- [Rich Docs](https://rich.readthedocs.io/)
- [Questionary Docs](https://questionary.readthedocs.io/)
- [Pydantic Docs](https://docs.pydantic.dev/)
- [Cryptography Fernet](https://cryptography.io/en/latest/fernet/)
- [SQLite WAL Mode](https://sqlite.org/wal.html)
- [Conventional Commits](https://www.conventionalcommits.org/)