# GitHub CLI (gh)

## Repositórios

```bash
gh repo list SEU-USUARIO --limit 100
gh repo create nome --public --description "..." --add-readme
gh repo edit usuario/repo --visibility private --accept-visibility-change-consequences
gh repo delete usuario/repo --yes
```

## Pull Requests

```bash
gh pr create --base main --head minha-branch --title "..." --body "..."
gh pr merge 1 --merge --delete-branch
gh pr view 1 --json state,mergedAt,reviewDecision
```

## Issues

```bash
gh issue create --title "..." --body "..."
gh issue close 1 --comment "..."
```

## API direta

```bash
gh api user
gh api repos/USUARIO/REPO/languages
gh api -X PATCH /user --input payload.json
```

Para enviar acentuação corretamente, monte o JSON em arquivo UTF-8 e use `--input` — passar direto no argumento corrompe os caracteres.
