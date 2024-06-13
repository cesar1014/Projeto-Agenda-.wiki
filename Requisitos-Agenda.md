## Requisitos Funcionais

1. **RF01 - Carregar Contatos**
   - **Descrição:** O sistema deve carregar os contatos armazenados no arquivo `contatos.txt` ao iniciar.
   - **Entrada:** Nenhuma.
   - **Saída:** Lista de contatos carregada na memória.

2. **RF02 - Adicionar Contato**
   - **Descrição:** O sistema deve permitir que o usuário adicione um novo contato.
   - **Entrada:**
     - Nome do contato.
     - Número de telefone do contato.
   - **Validação:** O número de telefone deve estar no formato válido conforme a expressão regular `regexTelefone`.
   - **Saída:** Contato adicionado à lista e armazenado no arquivo `contatos.txt`.

3. **RF03 - Remover Contato**
   - **Descrição:** O sistema deve permitir que o usuário remova um contato existente.
   - **Entrada:**
     - Índice do contato a ser removido.
   - **Validação:** O índice deve ser um número válido e deve corresponder a um contato existente.
   - **Saída:** Contato removido da lista e atualizado no arquivo `contatos.txt`.

4. **RF04 - Exibir Contatos**
   - **Descrição:** O sistema deve permitir que o usuário visualize todos os contatos.
   - **Entrada:** Nenhuma.
   - **Saída:** Lista de contatos exibida no console.

5. **RF05 - Salvar Contatos**
   - **Descrição:** O sistema deve salvar todos os contatos no arquivo `contatos.txt` ao encerrar.
   - **Entrada:** Nenhuma.
   - **Saída:** Contatos salvos no arquivo `contatos.txt`.

6. **RF06 - Sair do Sistema**
   - **Descrição:** O sistema deve permitir que o usuário saia da aplicação.
   - **Entrada:** Escolha de sair do sistema.
   - **Saída:** Contatos salvos e aplicação encerrada.

## Requisitos Não Funcionais

1. **RNF01 - Interface de Usuário**
   - **Descrição:** O sistema deve ter uma interface de linha de comando (CLI) que permita ao usuário interagir com a aplicação.

2. **RNF02 - Formato de Armazenamento**
   - **Descrição:** Os dados dos contatos devem ser armazenados em um arquivo de texto (`contatos.txt`), com o nome e o número de telefone de cada contato em linhas consecutivas.

3. **RNF03 - Validação de Entrada**
   - **Descrição:** O sistema deve validar os números de telefone usando a expressão regular `regexTelefone` para garantir que os números estejam no formato correto.

4. **RNF04 - Mensagens de Erro**
   - **Descrição:** O sistema deve exibir mensagens de erro apropriadas quando o usuário fornecer entradas inválidas.

5. **RNF05 - Portabilidade**
   - **Descrição:** O sistema deve ser executável em qualquer ambiente que suporte .NET, incluindo Windows, Linux e macOS.

6. **RNF06 - Persistência de Dados**
   - **Descrição:** Os dados devem ser persistidos no arquivo `contatos.txt` para que estejam disponíveis em execuções futuras do sistema.

7. **RNF07 - Segurança**
   - **Descrição:** O sistema não deve expor dados sensíveis (como números de telefone) a usuários não autorizados. No entanto, como se trata de uma aplicação local, a segurança pode ser tratada de maneira mais leve.

## Cenários de Uso

### Adicionar um Novo Contato
- **Ator:** Usuário
- **Descrição:** O usuário adiciona um novo contato fornecendo o nome e o número de telefone.
- **Fluxo Principal:**
  1. O usuário escolhe a opção de adicionar um contato.
  2. O sistema solicita o nome do contato.
  3. O usuário fornece o nome.
  4. O sistema solicita o número de telefone.
  5. O usuário fornece o número de telefone.
  6. O sistema valida o número de telefone.
  7. Se válido, o sistema adiciona o contato e exibe uma mensagem de sucesso.
  8. Se inválido, o sistema exibe uma mensagem de erro.

### Remover um Contato
- **Ator:** Usuário
- **Descrição:** O usuário remove um contato existente fornecendo o índice do contato.
- **Fluxo Principal:**
  1. O usuário escolhe a opção de remover um contato.
  2. O sistema exibe a lista de contatos com seus índices.
  3. O sistema solicita o índice do contato a ser removido.
  4. O usuário fornece o índice.
  5. O sistema valida o índice.
  6. Se válido, o sistema remove o contato e exibe uma mensagem de sucesso.
  7. Se inválido, o sistema exibe uma mensagem de erro.

### Exibir Contatos
- **Ator:** Usuário
- **Descrição:** O usuário visualiza todos os contatos armazenados.
- **Fluxo Principal:**
  1. O usuário escolhe a opção de exibir contatos.
  2. O sistema exibe a lista de contatos com nomes e números de telefone.

### Sair do Sistema
- **Ator:** Usuário
- **Descrição:** O usuário sai da aplicação.
- **Fluxo Principal:**
  1. O usuário escolhe a opção de sair do sistema.
  2. O sistema salva os contatos no arquivo `contatos.txt`.
  3. O sistema encerra a aplicação.
