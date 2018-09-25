# Especificações de Regras de Negócio e Mensagens do Sistema 

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|24/09/18|2.0|Regras de negócio|Emannuelli.

## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  

### RNG001: Os campos a serem preenchidos são: nome do titular,código da fatura,valor pago, meio de pagamento e Email pagador, sendo o último não obrigatório. O comprovante do pagamento no banco também deverá ser incluído por anexo pelo cliente. Terá uma opção de negociar a dívida caso o documento esteja vencido, sendo opcional.

### RNG002: Os campos: nome do titular e código da fatura deverão ter no  minimo 5 caracteres. O campo Email pagador, caso seja preenchido, deverá possuir o caractere '@' para ser validado. Caso o preenchimento seja diferente, apresenta a MSG001.

### RNG003: Os campos para preenchimento serão: Nome do titular, Email para contato, Código da conta em atraso, Telefone 1 para contato e Telefone 2 para contato.

### RNG004: Os campos Telefone 1 para contato e Telefone 2 para contato deverão possuir no mínimo 8 caracteres numéricos, e o campo Email para contato deverá possuir o caractere '@' para ser validado. Caso contrário apresentar MSG001.

### RNG005: Os campos para preenchimento serão: Informação do pagamento e Informação de abatimentos: Tipo 1, Tipo 2 e Tipo 3. Também haverá  uma checkbox para Gerar documentação do imposto e uma opção para avaliar satisfação com valor do imposto, ambos opcionais.

### RNG006: Todos os campos de informação de abatimentos: Tipo 1, 2 e 3, deverão ter no mínimo 3 caracteres para validação. Caso contrario apresentar MSG001.

### RNG007: O campo de informação do pagamento deverá possuir no mínimo 5 caracteres alfabéticos para sua validação.  

### RNG008: Os campos para preenchimento são: Informação do pagamento, Valor, Tipo de saída do caixa, Autor, Email de notificação, Dia de vencimento mensal, Atraso máximo, Juros ao dia de atraso e Multa de atraso. Os dados de informação de pagamento e autor deverão ter no mínimo 5 caracteres alfabéticos. O Email de notificação deverá ter o caractere '@' para ser validado.

### RNG009: Os campos para preenchimento são: Informação do pagamento, Valor, Nome completo, Email de notificação, Dia de vencimento mensal e  Atraso máximo. Os dados de informação do pagamento e nome completo deverão ter no mínimo 5 caracteres alfabéticos. O Email de notificação deverá ter o caractere '@' para ser validado.

### RNG010: O funcionário primeiramente vai tentar entrar em contato com o cliente via telefone, e caso não atenda, vai emitir o email para o cliente.

### RNG011: O pagamento deve sempre constar no banco.
***

## 2. Mensagens do Sistema  
<sub>_Mensagens do sistema definem todos os diálogos apresentados na interface com o usuário e podem estar associados a uma ou mais regras de negócio ou casos de uso._</sub>  

### MSG001: Dados informados de forma incorreta [ERRO]
### MSG002: Cadastrado com sucesso [SUCESSO]
### MSG003: Sem conexão de internet para salvar dados! [ERRO]
### MSG004: Assunto: Pagamento de conta validado. Conteúdo: O pagamento de titular [Nome do titular] com Código de fatura [Código da fatura] e valor [Valor pago] foi validado. [EMAIL]
### MSG005: Imposto declarado. Informação do pagamento: [Informação do pagamento], Informação de abatimentos: Tipo 1: [Tipo 1], Tipo 2: [Tipo 2] e Tipo 3: [Tipo 3]. [Notificação]
### MSG006: Obrigado(a) por avaliar satisfação com valor do imposto! [Notificação]
### MSG007: Um cliente tentou fazer o pagamento mas o mesmo não consta no banco!Entrar em contato com o mesmo. [Notificação]
### MSG008: O banco não identificou o pagamento! [Notificação]

//Mensagem a ser apresentada ao usuário (Selecione **Confirmação, Erro, Notificação ou Alerta.**]  
