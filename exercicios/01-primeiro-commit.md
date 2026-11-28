# Exercício 01 Primeiro commit

**Objetivo:** praticar o ciclo completo `status → add → commit → status`.

## Passos

1. Confira o estado inicial do repositório:

   ```bash
   git status
   ```

2. Crie um arquivo chamado `exercicios/01-primeiro-commit.txt` com três linhas sobre o que você aprendeu hoje.

   ```bash
   printf 'Aprendi o que é staging area.\nAprendi a fazer commit.\nAprendi a usar git status.\n' > exercicios/01-primeiro-commit.txt
   ```

3. Rode `git status` e observe o arquivo como *untracked*.

4. Prepare o arquivo e confirme o que mudou na staging area:

   ```bash
   git add exercicios/01-primeiro-commit.txt
   git status
   git diff --staged
   ```

5. Crie o commit:

   ```bash
   git commit -m "docs: adiciona exercicio do primeiro commit"
   ```

6. Confira o histórico e o status final:

   ```bash
   git log --oneline
   git status
   ```

## Resultado esperado

- `git log --oneline` mostra o novo commit no topo.
- `git status` termina com `nothing to commit, working tree clean`.

## Desafio extra

Faça um segundo commit alterando uma linha do arquivo. Depois use `git show` para comparar os dois commits.
