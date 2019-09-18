O procedimento abaixo serve para você sincronizar a sua master local (master em origin, local) com a master original (master em upstrem, remota).

Esse procedimento deve ser realizado sempre que for criar uma nova branch local.

1. **Provavelmente o git local de vocês não tem a menor noção de onde é o repositório original. Vamos cadastrá-lo (esse procedimento só precisa ser executado uma vez. Só é preciso repeti-lo se você fizer nova clonagem do seu repositório remoto)**:

`git remote add upstream https://github.com/julianobrasil/sar-frontend.git`

Ao fazer isso terão criado um link para o repositório original chamado `upstream`

2. **Vamos sincronizar o master local de vocês (que não deve estar mexido, senão não funciona):**

    2.1 `git checkout master`

    2.2 `git pull upstream master:master`

Agora o master de vocês está sincronizado com o remoto.

3. (esse passo deve ser executado somente se você estava trabalhando em uma branch quando resolveu sincronizar sua master) **Mudem para o ramo de trabalho de vocês e façam um `rebase`**

    3.1 `git checkout ramo_de_trabalho`

    3.2 `git rebase master`

Pronto. Agora o ramo está atualizado e vamos atualizar 2 coisas: o cli (globalmente) e o projeto (no caso, projeto é o passo 5. Ee o passo 3 não se aplica a você, então você precisa criar uma branch para executar o passo 5):

4. **Atualizando o `@angular/cli`** - Este passo só precisa ser feito quando for realizado um upgrade no `@angular/cli` (precisa de permissão de administrador no linux - no meu windows 10 tb precisa estar em um cmd ou powershell com permissão de admistrador). No linux basta colocar `sudo` na frente dos comandos.

```
npm uninstall -g @angular/cli
npm cache verify (se a versão do npm for <= 5, ou seja, se estiver usando um node.js antigo, use "npm cache clean")
npm install -g @angular/cli@latest
```

5. **Atualizando o projeto** - Este passo só precisa ser feito se alguma versão mudar no package.json (estejam dentro da pasta do projeto agora, ok?)

    5.1 **Precisamos remover o diretório node_modules do projeto**. Escolha o comando adequado para o seu caso (1 dos 3 abaixo)

```
rm -rf node_modules dist (linux) 
rmdir /S/Q node_modules dist (Windows Command Prompt)
rm -r -fo node_modules,dist (Windows PowerShell)
```

6.  **Finalmente, vamos reinstalar a bibliotecas no diretório node_modules do projeto** (não execute este passo a partir da master em hipotese alguma - sempre a partir de uma branch: se for o caso, crie uma branch somente para executá-lo e depois apague-a)

Apague o arquivo `package-lock.json`

```
npm install
```
