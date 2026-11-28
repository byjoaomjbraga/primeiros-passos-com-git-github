# Primeiros passos com Git: anotações e prática

![DIO.me](https://img.shields.io/badge/DIO.me-Desafio%20de%20Projeto-orange?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Licença: MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue?style=for-the-badge)

Repositório para dar os **primeiros passos com Git e GitHub na prática**: anotações, exercícios e o histórico de commits do aprendizado. Também é a entrega do desafio de projeto da DIO.me e o primeiro projeto do portfólio. 🎯

## 🎯 Objetivos

- Entender o fluxo de trabalho do Git: **working tree → staging area → repositório**.
- Praticar `init`, `add`, `commit`, `status`, `log` e `diff`.
- Criar branches, mesclar alterações e resolver conflitos.
- Conectar o repositório local ao GitHub com `remote`, `push`, `fetch` e `pull`.
- Documentar tudo em Markdown para compartilhar no portfólio.

## 📁 Estrutura

```text
primeiros-passos-com-git-github/
├── README.md                          # Apresentação do projeto
├── cheatsheet.md                      # Comandos mais usados
├── .gitignore                         # Arquivos que não devem ser versionados
├── anotacoes/
│   ├── 01-conceitos-basicos.md        # Git x GitHub, commit, estados, HEAD
│   ├── 02-comandos-essenciais.md      # init, add, commit, log, diff, desfazer
│   ├── 03-branches-e-merge.md         # Branches, merge, rebase e conflitos
│   └── 04-github-e-colaboracao.md     # Remote, push/pull, fork e Pull Request
└── exercicios/
    ├── 01-primeiro-commit.md          # Prática: ciclo básico de commit
    ├── 02-branches-e-conflitos.md     # Prática: branch, merge e conflito
    └── 03-sincronizacao-com-github.md # Prática: sincronizar local e remoto
```

## 🚀 Como usar

1. Clone o repositório:

   ```bash
   git clone https://github.com/joaomjbraga/primeiros-passos-com-git-github.git
   cd primeiros-passos-com-git-github
   ```

2. Leia as anotações em `anotacoes/` na ordem dos números.
3. Execute os exercícios em `exercicios/`, conferindo cada etapa com `git status` e `git log`.
4. Consulte `cheatsheet.md` quando precisar de um comando rápido.

> Dica: crie uma branch por exercício (`git switch -c exercicio-01`) e abra um Pull Request. Assim você pratica o fluxo de colaboração de verdade.

## 🛠️ Comandos usados para criar este projeto

```bash
mkdir primeiros-passos-com-git-github && cd primeiros-passos-com-git-github
git init
git add .
git commit -m "Primeiro commit: estrutura inicial do projeto de estudos"
git branch -M main
git remote add origin https://github.com/joaomjbraga/primeiros-passos-com-git-github.git
git push -u origin main
```

## 📝 Licença

Distribuído sob a licença MIT. Veja `LICENSE` para mais detalhes.
