![image](https://github.com/cesar1014/Projeto-Agenda-/assets/108631323/1c1d2a66-9eab-4530-b628-2378ed522adc)

Este diagrama de sequência ilustra o fluxo de execução do programa de Agenda Telefônica, detalhando a interação entre o usuário e o programa através de diferentes opções de menu.

1. Início do Programa
Ação: O usuário inicia o programa.
Descrição: O programa começa executando o método Main, que chama CarregarContatos() para carregar os contatos existentes do arquivo contatos.txt e popula a lista contatos.
2. Exibição do Menu Principal
Ação: O programa exibe o menu principal com as seguintes opções:
Adicionar Contato
Remover Contato
Mostrar Contatos
Sair
Descrição: O usuário escolhe uma opção digitando o número correspondente. O loop principal continua até que o usuário escolha a opção de sair.
3. Opção: Adicionar Contato
Ação: O usuário escolhe a opção "1".
Descrição:
O programa chama o método AdicionarContato().
O programa solicita ao usuário que insira o nome (nome) e o número de telefone (numeroTelefone).
O número de telefone é validado usando a expressão regular regexTelefone.
Caminhos Alternativos:
Se o telefone for válido, o contato é adicionado à lista contatos e a mensagem "Contato adicionado" é exibida.
Se o telefone for inválido, a mensagem "Telefone inválido" é exibida.
O programa retorna ao menu principal.
4. Opção: Remover Contato
Ação: O usuário escolhe a opção "2".
Descrição:
O programa chama o método RemoverContato().
O programa verifica se há contatos na lista contatos.
Caminhos Alternativos:
Se não houver contatos, a mensagem "Nenhum contato adicionado" é exibida.
Se houver contatos, o programa exibe a lista de contatos chamando o método ExibirContatos().
O usuário escolhe o número do contato a ser removido (indice).
O programa valida o número do contato.
Se o número for válido, o contato é removido da lista contatos e a mensagem "Contato removido com sucesso!" é exibida.
Se o número for inválido, a mensagem "Número de contato inválido" é exibida.
O programa retorna ao menu principal.
5. Opção: Mostrar Contatos
Ação: O usuário escolhe a opção "3".
Descrição:
O programa chama o método ExibirContatos().
O programa exibe a lista de contatos armazenados na lista contatos.
O programa retorna ao menu principal.
6. Opção: Sair
Ação: O usuário escolhe a opção "4".
Descrição:
O programa chama o método Salvar(), que grava os contatos da lista contatos no arquivo contatos.txt.
O programa encerra a execução.
7. Encerramento
Ação: O programa é encerrado.
Descrição: O controle volta para o usuário, concluindo a execução do programa.
Variáveis Utilizadas
caminhoArquivoContatos: Caminho do arquivo onde os contatos são armazenados.
contatos: Lista de objetos Contato que armazena os contatos.
regexTelefone: Expressão regular usada para validar números de telefone.
nome: Nome do contato inserido pelo usuário.
numeroTelefone: Número de telefone inserido pelo usuário.
indice: Índice do contato a ser removido, escolhido pelo usuário.
Métodos
CarregarContatos(): Carrega os contatos do arquivo para a lista contatos.
Salvar(): Salva os contatos da lista contatos no arquivo.
AdicionarContato(): Adiciona um novo contato à lista contatos após validação do número de telefone.
RemoverContato(): Remove um contato da lista contatos com base no índice fornecido pelo usuário.
ExibirContatos(): Exibe a lista de contatos armazenados na lista contatos.