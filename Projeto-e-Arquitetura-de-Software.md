# Projeto e Arquitetura de Software

## Visão Geral

[[https://github.com/ES2-UFPI/maltese/blob/master/docs/images/maltese-software-architecture-overview.png|alt=maltese-software-architecture-overview]]

Utilizaremos uma arquitetura baseada em camadas de software.

A camada cliente é responsável por interagir com a API do Maltese e realizar as operações relevantes para o lado cliente, como autenticar e realizar pedidos para o sistema.

A camada lógica é responsável por executar todos os processos necessários para atender a camada do cliente.

A camada de Banco de Dados é responsável por gerenciar o sistema de Banco de Dados.

## Detalhamento dos módulos

### Cliente, Entregador e Fornecedor

São os usuários do programa. Estão na visualização para mostrar quem são os componentes que irão interagir com a API.

### Maltese API

A API permite que dispositivos mobile e web façam chamadas para o sistema e execute certas ações, como autenticar e interagir com o sistema de pedidos e com o sistema de disponibilização de conteúdo.

## Diagrama de implantação

