# 01 Conceitos básicos

## Git x GitHub

- **Git** é o sistema de controle de versão: um software instalado na sua máquina que registra o histórico de alterações dos arquivos.
- **GitHub** é uma plataforma web que hospeda repositórios Git, facilitando backup, colaboração, Pull Requests e portfólio.
- Dá para usar Git sem GitHub, mas não GitHub sem Git.

## Repositório

Um **repositório** (repo) é a pasta do projeto com um subdiretório oculto `.git`, onde o Git guarda todo o histórico. Não apague essa pasta: é nela que vivem os commits, branches e configurações.

```bash
git init        # transforma a pasta atual em repositório
git clone <url> # cria uma cópia local de um repositório existente
```

## Os três estados do Git

```text
Working Tree  --git add-->  Staging Area  --git commit-->  Repositório (.git)
   (editar)                  (preparar)                     (salvar histórico)
```

1. **Working tree**: arquivos que você edita normalmente.
2. **Staging area** (índice): área onde você seleciona o que entra no próximo commit.
3. **Repositório**: histórico permanente dos commits.

`git status` mostra em qual estado cada arquivo está:

- *Untracked*: arquivo novo, ainda não rastreado pelo Git.
- *Changes not staged*: arquivo rastreado e modificado, mas não preparado.
- *Changes to be committed*: arquivo na staging area, pronto para commit.

## Commit

Um **commit** é um snapshot do projeto com autor, data e mensagem. Pense nele como um ponto de salvamento nomeado. Boas mensagens são curtas, no imperativo e explicam **por que** a mudança existe:

```text
✅ docs: adiciona anotações de conceitos básicos
❌ mudanças
```

Cada commit recebe um hash (identificador único), que permite voltar a qualquer ponto do histórico.

## HEAD

`HEAD` é um ponteiro para o commit atual da branch em que você está. Ao fazer um novo commit, o `HEAD` avança para ele. Ao trocar de branch, o `HEAD` passa a apontar para o último commit da outra branch.

## Rastreados x não rastreados

- Arquivos **rastreados** (tracked) são aqueles que já entraram em algum commit.
- Arquivos **não rastreados** (untracked) só entram no histórico depois de `git add`.
- Use `.gitignore` para declarar arquivos que nunca devem ser rastreados (senhas, `node_modules`, arquivos gerados pelo sistema).
