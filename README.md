# Datadog APM Integration Lab

Repositório de estudos e implementações práticas de **Datadog APM** e observabilidade, cobrindo múltiplas linguagens, frameworks e integrações com serviços de infraestrutura.

Aqui concentro laboratórios de instrumentação de aplicações, envio de métricas customizadas e correlação de traces, logs e métricas — sempre com foco em validar configurações antes de levá-las para ambientes de produção.

## 🎯 Visão geral

Este repositório faz parte do meu portfólio de observabilidade. Ele representa o **ambiente de laboratório e validação** onde testo integrações com o Datadog em stacks heterogêneas, incluindo:

- **APM (Application Performance Monitoring)** com distributed tracing
- **DogStatsD** para métricas customizadas
- **Integração com bancos de dados** (MySQL, Oracle)
- **Instrumentação em diferentes linguagens**: Python, Node.js, Java, Ruby
- **Ambientes containerizados** com Docker

O objetivo é documentar o que funciona, comparar abordagens e servir como referência para implementações reais.

## 🧪 Projetos

| Projeto | Stack principal | Foco |
|---|---|---|
| [`python-app-dd`](https://github.com/Giorgio-Ferraciolli/datadog-apm-integration/tree/main/python-app-dd) | Python | Instrumentação APM com `ddtrace` |
| [`python-app-dd-certificação`](https://github.com/Giorgio-Ferraciolli/datadog-apm-integration/tree/main/python-app-dd-certifica%C3%A7%C3%A3o) | Python | Estudos para a certificação **Datadog Fundamentals** |
| [`node-app-dd`](https://github.com/Giorgio-Ferraciolli/datadog-apm-integration/tree/main/node-app-dd) | Node.js | Monitoramento de aplicação Node com Datadog |
| [`node-app-full-o11y`](https://github.com/Giorgio-Ferraciolli/datadog-apm-integration/tree/main/node-app-full-o11y) | Node.js | Observabilidade completa (métricas, logs e traces) |
| [`java-app-dd`](https://github.com/Giorgio-Ferraciolli/datadog-apm-integration/tree/main/java-app-dd) | Java | APM em aplicação Java |
| [`ruby-app-dd`](https://github.com/Giorgio-Ferraciolli/datadog-apm-integration/tree/main/ruby-app-dd) | Ruby | Integração do Datadog em aplicação Ruby |
| [`dogstatsd`](https://github.com/Giorgio-Ferraciolli/datadog-apm-integration/tree/main/dogstatsd) | DogStatsD | Envio de métricas customizadas via UDP |
| [`mysql-dd`](https://github.com/Giorgio-Ferraciolli/datadog-apm-integration/tree/main/mysql-dd) | MySQL | Integração do Datadog Agent com MySQL |
| [`oracle-dd`](https://github.com/Giorgio-Ferraciolli/datadog-apm-integration/tree/main/oracle-dd) | Oracle | Configuração de monitoramento com Oracle |

Cada projeto possui seu próprio `README.md` com instruções específicas de execução.

## 🛠️ Tecnologias e conceitos

- **Datadog APM** — distributed tracing e service maps
- **DogStatsD** — métricas customizadas via protocolo UDP
- **Datadog Agent** — coleta e encaminhamento de telemetria
- **Docker / docker-compose** — ambientes reproduzíveis para cada laboratório
- **Python**, **Node.js**, **Java**, **Ruby**
- **MySQL** e **Oracle**
- **Linux / WSL**

### Fluxo típico de telemetria

```text
Aplicação instrumentada
        │
        ├── APM (traces) ──────┐
        ├── DogStatsD (métricas)├──► Datadog Agent ──► Datadog Cloud
        └── Logs ──────────────┘


## 🚀 Como usar

### Pré-requisitos

Antes de executar qualquer laboratório, garanta que você tem instalado:

- **Git** — para clonar o repositório
- **Docker** e **Docker Compose** — usados na maioria dos projetos
- **Python 3.10+** (para projetos Python executados fora de container)
- **Node.js 18+** (para projetos Node.js)
- **Java 17+** e **Maven** (para projetos Java)
- **Ruby 3.x** (para projetos Ruby)
- Uma **conta no Datadog** com uma **API Key** e **Application Key** válidas
- Acesso ao **Datadog Agent** (local via Docker ou já rodando no host)

> 💡 Os projetos foram desenvolvidos e testados em **Linux / WSL**. No Windows puro, recomenda-se usar WSL2 para evitar problemas de rede entre containers e o Agent.

### 1. Clonar o repositório

```bash
git clone https://github.com/Giorgio-Ferraciolli/datadog-apm-integration.git
cd datadog-apm-integration
