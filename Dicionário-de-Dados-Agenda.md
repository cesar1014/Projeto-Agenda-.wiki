# Dicionário de Dados

O dicionário de dados é utilizado para documentar as estruturas de dados e funcionalidades de sistemas que utilizam armazenamento permanente.

## Base de dados

O sistema utiliza um arquivo de texto (`contatos.txt`) para armazenar as informações dos contatos. Cada contato é armazenado em duas linhas consecutivas: a primeira linha contém o nome do contato e a segunda linha contém o número de telefone.

## Tabelas

A seguir são descritas as tabelas a serem modeladas no banco de dados.

### Contato

Tabela referente a um contato na agenda telefônica.

| Nome           | Tipo        | Anulável | Mapeada | Atributos Especiais | Restrições                              | Descrição                       |
| -------------- | ----------- | -------- | ------- | ------------------- | --------------------------------------- | ------------------------------- |
| Id             | Int         | Não      | Sim     | PK, Identity(1,1)   | -                                       | Chave identificadora do contato |
| Nome           | Varchar(50) | Não      | Sim     | -                   | Mínimo 1 caractere, máximo 50 caracteres | Nome do contato                 |
| NumeroTelefone | Varchar(15) | Não      | Sim     | -                   | Deve seguir o padrão de número telefônico | Número de telefone do contato   |
