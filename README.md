# Sock Shop — Evolução da Arquitetura de Software

Projeto acadêmico desenvolvido na disciplina de Arquitetura de Software, no curso de Análise e Desenvolvimento de Sistemas — semestre 2026.2.

O projeto utiliza como base a aplicação **Sock Shop**, um sistema de comércio eletrônico desenvolvido com arquitetura de microsserviços. O objetivo é analisar sua arquitetura, implementar melhorias de observabilidade e realizar sua implantação em ambiente AWS.

## 1. Identificação do projeto

| Informação | Descrição |
|---|---|
| Projeto | Sock Shop — Evolução da Arquitetura |
| Disciplina | Arquitetura de Software |
| Professor | Renato Leite |
| Instituição | SECTRAS |
| Semestre | 2026.2 |
| Prazo de entrega | 10/12/2026 |

## 2. Integrantes e responsabilidades

| Integrante | Responsabilidade |
|---|---|
| Monyelly | Documentação, organização e integração das entregas |
| Jefferson | Análise e modelagem da arquitetura |
| Caique | Instrumentação e padronização dos logs |
| Luan | Contêineres, implantação na AWS e observabilidade |

## 3. Projeto de origem

**Repositório oficial:**  
https://github.com/microservices-demo/microservices-demo

**Versão ou commit utilizado:** Pendente de confirmação.

As alterações deste trabalho serão documentadas em relação à versão original utilizada como referência.

## 4. Objetivos

- Analisar a arquitetura original da Sock Shop.
- Identificar os microsserviços, suas responsabilidades e formas de comunicação.
- Representar os fluxos de processamento e armazenamento de dados.
- Implementar logs estruturados em formato JSON.
- Propagar o identificador `correlation_id` entre microsserviços.
- Implantar a aplicação em ambiente AWS Academy.
- Centralizar os registros no Amazon CloudWatch Logs.
- Criar consultas e dashboards para monitoramento.
- Realizar testes de funcionamento e falhas controladas.

## 5. Arquitetura do sistema

A arquitetura original foi analisada considerando os microsserviços, os bancos de dados, os mecanismos de comunicação e o fluxo de compra.

A documentação técnica e os diagramas elaborados estão disponíveis em:

**[Arquitetura e Análise dos Microsserviços](docs/arquitetura-microsservicos.md)**

O documento apresenta:
- Responsabilidades dos microsserviços.
- Bancos de dados e armazenamento.
- Comunicação síncrona e assíncrona.
- Fluxo de compra.
- Proposta de propagação do `correlation_id`.
- Arquitetura inicial e proposta de observabilidade.
- Justificativas das decisões arquiteturais.

**Status:** Arquitetura inicial documentada. Diagrama definitivo da implantação AWS pendente de validação.

## 6. Instrumentação e monitoramento

Esta etapa contempla a implementação de logs estruturados em formato JSON nos microsserviços selecionados.

Os registros deverão conter:

| Campo | Finalidade |
|---|---|
| `timestamp` | Data e horário do evento, com fuso horário |
| `service` | Identificação do microsserviço |
| `level` | Nível de severidade |
| `ip` | Endereço IP associado ao evento |
| `message` | Descrição do evento |
| `correlation_id` | Identificação da operação distribuída |

O mesmo `correlation_id` deverá acompanhar a operação entre os serviços instrumentados.

**Status:** Implementação e testes pendentes de validação.

## 7. Implantação e infraestrutura AWS

A aplicação será executada em contêineres, com implantação no ambiente AWS Academy Learner Lab.

Esta seção registrará:
- Configuração dos contêineres.
- Dockerfiles e Docker Compose.
- Imagens e versões utilizadas.
- Recursos AWS efetivamente utilizados.
- Configuração de envio dos logs ao CloudWatch.
- Procedimentos de execução.

**Status:** Aguardando conclusão e validação da implantação.

## 8. Consultas e dashboards

Serão documentadas as consultas realizadas no Amazon CloudWatch Logs Insights e os indicadores de monitoramento.

Indicadores previstos:
- Volume de eventos por microsserviço.
- Quantidade de erros por microsserviço ao longo do tempo.
- Pesquisa de eventos por `correlation_id`.

**Status:** Pendente de implementação e evidências.

## 9. Testes e diagnóstico de falhas

Serão realizados testes para verificar o funcionamento da aplicação e a capacidade de identificar falhas distribuídas.

Os testes deverão contemplar:
- Operação normal de compra.
- Simulação controlada de falha.
- Rastreamento dos eventos pelo `correlation_id`.
- Identificação do microsserviço responsável pelo erro.

**Status:** Pendente de execução e registro das evidências.

## 10. Como executar o projeto

As instruções de instalação, configuração e execução serão documentadas após a validação do ambiente de implantação.

**Status:** Pendente.

## 11. Histórico de alterações

As modificações realizadas em relação ao projeto original serão registradas conforme forem implementadas e validadas.

As alterações deverão identificar os arquivos modificados, as funcionalidades acrescentadas e seus respectivos responsáveis.

## 12. Contribuições dos integrantes

As contribuições individuais serão registradas de acordo com os commits, documentos, implementações e evidências entregues por cada integrante.

## 13. Evidências e documentação complementar

A estrutura do repositório organiza os materiais do projeto:

| Diretório ou arquivo | Conteúdo |
|---|---|
| `docs/` | Documentação geral |
| `docs/arquitetura/` | Diretório destinado aos materiais de arquitetura |
| `docs/arquitetura-microsservicos.md` | Análise e diagramas da arquitetura |
| `docs/evidencias/` | Evidências de execução e testes |
| `docs/consultas/` | Consultas do CloudWatch |
| `docker/` | Arquivos e configurações complementares de contêineres |
| `.github/workflows/` | Espaço destinado aos fluxos de integração contínua |

---

**Observação:** os itens marcados como pendentes serão atualizados após a implementação e a validação técnica. A documentação distingue as propostas arquiteturais das funcionalidades efetivamente executadas.
