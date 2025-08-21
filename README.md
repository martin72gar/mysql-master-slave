# MariaDB Master–Slave (1 Master, 3 Slaves) — Docker Compose

Straight to the point: this repo spins up **1 master** and **3 slaves** of MariaDB in Docker. 
It includes sane configs, idempotent user creation, and quick verification commands.

---

## 1) Project Structure

```
mariadb-master-slave/
├─ conf/
│  ├─ master.cnf
│  ├─ slave1.cnf
│  ├─ slave2.cnf
│  └─ slave3.cnf
├─ data/
│  ├─ db-master-data/
│  ├─ db-slave1-data/
│  ├─ db-slave2-data/
│  └─ db-slave3-data/
└─ docker-compose.yaml
```

> **Notes**
> - Keep `conf/*.cnf` with **0644** perms. With Docker bind mounts, MariaDB ignores world‑writable files.
> - Mount configs **read-only** in compose (`:ro`).
> - For a clean start, delete everything under `data/` before `up -d` (it will be recreated).

---

## 2) docker-compose.yaml

```yaml
services:
  mariadb-master:
    image: mariadb:lts-noble
    container_name: mariadb-master
    hostname: mariadb-master
    environment:
      MARIADB_ROOT_PASSWORD: secret
      TZ: Asia/Jakarta
    volumes:
      - ./conf/master.cnf:/etc/mysql/conf.d/master.cnf:ro
      - ./data/db-master-data:/var/lib/mysql
    ports:
      - "3386:3306"
    healthcheck:
      test: ["CMD", "mariadb-admin", "-uroot", "-psecret", "ping"]
      interval: 10s
      timeout: 5s
      retries: 6
    restart: unless-stopped
    networks:
      - mariadb-master-slave-network

  mariadb-slave1:
    image: mariadb:lts-noble
    container_name: mariadb-slave1
    hostname: mariadb-slave1
    environment:
      MARIADB_ROOT_PASSWORD: secret
      TZ: Asia/Jakarta
    volumes:
      - ./conf/slave1.cnf:/etc/mysql/conf.d/slave.cnf:ro
      - ./data/db-slave1-data:/var/lib/mysql
    ports:
      - "3387:3306"
    depends_on:
      - mariadb-master
    healthcheck:
      test: ["CMD", "mariadb-admin", "-uroot", "-psecret", "ping"]
      interval: 10s
      timeout: 5s
      retries: 6
    restart: unless-stopped
    networks:
      - mariadb-master-slave-network

  mariadb-slave2:
    image: mariadb:lts-noble
    container_name: mariadb-slave2
    hostname: mariadb-slave2
    environment:
      MARIADB_ROOT_PASSWORD: secret
      TZ: Asia/Jakarta
    volumes:
      - ./conf/slave2.cnf:/etc/mysql/conf.d/slave.cnf:ro
      - ./data/db-slave2-data:/var/lib/mysql
    ports:
      - "3388:3306"
    depends_on:
      - mariadb-master
    healthcheck:
      test: ["CMD", "mariadb-admin", "-uroot", "-psecret", "ping"]
      interval: 10s
      timeout: 5s
      retries: 6
    restart: unless-stopped
    networks:
      - mariadb-master-slave-network

  mariadb-slave3:
    image: mariadb:lts-noble
    container_name: mariadb-slave3
    hostname: mariadb-slave3
    environment:
      MARIADB_ROOT_PASSWORD: secret
      TZ: Asia/Jakarta
    volumes:
      - ./conf/slave3.cnf:/etc/mysql/conf.d/slave.cnf:ro
      - ./data/db-slave3-data:/var/lib/mysql
    ports:
      - "3389:3306"
    depends_on:
      - mariadb-master
    healthcheck:
      test: ["CMD", "mariadb-admin", "-uroot", "-psecret", "ping"]
      interval: 10s
      timeout: 5s
      retries: 6
    restart: unless-stopped
    networks:
      - mariadb-master-slave-network

networks:
  mariadb-master-slave-network:
    name: mariadb-master-slave-network
    driver: bridge
```

---

## 3) Config files (`conf/*.cnf`)

### `conf/master.cnf`
```ini
[mysqld]
server_id=1
log_bin=/var/lib/mysql/mysql-bin
binlog_format=ROW
sync_binlog=1
expire_logs_days=7
skip_name_resolve=ON
```

### `conf/slave1.cnf`
```ini
[mysqld]
server_id=2
relay_log=relay-bin
read_only=ON
skip_name_resolve=ON
log_bin=/var/lib/mysql/mysql-bin
log_slave_updates=ON
```

