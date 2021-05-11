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
| Pré-condições | Cliente decide comprar os itens que estão no carrinho |
| Pós-Condições | Cliente recebe mensagem de pagamento efetuado |
| Pontos de inclusão | nenhum |
| Pontos de exclusão | nenhum |
  
**Fluxo principal**

| Ator | Sistema |
|---|---|
|1.cliente vai até a pagina do carrinho <br >2.cliente clica para comprar <br >3.cliente escolhe método de pagamento (cartão) |4.sistema pede dados do cartão (número do cartão, data <br >de vencimento, nome da pessoa registrada no cartão, código <br >de segurança e dados do cliente como endereço , CEP, número da<br > casa e se é apartamento ou não, estado e cidade)|
|5. cliente confirma pagamento |6.sistema verifica dados fornecidos e envia ao banco para confirmar <br >7.envia mensagem de pagamento efetuado|

**fluxos secundários**  

<br >
fluxo secundário - escolhe boleto - passo 3  
<br >  

| Ator | Sistema |  
|---|---|    
|3. cliente escolhe boleto|4.sistema envia boleto de pagamento|    

<br >
fluxo secundário - dados recusados- passo 5

|Ator | Sistema |
|---|---|
| |6.sistema identifica falha nas informações <br >6. sistema envia uma mensagem de erro ao cliente e pede os dados novamente|