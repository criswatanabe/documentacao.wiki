Tendo um projeto cypress criado, devemos rodar o comando: **npx cypress open**, escolher o E2E testing e clicar em **runs**. Em seguida, clique em **View runs in Cypress Cloud**

![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/2c67e569-be0d-4a81-832f-21f8589ee2e6)

Em Cypress Cloud, crie um novo projeto (público):
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/ba1c7fba-2c8e-43af-b902-ad12f0a450a0)

Em seguida, irá disponibilizar o **projectId **para você linkar no seu projeto cypress:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/0c98a79a-b02f-4a8f-9928-c50b46fd7729)

Em seguida, iniciando o Project setup, copie o **projectId** e cole em seu projeto cypress no arquivo **cypress.config.js**

![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/5273ff78-a2ef-4756-8e2c-82e0832b0997)

Marque o checkbox **Ok, I added my project ID**, e clique em **Next**. Escolha **GuitHub Actions** e clique em **Next**:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/f3236fcb-6845-495f-a8ef-b73cad936c36)

Para rodar o projeto e acompanhar o projeto no running, usando o cypress cloud, devemos usar o  comando:

**npx cypress run --record --key fc2e155e-deb1-4f21-bfe7-4ddd3b37459c**

Sendo de forma automática, podemos criar a secret key no github, basta copiar a chave e ir no caminho especificado do print abaixo, clicando em **New repository secret**:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/a5a62a63-cd0c-41f8-ad48-fd5b76517668)

Insira os valores e clique em **Add secret**:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/5a893876-d5f8-43e5-82a2-cc72f7efa773)

Desta forma seu projeto no vscode, estará associado ao github e ao cypress cloud.
A partir deste momento, não precisamos mais rodar projeto usando a key e podemos acompanhar a execução no cypress cloud.

**npx cypress run**

Não podemos esquecer de fazer a integração entre o cloud com o github, escolhendo um repositório:
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/62d362c5-5ed0-4fb2-9eb9-6da1f86b36d8)

precisamos autorizar o github no cypress:

Project settings> Integration > enable github – authorize cypress, escolher todos os repositorios e instalar, colocar senha e, depois voltará para a página, já autorizado
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/19db409d-5e9c-4e33-9ea2-6761cd192d13)
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/de9106ad-2d43-47c4-9d9b-94e29f7d3871)
![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/458b3b52-37b5-4a30-85cd-64cfcfcb2f6d)






