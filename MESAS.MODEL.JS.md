- [Propósito](#propósito)
- [Colunas do Schema Mesas](#colunas-do-schema-mesas)
- [Relações](#relações)
- [Schema Mesas](#schema-mesas)

# Propósito

Tem como propósito para criar a tabela mesas, especifícando as colunas e os tipos de dados que serão armazenados, além das relações que a tabela possuí.

# Colunas do Schema Mesas

1. `id`: chave primária, inteiro, auto-incremento;
1. `localizacao`: texto.

# Relações

Possuí um relacionamento de um para muito com a tabela comandas.

# Schema Mesas

```Javascript
export const Mesas = new EntitySchema({
  name: "mesas",
  tableName: "mesas",
  columns: {
    id: {
      primary: true,
      type: "int",
      generated: true,
    }, 
    localizacao: {
      type: "text",
    },
  },
  relations: {
    comandas: {
      type: "one-to-many",
      target: "comandas",
      inverseSide:"mesas",
    },
  },  
});
```