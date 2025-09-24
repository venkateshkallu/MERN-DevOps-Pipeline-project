---
title: Monitoring and Alerting for MERN Stack with Prometheus and Grafana
slug: /blogs/monitoring-and-alerting-prometheus-grafana
description: Learn how to monitor and alert a Dockerized MERN stack application using Prometheus and Grafana with step-by-step configuration.
date: 2025-07-29

authors: [venkatesh]
tags: [monitoring, alerting, prometheus, grafana, docker, devops]
---

# 🚀 Monitoring and Alerting for MERN Stack with Prometheus and Grafana

This guide walks you through setting up **Monitoring and Alerting** for a MERN stack application using **Prometheus** and **Grafana** in a **Dockerized environment**. You will:

- Scrape metrics from the backend
- Visualize them in Grafana
- Set up an alerting rule
- Get email notifications when alerts trigger

---

## 📁 Project Structure

MERN-Stack/
├── backend/
│ └── metrics.py (or your Prometheus-exposing endpoint)
├── frontend/
├── prometheus/
│ └── prometheus.yml
├── grafana/
├── docker-compose.yml

yaml
Copy
Edit

---

## 🐳 Step 1: Update `docker-compose.yml`

```yaml
version: '3.8'

services:
  backend:
    build: ./backend
    ports:
      - "8888:8888"
    networks:
      - monitoring

  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    networks:
      - monitoring
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=admin

networks:
  monitoring:
    driver: bridge
```
⚙️ Step 2: Prometheus Configuration (prometheus/prometheus.yml)
```yml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: 'backend'
    static_configs:
      - targets: ['backend:8888']
```
Make sure your backend app exposes metrics at /metrics.

🖥 Step 3: Backend Metrics Endpoint

Ensure your backend exposes a /metrics endpoint compatible with Prometheus. Example using FastAPI:

```python
from prometheus_client import start_http_server, Counter
import time

REQUEST_COUNT = Counter("request_count", "App Request Count")

@app.get("/metrics")
def metrics():
    REQUEST_COUNT.inc()
    return Response(generate_latest(), media_type=CONTENT_TYPE_LATEST)
```
🟢 Step 4: Launch the Stack
From your project root:
```bash
docker-compose up --build
```
Check services:

- Prometheus: http://localhost:9090

- Grafana: http://localhost:3000 (user/pass: admin / admin)

- Backend: http://localhost:8888/metrics

📊 Step 5: Connect Prometheus to Grafana

- Login to Grafana at http://localhost:3000

Go to Connections → Data sources

Click Add data source → Prometheus

- Set URL: http://prometheus:9090

Click Save & Test

📈 Step 6: Create a Dashboard Panel
Go to Dashboards → New → New Panel

Query:

prometheus

request_count
Set visualization type (e.g., Time Series)

Save panel to a dashboard

🚨 Step 7: Configure Alerting

🔗 Create Alert Rule
Go to Alerting → Alert rules

Click New alert rule

Set:

Name: High Request Count

Query: request_count

Condition: Is above 0

Evaluate every: 5m

Add label: severity=critical

Save to folder mern

📧 Add Contact Point (Email)
Go to Alerting → Contact points

Click New contact point

Name: mern

Type: Email

Add your email address

Save

🧭 Configure Notification Policy
Go to Alerting → Notification policies

Add a rule to route alerts with severity=critical to contact point mern

✅ Step 8: Validate
Confirm Prometheus Scraping
bash
Copy
Edit
docker exec -it prometheus wget backend:8888/metrics
You should see raw metrics data.

Test Alert
Manually trigger alert condition (e.g., generate requests)

Watch alert fire in Grafana

Receive email notification

🎯 Conclusion
You’ve now fully set up Monitoring and Alerting for a MERN app using Prometheus and Grafana. This system provides real-time visibility into your backend service and notifies you immediately when things go wrong.

📎 References
Prometheus Docs

Grafana Alerting

Prometheus Client Python