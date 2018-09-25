# CdU002 - Declarar imposto

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|11/09/18|1.0|Versão inicial|Luiz H.
|25/09/18|2.0|Versão secundária|Emannuelli

<img src="http://yuml.me/ifdog/diagram/usecase/[Contador]-(Declarar imposto)"/>

**Resumo**: Esse caso de uso tem como objetivo a declaração de imposto sobre o pagamento efetuado para controle de orçamento.  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Contador

## Fluxo Principal de Eventos:
P1. O contador entra no sistema.     
P2. O sistema apresenta lista de opções disponíveis.    
P3. O contador solicita declarar imposto.    
P4. O sistema apresenta um formulário para ser preenchido. ([RNG005](./regras_mensagens#rng005))   
P5. O contador preenche o formulário e solicita o cadastro do pagamento do imposto.     
P6. O sistema valida os dados e salva no banco de dados. ([MSG002](./regras_mensagens#msg002))    
P7. O sistema redireciona o cliente para a página de cadastrar pagamento e apresenta formulário para preenchimento.([RNG009](./regras_mensagens#rng009))   
P8. O cliente preenche os dados requeridos. ([RNG009](./regras_mensagens#rng009))      
P9. O sistema valida os dados e salva no banco de dados. ([MSG002](./regras_mensagens#msg002))    
P10. O caso de uso se encerra.

## Fluxos Alternativos:

#### A1. Gerar documentação do imposto. 
A1.1. Em P6, O sistema verifica que o contador solicitou gerar documentação do imposto ao marcar a checkbox de Gerar documentação do imposto.    
A1.2. O sistema emite ao contador uma cópia dos dados preenchidos através de uma caixa de texto flutuante. ([MSG005](./regras_mensagens#msg005))   
A1.3. Retorna a P7.

#### A2. Avaliar satisfação com valor do imposto
A2.1. Em P6, O sistema verifica que o contador avaliou satisfação com valor do imposto.    
A2.2. O sistema apresenta na tela uma mensagem. ([MSG006](./regras_mensagens#msg006))   
A2.3. Retorna a P7.

## Fluxos de Exceção:

#### E1. Falha de validação no preenchimento de dados.
E1.1. Em P5, o sistema verifica que um ou mais campos de preenchimento estão incorretos. ([RNG006](./regras_mensagens#rng006))     
E1.2. O sistema apresenta uma mensagem na tela. ([MSG001](./regras_mensagens#msg001))    
E1.3. Retorna para P4.    

#### E2. Falha na informação do pagamento
E2.1. Em P5, O sistema verifica invalidação do campo de informação do pagamento. ([RNG007](./regras_mensagens#rng007))  
E2.2. O sistema apresenta uma mensagem na tela. ([MSG001](./regras_mensagens#msg001))   
E2.3. Retorna para P4.
