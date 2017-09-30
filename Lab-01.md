[llala](https://github.com/Yurikamagoe/Labs/wiki)

# 1-Fase de Concepção(Informações básicas)
>
## Integrantes do grupo:
1.  **Elton Rodrigues** - Analise de requisitos, programação e integração
* Idade: 21 anos
* 4° período do curso de Ciências da Computação
* programação em Java e C
* experiência no mercado de trabalho na área de vendas
***
2. **Lucas Levi** - Analise de requisitos, programação e integração
* Idade: 19 anos
* 4° período do curso de Ciências da Computação
* programação em Java, C e PHP
* programação web
***
3. **Thalysson Silveira** - Analise de requisitos, programação e integração
* Idade: 20 anos
* 4° período do curso de Ciências da Computação
* programação em Java e C
* experiência de trabalho na área de informatica e experiência jurídica
***
4. **Yuri Kamagoe** - Analise de requisitos, programação e integração
* Idade: 20 anos
* 4° período do curso de Ciências da Computação
* programação em Java e C
* experiência em docência matemática

## Cliente
Biblioteca Soul Society, que requisitou serviços para a criação de uma aplicação que gerencie reservas e compras de livros em geral.

## Usuário
Público em geral que deseja comprar e reservar livros da biblioteca Soul Society, com idade variada.

## Visão de Negócio

A aplicação ajudará o gerenciamento de vendas e reservas de livros da biblioteca Soul Society, como também facilitará o acesso e compra para os usuários. A aplicação será desenvolvida para web e aplicativo para o windows.
A aplicação contará com uma interface com recursos tais como: Consultar o acervo da biblioteca, opções de pesquisa avançado, reservar e comprar livros online, verificar disponibilidade de livros em estoque, verificar informações de autor e datas de lançamento. 

## Restrições: 
* Geográfica - Apenas para usuários da localidade da biblioteca Soul Society.

## Glossário

## Lista de Riscos
* Atraso do projeto por indisponibilidade de algum integrante que desempenha alguma tarefa específica. 

## Casos de Uso

* Completo

**1.Realização de compra**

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
      
   
**2. Locação**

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



**3.Verificar Disponibilidade**

O usuário deverá procurar pelo item desejado na aba de produtos. Caso o produto não esteja disponível, então o usuário receberá um aviso que este encontra-se em falta.

## Modelos de Domínio
**Lista de Categorias**

**1.Transações de Negócio**
*- Compra, aluguel.*


**2.Transações de linhas de item**
*- Livro*

**3.Produtos ou serviços relacionados com transação ou com linha de item de transação** 
*- Livros.*


**4.Local da transação** 
*- Internet, loja.* 


**5.Papéis de pessoas ou organizações relacionadas à transação; atores no caso de uso**
*- Cliente, loja.*


**6.Eventos notáveis, cuja hora e local geralmente precisam ser lembrados**
*- Compra, locação*


**7.Objetos físicos**
*- Livro.*

**8.Descrição de coisas**
*- Detalhes do livro, detalhes da locação, detalhes da compra.*

**9.Catálogos**
*- Catálogo de compra, catálogo de locação.*


**10.Contêiner de coisas**
*- Carrinho de compras*


**11.Outros sistemas colaboradores**
*- Autorização de pagamento, operador do cartão* 


**12.Registro de finanças**
*- Nota fiscal eletrônica, recibo*







## Cronograma
* Interação 1 - Conceitos Básicos(06/09/2017) - (11/10/2017)
* Interação 2 - Mais Padrões(12/10/2017) - (15/11/2017)
* Interação 3 - Tópicos Intermediários(16/11/2017) - (15/12/2017) > Olhar a data de término da disciplina