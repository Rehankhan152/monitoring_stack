Monitoring Stack (Prometheus + Alertmanager + Grafana + Node Exporter + Node.js app)

To run:
1. docker-compose up -d --build
2. Visit:
   - Prometheus: http://localhost:9090
   - Grafana: http://localhost:3000 (admin/admin)
   - Alertmanager: http://localhost:9093
3. Grafana already provisioned with Prometheus datasource and dashboard.

Notes:
- Alertmanager webhook configured in alertmanager/config.yml is a placeholder. Configure real receiver.
- node-exporter collects host metrics; in Docker it uses mounted host paths.# monitoring_stack
