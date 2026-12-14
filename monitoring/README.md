# Monitoring

Run on the dedicated Ubuntu VM with Docker Compose. Use `docker compose config -q` and `docker compose up -d`. Forward 3000 and 9090 over SSH, change the initial Grafana password and import dashboard.json. Stop with `docker compose down` to preserve both volumes.
