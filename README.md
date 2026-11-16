# Complete Docker Development Stack

A comprehensive containerized development environment with databases, message queues, monitoring, testing tools, and GUI management interfaces.

## Services Overview

| Service        | Port       | Type           | GUI                    | Purpose                       |
| -------------- | ---------- | -------------- | ---------------------- | ----------------------------- |
| **PostgreSQL** | 5432       | Database       | pgAdmin (5050)         | Relational data, transactions |
| **MongoDB**    | 27017      | Database       | MongoDB Express (8081) | Document storage, NoSQL       |
| **Redis**      | 6379       | Cache/Queue    | Redis Commander (8082) | Caching, sessions, pub/sub    |
| **RabbitMQ**   | 5672/15672 | Message Queue  | Management UI (15672)  | Async tasks, messaging        |
| **JMeter**     | -          | Testing        | CLI                    | Load & performance testing    |
| **InfluxDB**   | 8086       | Time-Series DB | -                      | Metrics storage               |
| **Grafana**    | 3000       | Visualization  | Web UI                 | Dashboards & monitoring       |
| **Adminer**    | 8083       | Universal Tool | Web UI                 | Multi-DB management           |

---

## Quick Start

### 1. Initialize Environment

```bash
cp .env.example .env
# Edit .env with your credentials if needed
```

### 2. Start All Services

```bash
docker compose up -d
```

Postgres 15 and 17 are opt-in (to save memory). To start them too:

```bash
docker compose --profile pg-extra up -d
```

Each service has a `mem_limit` and log rotation (10MB × 3) set in `docker-compose.yml`.
MongoDB's WiredTiger cache is capped at 256MB and Redis at `maxmemory 256mb` (allkeys-lru).

### 3. Verify Services

```bash
docker compose ps
```

All services should show `Up` and healthy ones will show `(healthy)`.

---

## Connection Guides

### PostgreSQL (Port 5432)

**Connection String:**

```
postgresql://postgres:postgres@localhost:5432/app_db
```

**Tools:**

- **pgAdmin**: http://localhost:5050

  - Email: `admin@example.com`
  - Password: `admin`
  - Setup: Add Server → Host: `postgres`, Port: `5432`, User: `postgres`, Password: `postgres`

- **Adminer**: http://localhost:8083

  - Select: PostgreSQL
  - Server: `postgres`
  - Username: `postgres`
  - Password: `postgres`
  - Database: `app_db`

- **CLI:**
  ```bash
  psql -h localhost -U postgres -d app_db
  ```

**Environment Variables:**

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=app_db
```

---

### MongoDB (Port 27017)

**Connection String:**

```
mongodb://mongo:mongo@localhost:27017
```

**Tools:**

- **MongoDB Express**: http://localhost:8081

  - No login needed (pre-configured)
  - View databases, collections, documents

- **Adminer**: http://localhost:8083

  - Select: MongoDB
  - Server: `mongo`
  - Username: `mongo`
  - Password: `mongo`
  - Database: `admin`

- **CLI:**
  ```bash
  mongosh -u mongo -p mongo --authenticationDatabase admin --host localhost:27017
  ```

**Environment Variables:**

```env
MONGO_INITDB_ROOT_USERNAME=mongo
MONGO_INITDB_ROOT_PASSWORD=mongo
```

---

### Redis (Port 6379)

**Connection String:**

```
redis://:redis@localhost:6379
```

**Tools:**

- **Redis Commander**: http://localhost:8082

  - No login needed (auto-connected)
  - Browse keys, inspect values, monitor

- **CLI:**
  ```bash
  redis-cli -a redis
  PING          # Test connection
  SET key val   # Store value
  GET key       # Retrieve value
  ```

**Environment Variables:**

```env
REDIS_PASSWORD=redis
```

---

### RabbitMQ (Port 5672 / Management 15672)

**Connection String:**

```
amqp://admin:password@localhost:5672
```

**Tools:**

- **Management UI**: http://localhost:15672

  - Username: `admin`
  - Password: `password`
  - View queues, exchanges, connections

- **CLI (with Python):**
  ```python
  import pika
  credentials = pika.PlainCredentials('admin', 'password')
  connection = pika.BlockingConnection(
      pika.ConnectionParameters('localhost', 5672, '/', credentials)
  )
  ```

---

### JMeter (Load Testing)

**CLI Usage:**

```bash
# Run existing test plan
docker exec jmeter jmeter -n -t /tests/test-plan.jmx -l /results/results.jtl

# Run with HTML report
docker exec jmeter jmeter -n -t /tests/test-plan.jmx -l /results/results.jtl -e -o /results/report

# Copy results to host
docker cp jmeter:/results ./local-jmeter-results
```

**Test Plan Location:** `/tests/test-plan.jmx` (mounted from volume)

**Results Location:** `/results/` (mounted from volume)

---

### Grafana (Metrics & Dashboards - Port 3000)

**Web UI:** http://localhost:3000

**Login:**

- Username: `admin`
- Password: `admin`

**Setup InfluxDB Data Source:**

1. Go to Settings → Data sources
2. Click "Add data source"
3. Select InfluxDB
4. Settings:
   - URL: `http://influxdb:8086`
   - Organization: `myorg`
   - Token: `mytoken`
   - Bucket: `jmeter`

**Use for:**

