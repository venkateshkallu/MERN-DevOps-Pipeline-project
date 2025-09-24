# 📊 Centralized Logging with ELK Stack and Filebeat

In this blog, we’ll walk through setting up **centralized logging** using the **ELK Stack (Elasticsearch, Logstash, Kibana)** and **Filebeat** to forward logs from a local application to Elasticsearch, visualized via Kibana.

---

## 🧱 Prerequisites

- Basic knowledge of Linux & Docker
- Docker and Docker Compose installed
- A simple web app or log-generating service
- 4GB+ RAM machine recommended

---

## 🧰 Stack Overview

| Component     | Role                                  |
|---------------|----------------------------------------|
| **Elasticsearch** | Stores and indexes logs             |
| **Kibana**         | UI to visualize and search logs    |
| **Filebeat**       | Collects and ships logs to ES      |

---

## 🧪 Step 1: Create Project Directory

```bash
mkdir elk-logging && cd elk-logging
````

---

## 🐳 Step 2: Create `docker-compose.yml` for ELK

```yaml
version: '3.8'

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.13.0
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    ports:
      - "9200:9200"
    volumes:
      - esdata:/usr/share/elasticsearch/data

  kibana:
    image: docker.elastic.co/kibana/kibana:8.13.0
    container_name: kibana
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200

volumes:
  esdata:
```

Start the stack:

```bash
docker-compose up -d
```

Verify:

* Elasticsearch: [http://localhost:9200](http://localhost:9200)
* Kibana: [http://localhost:5601](http://localhost:5601)

---

## 📦 Step 3: Install Filebeat

```bash
sudo apt update
sudo apt install filebeat -y
```

---

## ⚙️ Step 4: Configure `filebeat.yml`

Edit the config:

```bash
sudo nano /etc/filebeat/filebeat.yml
```

Replace contents with:

```yaml
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /app/logs/*.log

output.elasticsearch:
  hosts: ["http://localhost:9200"]

setup.kibana:
  host: "localhost:5601"
```

---

## 📂 Step 5: Create Log Directory

Create and allow logs folder for your app:

```bash
sudo mkdir -p /app/logs/
sudo chown -R $USER:$USER /app
```

Add a sample log:

```bash
echo "My App log - $(date)" >> /app/logs/test.log
```

---

## 🚀 Step 6: Start Filebeat

```bash
sudo filebeat modules enable system
sudo filebeat setup
sudo systemctl enable filebeat
sudo systemctl start filebeat
```

---

## 📊 Step 7: View Logs in Kibana

1. Open [http://localhost:5601](http://localhost:5601)
2. Go to **Discover**
3. Set index pattern to `filebeat-*`
4. Explore logs 🎉

---

## ✅ Final Check

| Component      | Status                |
| -------------- | --------------------- |
| Elasticsearch  | ✅ Running @9200       |
| Kibana         | ✅ Running @5601       |
| Filebeat       | ✅ Forwarding logs     |
| Log Folder     | ✅ Contains .log files |
| Logs in Kibana | ✅ Visible in Discover |

---

## 🔒 Optional: Logstash Setup (Skipped Here)

You can use Logstash to:

* Parse JSON logs
* Enrich logs
* Filter or transform before storing in ES

We skipped this for simplicity, sending logs directly to Elasticsearch.

---

## 🧠 Pro Tips

* Use `tail -f /app/logs/test.log` to monitor live logs
* Add `setup.ilm.overwrite: true` in Filebeat config if you want to reset index patterns
* Set up alerts or filters in Kibana for “error” logs

---

## 📌 What's Next?

* Create dashboards in Kibana
* Add logs from multiple apps/servers
* Add user authentication to Kibana/Elasticsearch

---

## 📝 Conclusion

Centralized logging is essential for monitoring, debugging, and ensuring observability in production systems. With **ELK + Filebeat**, you have a powerful, open-source solution to collect, store, and visualize logs efficiently.

---

Need help integrating more services or scaling this setup? Let me know! 🚀

```

---

Let me know if you'd like:
- A version including Logstash
- This blog as a `.md` file
- Screenshots to include in your Docusaurus

Shall I export this as a `.md` file for your project?
```
