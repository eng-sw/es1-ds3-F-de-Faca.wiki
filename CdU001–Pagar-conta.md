# CdU001 - Pagar conta


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|24/09/18|1.0|Versão secundária|Emannuelli

<img src="http://yuml.me/ifdog/diagram/usecase/[Cliente]-(Pagar conta)"/>

**Resumo**: Esse caso de uso tem como objetivo o pagamento de contas para controle de orçamento eficiente.  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Cliente
 - *Secundário*: Funcionário

## Fluxo Principal de Eventos:     
P1. O cliente solicita pagar conta.  
P2. O sistema apresenta um formulário para ser preenchido. ([RNG001](./regras_mensagens#rng001))([IV002](./prototipos#iv002))  
P3. O cliente preenche o formulário e retorna ao sistema.([RNG002](./regras_mensagens#rng002))   
P4. O sistema valida os dados e salva no banco de dados. ([MSG002](./regras_mensagens#msg002))     
P5. O sistema redireciona o cliente para a página principal. ([IV001](./prototipos#iv001))  
P6. O sistema notifica um funcionário que um pagamento foi efetuado.  
P7. O funcionário solicita o formulário de cadastrar recebimento.   
P8. O sistema apresenta o formulário ao funcionário. ([RNG008](./regras_mensagens#rng008)) ([IV007](./prototipos#iv007))     
P9. O funcionário preenche e solicita o cadastro do recebimento. ([MSG002](./regras_mensagens#msg002))    
P10. O sistema salva no banco de dados.    
P11. O caso de uso se encerra. 

## Fluxos Alternativos:

#### A1. Negociar divida

A1.1. Em P3, o cliente seleciona a opção de negociar a divida.

A1.2. O sistema apresenta campos para serem preenchidos.([RNG003](./regras_mensagens#rng003))([IV003](./prototipos#iv003))

A1.3. O cliente preenche os campos solicitados.  ([RNG004](./regras_mensagens#rng004))  

A1.4. O sistema valida e apresenta a um funcionário. 

A1.5. O funcionário entra em contato com o cliente e negocia a dívida. ([RNG010](./regras_mensagens#rng010)) 

A1.6. Retorna o cliente a P1.


#### A2. Notificar via email

A2.1. Em P4, o sistema verifica que o campo Email pagador foi preenchido. ([RNG002](./regras_mensagens#rng002)) 

A2.2. O sistema envia email de notificação contendo as informações fiscais. ([MSG004](./regras_mensagens#msg004))

A2.3. Retorna a P5.

## Fluxos de Exceção:

#### E1. Erro no preenchimento

E1.1. Em P5, o sistema verifica que os dados não correspondem a RNG002. ([RNG002](./regras_mensagens#rng002)) 

E1.2. O sistema apresenta uma mensagem na tela. ([MSG001](./regras_mensagens#msg001))

E1.3. Retorna para P4.

#### E2. Dados de pagamento inválidos

E2.1. Em P4, os dados do pagamento não consta no banco. ([RNG011](./regras_mensagens#rng011)) 

E2.2. O sistema notifica um funcionário. ([MSG007](./regras_mensagens#rng007)) 

E2.3. O sistema se o campo Email pagador foi preenchido emite uma notificação por e-mail para o pagador. ([MSG008](./regras_mensagens#rng008)) 

E2.4. O funcionário entra em contato com o pagador. ([RNG010](./regras_mensagens#rng010)) 

E2.5. Retorna para P2.
