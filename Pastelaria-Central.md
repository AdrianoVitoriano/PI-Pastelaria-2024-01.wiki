<h1 align ="center" > PI-Pastelaria-2024-01 <br> <img src='https://github.com/AdrianoVitoriano/PI-Pastelaria-2024-01/assets/137364456/990c35bb-d341-4943-a6d3-9484c86adfa9'> </h1>

<h2 align ="center">  🚧 O projeto tem como objetivo gerir comandas de uma pastelaria 🚧 </h2>


> [!IMPORTANT]
> Esse é um projeto que está sendo desenvolvido para o Projeto integrador do 2° semestre de Análise e Desenvolvimento de Sistema, na Fatec Dr. Archimedes Lammoglia .


- [Routes](#routes)
- [Funcionalidades do projeto](#funcionalidades-do-projeto)
  - [ormconfig.js](#ormconfigjs)
    - [Imports](#imports-do-ormconfig)
  
  - [Models](#models)
    - [Imports dos models](#imports-dos-models)
    - [Estrutura](#estrutura)
    - [mesas.model.js](#mesasmodeljs)
      - [Colunas do Schema Mesas](#colunas-do-schema-mesas)
      - [Schema Mesas](#schema-mesas)
    - [tipoItens.model.js](#tipoitensmodeljs)
      - [Colunas do Schema TipoItens](#colunas-do-schema-tipoitens)
      - [Schema TipoItens](#schema-tipoitens)
    - [usuarios.model.js](#usuariosmodeljs)
      - [Colunas do Schema Usuarios](#colunas-do-schema-usuarios)
      - [Schema Usuarios](#schema-usuarios)
    - [itens.model.js](#itensmodeljs)
      - [Colunas do Schema Itens](#colunas-do-schema-itens)
      - [Schema Itens](#schema-itens)
    - [comandas.model.js](#comandasmodeljs)
      - [Colunas do Schema Comandas](#colunas-do-schema-comandas)
      - [Schema Comandas](#schema-comandas)
    - [pedidos.model.js](#pedidosmodeljs)
      - [Colunas do Schema Pedidos](#colunas-do-schema-pedidos)
      - [Schema Pedidos](#schema-pedidos)
    - [itensPedidos.model.js](#itenspedidosmodeljs)
      - [Colunas do Schema ItensPedidos](#colunas-do-schema-itenspedidos)
      - [Schema ItensPedidos](#schema-itenspedidos)
  - [Controllers](#controllers)

---

# lorem

lorem

# Sobre o Projeto

# Rotas


# Funcionalidades do projeto




### Funções ou comandos mais utilizados no routes

- `export const router = Router();`: Exporta e atribui a constante router a função Router do express.
- `router.MetodoDeRequisição("/CaminhoDaRota", Controller.Função);`: Essa é a estrutura básica para criar uma rota usando o router do express. Para visualizar todas as rotas clique [aqui](#rotas). Veja a documentação oficial [aqui](https://expressjs.com/en/5x/api.html#router)

## Controllers

Controllers são as funções chamadas pelas rotas, que recebem a requisição, processam e executam os processos necessários para inserir, alterar, consultar e deletar dados do banco de dados e posteriormente responder a requisição.

### mesas.controller.js

Tem como principal função criar a classe MesasController para executar ações referentes ao [model mesas](#mesasmodeljs).

#### imports mesas controller

1. `import { Mesas } from "../Model/mesas.model.js";`: Importa o [model Mesas](#mesasmodeljs).
1. `import { insert, updateById, deleteById, getById, getAll } from "../crud.js";`: Importa [funções do crud.js](#crudjs) para executar as ações solicitadas pelas rotas.

#### _MesasController{...}_

É o objeto contento todas as funções que executam ações no model Mesas solicitado pelas rotas.

```Javascript
  class MesasController {
    static asycn functionName(req,res){
      // código
    }
    // outras funções
  }

  export default MesasController;

```

- _Funções:_

##### _getAllMesas(req, res){...}_

Retorna todos os registros de mesas no banco de dados.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função, não se faz necessário passar nenhuma propriedade.

- _Função:_

  ```Javascript
    static async getAllMesas(req, res) {
      res.json(await getAll(Mesas));
    }
  ```

##### _getMesaById(req, res){...}_

Retorna um registro de uma mesa do banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário as propriedades: `id: int`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async getMesaById(req, res) {
      res.json(await getById(req.body, Mesas));
    }
  ```

##### _postMesa(req, res){...}_

Insere uma nova mesa no banco de dados.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário a propriedade: `localizacao: "texto"`. Exemplo:

   ```Javascript
     req{
       body{
         localizacao: "texto",
       }
     }
   ```

- _Função:_

  ```Javascript
    static async postMesa(req, res) {
      res.json(await insert(req.body, Mesas));
    }
  ```

##### _putMesa(req, res){...}_

Altera uma mesa no banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário as propriedades: `id: int` e `localizacao: "texto"`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
         localizacao: "texto",
       }
     }
   ```

- _Função:_

  ```Javascript
    static async putMesa(req, res) {
      res.json(await updateById(req.body, Mesas));
    }
  ```

##### _deleteMesa(req, res){...}_

deleta uma mesa no banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário a propriedade: `id: int`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async deleteMesa(req, res) {
      res.json(await deleteById(req.body, Mesas));
    }
  ```

### tipoItens.controller.js

Tem como principal função criar a classe TipoItensController para executar ações referentes ao [model TipoItens](#tipoitensmodeljs).

#### imports tipoItens controller

1. `import { TipoItens } from "../Model/tipoItens.model.js";`: Importa o [model TipoItens](#tipoitensmodeljs).
1. `import { insert, updateById, deleteById, getById, getAll } from "../crud.js";`: Importa [funções do crud.js](#crudjs) para executar as ações solicitadas pelas rotas.

#### _TipoItensController{...}_

É o objeto contento todas as funções que executam ações no model TipoItens solicitado pelas rotas.

```Javascript
  class TipoItensController {
    static asycn functionName(req,res){
      // código
    }
    // outras funções
  }

  export default TipoItensController;

```

- _Funções:_

##### _getAllTipoItens(req, res){...}_

Retorna todos os registros de tipos de itens no banco de dados.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função, não se faz necessário passar nenhuma propriedade.

- _Função:_

  ```Javascript
    static async getAllTipoItens(req, res) {
      res.json( await getAll(TipoItens));
    }
  ```

##### _getTipoItensById(req, res){...}_

Retorna um registro de um tipo de item do banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário as propriedades: `id: int`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async getTipoItensById(req, res){
      res.json(await getById(req.body, TipoItens));
    }
  ```

##### _postTipoItens(req, res){...}_

Insere um novo tipo de item no banco de dados.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário a propriedade: `nome: "texto"`. Exemplo:

   ```Javascript
     req{
       body{
         nome: "texto",
       }
     }
   ```

- _Função:_

  ```Javascript
    static async postTipoItens(req, res) {
      res.json(await insert(req.body, TipoItens));
    }
  ```

##### _putTipoItens(req, res){...}_

Altera um tipo de item no banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário as propriedades: `id: int` e `nome: "texto"`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
         nome: "texto",
       }
     }
   ```

- _Função:_

  ```Javascript
    static async putTipoItens(req, res) {
      res.json(await updateById(req.body, TipoItens));
    }
  ```

##### deleteTipoItens(req, res){...}\_

Deleta um tipo de item no banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário a propriedade: `id: int`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async deleteTipoItens(req, res) {
      res.json(await deleteById(req.body, TipoItens));
    }
  ```

### usuarios.controller.js

Tem como principal função criar a classe UsuarioController para executar ações referentes ao [model Usuarios](#usuariosmodeljs).

#### imports usuarios controller

1. `import { Usuarios } from "../Model/usuarios.model.js";`: Importa o [model usuarios](#usuariosmodeljs).
1. `import { insert, updateById, deleteById, getById, getAll } from "../crud.js";`: Importa [funções do crud.js](#crudjs) para executar as ações solicitadas pelas rotas.

#### _UsuariosController{...}_

É o objeto contento todas as funções que executam ações no model Usuarios solicitado pelas rotas.

```Javascript
  class UsuariosController {
    static asycn functionName(req,res){
      // código
    }
    // outras funções
  }

  export default UsuariosController;

```

- _Funções:_

##### _getAllUsuarios(req, res){...}_

Retorna todos os registros de usuários no banco de dados.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função, não se faz necessário passar nenhuma propriedade.

- _Função:_

  ```Javascript
    static async getAllUsuarios(req, res) {
      res.json(await getAll(Usuarios));
    }
  ```

##### _getUsuarioById(req, res){...}_

Retorna um registro de um usuário do banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário as propriedades: `id: int`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async getUsuarioById(req, res) {
      res.json(await getById(req.body, Usuarios));
    }
  ```

##### _postUsuario(req, res){...}_

Insere um novo usuário no banco de dados.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário a propriedade: `nome: "texto"`, `cargo: int`,`email: "texto"`,`cpf: int` e `senha: "texto"`. Exemplo:

   ```Javascript
     req{
       body{
         nome: "texto",
         cargo: int,
         email: "texto",
         cpf: int,
         senha: "texto",
       }
     }
   ```

- _Função:_

  ```Javascript
    static async postUsuario(req, res) {
      res.json(await insert(req.body, Usuarios));
    }
  ```

##### _putUsuario(req, res){...}_

Altera um usuário no banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário as propriedades: `id: int`, `nome: "texto"`, `cargo: int`,`email: "texto"`,`cpf: int` e `senha: "texto"`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
         nome: "texto",
         cargo: int,
         email: "texto",
         cpf: int,
         senha: "texto",
       }
     }
   ```

- _Função:_

  ```Javascript
    static async putUsuario(req, res) {
      res.json(await updateById(req.body, Usuarios));
    }
  ```

##### _deleteUsuario(req, res){...}_

Deleta um usuário no banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário a propriedade: `id: int`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async deleteUsuario(req, res) {
      res.json(await deleteById(req.body, Usuarios));
    }
  ```

### itens.controller.js

Tem como principal função criar a classe UsuarioController para executar ações referentes ao [model Usuarios](#usuariosmodeljs).

#### imports itens controller

1. `import { Itens } from "../Model/itens.model.js";`: Importa o [model itens](#itensmodeljs).
1. `import { insert, updateById, deleteById, getById, getAll,getSomeById } from "../crud.js";`: Importa [funções do crud.js](#crudjs) para executar as ações solicitadas pelas rotas.

#### _ItensController{...}_

É o objeto contento todas as funções que executam ações no model Usuarios solicitado pelas rotas.

```Javascript
  class ItensController {
    static asycn functionName(req,res){
      // código
    }
    // outras funções
  }

  export default ItensController;

```

- _Funções:_

##### _getAllItens(req, res){...}_

Retorna todos os registros de usuários no banco de dados.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função, não se faz necessário passar nenhuma propriedade.

- _Função:_

  ```Javascript
    static async getAllItens(req, res) {
      res.json(await getAll(Itens));
    }
  ```

##### _getItemById(req, res){...}_

Retorna um registro de um item do banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário as propriedades: `id: int`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async getItemById(req, res) {
      res.json(await getById(req.body, Itens));
    }
  ```

##### _postItem(req, res){...}_

Insere um novo item no banco de dados.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário a propriedade: `nome: "texto"`, `preco: real` e `idTipo: int`. Exemplo:

   ```Javascript
     req{
       body{
         nome: "texto",
         preco: real,
         idTipo: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async postItem(req, res) {
      res.json(await insert(req.body, Itens));
    }
  ```

##### _putItem(req, res){...}_

Altera um item no banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário as propriedades: `id: int`, `nome: "texto"`, `preco: real` e `idTipo: "int`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
         nome: "texto",
         preco: real,
         idTipo: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async putItem(req, res) {
      res.json(await updateById(req.body, Itens));
    }
  ```

##### _deleteItem(req, res){...}_

Deleta um item no banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário a propriedade: `id: int`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async deleteItem(req, res) {
      res.json(await deleteById(req.body, Itens));
    }
  ```

### comandas.controller.js

Tem como principal função criar a classe UsuarioController para executar ações referentes ao [model Comandas](#comandasmodeljs).

#### imports comandas controller

1. `import { Itens } from "../Model/itens.model.js";`: Importa o [model comandas](#comandasmodeljs).
1. `import { insert, updateById, deleteById, getById, getAll,getSomeById } from "../crud.js";`: Importa [funções do crud.js](#crudjs) para executar as ações solicitadas pelas rotas.

#### ComandasController{...}\_

É o objeto contento todas as funções que executam ações no model Usuarios solicitado pelas rotas.

```Javascript
  class ComandasController {
    static asycn functionName(req,res){
      // código
    }
    // outras funções
  }

  export default ComandasController;

```

- _Funções:_

##### _getAllComandas(req, res){...}_

Retorna todos os registros de comandas no banco de dados.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função, não se faz necessário passar nenhuma propriedade.

- _Função:_

  ```Javascript
    static async getAllComandas(req, res) {
      res.json(await getAll(Comandas));
    }
  ```

##### _getComandaById(req, res){...}_

Retorna um registro de uma comanda do banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário as propriedades: `id: int`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async getComandaById(req, res) {
      res.json(await getById(req.body, Comandas));
    }
  ```

##### _postComanda(req, res){...}_

Insere uma nova comanda no banco de dados.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário a propriedade: `total: real`, `idMesa: real` e `aberta: int`. Exemplo:

   ```Javascript
     req{
       body{
         total: real,
         idMesa: int,
         aberta: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async postComanda(req, res) {
      res.json(await conferirComandaExecutar(req, insert));
    }
  ```

##### _putComanda(req, res){...}_

Altera uma comanda no banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário as propriedades: `id: int`,`total: real`, `idMesa: real` e `aberta: int`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
         total: real,
         idMesa: int,
         aberta: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async putComanda(req, res) {
      res.json(await conferirComandaExecutar(req, updateById));
    }
  ```

##### _deleteComanda(req, res){...}_

Deleta uma comanda no banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário a propriedade: `id: int`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async deleteComanda(req, res) {
      res.json(await conferirComandaExecutar(req, deleteById));
    }
  ```

### pedidos.controller.js

Tem como principal função criar a classe UsuarioController para executar ações referentes ao [model Comandas](#comandasmodeljs).

#### imports pedidos controller

1. `import { Itens } from "../Model/itens.model.js";`: Importa o [model comandas](#comandasmodeljs).
1. `import { insert, updateById, deleteById, getById, getAll,getSomeById } from "../crud.js";`: Importa [funções do crud.js](#crudjs) para executar as ações solicitadas pelas rotas.

#### PedidosController{...}\_

É o objeto contento todas as funções que executam ações no model Pedidos solicitado pelas rotas.

```Javascript
  class PedidosController {
    static asycn functionName(req,res){
      // código
    }
    // outras funções
  }

  export default PedidosController;

```

- _Funções:_

##### _getAllPedidos(req, res){...}_

Retorna todos os registros de pedidos do banco de dados.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função, não se faz necessário passar nenhuma propriedade.

- _Função:_

  ```Javascript
    static async getAllPedidos(req, res) {
      res.json(await getAll(Pedidos));
    }
  ```

##### _getPedidoById(req, res){...}_

Retorna um registro de um pedido do banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário as propriedades: `id: int`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async getPedidoById(req, res) {
      res.json(await getById(req.body, Pedidos));
    }
  ```

##### _postPedido(req, res){...}_

Insere uma novo pedido no banco de dados. Executando a função, ela segue os seguintes passos:

1. Validação da Requisição: Verifica se todos os requisitos para a criação do pedido estão corretos e são validos. São validados a mesa, usuário e se foi passado algum item para o pedido, caso algum desses requisitos não seja atendido, retornará false;
1. Conferir Comanda: Irá conferir se existe alguma comanda em aberto para aquela mesa que está fazendo o pedido, caso positivo retornará o id da existente, caso negativo criará uma nova comanda e retornará o id;
1. Inserir pedido: Após receber um número de comanda, será inserido um novo pedido no banco de dados;
1. Inserir itens: Insere todos os itens, quantidades e preço no banco de dados, retornando o valor total do pedido.
1. Atualizar o Total do Pedido: Utilizando o id do pedido, atualiza o total do pedido para o valor total somado ao inserir os itens.
1. Atualizar o Total da Comanda: Utilizando o id da comanda, adiciona ao total da Comanda o valor total somado ao inserir os itens.
1. Retorna a Resposta: Retorna a propriedade `result: true`, indicando que foi executado com sucesso e a propriedade `id: body.id`, que é o id do pedido.

![alt text](./images/image.png)

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário a propriedade: `idMesa: int`, `idUsuario: int` e `itens: [{idItem:int,quantidade:int}]`. Exemplo:

   ```Javascript
     req{
       body{
         idMesa: int,
         idUsuario: int,
         itens: [
          {idItem:int,quantidade:int},
          {idItem:int,quantidade:int},
          {...}
         ]
       }
     }
   ```

- _Função:_

  ```Javascript
  static async postPedido(req, res) {
    let body = req.body;
    body.dataHorario = dataHora();

    if((await validarRequisição(body)).result ){
      const comanda = await conferirComandaExecutar({
        body: {
            idMesa: body.idMesa,
            abertura: body.dataHorario,
          }
        },insert);
      body.idComanda = comanda.id;
      body.id = (await insert(body, Pedidos)).id;
      body.total = await inserirItens(body.itens,body.id)
      await atualizarTotalPedido(body.id,body.total);
      await atualizarTotalComanda(body.idComanda,body.total + (isNaN(comanda.total)?0:comanda.total))
      res.json({result:true,id: body.id})
    }else{res.json({error:"requisição não passou nas validações."});}

  }
  ```

##### _putPedido(req, res){...}_

Altera um pedido no banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário as propriedades: `id: int`,`idMesa: int`, `idUsuario: int` e `itens: [{idItem:int,quantidade:int}]`. Exemplo:

   ```Javascript
     req{
       body{
          id: int,
          idMesa: int,
          idUsuario: int,
          itens: [
            {idItem:int,quantidade:int},
            {idItem:int,quantidade:int},
            {...}
          ]
       }
     }
   ```

- _Função:_

  ```Javascript
    static async putPedido(req, res) {
      res.json(await updateById(req.body, Pedidos));
    }
  ```

##### _deleteComanda(req, res){...}_

Deleta uma comanda no banco de dados, utilizando o id.

- _Parâmetros:_

1. `req`: Requisição http passada pela rota que chamou a função. Para o funcionamento dessa função é necessário a propriedade: `id: int`. Exemplo:

   ```Javascript
     req{
       body{
         id: int,
       }
     }
   ```

- _Função:_

  ```Javascript
    static async deleteComanda(req, res) {
      res.json(await conferirComandaExecutar(req, deleteById));
    }
  ```

---
