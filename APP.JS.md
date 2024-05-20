- [Propósito](#proposito)
- [Imports](#imports-do-app)
- [Explicando o funcionamento do app](#explicando-o-funcionamento-do-app)
- [Code](#code)

# Propósito

O arquivo app.js é o principal arquivo da API, responsável por:

- Ouvir a porta para receber as requisições e retornar a resposta;
- Inicializar o servidor;
- Redirecionar as requisições recebidas.

# Imports do app

1. `import express from "express";`: Importa a função [express()](https://expressjs.com/en/5x/api.html#express), onde usamos para criar a aplicação express.
1. `import { router } from "./routes.js";` Importa a constante router, onde possuí todas as nossas rotas.

# Explicando o funcionamento do app

- `const app = express();`: Atribuímos à constante app a aplicação [`express()`](https://expressjs.com/en/5x/api.html#expres), que é o framework que utilizamos para construir a API. Veja a documentação oficial [aqui](https://expressjs.com/en/5x/api.html#expres).
- `const port = 3000;`: Atribuímos à constante port uma porta para possibilitar o acesso a API.
- `app.use(express.json());`: Utilizando o método [`.use()`](https://expressjs.com/en/5x/api.html#app.use) do app, e passando o método [`express.json()`](https://expressjs.com/en/api.html#express.json) podemos permitir que o express receba requisições utilizando o formato JSON.
- `app.use(router);`: Utilizando o método [`.use()`](https://expressjs.com/en/5x/api.html#app.use) do app, e passando a constante `router` importada do arquivo [routes.js](./src/routes.js), podemos utilizar um sistema de objeto de rotas. Veja a documentação oficial [aqui](https://expressjs.com/en/5x/api.html#router).
- `app.listen();`: Utilizando o método [`.listen()`](https://expressjs.com/en/5x/api.html#app.listen_path_callback) podemos receber requisições pela porta que passarmos no parâmetro. Veja a documentação oficial [aqui](https://expressjs.com/en/5x/api.html#app.listen_path_callback).

# _Código_

```Javascript
const app = express();
const port = 3000;
app.use(express.json());
app.use(router);

app.listen(port, ()=>{
  console.clear();
  console.log(`API executando na porta ${port}`);
});
```