### `conf/slave2.cnf`
```ini
[mysqld]
server_id=3
relay_log=relay-bin
read_only=ON
skip_name_resolve=ON
log_bin=/var/lib/mysql/mysql-bin
log_slave_updates=ON
```

### `conf/slave3.cnf`
```ini
[mysqld]
server_id=4
relay_log=relay-bin
read_only=ON
skip_name_resolve=ON
log_bin=/var/lib/mysql/mysql-bin
log_slave_updates=ON
```

---

## 4) Bring it up

```bash
# optional: clean start
rm -rf data/db-*-data/*

docker compose up -d
```

---

## 5) Verify master is logging

```bash
docker exec -it mariadb-master mariadb -uroot -psecret -e "
SHOW VARIABLES LIKE 'log_bin';
SHOW VARIABLES LIKE 'server_id';
SHOW MASTER STATUS;
"
```
You should see `log_bin = ON`, `server_id = 1`, and a binlog `File`/`Position`.

If you get **no rows** from `SHOW MASTER STATUS;`, the master config wasn’t loaded (wrong path or bad perms).

---

## 6) Create replication user (idempotent)

```bash
docker exec -it mariadb-master mariadb -uroot -psecret -e "
CREATE USER IF NOT EXISTS 'replicauser'@'%' IDENTIFIED BY 'replicapassword';
ALTER USER 'replicauser'@'%' IDENTIFIED BY 'replicapassword';
GRANT REPLICATION SLAVE ON *.* TO 'replicauser'@'%';
FLUSH PRIVILEGES;
SHOW GRANTS FOR 'replicauser'@'%';
"
```

If you previously created the user with another host (e.g., `localhost`), drop it:
```bash
docker exec -it mariadb-master mariadb -uroot -psecret -e "
DROP USER IF EXISTS 'replicauser'@'localhost';
DROP USER IF EXISTS 'replicauser'@'127.0.0.1';
"
```

---

## 7) Wire slaves to master (file/pos)

Grab file/pos from the master:
```bash
FILE=$(docker exec mariadb-master mariadb -uroot -psecret -Nse "SHOW MASTER STATUS\G" | awk -F': ' '/File/{print $2}')
POS=$(docker exec mariadb-master mariadb -uroot -psecret -Nse "SHOW MASTER STATUS\G" | awk -F': ' '/Position/{print $2}')
echo "$FILE $POS"
```

On **each** slave (repeat for `mariadb-slave2` and `mariadb-slave3`):
```bash
docker exec -it mariadb-slave1 mariadb -uroot -psecret -e "
STOP SLAVE;
RESET SLAVE ALL;
CHANGE MASTER TO
  MASTER_HOST='mariadb-master',
  MASTER_USER='replicauser',
  MASTER_PASSWORD='replicapassword',
  MASTER_LOG_FILE='${FILE}',
  MASTER_LOG_POS=${POS};
START SLAVE;
SHOW SLAVE STATUS\G
"
```

> Want GTID instead of file/pos? Use MariaDB’s `MASTER_USE_GTID=slave_pos` and enable the `gtid_*` options in configs. (Ask if you need the exact snippets.)

---

## 8) Health checks

Master:
```bash
docker exec -it mariadb-master mariadb -uroot -psecret -e "SHOW MASTER STATUS;"
```

Each slave:
```bash
docker exec -it mariadb-slave1 mariadb -uroot -psecret -e "SHOW SLAVE STATUS\G" | egrep "Running|Last_IO_Error|Last_SQL_Error"
# Expect: Slave_IO_Running: Yes, Slave_SQL_Running: Yes
```

---

## 9) Troubleshooting quick hits

- **Ignored config warning**: make sure `conf/*.cnf` are **0644** and mounted `:ro`.
- **SHOW MASTER STATUS empty**: log_bin not enabled or config not loaded (wrong include dir).
- **Duplicate user error (1396)**: user exists for a different Host; `DROP USER 'replicauser'@'whatever'` and recreate.
- **Existing data dir**: if the data existed before enabling binlogs, the server will still enable them after restart; but for a pristine demo, wipe `data/` first.
- **Wrong include dir**: some images use `/etc/mysql/mariadb.conf.d/`. Verify with:
  ```bash
  docker exec -it mariadb-master sh -lc "mysqld --help --verbose | sed -n '/Default options/,/Variables and options/p'"
  ```

---

## 10) Credentials & Ports

- Root password: `secret` (change in compose).
- Master port: host `3386` → container `3306`.
- Slaves: `3387`, `3388`, `3389` → `3306` respectively.
- Network: `mariadb-master-slave-network` (bridge).

---

That’s it. Spin it up, run the checks, and if anything fails, paste the exact error lines from `SHOW SLAVE STATUS\G` and we’ll fix it fast.
