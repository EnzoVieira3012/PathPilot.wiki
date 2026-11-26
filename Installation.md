# Guia de Instalação

## Métodos Suportados

### 1. pipx (Recomendado - Isolado)
```bash
pipx install pathpilot
```
- Ambiente isolado, não polui Python do sistema
- Atualização fácil: `pipx upgrade pathpilot`
- Disponível no PATH automaticamente

### 2. pip (Global ou Virtualenv)
```bash
# Global (não recomendado em sistemas gerenciados)
pip install pathpilot

# Em virtualenv
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
.venv\Scripts\activate     # Windows
pip install pathpilot
```

### 3. Desenvolvimento (Editable Install)
```bash
git clone https://github.com/EnzoVieira3012/PathPilot
cd PathPilot
pip install -e ".[dev]"
```
Instala dependências de dev: `pytest`, `ruff`, `mypy`, `mkdocs`, etc.

### 4. Standalone (Sem Python instalado)
*Em desenvolvimento* — Build com PyInstaller/Nuitka para executável único.

---

## Pós-Instalação

### 1. Gerar Chave de Criptografia
```bash
pathpilot crypto-keygen
# Output: MDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAw=
```

### 2. Configurar `.env`
```bash
cp .env.example .env
# Edite .env com suas chaves
```

**`.env.example`**:
```ini
# Banco de dados (padrão: %USERPROFILE%\.pathpilot\pathpilot.db)
PATHPILOT_DB_PATH=C:\Users\<USER>\.pathpilot\pathpilot.db

# Chave Fernet (OBRIGATÓRIA para env vars criptografadas)
#