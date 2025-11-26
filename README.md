# 🐳 Local Dev Stack

[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)](https://kafka.apache.org/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![OrbStack](https://img.shields.io/badge/OrbStack-000000?style=for-the-badge&logo=apple&logoColor=white)](https://orbstack.dev/)

> 🚀 A curated collection of Docker Compose helpers for backend local development.  
> Modular, lightweight, and optimized for **Apple Silicon (M1/M2/M3/M4)**.

---

## 📋 Table of Contents

- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [Productivity Hacks](#-productivity-hacks)
- [Services Reference](#-services-reference)
- [Project Structure](#-project-structure)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## ⚙️ Prerequisites

| Requirement | Notes |
|-------------|-------|
| **Docker Engine** | v20.10+ or compatible |
| **Docker Compose** | v2.x (included in Docker Desktop / OrbStack) |
| **OrbStack** *(recommended)* | Lightweight Docker runtime for macOS, significantly faster than Docker Desktop on Apple Silicon |

> � **Pro tip:** If you're on a MacBook Pro with Apple Silicon, [OrbStack](https://orbstack.dev/) provides near-native performance and lower resource consumption compared to Docker Desktop.

---

## �🚀 Quick Start

Clone the repository to your preferred location (we recommend `~/local-stack`):

```bash
git clone https://github.com/DixonCarrizo/backend-survival-kit.git ~/local-stack
cd ~/local-stack
```

Start any service stack:

```bash
# Start PostgreSQL
docker compose -f postgres-docker-compose.yml up -d

# Start Kafka ecosystem
docker compose -f kafka-docker-compose.yml up -d
```

Stop services:

```bash
docker compose -f postgres-docker-compose.yml down
docker compose -f kafka-docker-compose.yml down
```

---

## ⚡ Productivity Hacks

**The goal is NOT to type `docker compose` commands manually every time.**

Add these aliases to your `~/.zshrc` (or `~/.bashrc`) and boost your workflow:

```bash
# ===========================================
# 🐳 Local Dev Stack Aliases
# ===========================================

# Base path (adjust if you cloned elsewhere)
export LOCAL_STACK="$HOME/local-stack"

# PostgreSQL
alias dpg-up='docker compose -f $LOCAL_STACK/postgres-docker-compose.yml up -d'
alias dpg-down='docker compose -f $LOCAL_STACK/postgres-docker-compose.yml down'
alias dpg-logs='docker compose -f $LOCAL_STACK/postgres-docker-compose.yml logs -f'
alias dpg-shell='docker exec -it postgres-global psql -U postgres'

# Kafka + Zookeeper + Kafdrop
alias dkafka-up='docker compose -f $LOCAL_STACK/kafka-docker-compose.yml up -d'
alias dkafka-down='docker compose -f $LOCAL_STACK/kafka-docker-compose.yml down'
alias dkafka-logs='docker compose -f $LOCAL_STACK/kafka-docker-compose.yml logs -f'

# Redis
alias dredis-up='docker compose -f $LOCAL_STACK/redis-docker-compose.yml up -d'
alias dredis-down='docker compose -f $LOCAL_STACK/redis-docker-compose.yml down'
alias dredis-logs='docker compose -f $LOCAL_STACK/redis-docker-compose.yml logs -f'
alias dredis-cli='docker exec -it redis-global redis-cli'

# Quick status check
alias dps='docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'
```

Reload your shell configuration:

```bash
source ~/.zshrc
```

### Usage Examples

```bash
# Spin up PostgreSQL in seconds
dpg-up

# Need Kafka? One command.
dkafka-up

# Jump into psql shell instantly
dpg-shell

# Redis CLI access
dredis-cli

# Check what's running
dps
```

---

## 📦 Services Reference

### Available Services

| Service | Port(s) | Default Credentials | UI / Access |
|---------|---------|---------------------|-------------|
| **PostgreSQL 16** | `5432` | user: `postgres` / pass: `root` | `psql -h localhost -U postgres` |
| **Kafka** | `9092` (external) | — | `localhost:9092` |
| **Zookeeper** | `2181` | — | Internal use |
| **Kafdrop** | `8000` | — | [http://localhost:8000](http://localhost:8000) |
| **Redis 7** | `6379` | — | `redis-cli -h localhost` |
| **Redis Commander** | `8081` | — | [http://localhost:8081](http://localhost:8081) |

### Service Details

#### 🐘 PostgreSQL

- **Image:** `postgres:16-alpine`
- **Container:** `postgres-global`
- **Persistence:** Data stored in Docker volume `pg_data`
- **Network:** `db-net`

```bash
# Connect via CLI
psql -h localhost -p 5432 -U postgres

# Connect from your app
DATABASE_URL=postgresql://postgres:root@localhost:5432/your_database
```

#### 📨 Kafka Stack

- **Kafka Image:** `wurstmeister/kafka`
- **Zookeeper Image:** `zookeeper`
- **Kafdrop Image:** `obsidiandynamics/kafdrop`
- **Network:** `kafka-net`
- **Pre-created Topics:** `kyc-group`, `kyc-co-group`, `kyc-mx-group`, `kyc-pe-group`, `kyc-br-group`, `kyc-cl-group`

```bash
# Produce a message
docker exec -it kafka kafka-console-producer.sh \
  --broker-list localhost:9092 \
  --topic kyc-group

# Consume messages
docker exec -it kafka kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 \
  --topic kyc-group \
  --from-beginning
```

> 🖥️ **Kafdrop UI:** Access the Kafka web interface at [http://localhost:8000](http://localhost:8000)

#### 🔴 Redis

- **Redis Image:** `redis:7-alpine`
- **Redis Commander Image:** `rediscommander/redis-commander`
- **Container:** `redis-global`
- **Persistence:** Data stored in Docker volume `redis_data` (AOF enabled)
- **Network:** `cache-net`

```bash
# Connect via CLI
redis-cli -h localhost -p 6379

# Connect from your app
REDIS_URL=redis://localhost:6379

# Basic commands
redis-cli SET mykey "Hello"
redis-cli GET mykey
```

> 🖥️ **Redis Commander UI:** Access the Redis web interface at [http://localhost:8081](http://localhost:8081)

---

## 📁 Project Structure

```
~/local-stack/
├── README.md
├── LICENSE
├── .gitignore
├── postgres-docker-compose.yml    # PostgreSQL 16 Alpine
├── kafka-docker-compose.yml       # Kafka + Zookeeper + Kafdrop
├── otel-docker-compose.yml        # OpenTelemetry (coming soon)
├── redis-docker-compose.yml       # Redis 7 + Redis Commander
├── activemq-docker-compose.yml    # ActiveMQ (planned)
└── sqs-docker-compose.yml         # LocalStack SQS (planned)
```

---

## 🗺️ Roadmap

Upcoming service configurations:

| Service | Status | Description |
|---------|--------|-------------|
| ✅ **Redis** | Done | In-memory cache & message broker |
| 📡 **OpenTelemetry Collector** | In Progress | Observability pipeline (traces, metrics, logs) |
| 📬 **ActiveMQ** | Planned | JMS message broker |
| 📦 **LocalStack SQS** | Planned | AWS SQS emulation for local development |

---

## 🤝 Contributing

Contributions are welcome! If you have a docker-compose configuration for a service that would benefit backend developers:

1. Fork this repository
2. Create a new branch: `git checkout -b feature/add-service-name`
3. Add your `service-docker-compose.yml` following the existing naming convention
4. Update this README with:
   - Service details in the reference table
   - Suggested aliases
   - Any relevant usage notes
5. Submit a Pull Request

### Guidelines

- Keep configurations **minimal and focused** (one concern per file)
- Use **official or well-maintained images** when possible
- Prefer **Alpine-based images** for smaller footprint
- Include **sensible defaults** for local development
- Document any **non-obvious environment variables**

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <sub>Built with ☕ for backend developers who value their time.</sub>
</p>
