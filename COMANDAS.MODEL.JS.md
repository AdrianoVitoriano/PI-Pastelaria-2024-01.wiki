- [Propósito](#propósito)
- [Colunas do Schema Comandas](#colunas-do-schema-comandas)
- [Relações](#relações)
- [Schema Comandas](#schema-comandas)

# Propósito

Tem como propósito para criar a tabela comandas, especifícando as colunas e os tipos de dados que serão armazenados, além das relações que a tabela possuí.

# Colunas do Schema Comandas 

1. `id`: chave primária, inteiro, auto-incremento;
1. `total`: real, valor padrão: 0;
1. `idMesa`: inteiro (id da mesa);
1. `abertura`: texto (dd/mm/aaaa | hh:mm:ss);
1. `aberta`: inteiro, valor padrão: 1.

# Relações

Possuí os relacionamentos abaixo:

1. Muitos para um com a tabela mesas;
1. Um para muitos com a tabela pedidos.

# Schema Comandas

```Javascript
export const Comandas = new EntitySchema({
  name: "comandas",
  tableName: "comandas",
  columns: {
    id: {
      primary: true,
      type: "int",
      generated: true,
    },
    total: {
      type: "real",
      default: 0,
    },
    idMesa: {
      name: "mesasId",
      type: "int",
    },
    abertura: {
      type: "text",
    },
    aberta: {
      type: "int",
      default: 1,
    },
  },
  relations: {
  mesas: {
    type: "many-to-one",
    target: "mesas",
    inverseSide:"comandas",
  }, 
  pedidos: {
    type: "one-to-many",
    target: "pedidos",
    inverseSide: "comandas",
  }
},
});
```