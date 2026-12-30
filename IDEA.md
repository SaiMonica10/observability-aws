# Project Idea — Observability DevOps with OpenTelemetry

## What is This Project?

This project is a hands-on study of **modern observability** using the official OpenTelemetry Demo application deployed on AWS EC2. The goal is to understand how distributed systems are monitored in real-world DevOps environments.

---

## Why This Project?

Modern applications are made of many small services (microservices). When something breaks, you need to answer:

- **Where** did it break? (tracing)
- **How bad** is it? (metrics)
- **What happened over time?** (dashboards)

This project gives you a live environment to answer all three questions using industry-standard tools.

---

## What You Learn

| Skill | Tool | What You Practice |
|---|---|---|
| Distributed Tracing | Jaeger | Follow a request across 10+ microservices |
| Metrics Collection | Prometheus | Query and understand PromQL |
| Dashboards | Grafana | Read pre-built dashboards, understand panels |
| Containerization | Docker | Run multi-service apps with Docker Compose |
| Cloud Infrastructure | AWS EC2 | Launch, configure, and manage a Linux server |
| Networking | Security Groups | Control traffic with inbound/outbound rules |
| OpenTelemetry | OTel Collector | Understand how telemetry data flows |

---

## The OpenTelemetry Demo App

The app is an **e-commerce store** with 10+ microservices (frontend, cart, checkout, recommendation, payment, shipping, etc.), each instrumented with OpenTelemetry SDK. This means every request automatically generates:

- **Traces** — the full journey of a request across services
- **Metrics** — counters, histograms, gauges for each service
- **Logs** — structured logs tied to traces

This makes it the perfect learning playground — real instrumentation, real data, no setup overhead.

---

## Key Concepts to Understand

### OpenTelemetry
An open-source standard for collecting telemetry data (traces, metrics, logs) from applications. Vendor-neutral — works with Jaeger, Prometheus, Grafana, Datadog, etc.

### The Three Pillars of Observability

```
Observability
├── Traces   → "What path did this request take?"  (Jaeger)
├── Metrics  → "How is the system performing?"     (Prometheus)
└── Logs     → "What exactly happened?"            (Grafana / Loki)
```

### OpenTelemetry Collector
A central pipeline that receives telemetry from all services and routes it to the right backends (Jaeger for traces, Prometheus for metrics).

```
Microservices
     │
     ▼ (gRPC :4317 / HTTP :4318)
OTel Collector
     │
     ├──► Jaeger   (traces)
     ├──► Prometheus (metrics)
     └──► Grafana  (dashboards)
```

---

## Potential Extensions (Future Ideas)

- [ ] Add **Loki** for log aggregation and connect it to Grafana
- [ ] Create a **custom Grafana dashboard** for a specific service
- [ ] Write a **PromQL alert rule** in Prometheus
- [ ] Set up **CloudWatch** alongside OTel for AWS-native monitoring
- [ ] Try **AWS Managed Grafana** instead of self-hosted
- [ ] Explore **auto-instrumentation** vs manual SDK instrumentation
- [ ] Add **ECS or EKS** as the deployment target instead of bare EC2

---

## Resources

- OpenTelemetry Demo GitHub: https://github.com/open-telemetry/opentelemetry-demo
- OpenTelemetry Docs: https://opentelemetry.io/docs/
- Jaeger Docs: https://www.jaegertracing.io/docs/
- Prometheus Docs: https://prometheus.io/docs/
- Grafana Docs: https://grafana.com/docs/

---

## Project Status

- [ ] Phase 1 — EC2 instance launched
- [ ] Phase 2 — SSH connected
- [ ] Phase 3 — Docker installed
- [ ] Phase 4 — OTel Demo running
- [ ] Phase 5 — All UIs accessible
- [ ] Phase 6 — Explored Jaeger, Prometheus, Grafana
