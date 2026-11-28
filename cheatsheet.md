# Cheatsheet de Git

Comandos mais usados no dia a dia. Para detalhes, veja a pasta `anotacoes/`.

## Iniciar e inspecionar

| Comando | O que faz |
| --- | --- |
| `git init` | Cria um repositório Git na pasta atual |
| `git clone <url>` | Baixa um repositório remoto para a máquina |
| `git status` | Mostra o estado dos arquivos e da branch |
| `git log --oneline --graph` | Histórico resumido em forma de grafo |
| `git diff` | Mostra alterações ainda não preparadas |
| `git diff --staged` | Mostra alterações já preparadas para commit |

## Salvar alterações

| Comando | O que faz |
| --- | --- |
| `git add <arquivo>` | Prepara um arquivo para o próximo commit |
| `git add .` | Prepara todas as alterações do diretório atual |
| `git commit -m "mensagem"` | Cria um commit com os arquivos preparados |
| `git commit -am "mensagem"` | Prepara e commita arquivos já rastreados |
| `git restore <arquivo>` | Descarta alterações não preparadas |
| `git restore --staged <arquivo>` | Retira um arquivo da staging area |

## Branches

| Comando | O que faz |
| --- | --- |
| `git branch` | Lista as branches locais |
| `git switch -c <nome>` | Cria e troca para uma nova branch |
| `git switch <nome>` | Troca de branch |
| `git merge <nome>` | Mescla a branch informada na atual |
| `git branch -d <nome>` | Exclui uma branch já mesclada |
| `git log --oneline --graph --all` | Visualiza todas as branches |

## GitHub e sincronização

| Comando | O que faz |
| --- | --- |
| `git remote -v` | Lista os repositórios remotos configurados |
| `git remote add origin <url>` | Adiciona o remoto `origin` |
| `git push -u origin main` | Envia a branch e define o upstream |
| `git fetch` | Baixa referências do remoto sem mesclar |
| `git pull` | Baixa e mescla as alterações do remoto |
| `git push` | Envia os commits locais para o remoto |

## Convenção de mensagens de commit

```text
<tipo>: <descrição curta no imperativo>

Tipos comuns:
feat   -> nova funcionalidade
docs   -> documentação
fix    -> correção
refactor -> mudança interna sem alterar comportamento
test   -> testes
chore  -> tarefas de manutenção
```

Exemplo: `docs: adiciona anotações sobre branches e merge`
