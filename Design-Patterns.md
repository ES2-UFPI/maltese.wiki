# Design Patterns

## Proxy

## Abstract Factory

Cria-se uma classe responsável para criar determinados tipos de objetos (de maneira abstrata, referenciados interfaces).
Essa classe responsável possui alguns métodos que controlam o processo de criação de objetos, padronizando o mesmo.

## Factory

Cria-se uma classe responsável para criar determinados tipos de objetos.
Essa classe responsável possui alguns métodos que controlam o processo de criação de objetos, padronizando o mesmo.

## Chain of Responsability

O nosso sistema trabalha com fluxos que podem variar ao decorrer do tempo.
Pode-se adicionar etapas, como verificações adicionais tanto do cliente como do fornecedor ou entregador.
A **Chain of Responsability** permite que cada um desses processos sejam isolados e específicos, atendendo ao **príncipio da responsabilidade única**.