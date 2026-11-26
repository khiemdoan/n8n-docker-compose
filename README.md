# n8n-docker-compose

A hardened Docker Compose stack for [n8n](https://n8n.io): n8n on Postgres,
external task runners for Code nodes, and an OWASP ModSecurity CRS WAF in
front on port 5678.

```
host :5678 → waf (nginx + ModSecurity) → n8n ──→ internet
                                          │
                       backend (internal) ├── postgres
                                          └── runners
```

## Common commands

```sh
docker compose ps                    # status and health
docker compose logs -f n8n           # follow logs
docker compose pull && docker compose up -d --wait   # upgrade
docker compose exec postgres sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' > backup.sql
```
