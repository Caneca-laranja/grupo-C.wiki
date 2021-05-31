**Especificação do caso de uso - emite nota fiscal**

<br> 

| Data | Descrição | Autor | 
|-----| --------- | --------- |
|25/03|	Especificação de cenário| Gabriela Lopes Francisco |
<br>

**Objetivo do documento** <br>
Este documento identifica e descreve os requisitos do projeto do grupo C. 

<br>

|  |  |
|---|---|
| Nome | Emite nota fiscal |
| **Ator** | Loja |
| **Resumo** | A loja emite a nota fiscal do pedido realizado pelo cliente |
| **Complexidade** | Baixa |
| **Pré-condições** | Separar o pedido do cliente |
| **Pós-Condições** | Enviar encomenda para a transportadora |
<br>

**Fluxo principal**
| Sistema | Loja |
|-----|-----|  
|1- Sistema verifica quais são os produtos do pedido|4- A loja verifica os produtos que foram separados|	
|2- Sistema verifica se o pagamento do pedido foi confirmado|5- A loja emite a nota fiscal com todos os produtos |
|3- O sistema separa o pedido |6- A loja envia a nota fiscal para o cliente por e-mail|