# Requisitos para a Agenda Telefônica
## Requisitos Funcionais

### Adicionar Contato

Descrição: Permitir ao usuário adicionar um novo contato na agenda.
Entrada: Nome e número de telefone.
Processamento: Validar o número de telefone usando uma expressão regular.
Saída: Mensagem de confirmação de sucesso ou erro de validação.

### Remover Contato

Descrição: Permitir ao usuário remover um contato existente da agenda.
Entrada: Índice do contato na lista.
Processamento: Verificar se o índice fornecido é válido.
Saída: Mensagem de confirmação de remoção ou erro de índice inválido.

### Mostrar Contatos

Descrição: Exibir todos os contatos armazenados na agenda.
Entrada: Nenhuma.
Processamento: Recuperar e listar todos os contatos.
Saída: Lista de contatos com nome e número de telefone.

### Carregar Contatos

Descrição: Carregar os contatos a partir de um arquivo ao iniciar o programa.
Entrada: Nenhuma.
Processamento: Ler o arquivo de contatos e preencher a lista de contatos.
Saída: Lista de contatos preenchida.

### Salvar Contatos

Descrição: Salvar os contatos no arquivo ao sair do programa.
Entrada: Nenhuma.
Processamento: Escrever a lista de contatos no arquivo.
Saída: Arquivo de contatos atualizado.

### Validar Número de Telefone

Descrição: Validar o formato do número de telefone inserido pelo usuário.
Entrada: Número de telefone.
Processamento: Verificar se o número de telefone corresponde ao padrão definido pela expressão regular.

Saída: Resultado da validação (válido ou inválido).

## Requisitos Não Funcionais

### Usabilidade

Descrição: A interface do usuário deve ser clara e intuitiva, facilitando a navegação entre as opções do menu.

### Desempenho

Descrição: O programa deve carregar e salvar os contatos rapidamente, sem atrasos perceptíveis para o usuário.

### Confiabilidade

Descrição: O programa deve garantir a integridade dos dados dos contatos durante o carregamento e salvamento.

### Portabilidade

Descrição: O programa deve ser executável em qualquer sistema que suporte .NET.

### Manutenibilidade

Descrição: O código deve ser modular e bem documentado para facilitar futuras modificações e atualizações.
Exceções

### Arquivo de Contatos Não Encontrado

Descrição: Se o arquivo de contatos não existir ao iniciar o programa, uma nova lista de contatos deve ser criada.

### Número de Telefone Inválido

Descrição: Se o usuário inserir um número de telefone inválido, o programa deve exibir uma mensagem de erro e solicitar um novo número.

### Índice de Contato Inválido

Descrição: Se o usuário fornecer um índice inválido ao remover um contato, o programa deve exibir uma mensagem de erro e solicitar um novo índice.