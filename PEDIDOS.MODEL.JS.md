- [Propósito](#propósito)
- [Colunas do Schema Pedidos](#colunas-do-schema-pedidos)
- [Relações](#relações)
- [Schema Pedidos](#schema-pedidos)

# Propósito

Tem como propósito para criar a tabela pedidos, especifícando as colunas e os tipos de dados que serão armazenados, além das relações que a tabela possuí.

# Colunas do Schema Pedidos 

1. `id`: chave primária, inteiro, auto-incremento;
1. `idUsuario`: inteiro (id do usuário);
1. `idComanda`: inteiro (id da comanda);
1. `total`: real, valor padrão: 0;
1. `dataHorario`: texto (dd/mm/aaaa | hh:mm:ss).

# Relações

Possuí os relacionamentos abaixo:

1. Um para muitos com a tabela itensPedidos.
1. Muitos para um com a tabela usuarios;
1. Muitos para um com a tabela comandas;
1. Um para muitos com a tabela cozinhas.

# Schema Pedidos

```Javascript
export const Pedidos = new EntitySchema({
  name: "pedidos",
  tableName: "pedidos",
  columns: {
    id: {
      primary: true,
      type: "int",
      generated: true,
    },
    idUsuario: {
      name: "usuariosId",
      type: "int",
    },
    idComanda: {
      name: "comandasId",
      type: "int",
    },
    total: {
      type: "real",
      default: 0,
    },
    dataHorario: {
      type: "text",
    },    
    finalizado: {
      type: "int",
      default: 0,
    },
  },
  relations: {
    itensPedidos: {
      type: "one-to-many",
      target: "itensPedidos", 
      inverseSide: "pedidos",
    },
    usuarios: {
      type: "many-to-one",
      target: "usuarios",
      inverseSide: "pedidos",
    },
    comandas: {
      type: "many-to-one",
      target: "comandas",
      inverseSide: "pedidos"
    },
    cozinhas:{
      type: "one-to-many",
      target:"cozinhas",
      inverseSide:"pedidos"
    },
  },
});

```