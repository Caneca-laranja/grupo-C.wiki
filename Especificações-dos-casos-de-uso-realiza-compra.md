------------------------------------
especificação do caso de uso- Realiza compra
----------------------  

<br >

| data | versão | descrição | autor |
|---|---|---|---|
| 25/03 | 1.0 | especificação de cenário | Karina Yukie Hashimoto |
| 18/03 | 1.1 | especificação de cenário | Karina Yukie Hashimoto |

<br > <br >
**Objetivo do documento**  

Este documento identifica e descreve os requisitos do projeto do grupo C.
 
<br > <br >

**Definições**  
-Carrinho (ou carrinho de compras)  
local que guarda os produtos que o cliente escolheu (marcou), eles então poderão ser comprados todos juntos no final.  

<br >

|  |  |
|---|---|
| Nome | Cliente realiza compra |
| Atores | Cliente |
| Resumo | cliente efetua compra e pagamento dos itens que estão no carrinho |
| Complexidade | Média |
| Regras de negócio | RN1 - Toda a compra feita pelo cliente passa pelo carrinho de compras <br > RN2- O cliente deve estar usando a conta dele|
| Pré-condições | Cliente está na página do carrinho e decide comprar |
| Pós-Condições | Cliente recebe mensagem de pagamento efetuado |
| Pontos de inclusão | nenhum |
| Pontos de exclusão | nenhum |
  
**Fluxo principal**

| Ator | Sistema |
|---|---|
|1.cliente clica para efetuar compra| 2.sistema mostra página de compra|
|3.cliente escolhe método de pagamento(cartão) e marca checkbox|4.sistema pede dados do cartão (número do cartão, data <br >de vencimento, nome da pessoa registrada no cartão, código <br >de segurança e dados do cliente como endereço , CEP, número da<br > casa e se é apartamento ou não, estado e cidade)|
|5. cliente preenche o formulário e confirma pagamento |6.sistema verifica dados fornecidos e envia ao banco para confirmar e envia mensagem de pagamento efetuado|

**fluxos secundários**  

<br >
fluxo secundário - escolhe boleto - passo 3
<br >  

| Ator | Sistema |  
|---|---|    
|3. cliente escolhe boleto|4.sistema envia boleto de pagamento|    

<br >
fluxo secundário - checkbox não marcada- passo 3  

| Ator | Sistema |    
|---|---|    
|3. cliente não marca checkbox | 4. sistema pede para assinalar checkbox|    

  
<br >
fluxo secundário - dados recusados- passo 6

|Ator | Sistema |
|---|---|
| |6.sistema identifica falha nas informações e envia uma mensagem de erro ao cliente e pede os dados novamente|