# GitHub ready

Projeto preparado pelo Agent Nexus para subir ao GitHub.

## Projeto

- Nome: premium cafeteria
- ID: proj_premium-cafeteria_c10888c1
- Visibilidade sugerida: public

## Segurança

- `.env`, `.env.*`, `node_modules`, builds e logs estao ignorados no Git.
- Use `.env.example` como referencia.
- Nao suba chaves reais em commits.

## Comandos manuais

```bash
git init
git add .
git commit -m "Initial Agent Nexus project"
gh repo create premium-cafeteria --public --source . --remote origin --push
```
