# CdU001 - Cadastrar pagamento


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|08/09/18|1.0|Versão inicial|Luiz H.

<img src="http://yuml.me/ifdog/diagram/usecase/[Administrador]-(Cadastrar pagamento)"/>

**Resumo**: Cadastro de pagamentos para controle de de orçamento e pagamentos de impostos.  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Administrador

## Fluxo Principal de Eventos:
P1. O administrador solicita abrir uma nova receita.  
P2. O sistema apresenta um formulário para ser preenchido. ([RNG001](./regras_mensagens#rng001))  
P3. O administrador preenche o formulário e solicita o cadastro.   
P4. O sistema salva o formulário e notifica o administrador. ([MSG001](./regras_mensagens#msg001), [MSG002](./regras_mensagens#msg002))  


**Resumo**: resumo do caso de uso.  
**Tipo**: Concreto / Abstrato  
**Atores**:  
 - *Primário*: Definir o ator primário  
 - *Secundário*: Definir o(s) ator(es) secundário(s), se houver  

## Fluxo Principal de Eventos:
P1. O ator solicita alguma coisa.  
P2. O sistema apresenta as opções de consulta e alteração. ([IV001](./prototipos#iv001), [RNG001](./regras_mensagens#rng001), [MSG001](./regras_mensagens#msg001) )   
P3. O ator escolhe a opção de consulta. ([A1](#a1))   
P4. ...

## Fluxos Alternativos:  

<a name="a1"/>    

### A1 Título do Fluxo  
A1.1. Passo do fluxo alternativo.  
A1.2. Passo do fluxo alternativo.  
A1.3. Passo do fluxo alternativo.  

<a name="a2"/>

### A2. Título do fluxo.
A2.1. Passo do fluxo alternativo.  
A2.2. Passo do fluxo alternativo.  
A2.3. Passo do fluxo alternativo.  

## Fluxos de Exceção:  

<a name="e1"/>

### E1. Título do fluxo.  
E1.1. Passo do fluxo.  
E1.2. Passo do fluxo.  
E1.3. Passo do fluxo.  