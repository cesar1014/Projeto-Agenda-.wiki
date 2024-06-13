<html>
<body>
<!--StartFragment--><h1>Dicionário de Dados</h1><p>O dicionário de dados é utilizado para documentar as estruturas de dados e funcionalidades de sistemas que utilizam armazenamento permanente.</p><h2>Base de dados</h2><p>A base de dados do sistema deve possuir o nome <code>AgendaTelefonica</code>. Ela deve estar contida no SQL Server 2022 Express Edition, podendo ser executada tanto nativamente quanto em um container no Docker. A conexão com o banco de dados deve ser feita utilizando o usuário <code>admin</code> e a senha <code>S3nh@F0rte</code>, conectando sempre na porta <code>1433</code>.</p><h2>Tabelas</h2><p>A seguir são descritas as tabelas a serem modeladas no banco de dados.</p><h3>Contato</h3><p>Tabela referente a um contato na agenda telefônica.</p>
Nome | Tipo | Anulável | Mapeada | Atributos Especiais | Restrições | Descrição
-- | -- | -- | -- | -- | -- | --
Id | Int | Não | Sim | PK, Identity(1,1) | - | Chave identificadora do contato
Nome | Varchar(50) | Não | Sim | - | Mínimo 1 caractere, máximo 50 caracteres | Nome do contato
NumeroTelefone | Varchar(15) | Não | Sim | - | Deve seguir o padrão de número telefônico | Número de telefone do contato

<!--EndFragment-->
</body>
</html>