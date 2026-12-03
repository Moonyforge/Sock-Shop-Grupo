# Arquitetura e Análise dos Microsserviços — Sock Shop

**Responsável:** Jefferson de Souza Barreto  
**Disciplina:** Arquitetura de Software  
**Professor:** Renato Leite  
**Semestre:** 2026.2

## 1. Introdução

A Sock Shop é uma aplicação que simula uma loja virtual de meias, utilizando uma arquitetura baseada em microsserviços.

Cada serviço possui uma responsabilidade específica, permitindo a separação das funcionalidades, a manutenção independente e a comunicação entre os componentes da aplicação.

## 2. Identificação dos microsserviços

| Microsserviço | Responsabilidade |
|---|---|
| Front-end | Interface de interação com o usuário. |
| Catalogue | Consulta e apresentação dos produtos. |
| User | Cadastro, autenticação e informações dos clientes. |
| Carts | Gerenciamento do carrinho de compras. |
| Orders | Criação e gerenciamento dos pedidos. |
| Payment | Simulação da autorização de pagamentos. |
| Shipping | Solicitação de envio dos pedidos. |
| Queue-master | Processamento das mensagens da fila. |

O RabbitMQ atua como intermediário de mensagens, permitindo a comunicação assíncrona.

## 3. Bancos de dados e armazenamento

| Componente | Tecnologia | Finalidade |
|---|---|---|
| Catalogue-db | MySQL | Armazenamento dos produtos. |
| User-db | MongoDB | Informações dos usuários. |
| Carts-db | MongoDB | Dados dos carrinhos. |
| Orders-db | MongoDB | Registro dos pedidos. |
| Session-db | Redis | Sessões do front-end na configuração Kubernetes. |

Na configuração original do Kubernetes, são utilizados volumes temporários do tipo emptyDir em memória para diretórios como /tmp.

No Docker Compose original, também existem montagens temporárias tmpfs e uma montagem do socket Docker para o Queue-master.

Não há volumes persistentes explicitamente configurados para os bancos nesses manifestos de referência. A persistência definitiva deverá ser definida conforme a infraestrutura implantada.

## 4. Comunicação entre os serviços

A aplicação utiliza:

- APIs REST para comunicação síncrona.
- HTTP para requisições entre microsserviços.
- JSON para troca de informações.
- AMQP e RabbitMQ para mensageria assíncrona.
- TCP para conexões com os bancos de dados.

### Principais operações

| Operação | Serviço |
|---|---|
| GET /catalogue | Catalogue |
| POST /orders | Orders |
| POST /paymentAuth | Payment |
| POST /shipping | Shipping |

A comunicação interna permite que os serviços executem suas responsabilidades de maneira independente.

## 5. Microsserviços selecionados

Para o acompanhamento do fluxo de compra, são propostos três microsserviços:

- Orders: recebe e coordena o pedido.
- Payment: verifica a autorização do pagamento.
- Shipping: solicita o envio após a autorização.

A escolha permite acompanhar uma mesma operação em diferentes etapas e identificar possíveis falhas.

A seleção deverá ser validada com o responsável pela instrumentação.

## 6. Fluxo de uma operação de compra

1. O cliente acessa a loja.
2. Consulta os produtos disponíveis.
3. Adiciona produtos ao carrinho.
4. Solicita a finalização da compra.
5. O Orders consulta os dados necessários e calcula o total.
6. O Payment verifica a autorização do pagamento.
7. Caso autorizado, o Orders solicita o envio ao Shipping.
8. O Shipping encaminha informações para a fila RabbitMQ.
9. O Queue-master processa as mensagens.
10. O Orders registra o pedido após receber a resposta do Shipping.

Caso o pagamento seja recusado, o fluxo não prossegue para o envio.

## 7. Diagrama inicial da arquitetura

```mermaid
flowchart TD
    A[Cliente] --> B[Front-end]
    B --> C[Catalogue]
    B --> D[User]
    B --> E[Carts]
    B --> F[Orders]

    C --> CDB[(MySQL)]
    D --> DDB[(MongoDB User)]
    E --> EDB[(MongoDB Carts)]
    F --> FDB[(MongoDB Orders)]

    B --> R[(Redis - Kubernetes)]
    F --> D
    F --> E
    F --> G[Payment]
    F --> H[Shipping]
    H --> I[RabbitMQ]
    I --> J[Queue-master]
```

O diagrama representa os principais componentes da arquitetura original, incluindo processamento, armazenamento e comunicação.

## 8. Diagrama do fluxo de compra

```mermaid
sequenceDiagram
    actor Cliente
    participant Front as Front-end
    participant O as Orders
    participant U as User
    participant C as Carts
    participant P as Payment
    participant S as Shipping
    participant DB as Orders-db

    Cliente->>Front: Finalizar compra
    Front->>O: Criar pedido
    O->>U: Consultar cliente
    O->>C: Consultar itens
    O->>P: Autorizar pagamento
    P-->>O: Resultado

    alt Pagamento autorizado
        O->>S: Solicitar envio
        S-->>O: Dados do envio
        O->>DB: Salvar pedido
        O-->>Front: Pedido criado
        Front-->>Cliente: Confirmacao
    else Pagamento recusado
        O-->>Front: Erro no pagamento
        Front-->>Cliente: Compra recusada
    end
```

