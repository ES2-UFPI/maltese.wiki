# Projeto e Arquitetura de Software

## Visão Geral

[[https://github.com/ES2-UFPI/maltese/blob/master/docs/images/maltese-software-architecture-overview.png|alt=maltese-software-architecture-overview]]

Utilizaremos uma arquitetura baseada em camadas de software.

A camada cliente é responsável por interagir com a API do Maltese e realizar as operações relevantes para o lado cliente, como autenticar e realizar pedidos para o sistema.

A camada lógica é responsável por executar todos os processos necessários para atender a camada do cliente.

A camada de Banco de Dados guarda as informações do sistema.

## Detalhamento dos módulos

A **comunicação entre os módulos** são feitas utilizando **JSON**, para aproveitar as facilidades do **JavaScript** e do motor **Node.js**.

### Cliente, Entregador e Fornecedor

São os usuários do programa. Estão na visualização para mostrar quem são os componentes que irão interagir com a API.

### Maltese API

A API permite que dispositivos mobile e web façam chamadas para o sistema e execute certas ações, como autenticar e interagir com o sistema de pedidos e com o sistema de disponibilização de conteúdo.

### Order API (Pedidos)

A API de Pedidos é responsável por receber os pedidos das camadas superiores e encaminhar para o **Motor de Pedidos**, onde ele será devidamente processado. Nesse modelo são feitos algumas verificações simples, antes de repassar o pedido em si.

### Authentication API (Autenticação)

Sistema para autenticação de usuários. Inclui login e cadastro. Comunica-se com a API de Usuários para fazer operações relacionadas com seus cadastros.

### Content API (Conteúdos)

Sistema para mostrar o conteúdo disponível para os usuários da aplicação.
Mostra informações sobre os itens disponíveis para pedido para os clientes.
Mostra informações específicas para o entregador.
Mostra informações sobre o seu ponto comercial na plataforma, incluindo itens disponíveis e pedidos em execução.

### Users API (Usuários)

Sistema para interagir com os dados de usuário na plataforma.
Permite criar, modificar e deletar dados de usuários.

### Order Engine (Motor de Pedidos)

O Motor de Pedidos é um sistema voltado para manipular os pedidos seguindo as regras de negócio.
É isolado da API para gerar uma caixa-preta, permitindo a distribuição desse conteúdo para uma rede distribuída ou para processamento em nuvem.

### Content Engine (Motor de Pedidos)

O Motor de Conteúdo é outro sistema voltado para manipulação do conteúdo.
É também é isolado da API para gerar uma caixa-preta, permitindo a distribuição desse conteúdo para uma rede distribuída ou para processamento em nuvem.
Ele serve para realizar processos de ordenação do conteúdo, baseado em preferências de usuário ou disponibilidade desse.
Faz parte do conteúdo: itens de lojas, lojas, entregadores e qualquer outro item de sistema disponibilizado para escolha do usuário.

### Tracking Engine (Motor de Rastreamento)

O motor de rastreamento é responsável por receber e enviar informações de **geolocalização** e **estado dos pedidos**.
É isolado a parte também para permitir o processamento em outro local, servidor ou serviço.

### Database Engine (Motor de Banco de Dados)

O motor de Banco de Dados é responsável por armazenar os dados da aplicação no Banco de Dados.
Ele comunica-se com a camada de dados, e realiza os devidos procedimentos especificados pelo desenvolvedor, como *logging* ou *replicação*.
A utilização de um motor permite o controle do fluxo de transferência.

### Database (Banco de Dados)

Armazena tudo com relação ao sistema.
Armazena dados de usuários.
Armazena informações dos pedidos.
Armazena logs.
Armazena itens de lojas criados.
Armazena preferências.
Armazena metadados relevantes.


## Diagrama de implantação

[[https://github.com/ES2-UFPI/maltese/blob/master/docs/images/maltese-infrastructure-diagram.png|alt=maltese-infrastructure-diagram]]

O diagrama de implementação acima mostra uma descrição visual da implementação desejada.

O cliente se comunica com os nossos servidores através de requisições emitidas pela aplicação no ambiente Web e Mobile.
O servidor de aplicação está na nuvem, para garantir maior disponibilidade.
O servidor de banco de dados está separado da aplicação, ou seja, você apenas referencia o mesmo, garantindo independência de infraestrutura entre a aplicação e o banco.

A possibilidade de utilização de serviços externos na nuvem está disponível, para cobrir necessidades para features, como por exemplo, sistemas de *logging* ou *Amazon Elastic Search*.