**Continuous Integration e Continuous Delivery**

Integrando várias ações no nosso projeto de processo de build de entregar um pacote pronto no servidor de força automatizada.

Entrega contínua, esteira, processo de ações, para entregar de forma rápida, segura e automatizada.

-**jenkins**– CI-CD mais famoso do mercado

-**gitlab ci** 

–**github actions**

**conjunto de ações:**
testes unitários; testes integrados; atualizar ambiente de qa/homologação; rodar tds os testes; entregar o produto final

poderia fazer no projeto de desenvolvimento desde q use javascript/typescript seria até mais fácil, uma boa prática.

GitHub Actions é uma plataforma de integração contínua e entrega contínua (CI-CD) quer permite automatizar a sua compilação, testar a pipeline de implantação. 

É possível criar fluxos de trabalho que criam e testam cada pull request no seu repositório.

Isso garante que o projeto não quebrou, continua funcionando.

A partir de novos cenários, feature nova verifica se não mexeu em nada que causou algum problema que funcionava antes.

Pode agendar a execução da pipeline para rodar todos os testes as 20hs. Aí poderá avaliar no dia seguinte. São estratégias que podemos adotar.

Github actions - Executando comandos do computador, executar passo a passo para rodar o projeto.

Baixar do repositório, instalar o node, instalar o cypress e gerar relatório.

Tem action para cada ação que precisaremos fazer, ações pre prontas.

Qualquer pessoa pode criar uma action, então é bom verificar quem fabrica, quem criou, se é bem usada ou criada por alguém de relevância, criador verificado, qts estrelas, qts pessoas estão utilizando:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/22ecc5ee-8bb0-4880-8f17-1df10676c7d4)
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/80b946a9-f5b4-4bd6-ac1e-803548d6aa2b)
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/fc7c5b95-3fce-4fc9-bdd7-8c95cee9975f)

********************************************
github actions trabalha em uma estrutura padrão, independente da linguagem e framework usado

qual é esta estrutura que o github espera?

No seu projeto, crie uma branch nova

git checkout -b feature/create-pipeline-file

Crie uma pasta na raiz do seu projeto chamada: 
**.github**
e dentro dela outra pasta chamada: 
**workflows**

são as pipelines que iremos executar

pipeline p rodar um teste ou todos
uma q gera relatório outra q não gera

dentro de workflows, crie um arquivo chamado:
**cypress-pipeline.yml** - um arquivo de texto onde precisa ter indentação, espaços de linhas e colunas devem ser representados rigorosamente.
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/9c8bc615-1d0b-41c0-a1b2-db3d944ca337)

Entendendo as actions:

No github/marketplace procure pelas actions. checkout por exemplo:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/617d6ac6-3323-4ca5-8221-5d7557fbcb20)

clique no action e vá até usage:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/d07af56d-797f-450c-8ec4-6a661c8927ba)

busque pela action cypress:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/7e3034a5-e205-4426-bd11-6b084c2c6932)

tem uma serie de configurações que pode colocar, por ex. Se for rodar os testes cypress no projeto de desenvolvimento, colocar o caminho do projeto de testes conforme print:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/db42e1f6-e598-4992-a26c-e57886def876)

Com este action, baixa cypress, instala dependências, instala o node:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/b67a8f93-957e-4022-aae1-b1b67efa89d8)

colocar record: true p gravar no cypress cloud é o mesmo que passa na linha de comando

precisamos passar uma key também, mas como criamos a secret passamos a chave no env

![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/e8b98913-2196-40e1-8628-cf5a4ebc4a36)

Se não tiver actions existentes, eu posso rodar qualquer comando como se eu tivesse no terminal.
Caso não tenha uma action pronta pode passar de maneira manual:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/bdff06aa-1d4b-4695-90a2-965c7762272f)

Terminando a configuração da pipeline:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/9bc452fd-6f8c-4af4-8fbe-73710dfa3bb0)

Aí teremos que atualizar nosso projeto no repositório:
**git add .**
**git commit -m “comentário commit”**
**git push **(usar comando sugerido, pois a branch não existe ainda no repositorio)

branch local para a branch remota

abrir o PR (pull request) pela tela do github ou pelo link sugerido no terminal:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/25908397-d08b-46a4-9eec-c2deb35da9a6)

clicar em compare e pull request para a criação do PR e logo após clicar em Merge pull request:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/05282f92-7c53-4916-b42c-bad80400d705)

Se for em Actions, pode ver que a pipeline ainda não foi executada mas se clicar no nosso projeto, verá que subimos o arquivo, então para as próximas irá rodar.
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/15b16c2f-b60e-4928-b360-f694af14d114)

![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/cdf91f10-a5e4-4a8f-ae56-c770acdc600b)



![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/ea486165-65f1-4191-b642-5c8ff627adc4)
Ao clicar em Actions, podemos ver que a pipeline está sendo executada (in progress):
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/63ca90c8-8a8d-4df1-a200-7b0c370800f4)
e, pouco tempo dps, aparecerá finalizada:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/a0d107b9-e147-400a-b78e-1a6da921c45c)
ao clicar nela, poderemos ver detalhes/resultados:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/1a6d30ef-dcf1-4e1e-9da0-bac4ea1cd045)
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/0423def5-e195-4a1b-8dd7-e9c96379de53)

Na execução anterior, podemos ver que ocorreu falhas e não passou:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/027b2527-c27c-490d-855f-62f5016cf7d6)
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/6783e3a4-c767-4536-a416-c8219632770d)






