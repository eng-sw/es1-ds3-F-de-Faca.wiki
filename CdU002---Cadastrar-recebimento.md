# CdU001 - Cadastrar recebimento


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|08/09/18|1.0|Versão inicial|Mannu

<img src="http://yuml.me/ifdog/diagram/usecase/[User]-(Cadastrar recebimento)"/>

**Resumo**: Cadastro de recebimentos para controle de orçamento e gestão administrativa.  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Cobrador

## Fluxo Principal de Eventos:
P1. O cobrador solicita abrir uma nova receita.  
P2. O sistema apresenta um formulário para ser preenchido. ([RNG001](./regras_mensagens#rng001))  
P3. O cobrador preenche o formulário e solicita o cadastro.   
P4. O sistema salva o formulário e notifica o cobrador. ([MSG001](./regras_mensagens#msg001), [MSG002](./regras_mensagens#msg002))
