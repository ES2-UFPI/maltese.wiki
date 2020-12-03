# Design Patterns

## Proxy

O proxy permite que **controlemos o processo de solicitação de recursos**.
Caso haja um **recurso muito pesado** (como a solicitação de lista de itens, imagens ou dados de usuário),
consome-se o recurso pelo menos uma vez, e permite que a aplicação armazene esses recursos em cache.

Isso **permite diminuir a quantidade de requisições** ao site, liberando o consumo de recursos/banda/tráfego do servidor.

## Abstract Factory

Cria-se uma classe responsável para criar determinados tipos de objetos (de maneira abstrata, referenciando interfaces).
Essa classe responsável possui alguns métodos que controlam o processo de criação de objetos, padronizando o mesmo.

## Factory

Cria-se uma classe responsável para criar determinados tipos de objetos.
Essa classe responsável possui alguns métodos que controlam o processo de criação de objetos, padronizando o mesmo.

## Chain of Responsability

O nosso sistema trabalha com fluxos que podem variar ao decorrer do tempo.
Pode-se adicionar etapas, como verificações adicionais tanto do cliente como do fornecedor ou entregador.
A **Chain of Responsability** permite que cada um desses processos sejam isolados e específicos, atendendo ao **príncipio da responsabilidade única**.