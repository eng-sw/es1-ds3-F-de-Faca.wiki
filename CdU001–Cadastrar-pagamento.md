# CdU001 - Cadastrar pagamento


### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|24/09/18|1.0|Versão secundária|Emannuelli

<img src="http://yuml.me/ifdog/diagram/usecase/[Administrador]-(Cadastrar pagamento)"/>

**Resumo**: Cadastro de pagamentos para controle de orçamento e pagamentos de impostos.  
**Tipo**: Concreto  
**Atores**:  
 - *Primário*: Administrador

## Fluxo Principal de Eventos:
P1. O administrador entra no sistema.
P2. O sistema apresenta lista de pagamentos cadastrados e opção de cadastrar pagamento.
P3. O administrador solicita cadastrar pagamento.  
P4. O sistema apresenta um formulário para ser preenchido. ([RNG001](./regras_mensagens#rng001))  
P5. O administrador preenche o formulário e solicita o cadastro.([RNG002](./regras_mensagens#rng001))  
P6. O sistema valida os dados e salva no banco de dados([MSG002](./regras_mensagens#msg001), [MSG002](./regras_mensagens#msg002))  
P7. O sistema notifica o administrador.
P8. O caso de uso se encerra.

## Fluxos Alternativos:

A1 Editar dados do formulário

A1.1. Em P4, o administrador seleciona o pagamento cadastrado desejado para editar os dados preenchidos anteriormente.

A1.2. O sistema apresenta campos para serem preenchidos.([RNG001](./regras_mensagens#rng001))  

A1.3. O aluno preenche os campos solicitados.([RNG003](./regras_mensagens#rng003))  

A1.4. O sistema valida e salva no banco de dados. ([RNG002](./regras_mensagens#rng002))  

A1.5. Retorna a P5.



A2. Excluir trabalho cadastrado

A2.1. Em P2, o administrador seleciona um pagamento cadastrado para excluir.

A2.2. O sistema verifica se o pagamento selecionado corresponde ao usuário logado.([RNG004](./regras_mensagens#rng004)) 

A2.3. O sistema valida os dados e exclui o pagamento selecionado.([MSG005](./regras_mensagens#msg001), [MSG005]

A2.4. Retorna para P2.



##Fluxos de Exceção:

E1. Erro no preenchimento

E1.1. Em P5, o sistema verifica que os dados não correspondem a RNG002.([RNG002](./regras_mensagens#rng004)) 

E1.2. O sistema apresenta uma mensagem na tela. ([MSG001](./regras_mensagens#msg001), [MSG001]

E1.3. Retorna para P4.

E2. Erro na conexão de rede

E2.1. Em P6, o sistema verifica que não foi possível acessar o banco de dados para salvar os dados preenchidos, pois não há conexão de rede de Internet.

E2.2. O sistema apresenta uma mensagem na tela. ([MSG006](./regras_mensagens#msg006), [MSG006]

E2.3. Retorna para P5.
