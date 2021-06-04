![](https://media.discordapp.net/attachments/813817596683616320/850198950497222676/ClassDiagram1.jpg?width=921&height=587)
**DICIONÁRIO**   
conta_do_cliente- comprador, público-alvo do produto.  
| tabela da conta_do_cliente | definições |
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
<br >
carrinho- carrinho de compras do cliente. Mostra os produtos escolhidos e o preço.  
<br >  
    
|Tabela do carrinho| definições|
|---|---|
|QuantidadeDoProduto| quantidade total de produtos|
|ValorTotal| valor total de tudo|
 <br >
pedido- pedido feito pelo cliente.    
<br >  

|Tabela de pedido| definições|
|---|---|  
|CódigoDoPedido| código do pedido|  
<br >

<br >  
qtd_item - quantidade por item

|tabela de qtd_item| definições|  
|---|---|
|Quantidade| quantidade do produto|
|ValorQuanti| valor (preço unitário x quantidade pedida)|


produto- objeto, no caso de nossa empresa seriam as roupas a serem vendidas.   
<br >  
 
|tabela do produto|definições|
|---|---|
|PreçoPorUnidade| preço do produto por unidade|
|Descrição |descrição do produto|
|NomeDoProduto|nome do produto|  
|CódigoProduto |código do produto|
<br >  

pagamento- tipo de pagamento, valor devido e data. Basicamente informações do pagamento.    
<br >  

|tabela do pagamento|definições|
|---|---|
|TipoDePagamento| Como o pagamento será realizado (cartão, boleto)
|DataDoPagamento| data de quando foi realizada o pagamento|
|ValorDoPagamento|valor do pagamento|
