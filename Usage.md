# Guia de Uso Completo

## Ajuda Global

```bash
pathpilot --help
pathpilot <comando> --help
```

---

## PATH Management

### Listar Paths
```bash
# Tabela colorida (padrão)
pathpilot list --scope user --format table

# JSON para scripts
pathpilot list --scope system --format json --active-only

# Tree view
pathpilot list --scope both --format tree
```

### Adicionar Path
```bash
# Básico
pathpilot add "C:\Tools" --scope user --desc "Minhas ferramentas" --position 0

# Com validação automática (existe? duplicado? expansível?)
pathpilot add "C:\Python311\Scripts" --scope user
```

### Remover Path
```bash
# Com confirmação interativa
pathpilot remove "C:\OldPath" --scope user

# Forçar sem confirmação (cuidado!)
pathpilot remove "C:\OldPath" --scope user --force
```

### Reordenar / Mover
```bash
# Mover para cima/baixo
pathpilot reorder "C:\Tools" --direction up --scope user
pathpilot reorder "C:\Tools" --direction down --scope user

# Mover para posição absoluta
pathpilot move-to "C:\Tools" 0 --scope user
```

### Priorizar Múltiplos
```bash
pathpilot prioritize --paths "C:\Python311,C:\Python311\Scripts,C:\Tools\bin" --scope user
```

### Operações em Lote
```bash
# Adicionar múltiplos
pathpilot add-bulk --paths "C:\A,C:\B,C:\C" --scope user

# Remover múltiplos
pathpilot remove-bulk --paths "C:\A,C:\B" --scope user
```

### Validar
```bash
# Rápido
pathpilot validate --scope user

# Detalhado (existe, duplicado, inválido, expansível)
pathpilot validate-detailed --scope user
```

### Expandir Variáveis
```bash
# Expande %VAR% nos paths do database
pathpilot expand-vars --scope user
```

### Sincronizar DB ↔ Windows Registry
```bash
# Dry-run (mostra o que faria)
pathpilot sync --scope user --dry-run

# Sincronizar (resolve drift)
pathpilot sync --scope user

# Conflitos: merge, db-wins, registry-wins
pathpilot sync-conflicts --strategy merge --scope user
```

---

## Import/Export

```bash
# Exportar para JSON (com metadados)
pathpilot export paths.json --scope user --format json

# Exportar para CSV
pathpilot export paths.csv --scope user --format csv

# Importar de JSON
pathpilot import-cmd paths.json --scope user
```

---

## Backup & Restore

### Criar Backup
```bash
# Snapshot completo com checksum SHA-256
pathpilot backup "antes-update" --scope user --desc "Backup antes do update"
```

### Listar Backups
```bash
pathpilot backups --scope user
```

### Verificar Integridade
```bash
pathpilot backup-verify 1 --scope user
```

### Restaurar
```bash
# Merge: adiciona paths faltando (não remove existentes)
pathpilot restore 1 --merge --scope user --dry-run
pathpilot restore 1 --merge --scope user

# Full: SUBSTITUI tudo (CUIDADO!)
pathpilot restore 1 --full --scope user --dry-run
pathpilot restore 1 --full --scope user
```

### Agendamento Automático
```bash
# Ativar: a cada 12h, máx 30 backups
pathpilot backup-schedule --enable --interval 12 --max-backups 30 --scope user

# Desativar
pathpilot backup-schedule --disable --scope user

# Limpeza: máx 10 backups, máx 30 dias
pathpilot backup-cleanup --max-backups 10 --max-age-days 30 --scope user
```

---

## Variáveis de Ambiente (Security)

### Adicionar
```bash
# Simples
pathpilot env-add MINHA_VAR "valor" --scope user

# Criptografada (Fernet)
pathpilot env-add API_TOKEN "ghp_xxx" --scope user --encrypt
```

### Obter
```bash
# Valor mascarado
pathpilot env-get API_TOKEN --scope user

# Descriptografar e mostrar
pathpilot env-get API_TOKEN --scope user --show
```

### Listar
```bash
# Todas
pathpilot env-list --scope user

# Apenas criptografadas
pathpilot env-list --scope user --encrypted-only
```

### Criptografar/Descriptografar Existentes
```bash
pathpilot env-encrypt MINHA_VAR --scope user
pathpilot env-decrypt API_TOKEN --scope user
```

### Gerar Chave Fernet
```bash
pathpilot crypto-keygen
```

---

## Database & Auditoria

### Migrações
```bash
# Status
pathpilot migrate --status

# Aplicar pendentes
pathpilot migrate
```

### Estatísticas + Health Check
```bash
pathpilot db-stats
```

### Histórico de Operações (Audit Log)
```bash
# Últimas 50 operações
pathpilot history --limit 50 --scope user

# Verificar integridade HMAC dos logs
pathpilot log-verify
```

---

## Modo Interativo (TUI)

```bash
pathpilot interactive
```

**Menu completo com setas, seleção, confirmação:**
- 📋 Listar paths
- ➕ Adicionar path
- 🗑️ Remover path
- 🔄 Reordenar
- 📦 Backup/Restore
- 🔐 Variáveis de ambiente
- ⚙️ Configurações
- 📊 Estatísticas

---

## Exemplos Práticos

### Setup Inicial Completo
```bash
# 1. Instalar
pipx install pathpilot

# 2. Gerar chaves
pathpilot crypto-keygen
# Copie para .env

# 3. Backup do PATH atual
pathpilot backup "initial-setup" --scope both --desc "PATH original do sistema"

# 4. Adicionar ferramentas comuns
pathpilot add "C:\Python311" --scope user --desc "Python 3.11"
pathpilot add "C:\Python311\Scripts" --scope user --desc "Python Scripts"
pathpilot add "C:\Tools\bin" --scope user --desc "Ferramentas custom"

# 5. Validar e sincronizar
pathpilot validate-detailed --scope user
pathpilot sync --scope user
```

### Migração de Máquina
```bash
# Máquina antiga
pathpilot export my-paths.json --scope both --format json

# Máquina nova
pathpilot import-cmd my-paths.json --scope both
pathpilot sync --scope both
```

### Rotina de Backup Semanal
```bash
# Ativar agendamento
pathpilot backup-schedule --enable --interval 168 --max-backups 52 --scope both  # 1 semana

# Limpeza mensal
pathpilot backup-cleanup --max-backups 12 --max-age-days 365 --scope both
```