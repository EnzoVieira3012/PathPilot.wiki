# Referência da API Interna

## Módulos Principais

### `pathpilot.models` — Dataclasses & Enums

```python
from pathpilot.models import (
    Scope,           # Enum: USER, SYSTEM, BOTH
    PathEntry,       # Path do PATH
    EnvVar,          # Variável de ambiente
    Backup,          # Snapshot de backup
    OperationLog,    # Log de auditoria
    UserSettings,    # Configurações usuário
    ValidationResult # Resultado de validação
)
```

### `pathpilot.repositories` — Repository Pattern

```python
from pathpilot.repositories import (
    PathEntryRepository,
    EnvVarRepository,
    BackupRepository,
    OperationLogRepository,
    UserSettingsRepository
)

# Exemplo uso
repo = PathEntryRepository()
entries = repo.list_all(scope=Scope.USER)
entry = repo.create(PathEntry(path=r"C:\Tools", scope=Scope.USER, description="Minhas tools"))
repo.update(entry.id, {"enabled": False})
repo.delete(entry.id)
```

### `pathpilot.core` — Services (Lógica de Negócio)

```python
from pathpilot.core import PathService, BackupService

# PathService - operações de PATH
service = PathService()
service.list_paths(scope=Scope.USER, format="table")
service.add_path(r"C:\Tools", scope=Scope.USER, description="Tools", position=0)
service.remove_path(r"C:\Tools", scope=Scope.USER)
service.reorder_path(r"C:\Tools", direction="up", scope=Scope.USER)
service.move_to_position(r"C:\Tools", 0, scope=Scope.USER)
service.prioritize_paths([r"C:\A", r"C:\B"], scope=Scope.USER)
service.validate_paths(scope=Scope.USER, detailed=True)
service.sync_paths(scope=Scope.USER, dry_run=False)
service.export_paths("paths.json", scope=Scope.USER, format="json")
service.import_paths("paths.json", scope=Scope.USER)

# BackupService - backup/restore
backup_svc = BackupService()
backup_svc.create_backup("nome", scope=Scope.USER, description="desc")
backup_svc.list_backups(scope=Scope.USER)
backup_svc.verify_backup(backup_id, scope=Scope.USER)
backup_svc.restore_backup(backup_id, strategy="merge", scope=Scope.USER, dry_run=False)
backup_svc.schedule_backups(enable=True, interval_hours=12, max_backups=30, scope=Scope.USER)
backup_svc.cleanup_backups(max_backups=10, max_age_days=30, scope=Scope.USER)
```

### `pathpilot.crypto` — CryptoService

```python
from pathpilot.crypto import CryptoService

crypto = CryptoService()  # Usa PATHPILOT_FERNET_KEY do .env

# Criptografar
encrypted = crypto.encrypt("valor-secreto")
# Descriptografar
decrypted = crypto.decrypt(encrypted)

# Hash SHA-256
checksum = crypto.sha256("dados")

# HMAC-SHA256
signature = crypto.hmac_sign("dados")
valid = crypto.hmac_verify("dados", signature)
```

### `pathpilot.windows_api` — WindowsPathAPI

```python
from pathpilot.windows_api import WindowsPathAPI

api = WindowsPathAPI()

# Ler PATH do registry
user_paths = api.get_user_path()
system_paths = api.get_system_path()

# Escrever PATH (requer admin para system)
api.set_user_path(paths_list)
api.set_system_path(paths_list)  # Requer Admin

# Broadcast WM_SETTINGCHANGE para apps abertos
api.broadcast_environment_change()
```

### `pathpilot.config` — Settings

```python
from pathpilot.config import Settings

settings = Settings()  # Carrega de .env via pydantic-settings

settings.db_path
settings.fernet_key
settings.hmac_key
settings.default_scope
settings.auto_backup
settings.confirm_destructive
settings.theme
settings.show_progress
settings.use_emoji
```

### `pathpilot.utils` — Helpers

```python
from pathpilot.utils import (
    normalize_path,      # Normaliza separadores, expande vars
    is_valid_path,       # Valida path (traversal, null bytes)
    path_exists,         # Verifica existência no FS
    expand_path,         # Expande %VAR% recursivamente
    sanitize_path,       # Remove chars perigosos
    safe_join,           # Join seguro (evita traversal)
    validate_env_var,    # Valida nome/valor de env var
    split_path,          # Split PATH string -> list
    join_path,           # Join list -> PATH string
    confirm_action       # Prompt interativo confirmação
)
```

### `pathpilot.db` — Database Singleton

```python
from pathpilot.db import Database

db = Database()
conn = db.get_connection()  # Thread-local, WAL mode
db.health_check()
db.get_schema_version()
db.apply_migrations()
```

### `pathpilot.migrations` — Migration System

```python
from pathpilot.migrations import MigrationManager

mgr = MigrationManager()
mgr.get_status()        # Lista migrações aplicadas/pendentes
mgr.apply_all()         # Aplica pendentes
mgr.get_current_version()
```

---

## CLI Commands (Typer)

Todos os comandos expostos via `pathpilot` CLI:

| Comando | Módulo | Descrição |
|---------|--------|-----------|
| `list` | cli.py | Listar paths |
| `add` | cli.py | Adicionar path |
| `remove` | cli.py | Remover path |
| `reorder` | cli.py | Mover up/down |
| `move-to` | cli.py | Mover para posição |
| `prioritize` | cli.py | Priorizar múltiplos |
| `add-bulk` | cli.py | Adicionar em lote |
| `remove-bulk` | cli.py | Remover em lote |
| `validate` | cli.py | Validar paths |
| `validate-detailed` | cli.py | Validar detalhado |
| `expand-vars` | cli.py | Expandir %VAR% |
| `sync` | cli.py | Sincronizar DB↔Registry |
| `sync-conflicts` | cli.py | Resolver conflitos sync |
| `export` | cli.py | Exportar JSON/CSV |
| `import-cmd` | cli.py | Importar JSON |
| `backup` | cli.py | Criar backup |
| `backups` | cli.py | Listar backups |
| `backup-verify` | cli.py | Verificar backup |
| `restore` | cli.py | Restaurar backup |
| `backup-schedule` | cli.py | Agendar backups |
| `backup-cleanup` | cli.py | Limpar backups |
| `env-add` | cli.py | Adicionar env var |
| `env-get` | cli.py | Obter env var |
| `env-list` | cli.py | Listar env vars |
| `env-encrypt` | cli.py | Criptografar env var |
| `env-decrypt` | cli.py | Descriptografar env var |
| `crypto-keygen` | cli.py | Gerar chave Fernet |
| `migrate` | cli.py | Migrações |
| `db-stats` | cli.py | Stats + health |
| `history` | cli.py | Log auditoria |
| `log-verify` | cli.py | Verificar HMAC logs |
| `interactive` | cli.py | Modo TUI |