# Requisitos Funcionais

### RF01 - Carregar Contatos**
   - **Descrição:** O sistema deve carregar os contatos armazenados no arquivo `contatos.txt` ao iniciar.
   - **Entrada:** Nenhuma.
   - **Saída:** Lista de contatos carregada na memória.

### RF02 - Adicionar Contato**
   - **Descrição:** O sistema deve permitir que o usuário adicione um novo contato.
   - **Entrada:**
     - Nome do contato.
     - Número de telefone do contato.
   - **Validação:** O número de telefone deve estar no formato válido conforme a expressão regular `regexTelefone`.
   - **Saída:** Contato adicionado à lista e armazenado no arquivo `contatos.txt`.

### RF03 - Remover Contato**
   - **Descrição:** O sistema deve permitir que o usuário remova um contato existente.
   - **Entrada:**
     - Índice do contato a ser removido.
   - **Validação:** O índice deve ser um número válido e deve corresponder a um contato existente.
   - **Saída:** Contato removido da lista e atualizado no arquivo `contatos.txt`.

### RF04 - Exibir Contatos**
   - **Descrição:** O sistema deve permitir que o usuário visualize todos os contatos.
   - **Entrada:** Nenhuma.
   - **Saída:** Lista de contatos exibida no console.

### RF05 - Salvar Contatos**
   - **Descrição:** O sistema deve salvar todos os contatos no arquivo `contatos.txt` ao encerrar.
   - **Entrada:** Nenhuma.
   - **Saída:** Contatos salvos no arquivo `contatos.txt`.

### RF06 - Sair do Sistema**
   - **Descrição:** O sistema deve permitir que o usuário saia da aplicação.
   - **Entrada:** Escolha de sair do sistema.
   - **Saída:** Contatos salvos e aplicação encerrada.

# ## Requisitos Não Funcionais

### RNF01 - Interface de Usuário**
   - **Descrição:** O sistema deve ter uma interface de linha de comando (CLI) que permita ao usuário interagir com a aplicação.

### RNF02 - Formato de Armazenamento**
   - **Descrição:** Os dados dos contatos devem ser armazenados em um arquivo de texto (`contatos.txt`), com o nome e o número de telefone de cada contato em linhas consecutivas.

### RNF03 - Validação de Entrada**
   - **Descrição:** O sistema deve validar os números de telefone usando a expressão regular `regexTelefone` para garantir que os números estejam no formato correto.

### RNF04 - Mensagens de Erro**
   - **Descrição:** O sistema deve exibir mensagens de erro apropriadas quando o usuário fornecer entradas inválidas.

### RNF05 - Portabilidade**
   - **Descrição:** O sistema deve ser executável em qualquer ambiente que suporte .NET, incluindo Windows, Linux e macOS.

### RNF06 - Persistência de Dados**
   - **Descrição:** Os dados devem ser persistidos no arquivo `contatos.txt` para que estejam disponíveis em execuções futuras do sistema.

### RNF07 - Segurança**
   - **Descrição:** O sistema não deve expor dados sensíveis (como números de telefone) a usuários não autorizados. No entanto, como se trata de uma aplicação local, a segurança pode ser tratada de maneira mais leve.
