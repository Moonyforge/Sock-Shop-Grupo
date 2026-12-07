# Implantação AWS e Observabilidade — Sock Shop

## 1. Responsável

- Luan Gabriel Vicente da Silva
- Branch: feature/aws-deploy
- Responsabilidade: infraestrutura, deploy e observabilidade na AWS.

## 2. Objetivo

Implantar a aplicação Sock Shop na AWS EC2 e centralizar
os logs dos microsserviços no Amazon CloudWatch, permitindo
o monitoramento e o diagnóstico de falhas.

## 3. Infraestrutura utilizada

| Recurso | Configuração |
|---|---|
| Provedor | Amazon Web Services |
| Serviço | Amazon EC2 |
| Instância | t3.large |
| Sistema operacional | Amazon Linux 2023 |
| Memória RAM | 8 GB |
| Armazenamento | 30 GiB |
| Região | us-east-1 |
| Contêineres | Docker |
| Orquestração | Docker Compose |
| Autenticação AWS | IAM LabRole |
| Acesso remoto | SSH |

## 4. Projeto original

Repositório:
https://github.com/microservices-demo/microservices-demo

Commit de referência:
9dff06fae4981921caec6a62393a6ebfce4b3e3f

## 5. Configuração da observabilidade

- Driver de logs: awslogs
- Grupo de logs: /sock-shop/microservices
- Retenção: 14 dias
- Dashboard: SockShop-Observabilidade

### Microsserviços configurados inicialmente

- front-end
- carts
- orders

## 6. CloudWatch Logs Insights

Foram criadas três consultas:

1. Volume de logs por microsserviço.
2. Identificação de possíveis erros por microsserviço.
3. Rastreamento de requisições por correlation_id.

A consulta de correlation_id está preparada para a
integração com os logs estruturados da aplicação.

## 7. Dashboard

O dashboard possui três componentes:

- Volume de eventos por microsserviço.
- Possíveis erros por microsserviço ao longo do tempo.
- Eventos recentes dos microsserviços.

## 8. Arquivos de infraestrutura

- docker-compose.aws.yml: configuração de envio de logs.
- dashboard.json: definição do painel de monitoramento.
- queries.json: consultas exportadas do Logs Insights.
- README.md: documentação técnica da implantação.

## 9. Procedimento de implantação

Pré-requisitos:

- Docker e Docker Compose instalados.
- Projeto original disponível na EC2.
- Grupo de logs criado no CloudWatch.
- Permissões IAM adequadas.

Executar a partir do diretório do Docker Compose original:

```bash
sudo docker compose -f docker-compose.yml \
  -f ~/Sock-Shop-Grupo/infrastructure/aws/docker-compose.aws.yml \
  up -d
```

Verificar a aplicação:

```bash
curl -I http://localhost
```

Consultar os logs:

```bash
aws logs tail /sock-shop/microservices \
  --since 1h --region us-east-1
```

## 10. Validações realizadas

- [x] Criação e configuração da instância EC2.
- [x] Instalação do Docker e Docker Compose.
- [x] Implantação da aplicação original.
- [x] Validação HTTP 200 OK.
- [x] Integração Docker com CloudWatch.
- [x] Criação dos três fluxos de logs.
- [x] Recebimento de logs reais de carts e orders.
- [x] Retenção de logs por 14 dias.
- [x] Criação das três consultas Logs Insights.
- [x] Criação do dashboard de observabilidade.

## 11. Pendências para integração final

- [ ] Implantar as imagens Docker modificadas e versionadas.
- [ ] Validar os logs estruturados em JSON.
- [ ] Validar a propagação do correlation_id.
- [ ] Validar os gráficos com dados reais.
- [ ] Ajustar consultas ao padrão JSON definitivo.
- [ ] Executar testes de sucesso e falha controlada.
- [ ] Integrar as alterações ao repositório principal.


