# Arquitetura do PathPilot

## Visão Geral da Estrutura

```
src/pathpilot/
├── cli.py              # Typer + Rich + Questionary commands
├── core.py             # PathService, BackupService - lógica de negócio
├── models.py           # Dataclasses/Pydantic (Scope, PathEntry, EnvVar, Backup, etc)
├── db.py               # Database singleton, WAL, thread-local, health check
├── migrations.py       # Sistema migrações versionadas (5 migrações + seeds)
├── repositories.py     # Repository Pattern (PathEntry, EnvVar, Backup, Log, Settings)
├── crypto.py           # CryptoService - Fernet + HMAC + SHA-256
├── windows_api.py      # winreg wrapper (user/system PATH)
├── config.py           # pydantic-settings (.env)
├── utils.py            # Helpers (normalize, sanitize, validate, checksum)
└── __main__.py         # Entry point python -m pathpilot
```

---

## Padrões Arquiteturais

### Repository Pattern
Todos os acessos a dados passam por repositories tipados:
- `PathEntryRepository` — CRUD de paths
- `EnvVarRepository` — CRUD de variáveis de ambiente (com criptografia)
- `BackupRepository` — Backups com checksum SHA-256
- `OperationLogRepository` — Logs de auditoria com HMAC
- `UserSettingsRepository` — Configurações do usuário

### Database Singleton (WAL Mode)
```python
# db.py - Thread-local connections para segurança CLI
class Database:
    _instance = None
    _local = threading.local()
    
    def get_connection(self) -> sqlite3.Connection:
        if not hasattr(self._local, 'conn'):
            self._local.conn = sqlite3.connect(DB_PATH, isolation_level=None)
            self._local.conn.execute("PRAGMA foreign_keys = ON")
            self._local.conn.execute("PRAGMA journal_mode = WAL")
        return self._local.conn
```

**Benefícios**: Leitores não bloqueiam escritores, seguro para CLI concorrente.

---

## Migrações Versionadas (5 versões)

| Versão | Nome | Descrição |
|--------|------|-----------|
| 1 | `create_core_tables` | Tabelas principais + `schema_version` |
| 2 | `add_indexes` | Índices compostos para performance |
| 3 | `add_columns` | `description`, `encrypted`, `position`, `checksum` |
| 4 | `add_hmac_column` | `hmac_signature` em `operation_log` |
| 5 | `add_triggers_and_seeds` | Triggers `updated_at` + seed settings |

```bash
# Ver status
pathpilot migrate --status

# Aplicar migrações
pathpilot migrate
```

---

## Modelo de Dados Principal

### PathEntry
```python
@dataclass
class PathEntry:
    id: int
    path: str                    # Caminho normalizado
    scope: Scope                 # USER | SYSTEM | BOTH
    description: str             # Descrição livre
    position: int                # Ordem no PATH
    enabled: bool                # Ativo/inativo
    checksum: str                # SHA-256 do path expandido
    created_at: datetime
    updated_at: datetime
```

### EnvVar (com criptografia)
```python
@dataclass
class EnvVar:
    id: int
    name: str
    value: str                   # Armazenado criptografado se encrypted=True
    scope: Scope
    encrypted: bool              # True = Fernet encrypt
    hmac_signature: str          # HMAC-SHA256 para integridade
    created_at: datetime
    updated_at: datetime
```

### Backup
```python
@dataclass
class Backup:
    id: int
    name: str
    scope: Scope
    checksum: str                # SHA-256 do snapshot completo
    path_count: int
    env_var_count: int
    created_at: datetime
```

---

## Segurança por Design

### Criptografia (crypto.py)
- **Fernet** (AES-128-CBC + HMAC) para variáveis sensíveis
- Chave derivada de `PATHPILOT_FERNET_KEY` (base64, 32 bytes)
- `crypto-keygen` gera chave segura: `MDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAw=`

### Auditoria (HMAC-SHA256)
```python
# Cada operação gera log assinado
log_entry = OperationLog(
    operation="add",
    entity_type="path_entry",
    entity_id=entry.id,
    details=json.dumps({...}),
    hmac_signature=hmac_sign(details, HMAC_KEY)
)
```

### Validações de Input
- Path traversal protection (`sanitize_path`, `safe_join`)
- Null byte injection prevention
- Scope `system` requer execução como Administrador
- Confirmação interativa para operações destrutivas

---

## Fluxo de Sincronização (DB ↔ Windows Registry)

```mermaid
graph LR
    A[pathpilot sync] --> B[Ler Registry USER/SYSTEM]
    B --> C[Comparar com DB]
    C --> D{Drift detectado?}
    D -->|Sim| E[sync-conflicts --strategy merge|db-wins|registry-wins]
    D -->|Não| F[OK - sincronizado]
    E --> G[Aplicar resolução]
    G --> H[Log de auditoria]
```

---

## Testes (163 testes)

```
tests/
├── conftest.py                 # Fixtures: mock_db, temp_db_path, sample_data
├── test_models.py              # 17 testes - Dataclasses/enums
├── test_utils.py               # 24 testes - Path helpers/validation
├── test_crypto.py              # 10 testes - CryptoService
├── test_db.py                  # 8 testes - Database singleton/health
├── test_repositories.py        # 25 testes - 5 repositories
├── test_migrations.py          # 9 testes - 5 migrações/seeds/triggers
├──