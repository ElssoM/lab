# Git — comandos do dia a dia

## Configuração inicial

```bash
git config --global user.name "Seu Nome"
git config --global user.email "ID+usuario@users.noreply.github.com"
git config --global init.defaultBranch main
```

O e-mail `noreply` do GitHub vincula os commits à sua conta sem expor e-mail pessoal.

## Fluxo com branch e Pull Request

```bash
git checkout -b minha-feature
git add .
git commit -m "feat: descricao curta"
git push -u origin minha-feature
```

## Commit com co-autor

```
feat: implementa a funcionalidade

Co-authored-by: Nome <email@do-github>
```

O e-mail precisa estar vinculado a uma conta do GitHub, senão o co-autor não é reconhecido.

## No Windows

```bash
git config --global core.longpaths true
```

Necessário quando o repositório tem arquivos com caminhos longos — sem isso o `clone` falha no meio.
