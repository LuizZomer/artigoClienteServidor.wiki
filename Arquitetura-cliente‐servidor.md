# Arquitetura cliente-servidor 

#### 1 INTRODUÇÃO

A arquitetura cliente-servidor é um modelo amplamente adotado no desenvolvimento de aplicações e sistemas distribuídos, sendo fundamental para o funcionamento de serviços de rede modernos, como sites, bancos de dados e aplicativos corporativos. De acordo com Fileto (2006), esse modelo organiza o software em dois componentes principais: Existe o servidor q é responsavel por executarem a tarefa solicitada e enviar uma resposta ao cliente. E o Cliente que solicita um serviço por meio de uma mensagem ao servidor, esperam assim a resposta dele, mas estando livre para executar outras tarefas neste tempo. O artigo do site Awari, publicado em 2023, diz que a divisão clara entre cliente e servidor proporciona vantagens significativas, como escalabilidade e facilidade de manutenção, mas também apresenta desafios em termos de latência e confiabilidade de rede (Souza, 2024).

#### 2 DESENVOLVIMENTO

#### 2.1 DEFINIÇÃO DE ARQUITETURA CLIENTE-SERVIDOR

De acordo com Souza (2024), a arquitetura cliente-servidor é um modelo que divide as aplicações em dois componentes principais: o cliente e o servidor, onde o cliente é a aplicação que o usuário interage diretamente, sendo responsável por apresentar a interface do usuário e coletar entradas para enviar ao servidor, e o servidor é a aplicação que recebe e processa as solicitações do cliente, gerenciando os dados, executando a lógica de negócios e retornando as respostas apropriadas ao cliente.

#### 2.2 CARACTERÍSTICAS PRINCIPAIS

#### 2.2.1 Escalabilidade

Como mencionado por Souza (2024), a arquitetura cliente-servidor é altamente escalável. Podem haver servidores adicionais para lidar com aumentos na carga de trabalho e oferecem soluções para escalar conforme a demanda.

#### 2.2.2 Flexibilidade

É possível entender, de acordo com o artigo do site Awari, publicado em 2023, que a divisão em camadas facilita a manutenção do sistema, uma vez que cada camada possui responsabilidades bem definidas.

#### 2.2.3 Vantagens e desvantagens

De acordo com Souza (2024) entre as principais vantagens estão a manutenção simplificada e escalabilidade. A divisão clara entre cliente-servidor permite um desenvolvimento e atualização independente, o que ajuda facilitando a manutenção. Esta arquitetura também apresenta alguns desafios como latência e confiabilidade da rede.
A dependência da conectividade de rede pode ser um ponto de falha. Portanto, é essencial projetar sistemas que possam lidar com esses desafios. (SOUZA, 2024)

#### 2.2.4 Segurança

De acordo com Souza (2024) é extremamente importante usar um protocolo seguro como o https para criptografar a comunicação e impossibilitar a interceptação de terceiros, além de utilizar algum mecanismo de autenticação para controlar que apenas usuários autorizados consigam acessar partes do servidor, como por exemplo tokens ou autenticação multi-fator.


#### 2.2.5 Limitações

De acordo com Souza (2024) alguns desafios que está arquitetura enfrenta é a confiabilidade de rede e latência, como se comunicam através da rede pode haver atrasos.


#### 3 CONCLUSÃO

Podemos concluir que arquitetura Cliente-Servidor é um modelo amplamente utilizado em sites, com dois componentes principais, o cliente e o servidor, esta arquitetura é altamente escalável, tem camadas bem definidas, possui algumas vantagens como manutenção simplificada, com uma divisão clara facilita a manutenção, mas também possui desvantavens como ter um ponto de falha e limitações por depender da rede como latência e confiabilidade de rede. Para a parte de segurança da aplicação é de extrema importancia usar um protocolo seguro e autenticação. 	

#### 4 REFERÊNCIAS BIBLIOGRÁFICAS

Arquitetura de Software Cliente-Servidor: Estrutura e Interação entre os Componentes. Awari, 2023. Disponível em https://awari.com.br/arquitetura-de-software-cliente-servidor-estrutura-e-interacao-entre-os-componentes/?utm_source=blog&utm_campaign=projeto+blog&utm_medium=Arquitetura%20de%20Software%20Cliente-Servidor:%20Estrutura%20e%20Intera%C3%A7%C3%A3o%20entre%20os%20Componentes%23:~:text=Flexibilidade%3A%20A%20arquitetura%20cliente-servidor,camada%20possui%20responsabilidades%20bem%20definidas. Acesso em: 25 out. 2024.

SOUZA, Ana Júlia. Arquitetura Cliente-Servidor. Disponível em:
https://blog.grancursosonline.com.br/arquitetura-cliente-servidor/. Acesso em: 25 out. 2024.

FILETO, Renato. Sistemas Cliente-Servidor. 2006. Disponível em: https://www.inf.ufsc.br/~r.fileto/Disciplinas/BD-Avancado/Aulas/03-ClienteServidor.pdf. Acesso em: 26 out. 2024.