# Curso rápido de Git e GitHub

Nove lições curtas, de 5 a 15 minutos cada. Faça na ordem na primeira vez e depois use a [cola](#cola-de-comandos) para consultar.

**Progresso**

- [ ] 1. A ideia
- [ ] 2. Primeiro repositório
- [ ] 3. Ver o que mudou
- [ ] 4. Desfazer
- [ ] 5. GitHub: push e pull
- [ ] 6. O que nunca enviar
- [ ] 7. Branches
- [ ] 8. Conflitos
- [ ] 9. Pull request

**Antes de começar:** abra o VS Code e o terminal dele em **Terminal > Novo Terminal**. As lições 2, 3, 4, 7 e 8 usam uma pasta de treino, então pode errar à vontade.

---

## 1. A ideia

**Git** é um programa no seu computador que guarda versões de uma pasta. **GitHub** é um site que hospeda uma cópia dela. Dá para usar Git sem GitHub.

Pense em um jogo: cada **commit** é um ponto salvo, com data e descrição, para o qual você pode voltar.

Uma mudança passa por quatro lugares:

```text
Sua pasta  --git add-->  Preparação  --git commit-->  Histórico no PC  --git push-->  GitHub
```

| Palavra | Significado |
|---|---|
| Repositório | Pasta que o Git acompanha |
| Preparação (*staging*) | O que vai entrar no próximo commit |
| Commit | Uma versão salva |
| Branch | Uma linha de trabalho separada; a principal é a `main` |
| Remoto (`origin`) | A cópia que está no GitHub |

**Por que a preparação existe?** Para você escolher. Se mexeu em cinco arquivos e só dois estão prontos, prepara e salva só os dois.

> **Diferença para o OneDrive:** o OneDrive sincroniza tudo sozinho. No Git, você decide o que salvar, quando e com qual descrição.

---

## 2. Primeiro repositório

Crie a pasta de treino e abra no VS Code:

```powershell
mkdir $HOME\treino-git
cd $HOME\treino-git
git init -b main
code .
```

`git init` transforma a pasta em repositório, e `-b main` dá o nome da branch principal. O `code .` abre outra janela: continue nela, com um novo terminal.

Crie o arquivo `lista.txt` pelo VS Code, com este conteúdo, e salve com Ctrl+S:

```text
estudar listas
estudar funções
```

Agora salve a primeira versão:

```powershell
git status
git add lista.txt
git status
git commit -m "Cria lista de estudos"
git log --oneline
```

- No primeiro `git status`, o arquivo aparece como *untracked*: o Git viu, mas ainda não acompanha.
- Depois do `git add`, ele aparece em *Changes to be committed*.
- O `git log --oneline` mostra um código curto, como `a1b2c3d`. É a identidade do commit.

**Na dúvida, rode `git status`.** Ele diz onde você está e costuma sugerir o próximo comando.

### Boas mensagens de commit

A mensagem completa a frase "este commit...".

| Ruim | Bom |
|---|---|
| `att` | `Adiciona exercícios de dicionários` |
| `teste` | `Corrige cálculo da média` |
| `várias coisas` | Dois commits, um para cada assunto |

---

## 3. Ver o que mudou

Acrescente a linha `estudar git` no fim do `lista.txt`, salve e rode:

```powershell
git diff
```

Linhas com `+` entraram, e linhas com `-` saíram. Se a tela ficar presa mostrando `:` ou `(END)`, aperte **q** para sair.

```powershell
git add lista.txt
git diff --staged
git commit -m "Adiciona git na lista"
```

- `git diff` compara sua pasta com a preparação.
- `git diff --staged` mostra o que vai entrar no próximo commit.

Para ver um commit antigo, copie o código do `git log --oneline` e use `git show a1b2c3d`.

---

## 4. Desfazer

| Situação | Comando |
|---|---|
| Editei e quero descartar | `git restore lista.txt` |
| Dei `add` sem querer | `git restore --staged lista.txt` |
| Errei a mensagem do último commit, ainda sem push | `git commit --amend -m "Nova mensagem"` |
| Quero anular um commit já enviado | `git revert a1b2c3d` |

> **Cuidado:** `git restore lista.txt` apaga a edição que não foi salva em commit, e o Git não traz de volta.

O `revert` não apaga o commit: ele cria um novo que faz o contrário. Por isso é o jeito seguro quando o commit já está no GitHub.

**Pratique:** apague uma linha do `lista.txt`, salve, veja com `git diff` e recupere com `git restore lista.txt`.

**Evite por enquanto:** `git reset --hard` e `git push --force`. Os dois podem apagar trabalho.

---

## 5. GitHub: push e pull

Agora no repositório de verdade. Abra a pasta `AI-Engineer` no VS Code e rode:

```powershell
git pull
git status
```

Faça uma mudança pequena, como marcar uma caixa do **Progresso** no topo deste arquivo (troque `[ ]` por `[x]`). Depois:

```powershell
git add materiais/curso-rapido-de-git.md
git commit -m "Marca progresso no curso de Git"
git push
```

Abra o repositório no GitHub e confira.

- `git push` envia seus commits.
- `git pull` traz os commits que estão no GitHub e ainda não estão no seu PC.
- `git clone <endereço>` baixa um repositório inteiro para um computador novo.

**Rotina diária:** `pull` ao começar, `commit` a cada parte pronta, `push` ao terminar.

### O mesmo pelo VS Code

1. Abra o Controle do Código-Fonte com Ctrl+Shift+G.
2. Clique em um arquivo para ver a diferença.
3. Clique em **+** ao lado dele. É o `git add`.
4. Escreva a mensagem e clique em **Commit**.
5. Clique em **Sync Changes**. Ele faz o `pull` e o `push`.

### Se o push for recusado

A mensagem `rejected (fetch first)` diz que o GitHub tem commits que você não tem. Rode `git pull` e depois `git push`. Se abrir um editor com uma mensagem de merge, aceite: no Vim, digite `:wq` e aperte Enter; em outro editor, salve e feche.

---

## 6. O que nunca enviar

O repositório é público, e o histórico guarda tudo. Apagar o arquivo em um commit novo **não** remove o que já foi enviado.

Nunca envie:

- senhas, tokens e chaves de API
- dados de clientes ou arquivos do trabalho
- arquivos muito grandes (o GitHub recusa acima de 100 MB)

O arquivo `.gitignore` lista o que o Git deve ignorar:

```text
.env
*.csv
_privado/
```

Ele só funciona para arquivos que ainda **não** foram salvos em um commit. Se o arquivo já entrou, pare de acompanhar com `git rm --cached arquivo` e faça um commit. O arquivo continua no seu PC.

> **Enviou uma chave sem querer?** Cancele a chave no site do serviço e crie outra. Faça isso primeiro: considere que ela já foi copiada.

**Antes de cada commit:** leia a lista do `git status`. Se houver algo que você não reconhece, não salve ainda.

---

## 7. Branches

Uma branch é uma linha de trabalho separada. Você testa uma ideia sem mexer na `main`.

Volte para a pasta `treino-git`:

```powershell
git switch -c ideia-nova
```

O `-c` cria a branch e já entra nela. Acrescente `estudar pandas` no fim do `lista.txt`, salve e rode:

```powershell
git add lista.txt
git commit -m "Adiciona pandas na lista"
git switch main
```

Olhe o arquivo: a linha sumiu, porque ela só existe na outra branch. Agora junte as duas:

```powershell
git merge ideia-nova
git branch -d ideia-nova
```

O `merge` traz os commits para a branch em que você está, e o `branch -d` apaga a que já foi juntada.

---

## 8. Conflitos

O conflito acontece quando duas branches mudam **a mesma linha**. O Git não escolhe por você. É normal e não quebra nada.

Provoque um, ainda na `treino-git`:

1. Crie a branch com `git switch -c versao-a`.
2. Troque a primeira linha do `lista.txt` por `estudar listas e tuplas` e salve.
3. Rode `git commit -am "Muda a primeira linha na versao-a"`.
4. Volte com `git switch main`.
5. Troque a mesma linha por `estudar listas e dicionários` e salve.
6. Rode `git commit -am "Muda a primeira linha na main"`.
7. Rode `git merge versao-a`.

O `-am` prepara e salva de uma vez os arquivos que o Git já acompanha.

O arquivo fica assim:

```text
<<<<<<< HEAD
estudar listas e dicionários
=======
estudar listas e tuplas
>>>>>>> versao-a
```

Acima do `=======` está a branch atual. Abaixo está a que você quer juntar. Para resolver:

1. Deixe a linha como deve ficar, por exemplo `estudar listas, tuplas e dicionários`.
2. Apague as três linhas de marcação e salve.
3. Finalize:

```powershell
git add lista.txt
git commit -m "Junta as duas versões da primeira linha"
```

Quer desistir no meio? `git merge --abort` volta para antes do merge.

---

## 9. Pull request

O pull request (PR) é um pedido para juntar uma branch à `main` pelo GitHub, com espaço para revisão. É assim que as equipes trabalham.

No repositório `AI-Engineer`:

```powershell
git switch main
git pull
git switch -c progresso-git
```

Marque mais caixas do **Progresso** deste arquivo, salve e rode:

```powershell
git add materiais/curso-rapido-de-git.md
git commit -m "Atualiza progresso no curso de Git"
git push -u origin progresso-git
```

O `-u` liga a branch do PC à do GitHub, e só é necessário no primeiro push dela.

No GitHub:

1. Clique em **Compare & pull request**.
2. Escreva o que mudou e por quê, e clique em **Create pull request**.
3. Abra a aba **Files changed** e revise como se fosse de outra pessoa.
4. Clique em **Merge pull request** e confirme.

De volta ao PC:

```powershell
git switch main
git pull
git branch -d progresso-git
```

---

## Cola de comandos

| Quero | Comando |
|---|---|
| Ver a situação | `git status` |
| Ver o que mudei | `git diff` |
| Preparar um arquivo | `git add arquivo` |
| Preparar tudo | `git add .` |
| Salvar uma versão | `git commit -m "mensagem"` |
| Ver o histórico | `git log --oneline` |
| Trazer do GitHub | `git pull` |
| Enviar ao GitHub | `git push` |
| Descartar uma edição | `git restore arquivo` |
| Tirar da preparação | `git restore --staged arquivo` |
| Criar uma branch | `git switch -c nome` |
| Trocar de branch | `git switch nome` |
| Juntar uma branch | `git merge nome` |
| Desistir de um merge | `git merge --abort` |

## Mensagens comuns

| Mensagem | O que fazer |
|---|---|
| `not a git repository` | Você está na pasta errada. Entre no repositório com `cd` |
| `nothing to commit, working tree clean` | Não há mudança. Confira se salvou o arquivo |
| `rejected (fetch first)` | `git pull` e depois `git push` |
| `LF will be replaced by CRLF` | Pode ignorar. É só a diferença de fim de linha entre Windows e Linux |
| `CONFLICT (content)` | Siga a lição 8 |
| `Your local changes would be overwritten` | Faça um commit antes de trocar de branch ou dar `pull` |

## Teste-se

1. Qual a diferença entre commit e push?
2. Você editou três arquivos e só um está pronto. O que faz?
3. Enviou um commit com erro para o GitHub. Qual comando usa para anular?
4. Colocou `.env` no `.gitignore`, mas ele continua aparecendo no GitHub. Por quê?
5. Para que serve um PR se você trabalha sozinho?

<details>
<summary>Respostas</summary>

1. O commit salva uma versão no PC. O push envia os commits para o GitHub.
2. `git add` só nesse arquivo e depois `git commit`. Os outros continuam na pasta, fora do commit.
3. `git revert` com o código do commit, e depois `git push`.
4. Ele já tinha entrado em um commit. Use `git rm --cached .env`, faça commit e push. Se havia uma chave nele, cancele a chave.
5. Para revisar a própria mudança antes de juntar, registrar o motivo e praticar o fluxo usado em equipes.

</details>
