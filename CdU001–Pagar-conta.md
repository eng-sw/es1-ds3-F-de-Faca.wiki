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
P1. O cliente entra no sistema.       
P2. O sistema apresenta lista de opções disponíveis.       
P3. O cliente solicita pagar conta.  
P4. O sistema apresenta um formulário para ser preenchido. ([RNG001](./regras_mensagens#rng001))  
P5. O cliente preenche o formulário e retorna ao sistema.([RNG002](./regras_mensagens#rng002))  
P6. O sistema valida os dados e salva no banco de dados. ([MSG002](./regras_mensagens#msg002))    
P7. O sistema redireciona o cliente para a página de principal, e notifica um funcionário que um pagamento foi efetuado. ([RNG008](./regras_mensagens#rng008))   
P8. O funcionário solicita o formulário de cadastrar recebimento. ([RNG008](./regras_mensagens#rng008))   
P9. O sistema apresenta o formulário ao funcionário. ([MSG002](./regras_mensagens#msg002))   
P10. O funcionário preenche e solicita o cadastro do recebimento.
P11. O sistema salva no banco de dados.   

## Fluxos Alternativos:

#### A1. Negociar divida

A1.1. Em P4, o cliente seleciona a opção de negociar a divida.

A1.2. O sistema apresenta campos para serem preenchidos.([RNG003](./regras_mensagens#rng003))  

A1.3. O cliente preenche os campos solicitados.  

A1.4. O sistema valida e apresenta a um funcionário. ([RNG004](./regras_mensagens#rng004))  

A1.5. O funcionário entre em contato com o cliente e negocia a dívida.

A1.6. Retorna o cliente P5.


#### A2. Notificar via email

A2.1. Em P11, o sistema verifica se o campo Email pagador foi preenchido. ([RNG002](./regras_mensagens#rng002)) 

A2.2. O sistema envia email de notificação contendo as informações fiscais. ([MSG004](./regras_mensagens#msg004))

A2.3. Retorna a P7.

## Fluxos de Exceção:

#### E1. Erro no preenchimento

E1.1. Em P5, o sistema verifica que os dados não correspondem a RNG002. ([RNG002](./regras_mensagens#rng002)) 

E1.2. O sistema apresenta uma mensagem na tela. ([MSG001](./regras_mensagens#msg001))

E1.3. Retorna para P4.

#### E2. Erro na conexão de rede

E2.1. Em P6, o sistema verifica que não foi possível acessar o banco de dados para salvar os dados preenchidos, pois não há conexão de rede de Internet.

E2.2. O sistema apresenta uma mensagem na tela. ([MSG003](./regras_mensagens#msg003))

E2.3. Retorna para P5.
