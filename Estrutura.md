- [Propósito](#propósito)
- [Imports](#imports)
- [Estrutura](#estrutura)
  - [name](#name)
  - [tableName](#tableName)
  - [columns](#columns)
    - [Definindo as colunas](#definindo-as-colunas)
  - [relations](#relations)
    - [Definindo as relações](#definindo-as-relações)
- [Exemplo](#exemplo-de-um-model)

# Propósito

O propósito de criar um model é traduzir para o código a entidade que temos no banco de dados, afim de conseguirmos fazer comandos SQL (usando ORM's ou o código SQL em si).

# Imports

1. `import { EntitySchema } from "typeorm";`: Todos os arquivos de models importam o EntitySchema, para que possamos construir nossas tabelas usando o schema do Typeorm.

# Estrutura

Veja como funciona a estrutura de um model utilizando o EntitySchema do Typeorm.

## name

`name: "lorem"`: é a abreviação do nome da tabela, ou seja, um nome mais fácil de você manipular durante o código

## tableName

`tableName: "lorem"`: é o nome da tabela no banco de dados

## columns

`columns: {...}` é a propriedade onde se recebe todas as colunas que existe na tabela

### Definindo as colunas

```Javascript

columns:{
  nomeColuna: {
    name: "nomecoluna2", // Nome da coluna na tabela, caso não passado irá considerar o nome da propriedade, nesse caso "nomeColuna".
    primary: true, // Se true o campo é tratado como chave primária, valor padrão é false.
    type: "int", // Tipo do valor do campo. O tipo varia de banco para banco utilizado, no Sqlite temos o integer,text,real, null e blob.
    generated: true, // Se true o campo é auto-incrementado, valor padrão é false.
    default: valor, // Preenche com o valor default caso nenhum valor seja passado na hoje da criação de uma nova linha.
 }

```

## relations

`relations: {...}` é a propriedade onde se recebe todas as relações entre as tabelas

### Definindo as relações

```Javascript

  relations: {
    nomeRelação: { // Nome que será usado para acessar a relação.
      type: "many-to-one", // Tipo de relação com a outra tabela.
      target: "NomeDaOutraTabela", // Nome do outro Model que será relacionado.
      inverseSide: "NomeDaRelaçãoNaOutraTabela", // Nome da relação inversa na tabela relacionada. 
    },

```

# Exemplo de um model.

```Javascript

export const NomeModel = new EntitySchema({
  name: "abreviacaoNomeTabela",
  tableName: "nomeTabela",
  columns: {
    coluna1: {
      primary: true,
      type: "int",
      generated: true,
    },
    coluna2:{
      name: "colunaABC",
      type: "int",  
    },
    coluna3:{
      name:"colunaXYZ",
      type: "int",  
    },
    coluna4:{
        type: "int",  
      },
    coluna5: {
      type: "int",
      default:0,
    }
  },
  relations: {
    nomeRelação1: {
      type: "many-to-one",
      target: "tabelaRelacionada1",
      inverseSide: "nomeRelaçãoContrária1",
    },
    nomeRelação2:{
      type: "many-to-one",
      target:"tabelaRelacionada2",
      inverseSide:"nomeRelaçãoContrária2"
    },
  },
});

```