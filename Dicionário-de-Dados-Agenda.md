# Dicionário de Dados

O dicionário de dados é utilizado para documentar as estruturas de dados e funcionalidades de sistemas que utilizam armazenamento permanente.

## Base de dados

A base de dados do sistema deve possuir o nome `AgendaTelefonica`. Ela deve estar contida no SQL Server 2022 Express Edition, podendo ser executada tanto nativamente quanto em um container no Docker. A conexão com o banco de dados deve ser feita utilizando o usuário `admin` e a senha `S3nh@F0rte`, conectando sempre na porta `1433`.

## Tabelas

A seguir são descritas as tabelas a serem modeladas no banco de dados.

### Contato

Tabela referente a um contato na agenda telefônica.

| Nome           | Tipo        | Anulável | Mapeada | Atributos Especiais | Restrições                              | Descrição                       |
| -------------- | ----------- | -------- | ------- | ------------------- | --------------------------------------- | ------------------------------- |
| Id             | Int         | Não      | Sim     | PK, Identity(1,1)   | -                                       | Chave identificadora do contato |
| Nome           | Varchar(50) | Não      | Sim     | -                   | Mínimo 1 caractere, máximo 50 caracteres | Nome do contato                 |
| NumeroTelefone | Varchar(15) | Não      | Sim     | -                   | Deve seguir o padrão de número telefônico | Número de telefone do contato   |
