# CdU004 - Declarar imposto

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|11/09/18|1.0|Versão inicial|Luiz H.

<img src="http://yuml.me/ifdog/diagram/usecase/[Contador]-(Negociar dívida)"/>

**Resumo**: Declaração de imposto sobre o pagamento efetuado para controle de orçamento.  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Contador

## Fluxo Principal de Eventos:
P1. O contador solicita abrir uma nova receita de declaração.  
P2. O sistema apresenta um formulário para ser preenchido. ([RNG001](./regras_mensagens#rng001))  
P3. O contador preenche o formulário e solicita o cadastro do pagamento e do imposto declarado.    
P4. O sistema salva o formulário. ([MSG001](./regras_mensagens#msg001), [MSG002](./regras_mensagens#msg002))  
P5. Se for necessário enviar para o governo regulador local algum documento, o cliente pode gerar documentos a serem impressos.