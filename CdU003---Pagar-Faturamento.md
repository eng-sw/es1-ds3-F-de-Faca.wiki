# CdU003 - Pagar Faturamento


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|11/09/18|1.0|Versão inicial|Mannu

<img src="http://yuml.me/ifdog/diagram/usecase/[Administrador]-(Pagar faturamento)"/>

**Resumo**: Pagamento de faturamentos para controle de orçamento e dívidas.  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Cliente

## Fluxo Principal de Eventos:
P1. O cliente solicita abrir uma nova receita.  
P2. O sistema apresenta um formulário para ser preenchido. ([RNG001](./regras_mensagens#rng001))  
P3. O cliente preenche o formulário e solicita o cadastro.(A1)   
P4. O sistema salva o formulário e notifica o cliente. ([MSG001](./regras_mensagens#msg001), [MSG002](./regras_mensagens#msg002))

## Fluxo Alternativo:
### A1 Negociar dívida.
A1.1. Caso o faturamento esteja em atraso, o cliente poderá negociar a dívida ao solicitar função ao sistema.  
A1.2. O cliente decide se quer negociar ou não a dívida.  
A1.3. O sistema executa a função selecionada pelo cliente.