- Create dashboards
- Monitor metrics
- Set up alerts
- Visualize time-series data

---

### InfluxDB (Time-Series Database - Port 8086)

**Connection String:**

```
http://localhost:8086
```

**API Endpoints:**

- `/api/v2/write` - Write metrics
- `/api/v2/query` - Query data
- `/health` - Health check

**Credentials:**

- Username: `admin`
- Password: `adminpassword`
- Organization: `myorg`
- Bucket: `jmeter`
- Token: `mytoken`

**CLI:**

```bash
docker exec influxdb influx auth list
docker exec influxdb influx bucket list
```

---

### Adminer (Universal DB Tool - Port 8083)

**Web UI:** http://localhost:8083

**Features:**

- Connect to any database system
- No pre-configuration needed
- Query builder, data browser

**Supported Systems:**

- PostgreSQL
- MongoDB
- MySQL
- SQLite
- Oracle
- And more...

---

## Environment Variables

Edit `.env` to customize credentials and settings:

```env
# PostgreSQL
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=app_db

# Redis
REDIS_PASSWORD=redis

# MongoDB
MONGO_INITDB_ROOT_USERNAME=mongo
MONGO_INITDB_ROOT_PASSWORD=mongo

# InfluxDB
INFLUXDB_USERNAME=admin
INFLUXDB_PASSWORD=adminpassword
INFLUXDB_ORG=myorg
INFLUXDB_BUCKET=jmeter
INFLUXDB_TOKEN=mytoken

# Grafana
GRAFANA_USER=admin
GRAFANA_PASSWORD=admin

# pgAdmin
PGADMIN_EMAIL=admin@example.com
PGADMIN_PASSWORD=admin

# MongoDB Express
ME_CONFIG_USERNAME=admin
ME_CONFIG_PASSWORD=admin
```

---

## Common Tasks

### View Logs

```bash
# All services
docker compose logs -f

# Specific service
docker compose logs -f postgres

# Last 50 lines
docker compose logs --tail=50 redis
```

### Stop All Services

```bash
docker compose down
```

### Stop & Remove Volumes (Clean Reset)

```bash
docker compose down -v
```

### Restart a Service

```bash
docker compose restart postgres
```

### Execute Commands Inside Container

```bash
# PostgreSQL
docker exec postgres psql -U postgres -d app_db -c "SELECT 1;"

# MongoDB
docker exec mongo mongosh -u mongo -p mongo --authenticationDatabase admin --eval "db.runCommand({ping: 1})"

# Redis
docker exec redis redis-cli -a redis PING

# RabbitMQ
docker exec rabbitmq rabbitmqctl status
```

---

## Persistence

All data is persisted using named volumes:

- `postgres_data` - PostgreSQL database files
- `mongo_data` - MongoDB database files
- `redis_data` - Redis persistence file
- `rabbitmq_data` - RabbitMQ data
- `influxdb_data` - InfluxDB metrics
- `grafana_data` - Grafana dashboards & settings
- `pgadmin_data` - pgAdmin server settings
- `jmeter_tests` - Test plans
- `jmeter_results` - Test results

Data survives container restarts but is lost when running `docker compose down -v`.

---

## Health Checks

Most services include health checks. View status:

```bash
docker compose ps
```

Services with `(healthy)` are ready. If a service shows unhealthy:

```bash
docker logs <service-name>
```

---

## Troubleshooting

### Service Won't Start

```bash
# Check logs
docker compose logs <service-name>

# Check if ports are already in use
lsof -i :5432  # PostgreSQL
lsof -i :6379  # Redis
lsof -i :27017 # MongoDB

# Force stop & restart
docker compose down
docker compose up -d
```

### Can't Connect to Database

1. Ensure service is running: `docker compose ps`
2. Check credentials in `.env`
3. Verify port is not blocked: `telnet localhost 5432`
4. Check container logs: `docker compose logs <service>`

### GUI Tools Not Accessible

```bash
# Check if containers are running
docker compose ps | grep pgadmin

# Check port forwarding
docker port pgadmin

# Restart the service
docker compose restart pgadmin
```

---

## Production Recommendations

For production deployments:

1. **Change default passwords** in `.env`
2. **Use environment-specific compose files** (`docker-compose.prod.yml`)
3. **Don't expose ports** unnecessarily (remove port mappings)
4. **Use secrets management** (Docker Secrets, Vault)
5. **Enable authentication** on all services
6. **Use persistent volumes** with proper backup strategy
7. **Monitor resource usage** and set limits
8. **Use separate databases** for each service
9. **Implement SSL/TLS** for connections
10. **Set up proper logging** and monitoring

---

## Additional Resources

- [PostgreSQL Docs](https://www.postgresql.org/docs/)
- [MongoDB Docs](https://docs.mongodb.com/)
- [Redis Docs](https://redis.io/documentation)
- [RabbitMQ Docs](https://www.rabbitmq.com/documentation.html)
- [JMeter Docs](https://jmeter.apache.org/usermanual/index.html)
- [Grafana Docs](https://grafana.com/docs/grafana/latest/)
- [Docker Compose Docs](https://docs.docker.com/compose/)

---

## Support

For issues or questions:

1. Check service logs: `docker compose logs <service>`
2. Verify `.env` configuration
3. Review port availability
4. Consult service documentation

Happy developing! 🚀
