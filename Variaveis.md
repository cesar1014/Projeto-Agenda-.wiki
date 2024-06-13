### Descrição do Diagrama de Sequência para o Programa de Agenda Telefônica

1. **Início do Programa**
   - O usuário inicia o programa.
   - O programa carrega os contatos existentes chamando o método `CarregarContatos()`, que lê o arquivo `contatos.txt` e popula a lista `contatos`.

2. **Exibição do Menu Principal**
   - O programa exibe o menu principal com as opções: Adicionar Contato, Remover Contato, Mostrar Contatos e Sair.
   - O usuário escolhe uma opção digitando o número correspondente.

3. **Opção: Adicionar Contato**
   - Se o usuário escolhe "1", o programa chama o método `AdicionarContato()`.
   - O programa solicita ao usuário que insira o nome (`nome`) e o número de telefone (`numeroTelefone`).
   - O programa valida o número de telefone usando a expressão regular `regexTelefone`.
   - Se o telefone for válido, o contato é adicionado à lista `contatos` e a mensagem "Contato adicionado" é exibida.
   - Se o telefone for inválido, a mensagem "Telefone inválido" é exibida.
   - O programa retorna ao menu principal.

4. **Opção: Remover Contato**
   - Se o usuário escolhe "2", o programa chama o método `RemoverContato()`.
   - O programa verifica se há contatos na lista `contatos`.
   - Se não houver contatos, a mensagem "Nenhum contato adicionado" é exibida.
   - Se houver contatos, o programa exibe a lista de contatos chamando o método `ExibirContatos()`.
   - O usuário escolhe o número do contato a ser removido (`indice`).
   - O programa valida o número do contato.
   - Se o número for válido, o contato é removido da lista `contatos` e a mensagem "Contato removido com sucesso!" é exibida.
   - Se o número for inválido, a mensagem "Número de contato inválido" é exibida.
   - O programa retorna ao menu principal.

5. **Opção: Mostrar Contatos**
   - Se o usuário escolhe "3", o programa chama o método `ExibirContatos()`.
   - O programa exibe a lista de contatos armazenados na lista `contatos`.
   - O programa retorna ao menu principal.

6. **Opção: Sair**
   - Se o usuário escolhe "4", o programa chama o método `Salvar()`, que grava os contatos da lista `contatos` no arquivo `contatos.txt`.
   - O programa encerra a execução.

7. **Encerramento**
   - O programa é encerrado e o controle volta para o usuário.

### Variáveis Utilizadas
- `caminhoArquivoContatos`: Caminho do arquivo onde os contatos são armazenados.
- `contatos`: Lista de objetos `Contato` que armazena os contatos.
- `regexTelefone`: Expressão regular usada para validar números de telefone.
- `nome`: Nome do contato inserido pelo usuário.
- `numeroTelefone`: Número de telefone inserido pelo usuário.
- `indice`: Índice do contato a ser removido, escolhido pelo usuário.

### Métodos
- `CarregarContatos()`: Carrega os contatos do arquivo para a lista `contatos`.
- `Salvar()`: Salva os contatos da lista `contatos` no arquivo.
- `AdicionarContato()`: Adiciona um novo contato à lista `contatos` após validação do número de telefone.
- `RemoverContato()`: Remove um contato da lista `contatos` com base no índice fornecido pelo usuário.
- `ExibirContatos()`: Exibe a lista de contatos armazenados na lista `contatos`.