# CdU003 - Declarar imposto

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|11/09/18|1.0|Versão inicial|Luiz H.

<img src="http://yuml.me/ifdog/diagram/usecase/[Contador]-(Negociar dívida)-->(Cadastrar pagamento)"/>

**Resumo**: Cadastro de pagamentos para controle de orçamento e pagamentos de impostos.  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Administrador

## Fluxo Principal de Eventos:
P1. O administrador solicita abrir uma nova receita.  
P2. O sistema apresenta um formulário para ser preenchido. ([RNG001](./regras_mensagens#rng001))  
P3. O administrador preenche o formulário e solicita o cadastro.   
P4. O sistema salva o formulário e notifica o administrador. ([MSG001](./regras_mensagens#msg001), [MSG002](./regras_mensagens#msg002))  
