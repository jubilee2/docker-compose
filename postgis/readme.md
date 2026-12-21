# PostGIS over Tailscale

Use an amd64 Linux host with Docker Compose v2 and /dev/net/tun.
From this directory, create a local .env file with a strong
`POSTGRES_PASSWORD` before the first start. For example, on a fresh checkout run

```sh
chmod 644 init-extensions.sql
(umask 077 && set -C && printf 'POSTGRES_PASSWORD=%s\n' "$(openssl rand -hex 32)" > .env)
docker compose up -d
docker compose logs -f tailscale
```

Open the login URL in the logs to authorize the node. The tailscale-state
volume preserves its identity. Restrict TCP port 5432 to authorized clients
in your tailnet policy. Docker publishes no host port, though the host and
containers sharing the Docker network may still reach PostgreSQL.

From an authorized tailnet client with MagicDNS enabled, run

```sh
psql -h psed-postgis -U psed -d psed -W -c 'SELECT postgis_version();'
```

Without MagicDNS, use the address from `docker compose exec tailscale tailscale ip -4`.
The psed role is a database superuser. Use a separate limited role for applications.

PostgreSQL runs init-extensions.sql and sets the initial password only when
the data volume is empty. Changing .env later does not rotate the database password.
