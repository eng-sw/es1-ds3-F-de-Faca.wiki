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
P6. O sistema valida os dados informados e salva no banco de dados, fazendo o cadastro de pagamento com os dados do imposto informados também. ([MSG001](./regras_mensagens#msg001))   
P7. O caso de uso se encerra.

## Fluxos Alternativos:

#### A1 Gerar documentação do imposto. 
A1.1. Em P6, O sistema verifica que o contador solicitou gerar documentação do imposto ao marcar a checkbox de Gerar documentação do imposto.    
A1.2. O sistema emite ao contador uma cópia dos dados preenchidos através de uma caixa de texto flutuante. ([MSG005](./regras_mensagens#msg005))   
A1.3. Retorna a P7.
