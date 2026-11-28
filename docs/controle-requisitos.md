# Controle de Requisitos — Avaliação Sock Shop

## 1. Arquitetura — 2,0 pontos

- [ ] Identificar os microsserviços e suas responsabilidades.
- [ ] Representar o processamento de dados.
- [ ] Identificar bancos de dados e volumes.
- [ ] Representar as comunicações entre os serviços.
- [ ] Representar o fluxo de logs.
- [ ] Elaborar o diagrama inicial.
- [ ] Elaborar o diagrama final.
- [ ] Justificar duas decisões arquiteturais.

## 2. Logs e instrumentação — 3,0 pontos

- [ ] Instrumentar pelo menos três microsserviços.
- [ ] Escolher serviços que participem do mesmo fluxo funcional.
- [ ] Implementar logs estruturados em JSON.
- [ ] Registrar timestamp com fuso horário.
- [ ] Identificar o serviço de origem.
- [ ] Padronizar os níveis de severidade.
- [ ] Registrar o IP.
- [ ] Registrar a mensagem do evento.
- [ ] Propagar o correlation_id entre os serviços.
- [ ] Encaminhar os logs para o CloudWatch Logs.
- [ ] Executar consultas por correlation_id.

## 3. Contêineres e implantação AWS — 2,0 pontos

- [ ] Adaptar Dockerfiles e configurações.
- [ ] Reconstruir as imagens dos serviços.
- [ ] Identificar e versionar as imagens.
- [ ] Implantar a aplicação na AWS Academy.
- [ ] Demonstrar a aplicação em funcionamento.
- [ ] Demonstrar uma falha controlada.

## 4. Dashboard e diagnóstico — 1,0 ponto

- [ ] Criar dashboard com volume de eventos por serviço.
- [ ] Criar visualização de erros por serviço ao longo do tempo.
- [ ] Correlacionar os eventos de uma operação.
- [ ] Identificar o microsserviço relacionado à falha.
- [ ] Registrar evidências do diagnóstico.

## 5. Repositório e documentação — 1,0 ponto

- [x] Criar repositório GitHub.
- [x] Criar README inicial.
- [x] Organizar estrutura de pastas.
- [x] Criar arquivo .gitignore.
- [x] Criar controle de entregas.
- [x] Criar diário de desenvolvimento.
- [ ] Documentar a arquitetura.
- [ ] Documentar as alterações realizadas.
- [ ] Documentar os serviços AWS.
- [ ] Documentar as instruções de execução.
- [ ] Documentar consultas e testes.
- [ ] Revisar o README final.

## 6. Vídeo de apresentação — 1,0 ponto

- [ ] Preparar roteiro de apresentação.
- [ ] Garantir a participação de todos os integrantes.
- [ ] Demonstrar a aplicação na AWS.
- [ ] Demonstrar o caminho dos logs.
- [ ] Apresentar o dashboard.
- [ ] Demonstrar o diagnóstico de falha.
- [ ] Gravar vídeo entre 5 e 10 minutos.
- [ ] Publicar e conferir o link do vídeo.

## 7. Bônus — CI/CD (até 1,0 ponto)

- [ ] Configurar GitHub Actions.
- [ ] Automatizar testes.
- [ ] Automatizar a construção das imagens Docker.
- [ ] Demonstrar implantação em ambiente de teste.

## 8. Situação geral

**Pontuação principal:** 10,0 pontos.

**Bônus:** até 1,0 ponto, respeitando o limite máximo de nota estabelecido pelo professor.

Este documento deverá ser atualizado conforme cada requisito for implementado e validado. Marcar um item como concluído exige evidência correspondente.
