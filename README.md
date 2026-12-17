# Awesome-Developer-Monitoring-Debugging

## Top Developer Monitoring & Debugging Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Distributed Tracing, Error & Crash Tracking, Session Replay, API & Webhook Debugging, Synthetic Monitoring & Developer Observability*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Developer Monitoring & Debugging**. These tools help software engineers inspect real-time API request/response logs, debug webhooks locally, capture stack traces and exceptions, trace distributed microservice spans (OpenTelemetry), replay frontend user sessions, run synthetic uptime checks, and pinpoint latency bottlenecks across full-stack applications.



**Examples** include Stripe Workbench, Datadog, Sentry, New Relic, Postman, Honeycomb, LogRocket, Checkly, Better Stack, and Grafana Cloud (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, OpenTelemetry-native observability stacks, error tracking, session replay, webhook inspection, and synthetic monitoring — ideal for full-stack developers, backend engineers, SREs, and DevOps teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Paid Tier) | Free Tier Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Workbench](https://stripe.com)** | Built-in developer debugging and observability console inside the Stripe Dashboard offering real-time API request/response inspection, webhook delivery logs, event sandboxes, and latency breakdowns. | Included with Stripe account (no separate Workbench fee; standard payment processing starts at 2.9% + $0.30/txn) | Free forever with any Stripe account; no monthly platform fee or separate Workbench usage cap | ~$159B valuation (~$5B–$7B net revenue) |
| **[Datadog](https://datadoghq.com)** | Full-stack cloud monitoring and debugging platform unifying APM distributed tracing, log management, real-user monitoring (RUM), session replay, continuous profiling, and synthetic API tests. | Pro starts at $15/host/month (annual) or $18 on-demand for Infrastructure; APM starts at $36/host/month | Free forever for up to 5 hosts with 1-day metric retention (14-day full-platform free trial available) | ~$60B market cap (~$4.3B TTM revenue) |
| **[Grafana Cloud](https://grafana.com)** | Managed composable observability stack uniting Grafana dashboards, Prometheus/Mimir metrics, Loki logs, Tempo distributed traces, Pyroscope profiling, and k6 synthetic testing. | Pro starts at $19/month base + usage-based rates | Free forever: 10,000 active metric series, 50 GB logs/traces/profiles per month, 14-day retention, up to 3 active users | $9B valuation ($600M+ ARR) |
| **[New Relic](https://newrelic.com)** | All-in-one observability platform delivering code-level diagnostics, distributed tracing, log analytics, browser monitoring, and AI-assisted anomaly detection across modern stacks. | Standard/Pro starts at $0.40/GB for data ingest beyond free tier + per-user seat fees | Free forever: 100 GB/month data ingest, 1 Full Platform user, unlimited basic users, 8-day retention, 500 synthetic checks/month | $6.5B valuation (~$1B ARR) |
| **[Postman (Monitors & API Debugging)](https://postman.com)** | Collaborative API development and debugging platform featuring real-time HTTP/GraphQL/gRPC request inspection, console debugging, mock servers, and scheduled synthetic API monitors. | Solo starts at $9/month (annual); Team starts at $19/user/month (annual) | Free forever: 1 user only, 10,000 Postman API calls/month, up to 5 integrations, ~1,000 monitor calls/month | $5.6B valuation (~$310M+ est. revenue) |
| **[Sentry](https://sentry.io)** | Developer-first application monitoring and error tracking platform providing detailed stack traces, release health, distributed performance tracing, session replay, and automated root-cause analysis. | Team starts at $26/month (annual) or $29/month (monthly) for 50,000 error events | Free forever (Developer plan): 1 user, 5,000 error events/month, 5M tracing spans, 50 session replays, 5 GB logs, 30-day lookback | $3B valuation (~$100M–$130M+ est. ARR) |
| **[LogRocket](https://logrocket.com)** | Frontend application monitoring and session replay platform combining pixel-perfect DOM playback with Redux/state inspection, network request logs, console errors, and performance telemetry. | Core starts at $83–$99/month for 10,000 sessions/month | Free forever: 1,000 sessions/month, 30-day data retention, unlimited analytics/error events | ~$1.1B–$1.6B est. valuation (~$110M–$194M est. ARR) |
| **[Honeycomb](https://honeycomb.io)** | High-cardinality observability and distributed tracing platform built around wide events and OpenTelemetry to help developers debug complex production microservices in real time. | Pro starts at $150/month for 50M events/month | Free forever: up to 20M events/month, 100M time-series data points/month, unlimited seats and queries | $480M valuation (~$27M–$43.6M est. ARR) |
| **[Checkly](https://checklyhq.com)** | Monitoring-as-code platform allowing developers to run Playwright-based synthetic browser checks and API assertions globally from CI/CD and production schedules. | Starter starts at $24/month (annual) | Free forever (Hobby plan): up to 10 uptime monitors, 2-minute check frequency, 6 public locations, 7-day raw data retention | ~$80M est. valuation ($32.3M total funding) |
| **[Better Stack](https://betterstack.com)** | Modern developer observability platform combining fast SQL-queryable log management (Logtail), uptime monitoring, incident on-call scheduling, and status pages. | Starts at $24–$29/month (annual/monthly); responder seats from $29/user/month | Free forever: up to 10 monitors (3-minute interval), 1 status page, 1–3 GB logs with 3-day retention | ~$50M–$100M est. valuation (~$3M–$4M est. ARR) |



## Open-Source GitHub Projects



- **[SigNoz](https://github.com)**  

  Open-source, OpenTelemetry-native APM and observability platform built on ClickHouse unifying distributed traces, logs, metrics, and exception tracking as a self-hosted alternative to Datadog and New Relic.



- **[GlitchTip](https://gitlab.com)**  

  Lightweight, open-source error tracking, uptime monitoring, and performance alerting platform designed as a simple, Sentry-SDK-compatible alternative.



- **[Sentry (Self-Hosted Open-Source Core)](https://github.com)**  

  Industry-standard open-source error monitoring and performance debugging platform capturing stack traces, breadcrumbs, and profiling data across 100+ languages and frameworks.



- **[Jaeger](https://github.com)**  

  CNCF graduated open-source distributed tracing system originally created at Uber for monitoring and troubleshooting complex microservices architectures, root-cause analysis, and latency optimization.



- **[OpenTelemetry (OTel Collector & SDKs)](https://github.com)**  

  CNCF vendor-neutral open-source observability framework providing unified APIs, SDKs, and collectors for instrumenting and exporting traces, metrics, and logs.



- **[Grafana Tempo](https://github.com)**  

  High-scale, open-source distributed tracing backend requiring only object storage (S3/GCS/MinIO) and integrating seamlessly with Grafana, Loki, and Prometheus.



- **[Grafana Loki](https://github.com)**  

  Horizontally scalable, multi-tenant open-source log aggregation system inspired by Prometheus that indexes only metadata labels for fast, cost-effective developer log debugging.



- **[Grafana Pyroscope](https://github.com)**  

  Open-source continuous profiling platform enabling developers to capture and visualize CPU, memory, and goroutine flame graphs down to exact lines of code in production.



- **[OpenReplay](https://github.com)**  

  Self-hosted, open-source session replay and developer debugging suite recording user sessions alongside network payloads, console logs, state stores, and performance metrics.



- **[Highlight.io](https://github.com)**  

  Open-source, full-stack monitoring platform combining session replay, error monitoring, logging, and OpenTelemetry tracing in a unified developer workspace.



- **[HyperDX](https://github.com)**  

  Open-source developer-friendly observability platform built on ClickHouse and OpenTelemetry that correlates session replays, logs, traces, and metrics in one interface.



- **[Uptime Kuma](https://github.com)**  

  Easy-to-use, self-hosted open-source monitoring tool supporting HTTP(s), TCP, Ping, DNS, Docker container checks, and 90+ notification integrations.



- **[Gatus](https://github.com)**  

  Developer-oriented open-source health dashboard and automated synthetic monitoring service configured via YAML to assert HTTP status codes, response times, JSON payloads, and TLS certificates.



- **[Webhook.site / Svix (Webhook Debugging & Delivery)](https://github.com)**  

  Open-source enterprise-grade webhook sending and debugging service providing payload inspection, automatic retries, signature verification, and local forwarding.



- **[mitmproxy](https://github.com)**  

  Interactive, SSL/TLS-capable open-source intercepting HTTP/HTTPS proxy with terminal, web, and Python scripting interfaces for inspecting and replaying API traffic in real time.



- **[Bruno](https://github.com)**  

  Fast, Git-friendly, offline-first open-source API client storing requests in plain-text `.bru` files for local API debugging and automated assertion testing.



- **[Hoppscotch](https://github.com)**  

  Lightweight, open-source API debugging ecosystem offering a sleek web and desktop interface for inspecting REST, GraphQL, WebSocket, SSE, and MQTT streams.



- **[Coroot](https://github.com)**  

  Open-source eBPF-based observability and debugging platform that automatically builds service dependency maps, profiles code, and pinpoints database/network bottlenecks with zero code changes.



- **[Parca](https://github.com)**  

  Open-source continuous profiling tool powered by eBPF that tracks CPU and memory usage across every container and process over time without instrumentation overhead.



- **[Netdata](https://github.com)**  

  High-resolution, zero-configuration open-source real-time infrastructure and application monitoring agent providing per-second metrics and interactive troubleshooting charts.



### Additional Strong Open-Source Options



- **[Zipkin](https://github.com)** — Lightweight open-source distributed tracing system designed to gather timing data needed to troubleshoot latency problems in service architectures.

- **[Apache SkyWalking](https://github.com)** — Comprehensive open-source APM and observability platform designed specifically for microservices, cloud-native, and container-based architectures.

- **[Dozzle](https://github.com)** — Lightweight, real-time web-based Docker log viewer with live search, regex filtering, and multi-host container debugging.

- **[Inngest (Open-Source Event & Workflow Debugger)](https://github.com)** — Open-source durable workflow and background job engine featuring a local dev server UI for inspecting step traces, payloads, and retries.

- **[k6 (Grafana k6)](https://github.com)** — Modern open-source developer load and synthetic testing CLI using JavaScript to reproduce race conditions and latency spikes under load.
