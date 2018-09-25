# Especificações de Regras de Negócio e Mensagens do Sistema 

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|24/09/18|2.0|Regras de negócio|Emannuelli.

## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  

### RNG001: Os campos a serem preenchidos são: nome do titular,código da fatura,valor pago, meio de pagamento e Email pagador, sendo o último não obrigatório. O comprovante do pagamento no banco também deverá ser incluído por anexo.

### RNG002: Os campos: nome do titular e código da fatura deverão ter no  minimo 5 caracteres. Caso o preenchimento seja diferente, apresenta a MSG001.

### RNG003: Os dados deverão ter modificações em relação à versão anterior. Caso contrário, apresenta a MSG003.

### RNG004: Para a exclusão de um pagamento, os dados de nome completo no cadastro do pagamento devem ser iguais ao dados de nome completo na conta atual. Caso contrário apresentar MSG004.

***

## 2. Mensagens do Sistema  
<sub>_Mensagens do sistema definem todos os diálogos apresentados na interface com o usuário e podem estar associados a uma ou mais regras de negócio ou casos de uso._</sub>  

### MSG001: Dados informados de forma incorreta [ERRO]
### MSG002: Cadastrado com sucesso [SUCESSO]
### MSG003: Dados iguais à versão anterior![ERRO]
### MSG004: Exclusão impossível! [ERRO]
### MSG005: Excluído![SUCESSO]
### MSG006: Sem conexão de internet para salvar dados! [ERRO]
//Mensagem a ser apresentada ao usuário (Selecione **Confirmação, Erro, Notificação ou Alerta.**]  
