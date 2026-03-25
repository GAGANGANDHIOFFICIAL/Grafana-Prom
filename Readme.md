
<img width="1882" height="911" alt="image" src="https://github.com/user-attachments/assets/a48f1f52-1d86-4b06-af57-6636d86a79f2" />

<img width="1423" height="355" alt="image" src="https://github.com/user-attachments/assets/aa0818f7-4925-4872-808d-9ab64b6e496b" />

linkedin post


## 🚀 SRE Practice Notes – Load Testing + Monitoring (End-to-End)

Today I performed a **complete SRE workflow**:

1. Generated load using Apache Bench
2. Monitored system using Prometheus & Grafana
3. Analyzed CPU spike and system behavior

---

# 🔧 **Part 1: Load Testing using Apache Bench**

### 📦 Step 1: Install Apache Bench

```bash
sudo apt update
sudo apt install apache2-utils -y
```

---

### 🌐 Step 2: Verify Application is Running

```bash
curl http://13.40.156.192:8000/
```

---

### 🧪 Step 3: Run Basic Load Test (sequential)

```bash
for i in {1..1000}; do curl -s http://13.40.156.192:8000/ > /dev/null; done
```

👉 Observation:

* System handled requests easily
* No CPU spike

---

### 🚀 Step 4: Run Real Concurrent Load Test

```bash
ab -n 100000 -c 100 http://13.40.156.192:8000/
```

👉 Meaning:

* 100,000 total requests
* 100 concurrent users

---

### ❌ Step 5: Error Observed

```bash
apr_socket_recv: Connection reset by peer (104)
```

👉 System could not handle full load
👉 Around **85,000 requests succeeded**, rest failed

---

# 📊 **Part 2: Monitoring During Load Test**

### 🐳 Step 6: Monitor Containers

```bash
docker stats
```

👉 Observation:

* `notes-app` CPU → ~100%+ 🚀
* Other containers → stable

---

### 🧠 Step 7: Monitor System CPU

```bash
top
```

---

### ⚙️ Step 8: Check CPU Cores

```bash
nproc
```

---

# 📈 **Part 3: Prometheus + Grafana Setup**

### 🚀 Step 9: Run Node Exporter

```bash
docker run -d \
  --name=node-exporter \
  -p 9100:9100 \
  prom/node-exporter
```

---

### 📦 Step 10: Run cAdvisor

```bash
docker run -d \
  --name=cadvisor \
  -p 8080:8080 \
  --volume=/:/rootfs:ro \
  --volume=/var/run:/var/run:ro \
  --volume=/sys:/sys:ro \
  --volume=/var/lib/docker/:/var/lib/docker:ro \
  gcr.io/cadvisor/cadvisor:latest
```

---

### 📊 Step 11: Run Prometheus

```bash
docker run -d \
  --name=prometheus \
  -p 9090:9090 \
  prom/prometheus
```

---

### ⚙️ Step 12: Configure Prometheus

Edit `prometheus.yml`:

```yaml
scrape_configs:
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['13.40.156.192:9100']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['13.40.156.192:8080']
```

---

### 🔁 Step 13: Restart Prometheus

```bash
docker restart prometheus
```

---

### 📈 Step 14: Run Grafana

```bash
docker run -d \
  --name=grafana \
  -p 3000:3000 \
  grafana/grafana-enterprise
```

---

### 🔐 Step 15: Login Grafana

* Username: `admin`
* Password: `admin`

---

### 🔗 Step 16: Add Prometheus Data Source

```bash
http://prometheus:9090
```

---

### 📊 Step 17: Import Dashboards

* Node Exporter → ID: **1860**
* Docker Monitoring → ID: **193**

---

# 📊 **Part 4: Observations**

* CPU usage increased sharply during concurrent load 🚀
* `notes-app` container crossed **100% CPU usage**
* Memory usage remained stable ✅
* System handled ~85k requests before failure
* Grafana clearly showed CPU spike when traffic increased

---

# 🧠 **Key Learnings**

* Sequential requests ≠ real load testing
* Concurrent requests expose system limits
* CPU becomes bottleneck under high traffic
* Containers do NOT auto-scale
* Monitoring tools are essential for visibility

---

# 🚀 **Next Steps**

* Scale application:

```bash
docker-compose up --scale notes-app=3
```

* Add Nginx load balancer
* Implement Kubernetes autoscaling (HPA)
* Add alerting in Grafana

---

# 💡 **Final Insight**

> I simulated high traffic using Apache Bench and monitored system behavior using Prometheus and Grafana. The system showed CPU saturation under load, leading to request failures, which highlights the importance of horizontal scaling and load balancing in production systems.

---
