# Especificações de Regras de Negócio e Mensagens do Sistema 

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|04/09/18|1.0|Regras de negócio|Luiz H.

## 1. Regras de Negócio
<sub>_Regras de negócio são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional. Elas são definidas através de uma declaração independente que especifica a execução de uma ou mais ações quando determinada condição é satisfeita. Regras de negócio restringem o comportamento do sistema e fazem parte de um ou mais casos de uso._</sub>  

### RNG001  
Em relação ao formulário para cadastro de pagamentos:
- Utiliza a moeda Real para o cadastro.
- O cadastro de um anexo é opcional.
- O valor tem que ser maior que 0.

### RNG002  

Em relação ao formulário para cadastro de recebimentos:
- Utiliza a moeda Real para o cadastro.
- O cadastro de um anexo é opcional.
- O valor tem que ser maior que 0.

***

## 2. Mensagens do Sistema  
<sub>_Mensagens do sistema definem todos os diálogos apresentados na interface com o usuário e podem estar associados a uma ou mais regras de negócio ou casos de uso._</sub>  

### MSG001:  
-Foi cadastrado com o sucesso (Notificação)
### MSG002:  
-Não foi cadastrado com o sucesso (Notificação)


//Mensagem a ser apresentada ao usuário (Selecione **Confirmação, Erro, Notificação ou Alerta.**]  
