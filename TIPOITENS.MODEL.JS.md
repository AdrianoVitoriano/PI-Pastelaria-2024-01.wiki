- [Propósito](#propósito)
- [Colunas do Schema tipoItens](#colunas-do-schema-tipoitens)
- [Relações](#relações)
- [Schema TipoItens](#schema-tipoitens)

# Propósito

Tem como propósito para criar a tabela tipoItens, especifícando as colunas e os tipos de dados que serão armazenados, além das relações que a tabela possuí.

# Colunas do Schema TipoItens 

1. `id`: chave primária, inteiro, auto-incremento;
1. `nome`: texto.

# Relações

Possuí um relacionamento de um para muito com a tabela itens.

# Schema TipoItens

```Javascript
export const TipoItens = new EntitySchema({
  name: "tipoItens",
  tableName: "tipoItens",
  columns: {
    id: {
      primary: true,
      type: "int",
      generated: true,
    },
    nome: {
      type: "text",
    },
  },
  relations: {
    itens: {
      type: "one-to-many",
      target: "itens",
      inverseSide: "tipoItens",
    },
  },
});
```