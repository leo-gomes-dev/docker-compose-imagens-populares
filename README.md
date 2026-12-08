# Docker Compose — Imagens Populares

Coleção de **14 exemplos práticos** de **Docker Compose** para configurar, conectar e orquestrar aplicações e serviços com as principais imagens do mercado — cobrindo servidores web, bancos de dados relacionais e NoSQL, cache, mensageria, motor de busca, frameworks frontend/backend e stacks completas em PHP.

---

## Serviços Disponíveis

| # | Pasta | Tecnologia | Categoria | Portas | Descrição |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 01 | [`01-nginx/`](./01-nginx/docker-compose.yaml) | **Nginx** | Servidor Web / Proxy Reverso | `8080` | Servidor web Nginx com configuração customizada (`conf/`) e arquivos estáticos (`html/`). |
| 02 | [`02-apache/`](./02-apache/docker-compose.yaml) | **Apache HTTP Server** | Servidor Web | `8080` | Servidor Apache (`httpd`) com `httpd.conf` customizado (`conf/`) e página estática (`html/`). |
| 03 | [`03-mysql/`](./03-mysql/docker-compose.yaml) | **MySQL** | Banco de Dados Relacional | `3306` | Banco MySQL com volume nomeado (`mysql_data`) e arquivo de configuração em `config/`. |
| 04 | [`04-mariadb/`](./04-mariadb/docker-compose.yaml) | **MariaDB + phpMyAdmin** | Banco Relacional + UI | `3306`, `8080` | MariaDB persistido em `./data` com `config/` customizado e interface web phpMyAdmin. |
| 05 | [`05-postgresql/`](./05-postgresql/docker-compose.yaml) | **PostgreSQL + Adminer** | Banco Relacional + UI | `5432`, `8080` | PostgreSQL com `healthcheck`, persistência em `./data` e Adminer via profile `admin`. |
| 06 | [`06-mongodb/`](./06-mongodb/docker-compose.yaml) | **MongoDB + Mongo Express** | Banco NoSQL + UI | `27017`, `8081` | MongoDB com `mongod.conf`, `healthcheck`, persistência em `./data` e painel Mongo Express. |
| 07 | [`07-redis/`](./07-redis/docker-compose.yaml) | **Redis** | Cache / Em Memória | `6379` | Instância Redis com persistência de dados mapeada para `./data`. |
| 08 | [`08-RabbitMQ/`](./08-RabbitMQ/docker-compose.yaml) | **RabbitMQ** | Mensageria / Broker | `5672`, `15672` | Broker AMQP com imagem `management` (painel web), `healthcheck` e persistência em `./data`. |
| 09 | [`09-elasticsearch/`](./09-elasticsearch/docker-compose.yaml) | **Elasticsearch + Kibana** | Busca / Analytics | `9200`, `9300`, `5601` | Cluster single-node Elasticsearch 8.17 com `healthcheck`, volume `./data` e painel Kibana. |
| 10 | [`10-nestjs/`](./10-nestjs/docker-compose.yaml) | **NestJS** | Framework Backend (Node.js) | `3000` | Aplicação NestJS buildada a partir de `./nest/Dockerfile`. |
| 11 | [`11-nextjs/`](./11-nextjs/docker-compose.yaml) | **Next.js** | Framework Full-Stack (React) | `3000` | Aplicação Next.js buildada a partir de `./nextjs/Dockerfile`. |
| 12 | [`12-angular/`](./12-angular/docker-compose.yaml) | **Angular** | Framework Frontend (SPA) | `4200` | Container Node 22 com Angular CLI (`Dockerfile`), hot reload (`--poll 2000`) e código em `./src`. |
| 13 | [`13-wordpress/`](./13-wordpress/docker-compose.yaml) | **WordPress + MySQL** | CMS (PHP + Banco SQL) | `8080`, `3306` | WordPress conectado ao MySQL com `healthcheck` e persistência em `./data/wp` e `./data/db`. |
| 14 | [`14-laravel/`](./14-laravel/docker-compose.yaml) | **Laravel + Nginx + MySQL** | Stack PHP Full-Stack | `8080`, `3306` | PHP 8.3 FPM com extensões e Composer (`Dockerfile`), Nginx FastCGI, MySQL com `healthcheck` e código em `./src`. |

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

1. Clone o repositório e acesse a pasta raiz:

```bash
git clone https://github.com/leo-gomes-dev/docker-compose-imagens-populares.git
cd docker-compose-imagens-populares
```

2. Acesse a pasta do serviço desejado:

```bash
cd 01-nginx
```

3. Suba o serviço em segundo plano:

```bash
docker compose up -d
```

> Para serviços que utilizam `Dockerfile` local (`10-nestjs`, `11-nextjs`, `12-angular`, `14-laravel`), use `docker compose up -d --build`.
>
> No `05-postgresql`, para subir também o Adminer, execute `docker compose --profile admin up -d`.

4. Acompanhe o status e os logs:

```bash
docker compose ps
docker compose logs -f
```

5. Para encerrar e remover os containers (mantendo os dados persistidos):

```bash
docker compose down
```

> Para remover também os volumes gerenciados pelo Docker, utilize `docker compose down -v`.

---

## Notas Rápidas (Angular e Laravel)

- **`12-angular`**: caso a pasta `src/` ainda esteja vazia, suba o container e crie o projeto dentro dela:
  ```bash
  docker compose up -d --build
  docker compose exec angular ng new app --directory .
  docker compose restart
  ```
- **`14-laravel`**: caso a pasta `src/` ainda esteja vazia, suba a stack e crie o projeto Laravel com Composer:
  ```bash
  docker compose up -d --build
  docker compose exec app composer create-project laravel/laravel .
  ```

---

## Estrutura do Repositório

```text
.
├── 01-nginx/
│   ├── conf/
│   ├── html/
│   └── docker-compose.yaml
├── 02-apache/
│   ├── conf/
│   ├── html/
│   └── docker-compose.yaml
├── 03-mysql/
│   ├── config/
│   └── docker-compose.yaml
├── 04-mariadb/
│   ├── config/
│   └── docker-compose.yaml
├── 05-postgresql/
│   ├── config/
│   └── docker-compose.yaml
├── 06-mongodb/
│   ├── config/
│   └── docker-compose.yaml
├── 07-redis/
│   └── docker-compose.yaml
├── 08-RabbitMQ/
│   └── docker-compose.yaml
├── 09-elasticsearch/
│   └── docker-compose.yaml
├── 10-nestjs/
│   ├── nest/
│   └── docker-compose.yaml
├── 11-nextjs/
│   ├── nextjs/
│   └── docker-compose.yaml
├── 12-angular/
│   ├── src/
│   ├── Dockerfile
│   └── docker-compose.yaml
├── 13-wordpress/
│   └── docker-compose.yaml
├── 14-laravel/
│   ├── nginx/
│   ├── src/
│   ├── Dockerfile
│   └── docker-compose.yaml
└── README.md
```

> As pastas `data/` utilizadas para persistência local são ignoradas pelo Git através dos respectivos arquivos `.gitignore`.
