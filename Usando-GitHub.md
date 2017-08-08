# Criando uma conta 

* Acesse o seguinte link e crie sua conta: https://github.com/ 

# Criando um Repositório 

* No canto superior esquerdo clique em "+" e em "New Repository" 
* Escolha o nome do repositório e marque a opção "Initialize this repository with a README" 

# Adicionado Arquivos 

## Via WEB 

* Basta clicar no arquivo ou pasta e segurar; 
* Arrastar; 
* Posicionar em cima da página do seu repositório no github; 
* Soltar; 
* Clicar no botão "Commit Changes".   

## Via Terminal Linux 

### Primeiro Acesso 

* Abra um terminal
* Use o comando `ls` para listar as pastas disponíveis; 
* Use o comando `cd nome_pasta` para entrar em uma pasta; 
* Use o comando `git clone ..` para fazer uma cópia do repositório: 
```
git clone https://github.com/seu_login/nome_repositorio.git nome_pasta
```

### Adicionando Arquivos 

* Veja quais arquivos estão disponíveis para entrar no "commit" com o `git status`
* Escolha os arquivos para "commit" com o comando `git add nome_arquivo` 
* Execute o commit com o comando `git commit -m "uma mensagem sobre o commit"`
* Envie todos os arquivos do commit para o servior (repositório central) com `git push` 

### Atualizando um Repositório 

* Caso você já tenha um repositório git no seu computador você pode usar o comando `git pull` para sincronizar o conteúdo do seu repositório com o conteúdo do repositório central. 

## Criando uma Página Pública do Repositório 

* Ver tutorial: https://github.com/LoP-ECT2203/2017.2/repositorio-git.pdf 

## Referências 

* Tutorial Git no bitbucket, [https://www.atlassian.com](https://www.atlassian.com/git/tutorials/learn-git-with-bitbucket-cloud) 
* Guias github, https://guides.github.com/  
* Guia prático git, [http://rogerdudler.github.io](http://rogerdudler.github.io/git-guide/index.pt_BR.html)
