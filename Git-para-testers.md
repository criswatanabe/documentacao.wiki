Primeiramente verificar se há git instalado em seu computador, digitando o comando: **git --version**. Este comando mostra a versão do git que está instalado

Caso não tenha o git instalado, faça o download e prossiga com a instalação.

Caso tenha o git instalado, digite o comando **git init** para iniciar o git em seu projeto.
Caso tenha o git no computador, ele fica em uma pasta oculta, rodando este comando, vai iniciar uma pasta dentro do seu projeto **.git** com todas as credenciais.

**Branch** - é uma ramificação do nosso projeto. o Pacote final é a master (principal)

## Comandos úteis:
**git status** - identificar a situação do código, vai mostrar o que foi modificado

**git branch** - para ver todas as ramificações existentes localmente

**git merge** - realizar merge entre duas branches separadas, união de codigo de branch separadas

**git checkout – b nomedabranch** - utilizado para criar uma nova branch e fazer a navegação para a mesma
se estiver na master e digitar o comando, vai carregar tudo da master p a branch nova

**git fetch** - dá um refresh no seu projeto. Atualiza seu git local

**git checkout nomedasuabranch** - muda de branch

**git pull** - pega as atualizações mais recentes do repositório/servidor (pede as credenciais)

Estes três comandos trabalham juntos:

**git add .** - utilizado para adicionar todas as alterações realizadas localmente para posterior commit no servidor

**git commit -m “descricao do seu commit”** - utilizado para levar as mudanças de um ambiente local para o repositório git. Podemos descrever a alteração para que todos estejam cientes do que foi feito.

**git push** - mandar o código local para o servidor/repositório. 





