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

## Funcionalidades

### Carregar Contatos

- **Descrição:** Carrega os contatos do arquivo `contatos.txt`.
- **Método:** `public static void CarregarContatos()`
- **Entrada:** Nenhuma
- **Saída:** Nenhuma (carrega os contatos na lista `contatos`)

### Salvar Contatos

- **Descrição:** Salva os contatos no arquivo `contatos.txt`.
- **Método:** `public static void Salvar()`
- **Entrada:** Nenhuma
- **Saída:** Nenhuma

### Adicionar Contato

- **Descrição:** Adiciona um novo contato à lista de contatos.
- **Método:** `public static void AdicionarContato()`
- **Entrada:**
  - `string nome`: Nome do contato
  - `string numeroTelefone`: Número de telefone do contato
- **Validação:** 
  - `regexTelefone.IsMatch(numeroTelefone)` deve retornar `true`
- **Saída:** Nenhuma

### Remover Contato

- **Descrição:** Remove um contato da lista de contatos.
- **Método:** `public static void RemoverContato()`
- **Entrada:**
  - `int indice`: Índice do contato a ser removido
- **Saída:** Nenhuma

### Exibir Contatos

- **Descrição:** Exibe a lista de contatos no console.
- **Método:** `public static void ExibirContatos()`
- **Entrada:** Nenhuma
- **Saída:** Nenhuma
