- [Imports](#imports-do-ormconfig)
- [Funções](#funcoes)
  - [_dataBase = new DataSource({...})_](#database--new-datasource)
  - [_dataBase.initialize()_](#dataBaseinitialize)

# Imports do ormconfig

1. `import { DataSource } from "typeorm";`: Importa a class para que possamos configurar o objeto do banco de dados.Função
1. `import { Mesas } from "./Model/mesas.model.js";`: Importa o [model Usuario](./src/Controller/usuarios.controller.js)
1. `import { TipoItens } from "./Model/tipoItens.model.js";`: Importa o [controller do model Pedidos](./src/Controller/pedidos.controller.js)
1. `import { Itens } from "./Model/itens.model.js";`: Importa o [controller do model Mesas](./src/Controller/mesas.controller.js)
1. `import { ItensPedidos } from "./Model/itensPedidos.model.js";`: Importa o [controller do model Itens](./src/Controller/itens.controller.js)
1. `import { Pedidos } from "./Model/pedidos.model.js";`: Importa o [controller do model Comandas](./src/Controller/comandas.controller.js)
1. `import { Usuarios } from "./Model/usuarios.model.js";`: Importa o [controller do model TipoItens](./src/Controller/tipoItens.controller.js)
1. `import { Comandas } from "./Model/comandas.model.js";`: Importa o [controller do model ItensPedidos](./src/Controller/itensPedidos.controller.js)

# Funções

## _dataBase = new DataSource({...})_

Declara um objeto com as configurações do banco de dados utilizando a class DataSource.

- _Função:_

  ```Javascript
  export const dataBase = new DataSource({
    type: "sqlite", // Tipo do banco de dados, que é o Sqlite
    database: "./database.db", // Caminho do banco
    entities: [
      Mesas,
      TipoItens,
      Itens,
      ItensPedidos,
      Pedidos,
      Usuarios,
      Comandas,
    ], // Classe das entidades (Tabelas) que estão no banco de dados.
    logging: true, // log das queries executadas
    synchronize: true, // cria as tabelas automaticamente
  });
  ```

## _dataBase.initialize()_

Inicializa o banco de dados.

- _Função:_

  ```Javascript
  dataBase // Variável do Banco de dados
  .initialize() // Função para inicializar o Banco de dados
  .then(() => { // Se deu certo ele entra aqui
    console.log(`Banco de dados inicializado`);
  })
  .catch((err) => { // Se deu algum erro ele entra aqui
    console.error(`Erro ao inicializar o banco de dados`, err);
  });
  ```
