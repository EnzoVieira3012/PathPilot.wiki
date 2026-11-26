# Configuração do PathPilot

## Arquivo `.env`

Localização: Raiz do projeto ou `%USERPROFILE%\.pathpilot\.env`

### Variáveis Obrigatórias

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `PATHPILOT_FERNET_KEY` | Chave base64 32 bytes para Fernet | `MDAwMDAw...` |
| `PATHPILOT_HMAC_KEY` | Chave HMAC mínimo 32 chars | `minha-chave-hmac-super-secreta-32` |

### Variáveis Opcionais

| Variável | Padrão | Descrição |
|----------|--------|-----------|
| `PATHPILOT_DB_PATH` | `%USERPROFILE%\.pathpilot\pathpilot.db` | Caminho do banco SQLite |
| `PATHPILOT_DEFAULT_SCOPE` | `user` | Escopo padrão: `user`, `system`, `both` |
| `PATHPILOT_AUTO_BACKUP` | `false` | Backup automático antes de operações destrutivas |
| `PATHPILOT_CONFIRM_DESTRUCTIVE` | `true` | Confirmação interativa para remove/restore |
| `PATHPILOT_THEME` | `default` | Tema Rich: `default`, `monokai`, `dracula` |
| `PATHPILOT_SHOW_PROGRESS` | `true` | Mostrar barras de progresso |
| `PATHPILOT_USE_EMOJI` | `true` | Usar emojis no output |

---

## Geração de Chaves

### Fernet Key (para criptografia de env vars)
```bash
pathpilot crypto-keygen
# Copie a saída EXATA para PATHPILOT_FERNET_KEY
```

### HMAC Key (para integridade de logs)
```bash
# Qualquer string >= 32 caracteres
# Recomendado: use um password manager ou:
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

---

## Escopos (Scope)

| Escopo | Registry Key | Requer Admin |
|--------|--------------|--------------|
| `user` | `HKCU\Environment` | Não |
| `system` | `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment` | **Sim** |
| `both` | Ambos | **Sim** (para system) |

---

## Banco de Dados

- **Localização padrão**: `%USERPROFILE%\.pathpilot\pathpilot.db`
- **Formato**: SQLite 3 com WAL mode
- **Migrações**: Aplicadas automaticamente na primeira execução
- **Backup do DB**: Incluído no `pathpilot backup`

---

## Verificação de Configuração

```bash
# Verifica se chaves estão configuradas
pathpilot db-stats

# Testa criptografia
pathpilot env-add TEST_VAR "valor-teste" --scope user --encrypt
pathpilot env-get TEST_VAR --scope user --show
pathpilot env-list --scope user --encrypted-only
```