## 9. Propagação do correlation_id

O correlation_id é um identificador utilizado para relacionar os registros de uma mesma operação entre diferentes microsserviços.

A proposta consiste em:

1. Gerar um UUID no início da operação, caso ainda não exista um identificador.
2. Encaminhar o identificador no cabeçalho HTTP X-Correlation-ID.
3. Preservar o mesmo identificador no Orders, Payment e Shipping.
4. Registrar o correlation_id nos logs estruturados.
5. Encaminhar os logs para o Amazon CloudWatch Logs.
6. Consultar os eventos utilizando o identificador da operação.

Caso a instrumentação seja estendida ao RabbitMQ, o identificador deverá ser propagado também nos metadados das mensagens.

A implementação deverá ser alinhada com Caique, responsável pela instrumentação.

### Exemplo ilustrativo de log

```json
{
  "timestamp": "2026-12-02T21:30:00-03:00",
  "service": "orders",
  "level": "INFO",
  "ip": "192.0.2.10",
  "correlation_id": "550e8400-e29b-41d4-a716-446655440000",
  "message": "Pedido recebido"
}
```

O exemplo demonstra o formato esperado e não representa um registro real de execução.

Informações sensíveis, senhas e dados de cartão não devem ser registrados nos logs.

## 10. Arquitetura proposta na AWS

```mermaid
flowchart TD
    A[Usuario] --> B

    subgraph AWS[AWS Academy - Arquitetura proposta]
        B[Front-end]
        B --> CAT[Catalogue]
        B --> U[User]
        B --> C[Carts]
        B --> O[Orders]
        O --> U
        O --> C
        O --> P[Payment]
        O --> S[Shipping]

        CAT --> D1[(MySQL)]
        U --> D2[(MongoDB User)]
        C --> D3[(MongoDB Carts)]
        O --> D4[(MongoDB Orders)]

        S --> R[RabbitMQ]
        R --> Q[Queue-master]

        O -. Logs JSON .-> CW[Amazon CloudWatch Logs]
        P -. Logs JSON .-> CW
        S -. Logs JSON .-> CW

        CW --> LI[CloudWatch Logs Insights]
        CW --> M[Filtros de metricas]
        M --> DASH[CloudWatch Dashboard]
    end
```

A arquitetura proposta mantém os microsserviços separados e adiciona uma camada de observabilidade para acompanhamento das operações.

Este diagrama é preliminar. A versão definitiva deverá representar os recursos de processamento, rede, armazenamento e coleta de logs efetivamente implantados por Luan na AWS Academy.

## 11. Classificação dos componentes

| Categoria | Componentes |
|---|---|
| Processamento | Front-end, Catalogue, User, Carts, Orders, Payment, Shipping e Queue-master. |
| Dados | MySQL, MongoDB e Redis, conforme a configuração. |
| Conexão | HTTP, APIs REST, TCP, AMQP e RabbitMQ. |
| Observabilidade proposta | CloudWatch Logs, Logs Insights e Dashboard. |

## 12. Justificativas arquiteturais

### Decisão 1 — Separação dos microsserviços

A manutenção da arquitetura de microsserviços permite dividir a aplicação em componentes com responsabilidades específicas.

Essa abordagem facilita a manutenção, a identificação de problemas e a possibilidade de atualizar ou escalar serviços individualmente.

Apesar da maior complexidade de comunicação, a separação permite organizar melhor as funcionalidades da aplicação.

### Decisão 2 — Centralização dos logs e correlation_id

A utilização de logs centralizados no Amazon CloudWatch, juntamente com o correlation_id, permite acompanhar uma operação distribuída entre diferentes microsserviços.

Essa estratégia facilita a identificação da origem de erros, reduz o esforço de diagnóstico e melhora a observabilidade da aplicação.

A centralização também permite realizar consultas e criar indicadores para acompanhar o comportamento do sistema.

## 13. Conclusão

A análise da Sock Shop demonstra como uma arquitetura de microsserviços pode organizar uma aplicação de comércio eletrônico em serviços independentes.

A proposta de instrumentação e centralização dos logs busca melhorar o acompanhamento das operações e facilitar a identificação de falhas no ambiente distribuído.

## 14. Pendências para validação final

- [ ] Confirmar com Caique os três serviços instrumentados.
- [ ] Validar a propagação real do correlation_id.
- [ ] Confirmar com Luan os recursos utilizados na AWS.
- [ ] Atualizar o diagrama conforme a implantação realizada.
- [ ] Validar os diagramas e as evidências de funcionamento.

## 15. Referências

- [Repositório oficial Sock Shop](https://github.com/microservices-demo/microservices-demo)
- [Configuração Docker Compose](https://github.com/microservices-demo/microservices-demo/blob/master/deploy/docker-compose/docker-compose.yml)
- [Configuração Kubernetes](https://github.com/microservices-demo/microservices-demo/blob/master/deploy/kubernetes/complete-demo.yaml)
- [Código do serviço Orders](https://github.com/microservices-demo/orders)
- [Documentação Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/WhatIsCloudWatchLogs.html)

A análise utiliza o projeto original como referência acadêmica. O repositório oficial encontra-se descontinuado.
