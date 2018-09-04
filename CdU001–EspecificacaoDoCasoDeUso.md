# CdU001 - Especificação do Caso de Uso


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|08/09|1.0|Versão inicial|Luiz H.

<img src="http://yuml.me/ifdog/diagram/usecase/[Ator Primário]-(Caso de Uso)"/>

**Resumo**: Cadastro de Pagamento/Recebimento.  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Admin
 - *Secundário*: Contador

## Fluxo Principal de Eventos:
P1. O ator solicita abrir uma nova receita.
P2. O sistema apresenta um formulário para ser preenchido.   
P3. O ator ator preenche o formulário e envia de volta ao sistema.   
P4. O sistema notifica o usuário que foi cadastrado.

## Fluxos Alternativos:  

<a name="a1"/>    

### A1 Cadastro com sucesso  
A1.1. Sistema envia uma notificação para o contador. 

<a name="a2"/>

### A2. Cadastro sem sucesso.
A2.1. Sistema notifica que não foi cadastrado e envia o formulário para ser preenchido novamente.  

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