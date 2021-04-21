![](https://media.discordapp.net/attachments/813817596683616320/834031705643024414/ClassDiagram1.jpg?width=766&height=586)
  
**DICIONÁRIO**   
Cliente- comprador, público-alvo do produto.  
| tabela do cliente | definições |
|---|---|
| Login | login do perfil do cliente (login do cliente) |
| Senha | Senha do perfil do cliente (senha do cliente) |
|CPF| Cadastro de pessoa física, serve para comprovar a identidade da pessoa|
|Endereço | endereço de entrega do pedido |
|Nome | nome do cliente|
|Telefone | telefone do cliente para contato|
|E-mail | E-mail do cliente para contato |
|CEP | código de endereçamento postal, Serve para entregas |
|Estado | estado onde será entregue o pedido |
|cidade |cidade onde será entregue o pedido|  
<br >
Transportadora- companhia de transporte de pacotes (ex: SEDEX). enviaria os produto até o cliente. 
<br >  
   
| tabela da transportadora | definições |
|---|---|
|NomeDaTransportadora| nome da transportadora |
|CódigoDeRastreio| código dado pelas empresas de transporte, serve para rastrear a localização do pedido | 
|PegarIdPedido() | Pega o Id do pedido |
<br >
pedido- pedido feito pelo cliente, mostra os produtos escolhidos e o preço.  
<br >  
    
|Tabela do pedido| definições|
|---|---|
|QuantidadeDoProduto| quantidade total de produtos|
|ValorTotal| valor total de tudo|
|SomarValoresDosProdutos()| soma o valor total dos produtos|    

<br >  
qtd_item - quantidade por item

|tabela de pedido| definições|
|---|---|
|Quantidade| quantidade do produto|
|ValorQuanti| valor (preço unitário x quantidade pedida)


produto- objeto, no caso de nossa empresa seriam as roupas a serem vendidas.   
<br >  
 
|tabela do produto|definições|
|---|---|
|PreçoPorUnidade| preço do produto por unidade|
|Descrição |descrição do produto|
|NomeDoProduto|nome do produto|  
<br >  

pagamento- tipo de pagamento, valor devido e data. Basicamente informações do pagamento.    
<br >  

|tabela do pagamento|definições|
|---|---|
|IdDoPagamento|indetificação do pagamento no banco de dados|
|TipoDePagamento| Como o pagamento será realizado (cartão, boleto)
|DataDoPagamento| data de quando foi realizada o pagamento|
|ValorDoPagamento|valor do pagamento|
