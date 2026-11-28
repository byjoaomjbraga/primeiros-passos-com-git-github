# 04 GitHub e colaboração

## Remotos

Um **remote** é um atalho para um repositório remoto. Por convenção, o principal chama-se `origin`.

```bash
git remote -v                                  # lista remotos e URLs
git remote add origin https://github.com/usuario/repo.git
git remote set-url origin <nova-url>            # troca a URL
```

## Enviando e baixando alterações

```bash
git push origin main          # envia commits locais da branch main
git push -u origin main       # envia e define o upstream (depois basta git push)
git fetch                     # baixa referências novas, sem mesclar
git pull                      # fetch + merge da branch correspondente
git pull --rebase             # fetch + rebase (histórico mais limpo)
```

Relação entre os comandos:

```text
git pull  ≈  git fetch  +  git merge
```

## Fluxo de trabalho com Push

```bash
git switch -c docs/nova-anotacao
# editar arquivos...
git add .
git commit -m "docs: adiciona nova anotacao"
git push -u origin docs/nova-anotacao
```

Se outra pessoa alterou o remoto enquanto você trabalhava, o `push` será recusado. Nesse caso:

```bash
git pull --rebase origin docs/nova-anotacao
git push
```

## Fork x Clone

- **Clone**: cópia local de um repositório que você tem permissão de escrita.
- **Fork**: cópia do repositório **na sua conta do GitHub**, usada para colaborar em projetos de outras pessoas sem permissão direta. Depois você clona o seu fork e abre um Pull Request para o repositório original.

## Pull Request (PR)

Pull Request é uma solicitação para mesclar suas alterações em outra branch, com espaço para revisão e discussão.

1. Faça um fork (se necessário) e clone.
2. Crie uma branch com uma mudança específica.
3. Commite e faça push para o **seu** remoto.
4. No GitHub, clique em **Compare & pull request**.
5. Descreva o que mudou e por quê. Abra o PR para a branch de destino.
6. Após a revisão e os checks, clique em **Merge pull request**.

## Issues

Issues servem para registrar bugs, tarefas e ideias. Use referências como `Closes #3` na descrição do commit ou do PR para fechar automaticamente a issue quando o merge acontecer.

## Sincronizando um fork com o original

```bash
git remote add upstream https://github.com/autor/repositorio-original.git
git fetch upstream
git switch main
git merge upstream/main
git push origin main
```

## Segurança

- Nunca commite senhas, tokens ou chaves de API. Use `.gitignore` e variáveis de ambiente.
- Se um segredo vazar, revogue a credencial imediatamente apagar o commit não apaga o histórico.
- Habilite a verificação em duas etapas na conta do GitHub.
