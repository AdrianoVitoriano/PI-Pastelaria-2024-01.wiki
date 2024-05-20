# Routes

  - [Imports do Routes](#imports-do-routes)
  - [Rotas da tabela Mesas](#rotas-da-tabela-mesas)
  - [Rotas da tabela Usuarios](#rotas-da-tabela-usuarios)
  - [Rotas da tabela TipoItens](#rotas-da-tabela-tipoitens)
  - [Rotas da tabela Itens](#rotas-da-tabela-itens)
  - [Rotas da tabela Comandas](#rotas-da-tabela-comandas)
  - [Rotas da tabela Pedidos](#rotas-da-tabela-pedidos)
  - [Rotas da tabela ItensPedidos](#rotas-da-tabela-itenspedidos)

## Imports do Routes

1. `import { Router } from "express";`: Importa a função [Router()](https://expressjs.com/en/5x/api.html#router), onde usamos para criar um objeto de rotas do express.
1. `import UsuarioController from "./Controller/usuarios.controller.js";`: Importa o [controller do model Usuario](./src/Controller/usuarios.controller.js)
1. `import PedidosController from "./Controller/pedidos.controller.js";`: Importa o [controller do model Pedidos](./src/Controller/pedidos.controller.js)
1. `import MesasController from "./Controller/mesas.controller.js";`: Importa o [controller do model Mesas](./src/Controller/mesas.controller.js)
1. `import ItensController from "./Controller/itens.controller.js";`: Importa o [controller do model Itens](./src/Controller/itens.controller.js)
1. `import ComandasController from "./Controller/comandas.controller.js";`: Importa o [controller do model Comandas](./src/Controller/comandas.controller.js)
1. `import TipoItensController from "./Controller/tipoItens.controller.js";`: Importa o [controller do model TipoItens](./src/Controller/tipoItens.controller.js)
1. `import ItensPedidosController from "./Controller/itensPedidos.controller.js";`: Importa o [controller do model ItensPedidos](./src/Controller/itensPedidos.controller.js)


## Rotas da tabela Mesas

```Javascript
  router.get("/mesas", MesasController.getAllMesas); // Retorna todas as mesas cadastradas no banco de dados.
  router.post("/mesas", MesasController.postMesa); // Cadastra uma nova mesa no banco de dados.
  router.put("/mesas", MesasController.putMesa); // Altera o cadastro da mesa buscando pelo id.
  router.delete("/mesas", MesasController.deleteMesa); // Deleta o cadastro da mesa buscando pelo id.
  router.get("/mesas/:id", MesasController.getMesaById); //  Retorna uma mesa buscando pelo id.
```

## Rotas da tabela Usuarios

```Javascript
  router.get("/usuarios", UsuarioController.getAllUsuarios); // Retorna todas os usuarios cadastrados no banco de dados.
  router.post("/usuarios", UsuarioController.postUsuario); // Cadastra um novo Usuario no banco de dados.
  router.put("/usuarios", UsuarioController.putUsuario); // Altera o cadastro do usuario buscando pelo id.
  router.delete("/usuarios", UsuarioController.deleteUsuario); // Deleta o cadastro do usuario buscando pelo id.
  router.get("/usuarios/:id", UsuarioController.getUsuarioById); //  Retorna um usuario buscando pelo id.
```

## Rotas da tabela TipoItens

```Javascript
  router.get("/tipoitens", TipoItensController.getAllTipoItens); // Retorna todas os tipos de itens cadastrados no banco de dados.
  router.post("/tipoitens", TipoItensController.postTipoItens); // Cadastra um novo tipo de item no banco de dados.
  router.put("/tipoitens", TipoItensController.putTipoItens); // Altera o cadastro de um tipo de item buscando pelo id.
  router.delete("/tipoitens", TipoItensController.deleteTipoItens); // Deleta o cadastro de um tipo de item buscando pelo id.
  router.get("/tipoitens/:id", TipoItensController.getTipoItensById); //  Retorna um tipo de item buscando pelo id.
```

## Rotas da tabela Itens

```Javascript
  router.get("/itens", ItensController.getAllItens); // Retorna todas os itens cadastrados no banco de dados.
  router.post("/itens", ItensController.postItem); // Cadastra um novo item no banco de dados.
  router.put("/itens", ItensController.putItem); // Altera o cadastro do item buscando pelo id.
  router.delete("/itens", ItensController.deleteItem); // Deleta o cadastro do item buscando pelo id.
  router.get("/itens/:id", ItensController.getItemById); //  Retorna um item buscando pelo id.
```

## Rotas da tabela Comandas

```Javascript
  router.get("/comandas", ComandasController.getAllComandas); // Retorna todas as comandas cadastradas no banco de dados.
  router.post("/comandas", ComandasController.postComanda); // Cadastra uma nova comanda no banco de dados.
  router.put("/comandas", ComandasController.putComanda); // Altera o cadastro da comanda buscando pelo id.
  router.delete("/comandas", ComandasController.deleteComanda); // Deleta o cadastro da comanda buscando pelo id.
  router.get("/comandas/:id", ComandasController.getComandaById); //  Retorna uma comanda buscando pelo id.
```

## Rotas da tabela Pedidos

```Javascript
  router.get("/pedidos", PedidosController.getAllPedidos); // Retorna todas os pedidos cadastrados no banco de dados.
  router.post("/pedidos", PedidosController.postPedido); // Cadastra um novo pedido no banco de dados.
  router.put("/pedidos", PedidosController.putPedido); // Altera o cadastro do pedido buscando pelo id.
  router.delete("/pedidos", PedidosController.deletePedido); // Deleta o cadastro do pedido buscando pelo id.
  router.get("/pedidos/:id", PedidosController.getPedidoById); //  Retorna um pedido buscando pelo id.
```

## Rotas da tabela ItensPedidos

```Javascript
router.get("/itenspedidos", ItensPedidosController.getAllItensPedidos); // Retorna todas os itens de um pedido cadastrados no banco de dados.
router.get("/itenspedidos/:id", ItensPedidosController.getItensPedidosById); //  Retorna um item de um pedido buscando pelo id.
```
