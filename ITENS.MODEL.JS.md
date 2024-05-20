- [Propósito](#propósito)
- [Colunas do Schema Itens](#colunas-do-schema-itens)
- [Relações](#relações)
- [Schema Itens](#schema-itens)

# Propósito

Tem como propósito para criar a tabela itens, especifícando as colunas e os tipos de dados que serão armazenados, além das relações que a tabela possuí.

# Colunas do Schema Itens 

1. `id`: chave primária, inteiro, auto-incremento;
1. `nome`: texto;
1. `preco`: real;
1. `idTipo`: inteiro (id do tipo de itens).

# Relações

Possuí os relacionamentos abaixo:

1. Muitos para um com a tabela tipoItens;
1. Um para muitos com a tabela itensPedidos;
1. Um para muitos com a tabela cozinhas.

# Schema Itens

```Javascript
export const Itens = new EntitySchema({
  name: "itens",
  tableName: "itens",
  columns: {
    id: {
      primary: true,
      type: "int",
      generated: true,
    },
    nome: {
      type: "text",
    },
    preco: {
      type: "real",
    },
    idTipo: {
      name: "tipoItensId",
      type: "int",
    },
  },
  relations: {
    tipoItens: {
      type: "many-to-one",
      target: "tipoItens",
      inverseSide: "itens",
    },
    itensPedidos: {
      type: "one-to-many",
      target: "itensPedidos",
      inverseSide: "itens",
    },
    cozinhas: {
      type: "one-to-many",
      target: "cozinhas",
      inverseSide: "itens",
    },
  },
});
```