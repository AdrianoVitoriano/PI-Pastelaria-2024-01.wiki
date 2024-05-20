- [Propósito](#propósito)
- [Colunas do Schema ItensPedidos](#colunas-do-schema-itenspedidos)
- [Relações](#relações)
- [Schema ItensPedidos](#schema-itenspedidos)

# Propósito

Tem como propósito para criar a tabela itensPedidos, especifícando as colunas e os tipos de dados que serão armazenados, além das relações que a tabela possuí.

# Colunas do Schema ItensPedidos 

1. `id`: chave primária, inteiro, auto-incremento;
1. `idPedido`: inteiro (id do pedido);
1. `idItem`: inteiro (id do item);
1. `quantidade`: inteiro;
1. `cozinha`: inteiro, valor padrão: 0;
1. `subtotal`: real, valor padrão: 0;
1. `dataHorario`: texto (dd/mm/aaaa | hh:mm:ss).

# Relações

Possuí os relacionamentos abaixo:

1. Muitos para um com a tabela itens;
1. Muitos para um com a tabela pedidos.

# Schema ItensPedidos

```Javascript
export const ItensPedidos = new EntitySchema({
  name: "itensPedidos",
  tableName: "itensPedidos",
  columns: {
    id: {
      primary: true,
      type: "int",
      generated: true,
    },
    idPedido: {
      name: "pedidosId",
      type: "int",
    },
    idItem: {
      name: "itensId",
      type: "int",
    },
    quantidade: {
      type: "int",
    },
    cozinha: {
      type: "int",
      default: 0,
    },
    subtotal: {
      type: "real",
    },
  },
  relations: {
    itens: {
      type: "many-to-one",
      target: "itens",
      inverseSide: "itensPedidos",
    },
    pedidos: {
      type: "many-to-one",
      target: "pedidos",
      inverseSide: "itensPedidos",
    },
  },
});
```