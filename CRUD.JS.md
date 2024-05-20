- [Propóstio](#proposito)
- [Imports](#imports-do-crudjs)
- [Expressões e funções mais utilizados](#expressões-e-funções-mais-utilizados)
- [Funções](#funções)
  - [_getAll(table){...}_](#getalltable)
  - [_getById(body, table){...}_](#getbyidbody-table)
  - [_getSomeById(arrayId, table, arrayColumnsReturn){...}_](#getsomebyidarrayid-table-arraycolumnsreturn)
  - [_insert(body, table){...}_](#insertbody-table)
  - [_updateById(body, table){...}_](#updatebyidbody-table)
  - [_deleteById(body, table){...}_](#deletebyidbody-table)
  - [_conferirComanda(body, table){...}_](#conferircomandabody-table)
  - [_dataHora(){...}_](#datahora)
  - [_existeId(id){...}_](#existeidid)

# Propósito

Arquivo para executar funções que tenham que consultar o banco e/ou utilizado por vários outros arquivos. Por exemploFunções básicas para inserir, alterar, selecionar e deletar do banco de dados.

# Imports do CRUD.JS

1. `import { dataBase } from "./ormconfig.js";`: importa o objeto do banco de dados declarado no arquivo [ormconfig.js](./src/ormconfig.js);
1. `import { In } from "typeorm"` importa o operador In do typeorm para possibilitar consultas personalizadas.

# Expressões e funções mais utilizados

1. `const res = await dataBase...`: Atribui a constante res o resultado da consulta no banco de dados;
1. `.getRepository(table.options.name)`: Seleciona a entidade pelo nome passada no parâmetro table;
1. `.find(parâmetros)`: Procura na tabela com base nos parâmetros passados, caso não seja passado nenhum parâmetro, retorna toda a tabela.
1. `existeId(variável.id)`: Função com que executa um operador ternário para conferir se a propriedade onde deveria haver um id, realmente possui algum valor ou é undefined.

# Funções

## _getAll(table){...}_

Retorna todos os registros de uma tabela.

- _Parâmetros:_

1. `table`: Recebe o valor de um objeto constante de uma entidade (uma tabela), definidos nos arquivos da pasta [Model](./src/Model), ou seja, recebe a tabela na qual irá executar a ação.

- _Função:_

  ```Javascript
  export async function getAll(table) {
    return await dataBase.getRepository(table.options.name).find();
  }
  ```

## _getById(body, table){...}_

Retorna o registro correspondente ao id passado.

- _Parâmetros:_

1. `body`: Objeto onde é extraído o id. Exemplo de como objeto que deve ser passado::

   ```Javascript
    {
      id: int, // Valor que será usado para realizar a ação
      propriedade2: valor,
      [...]
    }
   ```

2. `table`: Recebe o valor de um objeto constante de uma entidade (uma tabela), definidos nos arquivos da pasta [Model](./src/Model), ou seja, recebe a tabela na qual irá executar a ação.

- _Função:_

  ```Javascript
  export async function getById(body, table) {
    if (existeId(body.id)) {
      const res = await dataBase
        .getRepository(table.options.name)
        .find({ where: { id: body.id } }) // Utilizando o "where:{propriedade: valor}", filtramos o resultado que queremos, que no caso é o registro com o id correspondente passado no body.
        .catch((err) => {
          return err;
        });
      if (res[0]) { // Verifica se a consulta retornou alguma correspondência.
        res.result = true; // Atribui a propriedade "result:true" indicando uma consulta com resultado.
        return res; // Retorna a resposta da consulta.
      } else {
        return { result: false }; // Retorna um objeto com a propriedade "result:false" indicando uma consulta sem resultado.
      }
    } else {
      return err400;
    }
  }
  ```

## _getSomeById(arrayId, table, arrayColumnsReturn){...}_

Retorna o(s) registro(s) correspondente(s) ao(s) id(s) passado.

- _Parâmetros:_

1. `arrayId`: Array com um ou vários id para a consulta. Exemplo de como o array deve ser passado:

   ```Javascript
    [1,2...id_N]
   ```

2. `table`: Recebe o valor de um objeto constante de uma entidade (uma tabela), definidos nos arquivos da pasta [Model](./src/Model), ou seja, recebe a tabela na qual irá executar a ação.
3. `arrayColumnsReturn`: Array com um ou várias colunas que devem ser retornadas. Exemplo de como o array deve ser passado:

   ```Javascript
    ["nomeTabela.coluna1", "nomeTabela.coluna2"..."nomeTabela.coluna_N"]
   ```

- _Função:_

  ```Javascript
  export async function getSomeById(arrayId, table, arrayColumnsReturn) {
    if (existeId(arrayId[0])) {
      return await dataBase
        .getRepository(table.options.name)
        .createQueryBuilder(table.options.name) // Cria um query sql, permitindo nesse caso, que retornemos apenas as colunas necessárias.
        .select(arrayColumnsReturn) // Especifica as colunas que devem ser retornadas. Caso não passado o argumento, retorna todas.
        .where({ id: In(arrayId) }) // Filtra onde o id for igual a um dos elementos no array.
        .getRawMany(); // Executa o comando da query retornando todos os valores correspondentes.
    } else {
      return err400;
    }
  }
  ```

## _insert(body, table){...}_

Insere um novo registro na tabela utilizando os dados passados.

- _Parâmetros:_

1. `body`: Objeto onde é extraído os dados. Exemplo de como objeto que deve ser passado::

   ```Javascript
    {
      propriedade1: valor, // O nome da propriedade deve ser igual ao nome da coluna a qual faz referência, e o dado do mesmo tipo que a coluna.
      propriedade2: valor,
      [...]
    }
   ```

2. `table`: Recebe o valor de um objeto constante de uma entidade (uma tabela), definidos nos arquivos da pasta [Model](./src/Model), ou seja, recebe a tabela na qual irá executar a ação.

- _Função:_

  ```Javascript
  export async function insert(body, table) {
  const res = await dataBase
    .getRepository(table.options.name)
    .save(body) // Utiliza a função save() para inserir na tabela os dados do objeto body.
    .catch((err) => {
      return err;
    });
    return {result:true,id:res.id}; // Retorna o resultado como verdadeiro e o id referente aos dados inseridos no banco.
  }
  ```

## _updateById(body, table){...}_

Altera o registro correspondente ao id passado.

- _Parâmetros:_

1. `body`: Objeto onde é extraído os dados. Exemplo de como objeto que deve ser passado::

   ```Javascript
    {
      id: int,
      propriedade2: valor, // O nome da propriedade deve ser igual ao nome da coluna a qual faz referência, e o dado do mesmo tipo que a coluna.
      [...]
    }
   ```

2. `table`: Recebe o valor de um objeto constante de uma entidade (uma tabela), definidos nos arquivos da pasta [Model](./src/Model), ou seja, recebe a tabela na qual irá executar a ação.

- _Função:_

  ```Javascript
  export async function updateById(body, table) {
    if (existeId(body.id)) {
      try{
      await dataBase
        .getRepository(table.options.name)
        .update(body.id, body) // Utiliza a função update() para atualizar o registro na tabela utilizando os dados do objeto body.
        .catch((err) => {
          return err;
        });
      return { result: true, id: body.id };
      }catch(err){
        return err
      }
    } else {
      return err400;
    }
  }
  ```

## _deleteById(body, table){...}_

Deleta o registro correspondente ao id passado.

- _Parâmetros:_

1. `body`: Objeto onde é extraído o id. Exemplo de como objeto que deve ser passado::

   ```Javascript
    {
      id: int, // Valor que será usado para realizar a ação
      propriedade2: valor,
      [...]
    }
   ```

2. `table`: Recebe o valor de um objeto constante de uma entidade (uma tabela), definidos nos arquivos da pasta [Model](./src/Model), ou seja, recebe a tabela na qual irá executar a ação.

- _Função:_

  ```Javascript
  export async function updateById(body, table) {
  if (existeId(body.id)) {
    try {
      await dataBase
        .getRepository(table.options.name)
        .update(body.id, body)  // Utiliza a função delete() para deletar o registro na tabela utilizando o id no objeto body.
        .catch((err) => {
          return err;
        });
      return { result: true, id: body.id };
    } catch (err) {
      return err;
    }
  } else {
    return err400;
  }
  }
  ```

## _conferirComanda(body, table){...}_

Confere se há comanda aberta para o id da mesa passada.

- _Parâmetros:_

1. `body`: Objeto onde é extraído o id da mesa. Exemplo de como objeto que deve ser passado:

   ```Javascript
    {
      idMesa: int, // Valor que será usado para realizar a ação
      propriedade2: valor,
      [...]
    }
   ```

2. `table`: Recebe o valor de um objeto constante de uma entidade (uma tabela), definidos nos arquivos da pasta [Model](./src/Model), ou seja, recebe a tabela na qual irá executar a ação.

- _Função:_

  ```Javascript
    export async function conferirComanda(body, table) {
    if (existeId(body.idMesa)) {
      try {
        const res = await dataBase
          .getRepository(table.options.name)
          .find({ where: { idMesa: body.idMesa, aberta: 1 } }) // // Utilizando o "where:{propriedade: valor}", filtramos o resultado que queremos, que no caso é o registro da comanda com o id da mesa correspondente e que a comanda esteja aberta.
          .catch((err) => {
            return err;
          });
        if (res[0]) {
          return { result: true, id: res[0].id, valorTotal: res[0].valorTotal };
        } else {
          return { result: false };
        }
      } catch (err) {
        return err;
      }
    } else {
      return err400;
    }
  }
  ```

## _dataHora(){...}_

Retorna a data e hora do sistema formatada.

- _Função:_

  ```Javascript
  export function dataHora(){
    const date = new Date(); // Atribui a data do sistema a constante date
    return `
    ${date.getDate()} ${/*Extrai o dia da constante date*/}
    /${date.getMonth() + 1} ${/*Extrai o mês da constante date e soma +1 pois para o sistema janeiro é 0*/}
    /${date.getFullYear()} ${/*Extrai o ano completo da constante date*/}
    | ${date.getHours()} ${/*Extrai a hora da constante date*/}
    :${date.getMinutes()} ${/*Extrai os minutos da constante date*/}
    :${date.getSeconds()} ${/*Extrai os segundos da constante date*/}
    `;
  }
  ```

## _existeId(id){...}_

Confere se foi passado um id.

- _Parâmetros:_

1. `id`: Recebe o que deveria ser o id, e confere se realmente existe.

- _Função:_

  ```Javascript
  function existeId(id) {
    return id === undefined ? false : true;
  }
  ```
