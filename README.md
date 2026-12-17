<p align="center">
  <img src="assets/banner.svg" alt="Awesome Developer Monitoring & Debugging Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Observability-OpenTelemetry-blue.svg?style=flat-square" alt="Observability OpenTelemetry" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Developer Monitoring & Debugging

## 🔍 Top Developer Monitoring, Observability & Debugging Ecosystem

**Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects**  
*Focused on Distributed Tracing, Error & Crash Tracking, Session Replay, API & Webhook Debugging, Synthetic Monitoring, Continuous Profiling & Developer Observability (OpenTelemetry)*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial observability platforms** and **open-source GitHub projects** for **Developer Monitoring & Debugging**. These tools help software engineers, SREs, and DevOps teams inspect real-time API request/response logs, debug webhooks locally, capture stack traces and exceptions, trace distributed microservice spans (OpenTelemetry), replay frontend user sessions, run synthetic uptime checks, and pinpoint latency bottlenecks across full-stack and AI/LLM applications.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global observability and developer monitoring market is estimated at **$2.9 billion to $11.7 billion** (2025–2026, growing at ~11%–15.6% CAGR), driven by cloud-native microservices, OpenTelemetry adoption, and AI/LLM workload tracing. The market is **concentrated at the top** among enterprise suite leaders (such as Datadog, Dynatrace, and New Relic), yet **moderately-to-highly fragmented** across specialized categories—including open-source observability, session replay, synthetic monitoring, and API/webhook debugging—where teams frequently combine multiple best-of-breed tools.

---

## ☁️ SaaS/Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted descending by GitHub Stars_Count. Click any Stars_Badge to view its stargazers!*

