# Documentação de Versionamento - 67GAMES

## 1. Sobre o projeto

O 67GAMES é um catálogo de jogos desenvolvido utilizando Python e Flask. O projeto permite organizar e consultar jogos, utilizando informações relacionadas a categorias e criadores.

O Git e o GitHub são utilizados para controlar as versões do projeto, registrar alterações e organizar o desenvolvimento.

## 2. Fluxo de trabalho escolhido

O projeto utiliza o **GitHub Flow**, um modelo de organização baseado em uma branch principal e branches separadas para cada alteração.

Esse fluxo foi escolhido por ser simples, organizado e adequado ao tamanho do projeto. Ele permite desenvolver novas alterações sem modificar diretamente a versão principal do sistema.

## 3. Organização das branches

O projeto utiliza as seguintes regras:

- **main:** branch principal, que contém a versão integrada e atualizada do projeto.
- **feature/nome-da-alteracao:** branches criadas para desenvolver funcionalidades ou realizar alterações específicas.
- **docs/nome-da-alteracao:** branches utilizadas para alterações na documentação.

As alterações são desenvolvidas nas branches secundárias e posteriormente integradas à `main`.

## 4. Padrão de mensagens dos commits

Os commits utilizam mensagens objetivas que identificam o tipo de alteração realizada.

Os principais padrões adotados são:

- `feat:` adiciona uma funcionalidade.
- `fix:` corrige um problema.
- `docs:` cria ou atualiza a documentação.
- `style:` realiza alterações visuais ou de formatação.

Exemplos utilizados no projeto:

- `docs: adiciona documentacao do GitHub Flow`
- `docs: documenta padrao de commits`

## 5. Processo de desenvolvimento e integração

O desenvolvimento segue estas etapas:

1. Atualizar a branch principal com as alterações mais recentes.
2. Criar uma nova branch para a alteração desejada.
3. Realizar as modificações nos arquivos do projeto.
4. Adicionar os arquivos modificados utilizando `git add`.
5. Registrar as alterações com `git commit`.
6. Enviar a branch para o GitHub utilizando `git push`.
7. Criar um Pull Request para solicitar a integração com a `main`.
8. Após verificar as alterações, realizar o merge do Pull Request.
9. Atualizar a branch `main` local com `git pull`.

Esse procedimento evita alterações diretas na branch principal e mantém o histórico de desenvolvimento organizado.

## 6. Adaptações realizadas

O GitHub Flow foi adaptado ao projeto por meio da utilização de branches específicas para documentação e funcionalidades.

Como o projeto já possuía um histórico de desenvolvimento, o fluxo foi aplicado às novas alterações, sem apagar os commits anteriores.

Também foram utilizados Pull Requests para registrar e demonstrar a integração das alterações à branch principal.

## 7. Exemplos reais do repositório

Durante a aplicação do fluxo, foram realizadas as seguintes alterações:

| Branch | Commit | Descrição |
|---|---|---|
| `feature/documentacao` | `5537682` | Adiciona a documentação inicial do GitHub Flow |
| `feature/padrao-commits` | `3833cf2` | Documenta o padrão de mensagens dos commits |

As duas branches foram integradas à `main` por meio de Pull Requests:

- Pull Request #1: integração da branch `feature/documentacao`.
- Pull Request #2: integração da branch `feature/padrao-commits`.

O histórico do Git registra os dois merges e mantém os commits anteriores do projeto.

## 8. Referências

- Documentação oficial do Git: https://git-scm.com/doc
- Documentação do GitHub Flow: https://docs.github.com/en/get-started/using-github/github-flow
- Repositório do projeto: https://github.com/JujuWeb/projeto67