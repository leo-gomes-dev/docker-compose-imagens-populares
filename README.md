# Docker Compose — Exemplos Práticos

Coleção de exemplos práticos de **Docker Compose** para configurar, conectar e orquestrar serviços com as principais tecnologias do mercado — cobrindo servidores web, bancos de dados relacionais, bancos NoSQL e cache em memória.

---

## Serviços Disponíveis

| # | Pasta | Tecnologia | Categoria |
| :-: | :--- | :--- | :--- |
| 01 | [`01-nginx/`](./01-nginx/docker-compose.yaml) | **Nginx** | Servidor Web / Proxy Reverso |
| 02 | [`02-apache/`](./02-apache/docker-compose.yaml) | **Apache HTTP Server** | Servidor Web |
| 03 | [`03-mysql/`](./03-mysql/docker-compose.yaml) | **MySQL** | Banco de Dados Relacional |
| 04 | [`04-mariadb/`](./04-mariadb/docker-compose.yaml) | **MariaDB** | Banco de Dados Relacional |
| 05 | [`05-postgresql/`](./05-postgresql/docker-compose.yaml) | **PostgreSQL** | Banco de Dados Relacional |
| 06 | [`06-mongodb/`](./06-mongodb/docker-compose.yaml) | **MongoDB** | Banco de Dados NoSQL |
| 07 | [`07-redis/`](./07-redis/docker-compose.yaml) | **Redis** | Cache / Armazenamento em Memória |

---

## Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/) instalado e em execução
- [Docker Compose](https://docs.docker.com/compose/install/) (`docker compose` v2+)

Verifique a instalação:

```bash
docker --version
docker compose version
```

---

## Como Usar

1. Acesse a pasta do serviço desejado:

```bash
cd 01-nginx
```

2. Suba o serviço em segundo plano:

```bash
docker compose up -d
```

3. Acompanhe o status e os logs:

```bash
docker compose ps
docker compose logs -f
```

4. Para encerrar e remover os containers (mantendo volumes persistentes):

```bash
docker compose down
```

> Para remover também os volumes associados ao serviço, utilize `docker compose down -v`.

---

## Estrutura do Repositório

```text
.
├── 01-nginx/
│   └── docker-compose.yaml
├── 02-apache/
│   └── docker-compose.yaml
├── 03-mysql/
│   └── docker-compose.yaml
├── 04-mariadb/
│   └── docker-compose.yaml
├── 05-postgresql/
│   └── docker-compose.yaml
├── 06-mongodb/
│   └── docker-compose.yaml
├── 07-redis/
│   └── docker-compose.yaml
└── README.md
```
