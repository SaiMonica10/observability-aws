# Observability DevOps Project — OpenTelemetry Demo Application

Deploy the OpenTelemetry Demo app on AWS EC2 and explore distributed tracing, metrics, and dashboards using **Jaeger**, **Prometheus**, and **Grafana**.

---

## Overview

You will:
- Launch an AWS EC2 instance
- SSH into it and install Docker + Docker Compose
- Clone the OpenTelemetry Demo app
- Run it and explore Jaeger, Prometheus, and Grafana

---

## Architecture

```
Your Browser
     │
     ▼
Frontend (8080)
     │
     ├── CartService
     ├── CheckoutService
     ├── RecommendationService
     └── ... (10+ microservices)
          │
          ▼
   OTel Collector (4317/4318)
     │          │          │
   Jaeger   Prometheus   Grafana
  (traces)  (metrics)  (dashboards)
```

---

## Phase 1 — Launch EC2 Instance

### Step 1: Launch Instance Settings

Go to **AWS Console → EC2 → Launch Instance** and fill in:

| Setting | Value |
|---|---|
| Name | `observability-project` |
| AMI | Ubuntu 22.04 LTS |
| Instance type | `t3.xlarge` (4 vCPU, 16 GB RAM) |
| Key pair | Create new → `observability-key` → download `.pem` |
| Storage | 30 GB gp3 |

### Step 2: Configure Security Group

Create a new security group named `observability-sg` with these inbound rules:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| Custom TCP | 8080 | 0.0.0.0/0 |
| Custom TCP | 8888 | 0.0.0.0/0 |
| Custom TCP | 8889 | 0.0.0.0/0 |
| Custom TCP | 16686 | 0.0.0.0/0 |
| Custom TCP | 9090 | 0.0.0.0/0 |
| Custom TCP | 3000 | 0.0.0.0/0 |
| Custom TCP | 4317 | 0.0.0.0/0 |
| Custom TCP | 4318 | 0.0.0.0/0 |

Click **Launch Instance**.

---

## Phase 2 — Connect to EC2 via SSH

### Step 3: Fix Key Permissions (Windows PowerShell)

```powershell
icacls "C:\path\to\observability-key.pem" /inheritance:r /grant:r "$($env:USERNAME):(R)"
```

### Step 4: SSH into the Instance

Get the **Public IPv4** address from the EC2 console, then:

```bash
ssh -i "observability-key.pem" ubuntu@<YOUR_EC2_PUBLIC_IP>
```

---

## Phase 3 — Install Docker & Docker Compose

### Step 5: Update System Packages

```bash
sudo apt-get update -y && sudo apt-get upgrade -y
```

### Step 6: Install Docker

```bash
sudo apt-get install -y ca-certificates curl gnupg lsb-release

sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update -y
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

### Step 7: Add User to Docker Group

```bash
sudo usermod -aG docker ubuntu
newgrp docker
```

### Step 8: Verify Docker is Running

```bash
docker --version
docker compose version
```

Expected output: `Docker version 24.x.x` and `Docker Compose version v2.x.x`

---

## Phase 4 — Clone and Run the OpenTelemetry Demo

### Step 9: Clone the Repository

```bash
git clone https://github.com/open-telemetry/opentelemetry-demo.git
cd opentelemetry-demo
```

### Step 10: Start the Application

```bash
docker compose up --no-build -d
```

> Pulls all pre-built images. First run takes 5–10 minutes.

Monitor progress:

```bash
docker compose logs -f
```

Press `Ctrl+C` to stop watching logs (the app keeps running).

### Step 11: Verify All Containers Are Running

```bash
docker compose ps
```

You should see ~20+ services all with status `running`.

---

## Phase 5 — Access the UIs

Replace `<EC2_PUBLIC_IP>` with your actual EC2 public IP address.

| Tool | URL | Purpose |
|---|---|---|
| Demo Frontend | `http://<EC2_PUBLIC_IP>:8080` | The e-commerce demo store |
| Jaeger UI | `http://<EC2_PUBLIC_IP>:16686` | Distributed tracing |
| Prometheus | `http://<EC2_PUBLIC_IP>:9090` | Metrics |
| Grafana | `http://<EC2_PUBLIC_IP>:3000` | Dashboards (admin / admin) |
| OTel Collector | `http://<EC2_PUBLIC_IP>:8888/metrics` | Collector metrics |
| Load Generator | `http://<EC2_PUBLIC_IP>:8089` | Locust load gen UI |

---

## Phase 6 — Explore Observability

### Jaeger (`:16686`) — Distributed Tracing

1. Click **Search**
2. Select a service (e.g., `frontend`)
3. Click **Find Traces**
4. Click any trace to see the full distributed call chain

### Prometheus (`:9090`) — Metrics

Go to the **Graph** tab and try a query:

```
http_server_duration_milliseconds_bucket
```

### Grafana (`:3000`) — Dashboards

1. Login: `admin` / `admin`
2. Go to **Dashboards → Browse**
3. Explore pre-built dashboards for the demo services

---

## Useful Commands

```bash
# Stop everything
docker compose down

# Restart
docker compose up -d

# Check resource usage
docker stats

# See logs for a specific service
docker compose logs frontend -f
```

---

## Cost Estimate (Study Use)

| Resource | Rate | Expected Total |
|---|---|---|
| t3.xlarge EC2 | ~$0.166/hr | ~$20–30 (stop when done) |
| 30 GB gp3 EBS | $0.08/GB/mo | ~$2.40/mo |
| Public IPv4 | $0.005/hr | ~$1–2 |

> **Always stop your EC2 instance after each study session to avoid unnecessary charges.**
> AWS Console → EC2 → Instances → Stop Instance

---

## Tech Stack

- **AWS EC2** — t3.xlarge, Ubuntu 22.04 LTS
- **Docker + Docker Compose** — Container runtime
- **OpenTelemetry Demo** — Microservices demo app
- **Jaeger** — Distributed tracing
- **Prometheus** — Metrics collection
- **Grafana** — Dashboards and visualization
- **OpenTelemetry Collector** — Telemetry pipeline
