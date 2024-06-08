Primeiramente devemos criar um repositório. Neste caso, usaremos o github.

Logo após, iremos seguir as sugestões propostas:

![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/511578e3-4d49-48d6-80d8-f6288ec12dfe)

No terminal do vscode do seu projeto digitar o comando **git init**

Seguindo com as sugestões, devemos linkar o projeto ao repositório **git remote add origin .caminho completo do repositorio.**

Criar o arquivo **.gitignore** na pasta raiz do projeto informando os arquivos que normalmente são criados na instalação do cypress. Isso irá evitar subirmos muitas coisas desnecessárias, ocupando espaço no repositório.

![image](https://github.com/criswatanabe/projeto-teste/assets/106974462/c803a135-2322-4ab8-bf4e-1c4d8ec98ab0)

Seguindo vamos rodar os comandos:
**git add .**
**git commit -m "descrição do commit"**
**git push**

Como é a primeira vez, não existindo nenhuma branch para este repositório então será sugerido outro comando push:
**git push --set-upstream origin master**