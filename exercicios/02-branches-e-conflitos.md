# Exercício 02 Branches, merge e conflitos

**Objetivo:** criar branches, mesclar alterações e resolver um conflito.

## Parte A Merge simples

1. Crie e entre em uma branch para o exercício:

   ```bash
   git switch -c exercicio-02
   ```

2. Crie o arquivo `exercicios/02-notas-branch.txt` com uma linha:

   ```bash
   echo "Linha criada na branch exercicio-02" > exercicios/02-notas-branch.txt
   git add exercicios/02-notas-branch.txt
   git commit -m "docs: adiciona nota na branch exercicio-02"
   ```

3. Volte para `main` e mescle:

   ```bash
   git switch main
   git merge exercicio-02
   git log --oneline --graph --all
   ```

4. Exclua a branch mesclada:

   ```bash
   git branch -d exercicio-02
   ```

## Parte B Conflito proposital

1. Crie duas branches a partir da `main`:

   ```bash
   git switch -c conflito-a
   echo "Versão A" > exercicios/02-conflito.txt
   git add exercicios/02-conflito.txt
   git commit -m "docs: cria arquivo na branch A"

   git switch main
   git switch -c conflito-b
   echo "Versão B" > exercicios/02-conflito.txt
   git add exercicios/02-conflito.txt
   git commit -m "docs: cria arquivo na branch B"
   ```

2. Mescle a primeira branch na `main`:

   ```bash
   git switch main
   git merge conflito-a
   ```

3. Tente mesclar a segunda. O Git vai avisar do conflito:

   ```bash
   git merge conflito-b
   git status
   ```

4. Abra `exercicios/02-conflito.txt`. Você verá os marcadores `<<<<<<<`, `=======` e `>>>>>>>`. Substitua tudo pelo texto que quiser manter, por exemplo:

   ```text
   Versão A e Versão B combinadas com sucesso
   ```

5. Finalize:

   ```bash
   git add exercicios/02-conflito.txt
   git commit -m "docs: resolve conflito entre branches A e B"
   git status
   ```

6. Limpe as branches:

   ```bash
   git branch -d conflito-a conflito-b
   ```

## Resultado esperado

- `git status` limpo após o commit de resolução.
- `git log --oneline --graph --all` mostra os merges e o commit de conflito resolvido.

## O que observar

Repare que o Git **não escolhe** por você: ele aponta o trecho conflitante e pede uma decisão humana. Por isso, ler os marcadores com calma evita perder trabalho.
