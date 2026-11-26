# Segurança do PathPilot

## Modelo de Ameaças

| Ameaça | Mitigação |
|--------|-----------|
| Path traversal | `sanitize_path()`, `safe_join()`, validação de entrada |
| Null byte injection | Validação rigorosa em `validate_env_var()` |
| Exposição de secrets | Criptografia Fernet (AES-128-CBC + HMAC) |
| Tampering de logs | HMAC-SHA256 em cada `OperationLog` |
| Corrupção de backup | Checksum SHA-256 verificado no restore |
| Escalação de privilégio | Scope `system` requer Admin; confirmação destrutiva |
| SQL Injection | Parâmetros preparados (parameterized queries) |

---

## Criptografia

### Fernet (Variáveis Sensíveis)
- **Algoritmo**: AES-128-CBC + HMAC-SHA256
- **Chave**: `PATHPILOT_FERNET_KEY` (base64, 32 bytes)
- **Geração**: `pathpilot crypto-keygen` (CSPRNG)
- **Armazenamento**: Apenas no `.env` (nunca no código/git)

```python
# Uso interno
from pathpilot.crypto import CryptoService
crypto = CryptoService()
encrypted = crypto.encrypt("ghp_token_xxx")  # Armazenado no DB
decrypted = crypto.decrypt(encrypted)       # Apenas com --show
```

### HMAC-SHA256 (Integridade de Logs)
- **Chave**: `PATHPILOT_HMAC_KEY` (mín 32 chars)
- **Aplicado**: Em cada `OperationLog.hmac_signature`
- **Verificação**: `pathpilot log-verify`

```python
# Assinatura
signature = hmac.new(HMAC_KEY, data.encode(), hashlib.sha256).hexdigest()

# Verificação
expected = hmac.new(HMAC_KEY, data.encode(), hashlib.sha256).hexdigest()
hmac.compare_digest(signature, expected)  # Timing-safe
```

### SHA-256 (Integridade de Backup)
- **Checksum** de todo o snapshot (paths + env vars + metadados)
- **Verificado** automaticamente em `backup-verify` e `restore`

---

## Validações de Entrada

### Paths
```python
# utils.py
def sanitize_path(path: str) -> str:
    # Remove null bytes
    # Normaliza separadores
    # Rejeita traversal (../, ..\)
    # Limita comprimento

def safe_join(base: str, *parts: str) -> str:
    # Join seguro que previne escape do base
```

### Variáveis de Ambiente
```python
def validate_env_var(name: str, value: str) -> ValidationResult:
    # Nome: [A-Za-z_][A-Za-z0-9_]* (POSIX)
    # Valor: sem null bytes, tamanho razoável
    # Retorna ValidationResult com erros/warnings
```

---

## Boas Práticas para Usuários

1. **Nunca committe `.env`** — Adicione ao `.gitignore`
2. **Use chaves fortes** — `crypto-keygen` usa CSPRNG
3. **Rotate chaves periodicamente** — Re-encripte vars antigas
4. **Verifique backups** — `backup-verify` antes de restore crítico
5. **Audite logs** — `log-verify` detecta tampering
6. **Scope `system` com cuidado** — Requer Admin, afeta toda a máquina

---

## Reporte de Vulnerabilidades

**Não abra issue pública** para vulnerabilidades.

Email: **enzovieira.trabalho@outlook.com**
Assunto: `[SECURITY] PathPilot - <descrição breve>`

Inclua:
- Descrição da vulnerabilidade
- Passos para reproduzir
- Impacto potencial
- Sugestão de fix (se tiver)

---

## Dependências de Segurança

```bash
# Verificar vulnerabilidades conhecidas
pip-audit  # ou: pip install pip-audit && pip-audit

# Atualizar dependências
pip install --upgrade -r requirements-dev.txt
```

**Dependências críticas monitoradas**:
- `cryptography` — Implementação Fernet
- `pydantic` — Validação de input
- `sqlite3` — Stdlib, mas versão do Python importa