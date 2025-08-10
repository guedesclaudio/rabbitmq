# RabbitMQ - Guia de Instalação e Execução

Este projeto utiliza o [RabbitMQ](https://www.rabbitmq.com/) como sistema de mensageria, com suporte ao protocolo AMQP e painel de gerenciamento via interface web.

## 📌 Pré-requisitos

- Docker instalado ([Guia de instalação](https://docs.docker.com/get-docker/))
- Docker Compose instalado ([Guia de instalação](https://docs.docker.com/compose/install/))

---

## 🚀 Passo a Passo

### 1. Clone o repositório

```bash
git clone <URL_DO_REPOSITORIO>
cd <nome_do_repositorio>
```

### 2. Configure as variáveis de ambiente

Crie um arquivo `.env` na raiz do projeto com o seguinte conteúdo:

```env
RABBITMQ_DEFAULT_USER=admin
RABBITMQ_DEFAULT_PASS=admin123
RABBITMQ_MANAGEMENT_PORT=15672
RABBITMQ_PORT=5672
```

> **Importante:** Para ambientes de produção, utilize credenciais seguras.

---

### 3. Inicie o RabbitMQ com Docker Compose

```bash
docker-compose up -d
```

---

### 4. Acesse o painel de gerenciamento

Após o serviço ser iniciado, abra o navegador e acesse:

```
http://localhost:15672
```

Realize o login com as credenciais definidas no `.env`.

---

### 5. Parar o serviço

```bash
docker-compose down
```

> Os dados da fila são persistidos em volume Docker chamado `rabbitmq_data`.

---

## 📚 Referências

- [Documentação Oficial RabbitMQ](https://www.rabbitmq.com/documentation.html)
- [Docker Hub - rabbitmq](https://hub.docker.com/_/rabbitmq)
- [Docker Compose](https://docs.docker.com/compose/)
