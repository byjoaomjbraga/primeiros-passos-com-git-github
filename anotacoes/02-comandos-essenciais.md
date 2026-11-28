# 02 Comandos essenciais

## Fluxo básico

```bash
git status                        # 1. olhar o estado do projeto
git add anotacoes/01-conceitos-basicos.md  # 2. preparar o arquivo
git commit -m "docs: adiciona anotações básicas"  # 3. salvar o snapshot
git status                        # 4. conferir que ficou limpo
```

## Inspecionando o histórico

```bash
git log                           # histórico completo
git log --oneline                 # um commit por linha
git log --oneline --graph --all   # grafo com todas as branches
git log -3                        # últimos 3 commits
git show <hash>                   # detalhes de um commit específico
```

## Comparando alterações

```bash
git diff              # o que mudou desde o último commit (não preparado)
git diff --staged     # o que está preparado para o próximo commit
git diff <hash1> <hash2>  # diferença entre dois commits
```

## Desfazendo alterações com segurança

| Situação | Comando |
| --- | --- |
| Descartar mudanças em um arquivo ainda não preparado | `git restore <arquivo>` |
| Retirar um arquivo da staging area (mantém a edição) | `git restore --staged <arquivo>` |
| Refazer o último commit (mantém alterações na staging) | `git reset --soft HEAD~1` |
| Refazer o último commit (mantém alterações na pasta) | `git reset HEAD~1` |
| Criar um novo commit que desfaz um commit antigo | `git revert <hash>` |

> `git revert` é mais seguro em repositórios compartilhados, pois não reescreve o histórico: ele cria um commit novo. `git reset` reescreve o histórico e deve ser evitado em commits já enviados ao GitHub.

## Arquivos ignorados

Crie um `.gitignore` na raiz com padrões como:

```gitignore
node_modules/
.env
*.log
.DS_Store
```

Para confirmar por que um arquivo está (ou não) ignorado:

```bash
git check-ignore -v arquivo.log
```

## Dica: `git status` é seu melhor amigo

Sempre que algo parecer estranho, rode `git status`. Ele diz o que está acontecendo e sugere o próximo comando.
