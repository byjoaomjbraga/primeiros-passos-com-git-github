# 03 Branches e merge

## O que é uma branch

Uma branch é um ponteiro móvel para um commit. Ela permite desenvolver algo sem mexer na linha principal do projeto (`main`). O `HEAD` indica em qual branch você está trabalhando.

```text
main:      A -- B -- C
                 \
exercicio-01:     D -- E
```

## Comandos de branch

```bash
git branch                  # lista branches locais (* indica a atual)
git branch -a               # lista locais e remotas
git switch -c exercicio-01  # cria e entra na branch
git switch main             # volta para main
git branch -d exercicio-01  # exclui branch já mesclada
git branch -D exercicio-01  # força a exclusão (cuidado!)
```

Versões mais antigas usam `git checkout -b nome` e `git checkout nome`. `git switch` foi criado para separar a troca de branch da restauração de arquivos.

## Merge

Mesclar é integrar o histórico de uma branch em outra.

```bash
git switch main
git merge exercicio-01
```

- **Fast-forward**: quando a branch atual não teve novos commits, o ponteiro simplesmente avança. Não cria commit de merge.
- **Merge commit**: quando as duas branches evoluíram, o Git cria um commit com dois pais para unir os históricos.
- Use `--no-ff` se quiser forçar um commit de merge e manter o histórico explícito:

  ```bash
  git merge --no-ff exercicio-01 -m "Merge: exercicio-01"
  ```

## Rebase (visão geral)

```bash
git switch exercicio-01
git rebase main
```

O rebase reaplica seus commits no topo de outra branch, deixando o histórico linear. É útil para branches locais, mas **nunca rebaseie commits que já foram enviados ao GitHub**, pois isso reescreve os hashes e atrapalha quem já baixou esses commits.

## Conflitos

Conflito acontece quando duas branches alteram as mesmas linhas de um arquivo (ou um arquivo é excluído em uma e modificado na outra).

```bash
git merge exercicio-01
# CONFLICT (content): Merge conflict em arquivo.md
```

O Git marca o arquivo assim:

```text
<<<<<<< HEAD
conteúdo da branch atual
=======
conteúdo da branch que está sendo mesclada
>>>>>>> exercicio-01
```

Para resolver:

1. Edite o arquivo, escolhendo/combinando o conteúdo e removendo os marcadores.
2. `git add arquivo.md` para marcar o conflito como resolvido.
3. `git commit` (ou `git merge --continue`) para finalizar o merge.

Dica: `git status` lista os arquivos em conflito durante o processo.

## Boas práticas

- Crie branches pequenas, com um objetivo claro por vez.
- Commite frequentemente, com mensagens descritivas.
- Atualize sua branch com a principal antes de abrir um Pull Request:

  ```bash
  git switch main && git pull
  git switch exercicio-01 && git rebase main
  ```
