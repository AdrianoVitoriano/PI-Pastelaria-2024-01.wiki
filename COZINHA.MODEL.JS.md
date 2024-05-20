- [Propósito](#propósito)
- [Colunas do Schema Cozinhas](#colunas-do-schema-cozinhas)
- [Relações](#relações)
- [Schema Cozinhas](#schema-cozinhas)

# Propósito

Tem como propósito para criar a tabela cozinhas, especifícando as colunas e os tipos de dados que serão armazenados, além das relações que a tabela possuí.

# Colunas do Schema Cozinhas 

1. `id`: chave primária, inteiro, auto-incremento;
1. `idPedido`: inteiro (id do pedido);
1. `idItem`: inteiro (id do item);
1. `quantidade`: inteiro;
1. `produzido`: inteiro, valor padrão: 0.

# Relações

Possuí os relacionamentos abaixo:

1. Muitos para um com a tabela itens;
1. Muitos para um com a tabela pedidos.

# Schema Cozinhas

```Javascript
export const Cozinhas = new EntitySchema({
  name: "cozinhas",
  tableName: "cozinhas",
  columns: {
    id: {
      primary: true,
      type: "int",
      generated: true,
    },
    idPedido:{
      name: "pedidosId",
      type: "int",  
    },
    idItem:{
      name:"itensId",
      type: "int",  
    },
    quantidade:{
        type: "int",  
      },
    produzido: {
      type: "int",
      default:0,
    }
  },
  relations: {
    itens: {
      type: "many-to-one",
      target: "itens",
      inverseSide: "cozinhas",
    },
    pedidos:{
      type: "many-to-one",
      target:"pedidos",
      inverseSide:"cozinhas"
    },
  },
});
```