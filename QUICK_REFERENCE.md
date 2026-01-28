# Claude Code Observability Quick Reference

## Stack Management

### Starting the Stack

```bash
cd ~/Code/claude-code-otel
make up
```

Wait about 90 seconds for all services to be ready.

### Stopping the Stack

```bash
cd ~/Code/claude-code-otel
make down
```

### Checking Container Status

```bash
docker ps --filter "name=otel-collector|prometheus|loki|grafana"
```

## Telemetry Configuration

The telemetry configuration is set in `~/.claude/settings.json` and includes:

```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "OTEL_METRICS_EXPORTER": "otlp",
    "OTEL_LOGS_EXPORTER": "otlp",
    "OTEL_EXPORTER_OTLP_PROTOCOL": "grpc",
    "OTEL_EXPORTER_OTLP_ENDPOINT": "http://localhost:4317"
  }
}
```

This configuration is automatically loaded when Claude Code starts. **You must restart Claude Code after changing these settings.**

## Accessing the Dashboards

### Grafana (Main Dashboard)

- **URL:** <http://localhost:3002>
- **Username:** admin
- **Password:** admin
- **Dashboard:** Look for "Claude Code Dashboard" in the dashboards section

### Prometheus (Metrics)

- **URL:** <http://localhost:9090>
- Use to query raw metrics and verify data collection

### Loki (Logs)

- **URL:** <http://localhost:3100>
- Integrated into Grafana for log viewing

## Troubleshooting

### Metrics Not Showing Up

1. **Check containers are running:**

   ```bash
   docker ps --filter "name=otel-collector|prometheus|loki|grafana"
   ```

   All four containers should show "Up" status.

2. **Verify telemetry endpoint is correct:**
   Check that `OTEL_EXPORTER_OTLP_ENDPOINT` in `~/.claude/settings.json` points to `http://localhost:4317`

3. **Restart Claude Code:**
   Settings changes require a Claude Code restart to take effect.

4. **Check container logs:**

   ```bash
   docker logs otel-collector
   docker logs grafana
   ```

5. **Verify port availability:**
   If Grafana fails to start, check if port 3002 is available:

   ```bash
   lsof -i :3002
   ```

### Port Conflicts

If you see "port is already allocated" errors, you can:

- Stop conflicting services
- Or edit `~/Code/claude-code-otel/docker-compose.yml` to use different ports

## Metric Collection

Metrics are exported automatically every 30 seconds. After running Claude Code commands, wait at least 30 seconds before checking Grafana for new data.

## Additional Resources

- Full documentation: `~/Code/claude-code-otel/README.md`
- Observability guide: `~/Code/claude-code-otel/CLAUDE_OBSERVABILITY.md`
- Collector configuration: `~/Code/claude-code-otel/collector-config.yaml`