- **[Uptime Kuma](https://github.com/louislam/uptime-kuma)** [![GitHub_Stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers)  
  Easy-to-use, self-hosted open-source monitoring tool supporting HTTP(s), TCP, Ping, DNS, Docker container checks, and 90+ notification integrations.

- **[Netdata](https://github.com/netdata/netdata)** [![GitHub_Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  High-resolution, zero-configuration open-source real-time infrastructure and application monitoring agent providing per-second metrics and interactive troubleshooting charts.

- **[Hoppscotch](https://github.com/hoppscotch/hoppscotch)** [![GitHub_Stars](https://img.shields.io/github/stars/hoppscotch/hoppscotch?style=social&color=white)](https://github.com/hoppscotch/hoppscotch/stargazers)  
  Lightweight, open-source API debugging ecosystem offering a sleek web and desktop interface for inspecting REST, GraphQL, WebSocket, SSE, and MQTT streams.

- **[Prometheus](https://github.com/prometheus/prometheus)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  CNCF graduated open-source systems monitoring and alerting toolkit featuring a multi-dimensional time-series data model and PromQL query language.

- **[Bruno](https://github.com/usebruno/bruno)** [![GitHub_Stars](https://img.shields.io/github/stars/usebruno/bruno?style=social&color=white)](https://github.com/usebruno/bruno/stargazers)  
  Fast, Git-friendly, offline-first open-source API client storing requests in plain-text `.bru` files for local API debugging and automated assertion testing.

- **[mitmproxy](https://github.com/mitmproxy/mitmproxy)** [![GitHub_Stars](https://img.shields.io/github/stars/mitmproxy/mitmproxy?style=social&color=white)](https://github.com/mitmproxy/mitmproxy/stargazers)  
  Interactive, SSL/TLS-capable open-source intercepting HTTP/HTTPS proxy with terminal, web, and Python scripting interfaces for inspecting and replaying API traffic in real time.

- **[Sentry (Self-Hosted Open-Source Core)](https://github.com/getsentry/sentry)** [![GitHub_Stars](https://img.shields.io/github/stars/getsentry/sentry?style=social&color=white)](https://github.com/getsentry/sentry/stargazers)  
  Industry-standard open-source error monitoring and performance debugging platform capturing stack traces, breadcrumbs, and profiling data across 100+ languages and frameworks.

- **[Langfuse](https://github.com/langfuse/langfuse)** [![GitHub_Stars](https://img.shields.io/github/stars/langfuse/langfuse?style=social&color=white)](https://github.com/langfuse/langfuse/stargazers)  
  Open-source LLM engineering and AI observability platform providing nested trace debugging, prompt management, evaluations, and cost/latency analytics.

- **[SigNoz](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  Open-source, OpenTelemetry-native APM and observability platform built on ClickHouse unifying distributed traces, logs, metrics, and exception tracking as a self-hosted alternative to Datadog and New Relic.

- **[Grafana k6](https://github.com/grafana/k6)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/k6?style=social&color=white)](https://github.com/grafana/k6/stargazers)  
  Modern open-source developer load and synthetic testing CLI using JavaScript to reproduce race conditions and latency spikes under load.

- **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Horizontally scalable, multi-tenant open-source log aggregation system inspired by Prometheus that indexes only metadata labels for fast, cost-effective developer log debugging.

- **[Apache SkyWalking](https://github.com/apache/skywalking)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/skywalking?style=social&color=white)](https://github.com/apache/skywalking/stargazers)  
  Comprehensive open-source APM and observability platform designed specifically for microservices, cloud-native, and container-based architectures.

- **[Jaeger](https://github.com/jaegertracing/jaeger)** [![GitHub_Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers)  
  CNCF graduated open-source distributed tracing system originally created at Uber for monitoring and troubleshooting complex microservices architectures, root-cause analysis, and latency optimization.

- **[OpenObserve](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  Cloud-native open-source observability platform built in Rust for logs, metrics, traces, and RUM with significantly lower storage costs.

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-performance, end-to-end observability data pipeline built in Rust for collecting, transforming, and routing logs and metrics.

- **[Zipkin](https://github.com/openzipkin/zipkin)** [![GitHub_Stars](https://img.shields.io/github/stars/openzipkin/zipkin?style=social&color=white)](https://github.com/openzipkin/zipkin/stargazers)  
  Lightweight open-source distributed tracing system designed to gather timing data needed to troubleshoot latency problems in service architectures.

- **[Dozzle](https://github.com/amir20/dozzle)** [![GitHub_Stars](https://img.shields.io/github/stars/amir20/dozzle?style=social&color=white)](https://github.com/amir20/dozzle/stargazers)  
  Lightweight, real-time web-based Docker log viewer with live search, regex filtering, and multi-host container debugging.

- **[OpenReplay](https://github.com/openreplay/openreplay)** [![GitHub_Stars](https://img.shields.io/github/stars/openreplay/openreplay?style=social&color=white)](https://github.com/openreplay/openreplay/stargazers)  
  Self-hosted, open-source session replay and developer debugging suite recording user sessions alongside network payloads, console logs, state stores, and performance metrics.

- **[Gatus](https://github.com/TwiN/gatus)** [![GitHub_Stars](https://img.shields.io/github/stars/TwiN/gatus?style=social&color=white)](https://github.com/TwiN/gatus/stargazers)  
  Developer-oriented open-source health dashboard and automated synthetic monitoring service configured via YAML to assert HTTP status codes, response times, JSON payloads, and TLS certificates.

- **[Grafana Pyroscope](https://github.com/grafana/pyroscope)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/pyroscope?style=social&color=white)](https://github.com/grafana/pyroscope/stargazers)  
  Open-source continuous profiling platform enabling developers to capture and visualize CPU, memory, and goroutine flame graphs down to exact lines of code in production.

- **[HyperDX](https://github.com/hyperdxio/hyperdx)** [![GitHub_Stars](https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social&color=white)](https://github.com/hyperdxio/hyperdx/stargazers)  
  Open-source developer-friendly observability platform built on ClickHouse and OpenTelemetry that correlates session replays, logs, traces, and metrics in one interface.

- **[Highlight.io](https://github.com/highlight/highlight)** [![GitHub_Stars](https://img.shields.io/github/stars/highlight/highlight?style=social&color=white)](https://github.com/highlight/highlight/stargazers)  
  Open-source, full-stack monitoring platform combining session replay, error monitoring, logging, and OpenTelemetry tracing in a unified developer workspace.

- **[Coroot](https://github.com/coroot/coroot)** [![GitHub_Stars](https://img.shields.io/github/stars/coroot/coroot?style=social&color=white)](https://github.com/coroot/coroot/stargazers)  
  Open-source eBPF-based observability and debugging platform that automatically builds service dependency maps, profiles code, and pinpoints database/network bottlenecks with zero code changes.

- **[OpenTelemetry (OTel Collector)](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers)  
  CNCF vendor-neutral open-source observability framework providing unified APIs, SDKs, and collectors for instrumenting and exporting traces, metrics, and logs.

- **[Pixie](https://github.com/pixie-io/pixie)** [![GitHub_Stars](https://img.shields.io/github/stars/pixie-io/pixie?style=social&color=white)](https://github.com/pixie-io/pixie/stargazers)  
  CNCF open-source Kubernetes observability tool using eBPF to automatically capture telemetry, service maps, and request/response payloads without manual instrumentation.

- **[Inngest (Event & Workflow Debugger)](https://github.com/inngest/inngest)** [![GitHub_Stars](https://img.shields.io/github/stars/inngest/inngest?style=social&color=white)](https://github.com/inngest/inngest/stargazers)  
  Open-source durable workflow and background job engine featuring a local dev server UI for inspecting step traces, payloads, and retries.

- **[Grafana Tempo](https://github.com/grafana/tempo)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/tempo?style=social&color=white)](https://github.com/grafana/tempo/stargazers)  
  High-scale, open-source distributed tracing backend requiring only object storage (S3/GCS/MinIO) and integrating seamlessly with Grafana, Loki, and Prometheus.

- **[Parca](https://github.com/parca-dev/parca)** [![GitHub_Stars](https://img.shields.io/github/stars/parca-dev/parca?style=social&color=white)](https://github.com/parca-dev/parca/stargazers)  
  Open-source continuous profiling tool powered by eBPF that tracks CPU and memory usage across every container and process over time without instrumentation overhead.

- **[Svix (Webhook Debugging & Delivery)](https://github.com/svix/svix-webhooks)** [![GitHub_Stars](https://img.shields.io/github/stars/svix/svix-webhooks?style=social&color=white)](https://github.com/svix/svix-webhooks/stargazers)  
  Open-source enterprise-grade webhook sending and debugging service providing payload inspection, automatic retries, signature verification, and local forwarding.

- **[GlitchTip](https://gitlab.com/glitchtip/glitchtip-backend)** [![GitLab stars](https://img.shields.io/gitlab/stars/glitchtip%2Fglitchtip-backend?style=social&color=white)](https://gitlab.com/glitchtip/glitchtip-backend/-/starrers)  
  Lightweight, open-source error tracking, uptime monitoring, and performance alerting platform designed as a simple, Sentry-SDK-compatible alternative.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Developer-Monitoring-Debugging&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Developer-Monitoring-Debugging&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Developer Monitoring & Debugging**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing new tools or updates via Pull Requests
- 📢 **Sharing** it with your engineering, SRE, and DevOps teams
- ☕ **[Buying me a coffee / Sponsoring on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!
