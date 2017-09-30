# Casos de Uso Completo

## 1. Realização de compra

**Ator Principal** - Usuário;

**Interessados e Interesses** - Usuário, compra de livros;

**Pré-condições** - Produto estar disponível;

**Garantia de sucesso** - Geração do boleto após a compra;

**Cenário de sucesso principal** - O usuário  recebe os dados da compra ao finaliza-la;

**Extensões** - Produto ficar indisponível durante o processo da compra;

O usuário deverá procurar pelo produto desejado no campo de busca, e será redirecionado para a página do livro, onde encontrará os detalhes do produto desejado.

Usuário seleciona o produto desejado na lista de produtos disponíveis, clicando no botão ADICIONAR AO CARRINHO em destaque na interface.

Logo após, o produto é adicionado no carro de compras que pode ser acessado livremente pelo usuário na interface. Na aba do carrinho de compras, o usuário selecionará a opção concluir compras. É necessário a confirmação do usuário sobre o formato do produto, que será versão física ou digital.

No caso do usuário optar pela versão física, será necessário informar os detalhes do local de entrega. No caso da versão digital, o usuário deverá efetuar o login antes da confirmação da compra.

Logo após, o item será removido da lista de produtos disponíveis e a compra será concluída, gerando um boleto online onde listará os detalhes da compra.
      
   
## 2. Locação

**Ator Principal** - Usuário;

**Interessados e Interesses** - Usuário, aloca livros;

**Pré-condições** - Produto estar disponível;

**Garantia de sucesso** - Geração do boleto após alocá-lo;

**Extensões**

a)Produto ficar indisponível durante o processo de alocação;

1.Nesse caso o cliente deve aguardar até que o estoque do produto seja reabastecido;

b)Risco de queda do servidor, por conta do alto fluxo de usuários;

2.O sistema irá fornecer uma mensagem de sobrecarga e irá reiniciar, sendo que a operação de alocação do usuário será salva;

c)O usuário  recebe os dados da confirmação de alocação ao finaliza-la;

**Cenário de Sucesso Principal**
 
1.Usuário seleciona o produto desejado na lista de produtos disponíveis, clicando no botão LOCAR em destaque na interface.

2.Logo após, o produto é adicionado na aba locação que pode ser acessado livremente pelo usuário. Na aba locação, o usuário recebera as informações de locação de livros, tais como preço e tempo disponível, e deverá concluir o processo na mesma aba.
 
3.O item será removido da lista de produtos disponíveis e a locação será finalizada. O usuário então receberá os dados da locação.

**Lista de Variantes**

1.O usuário pode dar como entrada nome do livro para busca, e a entrada de dados bancária no fechamento da alocação; 

# Casos de Uso Resumidos

1.Verificar Disponibilidade**

O usuário deverá procurar pelo item desejado na aba de produtos. Caso o produto não esteja disponível, então o usuário receberá um aviso que este encontra-se em falta.