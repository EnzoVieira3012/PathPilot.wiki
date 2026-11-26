# PathPilot Wiki

Bem-vindo à Wiki do **PathPilot** — Um gerenciador de PATH do Windows moderno, seguro e auditável.

---

## 🎯 Visão Geral

**PathPilot** é uma CLI construída com **Typer + Rich + Questionary** para gerenciar variáveis de ambiente e o PATH do Windows com:

- ✅ **Banco SQLite** com Repository Pattern + migrações versionadas (5 migrações)
- ✅ **Backup/Restore** com checksum SHA-256 + agendamento automático
- ✅ **Criptografia Fernet** (AES-128-CBC + HMAC) para variáveis sensíveis
- ✅ **Auditoria completa** com HMAC-SHA256 em logs de operação
- ✅ **163 testes** (unitários + integração + CLI)
- ✅ **Documentação MkDocs** completa + PowerShell completion + man page

---

## 🚀 Início Rápido

```bash
# Instalação recomendada (isolada)
pipx install pathpilot

# Ou via pip
pip install pathpilot

# Desenvolvimento
git clone https://github.com/EnzoVieira3012/PathPilot
cd PathPilot
pip install -e ".[dev]"
```

```bash
# Configure chaves de criptografia
pathpilot crypto-keygen
# Copie a saída para PATHPILOT_FERNET_KEY no .env

# Primeiros comandos
pathpilot list --scope user --format table
pathpilot interactive  # Menu TUI completo
```

---

## 📚 Navegação da Wiki

| Página | Descrição |
|--------|-----------|
| [Architecture](Architecture) | Arquitetura técnica, migrações, banco de dados |
| [Installation](Installation) | Guia completo de instalação (pipx, pip, dev, standalone) |
| [Configuration](Configuration) | Variáveis `.env`, geração de chaves, escopos |
| [Usage](Usage) | Todos os comandos: PATH, backup, env vars, database |
| [API Reference](API-Reference) | Referência completa da API interna |
| [Contributing](Contributing) | Como contribuir, padrões de commit, testes |
| [Security](Security) | Modelo de ameaças, criptografia, validações |
| [Development](Development) | Setup de dev, CI/CD, release process |

---

## 🔗 Links Úteis

- **Repositório**: https://github.com/EnzoVieira3012/PathPilot
- **Issues**: https://github.com/EnzoVieira3012/PathPilot/issues
- **Pull Requests**: https://github.com/EnzoVieira3012/PathPilot/pulls
- **Actions (CI)**: https://github.com/EnzoVieira3012/PathPilot/actions
- **Documentação Online**: (GitHub Pages / ReadTheDocs quando configurado)
- **Licença**: [MIT](https://github.com/EnzoVieira3012/PathPilot/blob/main/LICENSE)

---

## 👨‍💻 Autor

**Enzo Vieira**
- GitHub: [@EnzoVieira3012](https://github.com/EnzoVieira3012)
- LinkedIn: [enzovieira3012](https://www.linkedin.com/in/enzovieira3012/)
- Email: enzovieira.trabalho@outlook.com