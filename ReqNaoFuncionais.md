# Requisitos Não Funcionais

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
|10/09/18|1.0|------- | Mannu

## Usabilidade  
<sub> _Defina aqui os requisitos de qualidade como a facilidade de uso, facilidade de aprendizagem, padrões de usabilidade e localização._ </sub>  
* RNF001. O sistema irá suportar português e inglês como linguagens principais.
* RNF002. O sistema irá possuir um sistema de login de utilizadores, onde cada utilizador deve identificar-se através de um username e password.


## Confiabilidade
<sub> _Defina aqui como o produto ou sistema se comportará em situações de estresse ou adversas. Defina os níveis de aceitação e como eles serão medidos e avaliados. Tópicos sugeridos são disponibilidade,  frequência de falhas e recuperação._ </sub>  
* RNF003. A disponibilidade do sistema será de 24 horas ao dia, exceto horários de manutenção e feriados.
* RNF004. A cada vez que o sistema apresentar alguma falha, um relatório de erro poderá ser enviado pelo utilizador através de uma caixa de texto flutuante que surgirá na tela no momento do "bug".

## Performance  
<sub> _Defina aqui questões de performance como o tempo de resposta, vazão de informação, capacidade e tempos para iniciação e finalização do sistema._ </sub>  
* RNF00X. O tempo de resposta após autenticação de login não poderá ultrapassar 5 segundos.

## Suportabilidade
<sub> _Defina aqui a suportabilidade e manutenibilidade do sistema como a adaptação e evolução, compatibilidade, configurações e escalabilidade. Inclua também os requisitos referentes a instalação, nível de suporte e manutenção._ </sub>  
* RNF00X. O sistema será implementado com a linguagem HTML, e sua manutenção será feita em horários de manutenção pré definidos com base nos horários menos utilizados do sistema, buscando melhoramento de funções e correções de bugs relatados pelos utilizadores.

## Interfaces com Usuário
<sub> _Defina aqui os requisitos referentes a interface com o usuário. Considere as demandas do cliente quanto ao padrão visual a ser adotado através da definição de estilo, cores, grau de interação, etc._ </sub>  
* RNF00X. O sistema deverá adotar um estilo de cores azul e lilás, com fonte padrão ABNT.

## Padrão de Navegação e Leiaute
<sub> _Defina aqui como as grandes áreas do sistema devem se relacionar e se agrupar._ </sub>  
* RNF00X. O sistema deverá se adaptar ao tamanho da tela, verificando se o dispositivo possui medidas referentes a tela de um Computador, Smartphone ou Tablet.

## Consistência das Interfaces com Usuário
<sub> _Defina aqui como habilitar os usuários a predizer o que irá acontecer através da definição de controle de navegação, tamanhos e formatos das telas, locais para entrada e apresentação de dados, etc._ </sub>  
* RNF00X. O sistema deverá informar de imediato através de uma caixa de texto flutuante, uma resposta obtida de uma ação do usuário, esclarecendo o que foi feito ao interagir com algum setor no sistema.

## Interfaces com Sistemas Externos
<sub> _Defina aqui se existem sistemas externos no qual o sistema em desenvolvimento deve se comunicar. Inclua as restrições entre estes sistemas como o formato em que os dados serão transportados de um para outro, a definição do protocolo de comunicação, etc. Defina aqui a interface que cada sistema irá fornecer (formato de dados)._ </sub>  
* RNF00X. O sistema irá utilizar como forma de comunicação o banco de dados SQL Server.

## Interfaces de Hardware
<sub> _Defina aqui se existe alguma interface de hardware necessária para o sistema, incluindo a estrutura lógica local, endereços físicos, comportamento esperado, etc._ </sub>  
* RNF00X. É necessário para o sistema um teclado alfanumérico para o preenchimento dos dados no login.

## Interfaces de Comunicação
<sub> _Descreva aqui qualquer interface de comunicação com outros sistemas como LAN (Local Area Network), dispositivos de serviços remotos, etc._ </sub>  
* RNF00X. O sistema deverá apresentar modo offline para os utilizadores em sua página de dados.

## Licenciamento
<sub> _Defina aqui as condições de licenciamento e distribuição do sistema ou outras restrições que o software deva exibir._ </sub>  
* RNF00X. O sistema será disponibilizado para todas as pessoas que fizerem o cadastro.

## Legal
<sub> _Defina aqui todas as restrições legais, garantias, declarações de propriedades e patentes, marcas registradas, logos ou questões de adequações que o software deve possuir._ </sub>  
* RNF00X. Todo e qualquer logo apresentado no sistema, deverá apresentar um certificado de marca registrada ao ser selecionado.

## Padrões
<sub> _Defina aqui os padrões e referências  aplicáveis ao sistema em desenvolvimento. Por exemplo, defina aqui as restrições legais (legislação trabalhista, por exemplo), regulatórias, padrões da indústria para usabilidade, interoperabilidade, internacionalização, operacionalização, instruções normativas, etc._ </sub>  
* RNF00X. O sistema terá padrão de cadastro por indústria para usabilidade em empresas, com a referência de autenticidade localizada em uma seção da página inicial.

## Documentação do sistema
<sub> _Defina aqui os requisitos para a documentação online do sistema, sistemas de ajuda e sobre o sistema, novidades, etc. Defina o que é esperado de documentação e quem será responsável por cria-la._ </sub>  
* RNF00X. O sistema terá como responsável de sua documentação o admin, que poderá compartilhar novidades ou sistemas de ajuda para novos usuários, assim como a documentação original de uso e acordo ao usar o sistema.
