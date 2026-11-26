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

<type>(<scope>): <descrição>

[body opcional]

[footer opcional]


**Types**: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`

**Exemplos**:

feat(cli): adiciona comando sync-conflicts
fix(crypto): corrige geração de chave Fernet
docs(usage): adiciona exemplos de backup
test(repositories): adiciona testes para EnvVarRepository
refactor(core): extrai PathService de cli.py
chore(deps): atualiza dependências


### Estilo de Código
- **Python 3.10+** (match-case, union types `|`)
- **Type hints** obrigatórios em funções públicas
- **Docstrings** Google style para funções públicas
- **Rich** para output (tables, panels, progress)
- **Questionary** para prompts interativos
- **Pydantic** para validação de config/models

### Estrutura de Testes
```python
# tests/test_novo_modulo.py
import pytest
from pathpilot.novo_modulo import NovaClasse

class TestNovaClasse:
    def test_metodo_basico(self, mock_db):
        # Arrange
        service = NovaClasse()
        
        # Act
        result = service.metodo()
        
        # Assert
        assert result == esperado
```

**Fixtures disponíveis** (`conftest.py`):
- `mock_db` — Banco SQLite temporário com migrações aplicadas
- `temp_db_path` — Path temporário para arquivo .db
- `sample_paths` / `sample_env_vars` — Dados de exemplo

---

## CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/ci.yml
# - Lint: ruff check + format
# - Type check: mypy
# - Tests: pytest com coverage
# - Build: verifica se package instala
```

**PR Requirements**:
- ✅ Todos os checks passam
- ✅ Coverage não diminui
- ✅ Pelo menos 1 approval
- ✅ Branch atualizada com main

---

## Release Process

```bash
# 1. Atualizar versão em pyproject.toml
# 2. Atualizar CHANGELOG.md
# 3. Commit: "chore: release v1.2.0"
# 4. Tag: git tag v1.2.0
# 5. Push: git push origin main --tags
# 6. GitHub Actions publica no PyPI (se configurado)
# 7. Criar Release no GitHub com notas
```

---

## Code of Conduct

Seja respeitoso, inclusivo e construtivo. Reporte comportamento inadequado para o mantenedor.

---

## Dúvidas?

- Abra uma [Issue](https://github.com/EnzoVieira3012/PathPilot/issues) com label `question`
- Inicie uma [Discussion](https://github.com/EnzoVieira3012/PathPilot/discussions)