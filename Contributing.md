# Guia de Contribuição

## Como Contribuir

### 1. Fork & Clone
```bash
# Fork no GitHub, depois:
git clone https://github.com/SEU-USUARIO/PathPilot
cd PathPilot
git remote add upstream https://github.com/EnzoVieira3012/PathPilot
```

### 2. Setup Desenvolvimento
```bash
pip install -e ".[dev]"
pre-commit install  # Se configurado
```

### 3. Branch & Commit
```bash
git checkout -b feat/minha-feature
# ou fix/, docs/, refactor/, test/, chore/

# Commits convencionais
git commit -m "feat: adiciona comando xyz"
git commit -m "fix: corrige bug na validação de path"
git commit -m "docs: atualiza guia de instalação"
```

### 4. Testes
```bash
# Rodar todos antes do PR
pytest tests/ -v

# Coverage mínima esperada: 80%
pytest tests/ --cov=pathpilot --cov-report=term-missing
```

### 5. Linting & Type Check
```bash
ruff check src/ tests/
ruff format src/ tests/
mypy src/pathpilot
```

### 6. Push & PR
```bash
git push origin feat/minha-feature
# Abrir PR no GitHub contra main
```

---

## Padrões de Código

### Commits (Conventional Commits)