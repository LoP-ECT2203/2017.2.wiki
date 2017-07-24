# Trabalhando com JavaScript e Páginas WEB 

## Primeiro Código em JavaScript 

Abrir o navegador firefox e executar o primeiro código em JavaScript: 
```javascript
	alert(“Olá mundo”); 
```

## Primeira Página WEB 

Usando o editor de sua preferência crie o arquivo **index.html** com o conteúdo a seguir: 

```html
<html>
	<head>
	  <meta charset="UTF-8">
	</head>
	<body>
		Minha Primeira Página WEB! 
	</body>
</html>
```
Esta é uma página web muito simples. 

## Inserindo Código JavaScript 

Usando o comando _alert_ na página web para criar a primeira página com JavaScript. 

```html
<html>
	<head>
	  <meta charset="UTF-8">
	  <script> alert("Olá Mundo!") </script>
	</head>
	<body>
		Página WEB!
	</body>
</html>
```
Observe que para usar código java script foi necessário usar as tags `<script>  </script>`: 
```javascript
<script> alert("Olá Mundo!") </script>
```

## Separando o código JavaScript do HTML 
Crie um novo arquivo chamado **meu_codigo.js** e coloque o seguinte conteúdo: 
```javascript
alert("Olá Mundo!"); 
```

O arquivo **index.html** deve possuir o seguinte conteúdo para "chamar" o script **meu_código.js**: 
```html
<html>
	<head>
	  <meta charset="UTF-8">
	  <script src="meu_codigo.js"></script>
	</head>
	<body>
		Página WEB! 
	</body>
</html>
```

## Usando uma Script Complementar
O script "ect.js" possui funções básicas para o uso na disciplina de Lógica de Programação.  
5. Adicionar o “ect.js” na página web, criar uma arquivo meu_codigo.js  e usar a função escreva neste novo arquivo