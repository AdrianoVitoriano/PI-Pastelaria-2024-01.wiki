- [Propósito](#propósito)
- [Colunas do Schema Usuarios](#colunas-do-schema-usuarios)
- [Relações](#relações)
- [Schema Usuarios](#schema-usuarios)

# Propósito

Tem como propósito para criar a tabela usuarios, especifícando as colunas e os tipos de dados que serão armazenados, além das relações que a tabela possuí.

# Colunas do Schema Usuarios 

1. `id`: chave primária, inteiro, auto-incremento;
1. `nome`: texto;
1. `cargo`: inteiro;
1. `email`: texto;
1. `cpf`: inteiro;
1. `senha`: texto.

# Relações

Possuí um relacionamento de um para muito com a tabela pedidos.

# Schema Usuarios

```Javascript
export const Usuarios = new EntitySchema({
  name: "usuarios",
  tableName: "usuarios",
  columns: {
    id: {
      primary: true,
      type: "int",
      generated: true,
    },
    nome: {
      type: "text",
    },
    cargo: {
      type: "int",
    },
    email: {
      type: "text",
    },
    cpf: {
      type: "int",
    },
    senha: {
      type: "text",
    },
  },
  relations: {
    pedidos: {
      type: "one-to-many",
      target: "pedidos",
      inverseSide: "usuarios",
    },
  },
});
```