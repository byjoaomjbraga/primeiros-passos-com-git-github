# Exercício 03 Sincronização com o GitHub

**Objetivo:** publicar este repositório local no GitHub e praticar push/pull.

## Pré-requisitos

- Conta no GitHub.
- Git configurado:

  ```bash
  git config --global user.name "seu-nome"
  git config --global user.email "seu-email"
  ```

## Parte A Criar o repositório no GitHub

1. Acesse <https://github.com/new>.
2. Nome do repositório: `primeiros-passos-com-git-github`.
3. Descrição sugerida: `Primeiros passos com Git e GitHub na prática: anotações e exercícios`.
4. Deixe como **Public** (é um projeto de portfólio).
5. **Não** marque *Initialize this repository with a README*, nem adicione `.gitignore` ou licença pelo site o projeto local já tem esses arquivos e isso evita conflitos iniciais.
6. Clique em **Create repository**.

## Parte B Conectar o repositório local

Copie a URL HTTPS mostrada na tela do GitHub (algo como `https://github.com/joaomjbraga/primeiros-passos-com-git-github.git`) e execute na pasta do projeto:

```bash
git remote add origin https://github.com/joaomjbraga/primeiros-passos-com-git-github.git
git remote -v
git branch -M main
git push -u origin main
```

O `-u` define o *upstream*: a partir daí, `git push` e `git pull` já sabem qual remoto usar.

## Parte C Praticar o ciclo de sincronização

1. Faça uma alteração pequena no README, commite e faça push:

   ```bash
   echo "- Sincronização com GitHub praticada" >> README.md
   git add README.md
   git commit -m "docs: registra pratica de sincronizacao"
   git push
   ```

2. Edite um arquivo diretamente no site do GitHub e commite lá. Depois, traga a alteração para sua máquina:

   ```bash
   git pull
   git log --oneline -3
   ```

3. Verifique o histórico no GitHub e compare com `git log --oneline`. Eles devem estar iguais.

## Parte D PR de verdade (opcional, mas recomendado)

```bash
git switch -c docs/exercicio-03
printf '\nPR de teste criado no exercicio 03.\n' >> exercicios/03-sincronizacao-com-github.md
git add exercicios/03-sincronizacao-com-github.md
git commit -m "docs: adiciona nota sobre Pull Request"
git push -u origin docs/exercicio-03
```

No GitHub, clique em **Compare & pull request**, escreva uma descrição e abra o PR. Depois faça o merge pela interface e sincronize o local:

```bash
git switch main
git pull
```

## Resultado esperado

- `git remote -v` mostra `origin` com as URLs de fetch e push.
- `git status` limpo.
- O repositório no GitHub contém o mesmo histórico do local.
