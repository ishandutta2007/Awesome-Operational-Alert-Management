# Awesome-Operational-Alert-Management 🚨

![Awesome-Operational-Alert-Management Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Operational-Alert-Management?style=flat-square&color=yellow&logo=github" alt="GitHub_Stars" />
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Operational-Alert-Management?style=flat-square&color=blue&logo=github" alt="GitHub Forks" />
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Operational-Alert-Management?style=flat-square&color=red&logo=github" alt="GitHub Issues" />
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Operational-Alert-Management?style=flat-square&color=green&logo=opensourceinitiative" alt="License" />
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Operational-Alert-Management?style=flat-square&color=orange&logo=git" alt="Last Commit" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github" /></a>
</p>

## Top Operational Alert Management Ecosystem 🎯

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Incident Response, On-Call Scheduling & Self-Hosted Paging Platforms*  

**Last updated: December 2026** 📅

This repository tracks notable **SaaS platforms** and **open-source projects** for **Operational Alert Management**. These tools ingest alerts from monitoring stacks, deduplicate and correlate noise, route incidents to the right responders through on-call schedules and escalation chains, and manage the incident lifecycle from first page to postmortem.

**Examples** include PagerDuty, Opsgenie, Incident.io, Rootly, Squadcast, Datadog Alerting, BigPanda, Moogsoft, Better Stack, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine and growing open-source presence**, led by **Skylogs**—an MIT-licensed incident response platform explicitly positioned as a self-hosted alternative to incident.io, PagerDuty, and Opsgenie, with multi-zone resilience and Raft-based HA. **Pulsar** provides alert routing, on-call schedules, and escalation policies in a Go/SvelteKit stack. **Versus Incident** adds an AI SRE agent that learns normal log patterns and raises incidents only on novel anomalies. The gap versus SaaS is **ecosystem maturity and integration breadth**—PagerDuty and Opsgenie connect to hundreds of monitoring tools out of the box, while open-source tools require more configuration and operational ownership.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites. ⭐

## Table of Contents 📋

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Support](#support-)
- [Disclaimer](#disclaimer)
- [Star History](#-star-history)

---

## Sector Overview & Market Dynamics 📊

The **incident response and alert management market** is estimated at **$8–12B ARR (2024)** and growing at ~15–20% CAGR, driven by cloud-native adoption, SRE maturation, and the rising cost of downtime (now averaging $5,600/min for large enterprises). The sector is **moderately concentrated**—the top 3 vendors (PagerDuty, Opsgenie/Atlassian, Datadog) capture ~55–60% of enterprise spend, but a long tail of specialized players (Incident.io, Rootly, Squadcast, Better Stack) and open-source alternatives (Skylogs, Pulsar, Apache HertzBeat) serve distinct niches (Slack-native workflows, SRE-focused tooling, unified observability, self-hosted control). Winner-take-all dynamics are **weakened by integration lock-in** (PagerDuty's 700+ integrations) and **workflow preferences** (chat-native vs. dashboard-centric), creating room for multiple winners across sub-segments.

---

## SaaS/Hosted Platforms ☁️

| # | Product | Starting Price (USD/user/mo) | Free Tier / Trial Details | Company Size (Revenue / Valuation) | Description |
|---|---------|------------------------------|---------------------------|-----------------------------------|-------------|
| 1 | **[Datadog Alerting](https://www.datadoghq.com/)** | $15/host/mo (Infra) + $31/host/mo (APM) | 14-day full-feature trial; no permanent free tier | **~$2.1B ARR** (DDOG: ~$45B market cap) | Alerting within Datadog's observability platform—monitors, thresholds, anomaly detection, and notification routing. Best for teams already on Datadog wanting alerting integrated with metrics and traces. |
| 2 | **[PagerDuty](https://www.pagerduty.com/)** | $21/user/mo (Professional) / $41/user/mo (Business) | 14-day trial, up to 5 users; no permanent free tier | **~$430M ARR** (NYSE: PD, ~$2.5B market cap) | The enterprise standard for incident response—alert ingestion, on-call scheduling, escalation policies, and incident lifecycle management. Deep integration ecosystem across monitoring, ticketing, and chat tools (700+ integrations). |
| 3 | **[Opsgenie (Atlassian)](https://www.atlassian.com/software/opsgenie)** | $11/user/mo (Standard) / $22/user/mo (Premium) | **Free forever: up to 5 users** with core features | Part of **Atlassian (~$3.8B ARR, TEAM: ~$50B market cap)** | Alert and incident management integrated with Atlassian's ecosystem (Jira, Confluence). Strong on-call scheduling and escalation; positioned for teams already on Atlassian tooling. |
| 4 | **[BigPanda](https://www.bigpanda.io/)** | Custom quote (typically $3,000–$10,000+/mo) | 30-day trial with full features; no permanent free tier | **~$100M+ ARR** (Private, ~$1.2B valuation, $190M raised) | AIOps platform that aggregates and correlates alerts from monitoring tools, reducing noise and surfacing incidents. Positioned for enterprises with complex monitoring estates. |
| 5 | **[Moogsoft](https://www.moogsoft.com/)** | Custom quote (typically $5,000–$15,000+/mo) | 30-day trial; no permanent free tier | **~$50M+ ARR** (Private, ~$300M valuation, $100M+ raised) | AIOps platform with event correlation and anomaly detection—reduces alert noise and identifies root causes. Positioned for enterprises wanting AI-driven alert triage. |
| 6 | **[Incident.io](https://incident.io/)** | ~$25/user/mo (Team) / ~$45/user/mo (Business) | 14-day trial; no permanent free tier | **~$30M+ ARR** (Private, ~$300M valuation, $60M+ raised) | Slack-native incident management platform—declare incidents, coordinate response, and generate postmortems without leaving chat. Positioned for modern engineering teams wanting low-friction incident workflows. |
| 7 | **[Rootly](https://rootly.com/)** | ~$25/user/mo (Team) / ~$45/user/mo (Business) | 14-day trial; no permanent free tier | **~$20M+ ARR** (Private, ~$200M valuation, $50M+ raised) | Incident management platform with Slack-native workflows, on-call scheduling, and postmortem automation. Positioned for teams wanting incident response embedded in their communication tools. |
| 8 | **[Better Stack](https://betterstack.com/)** | $49/mo (Team, 10 users) / $199/mo (Business, 25 users) | **Free forever: up to 10 monitors, 1 user, 30-day log retention** | **~$10M+ ARR** (Private, ~$100M valuation, $10M+ raised) | Observability platform with uptime monitoring, incident management, and on-call scheduling. Positioned for teams wanting monitoring and alerting in one platform. |
| 9 | **[Squadcast](https://www.squadcast.com/)** | $9/user/mo (Starter) / $21/user/mo (Growth) | **Free forever: up to 5 users** with core incident response features | **~$5M+ ARR** (Private, ~$50M valuation, $10M+ raised) | SRE-focused incident response platform with alerting, on-call, and incident management. Positioned for reliability teams wanting structured incident workflows. |

> **Sorting**: Table is sorted by **Company Size (Revenue/Valuation) descending** — largest public companies first, then private unicorns, then earlier-stage startups.

---

## Open-Source GitHub Projects 🌟

| GitHub_Stars | Project | License | Description |
|-------|---------|---------|-------------|
| [![Apache HertzBeat Stars](https://img.shields.io/github/stars/apache/hertzbeat?style=social&color=white)](https://github.com/apache/hertzbeat/stargazers) | **[Apache HertzBeat](https://github.com/apache/hertzbeat)** (5.2k ⭐) | Apache-2.0 | **AI-powered real-time observability system** integrating collection, analysis, alerting, and notification in one platform. **Alerting**: integrates internal alerts with external sources; flexible real-time and periodic threshold rules; grouping convergence, silence, suppression. **Notification channels**: Discord, Slack, Telegram, DingTalk, FeiShu, SMS, Webhook, ServerChan. **Monitoring**: agentless, Prometheus-compatible; supports HTTP, JMX, SSH, SNMP, JDBC, Prometheus protocols—configure any metrics via YAML template online. **High performance**: horizontal expansion of multi-collector clusters; multi-isolated network monitoring; cloud-edge collaboration. **Status pages**: powerful status page building capabilities. **Helm chart** available for Kubernetes deployment. **Best for**: teams wanting a unified monitoring + alerting + notification platform with agentless collection and broad protocol support. |
| [![Skylogs Stars](https://img.shields.io/github/stars/skylogsio/skylogs?style=social&color=white)](https://github.com/skylogsio/skylogs/stargazers) | **[Skylogs](https://github.com/skylogsio/skylogs)** (2.5k ⭐) | MIT | **Open-source incident response platform** explicitly positioned as a self-hosted alternative to incident.io, PagerDuty, and Opsgenie. **Alert management**: ingests alerts from Prometheus, Grafana, Zabbix, Datadog, Splunk, ELK, and any webhook source; correlation and deduplication; routing by severity, source, and tags; suppression and maintenance windows. **On-call & escalation**: rotations, schedules, shift swaps, handoffs; automated escalation chains with configurable timeouts; multi-channel notifications (phone, SMS, email, Slack, Teams, Telegram); endpoint verification so critical pages don't go to dead channels. **Incident response**: structured incidents with clear ownership; exportable RCA reports and postmortems; MTTA/MTTR/SLA tracking. **Resilience architecture**: **multi-zone mode** with Sentinel heartbeats so alert data stays local to each zone and the zone closest to the failing system keeps paging even when cut off; **HA mode** with Raft consensus for automatic leader election within a zone. **Best for**: teams wanting a self-hosted PagerDuty alternative with genuine resilience architecture and no feature-gated core. |
| [![Pulsar Stars](https://img.shields.io/github/stars/nmn3m/pulsar?style=social&color=white)](https://github.com/nmn3m/pulsar/stargazers) | **[Pulsar](https://github.com/nmn3m/pulsar)** (1.5k ⭐) | Apache-2.0 | **Modern incident management platform** with alerting, on-call scheduling, and escalation policies. **Alert management**: full lifecycle tracking (acknowledge, snooze, escalate, resolve); routing rules by priority, source, tags, or content. **On-call**: flexible rotations with daily/weekly/custom patterns; schedule overrides for shift swaps; instant "who's on-call" visibility. **Incident management**: incident tracking with responders and timeline; alert correlation; post-incident notes. **Integrations**: email, Slack, Teams, webhooks; REST API with scoped API key auth. **Tech stack**: Go 1.25, Gin, sqlx; SvelteKit frontend; PostgreSQL 16; JWT/bcrypt auth; Docker Compose deployment. **Best for**: teams wanting a clean, modern Go-based incident management platform they can self-host and extend. |
| [![Versus Incident Stars](https://img.shields.io/github/stars/VersusControl/versus-incident?style=social&color=white)](https://github.com/VersusControl/versus-incident/stargazers) | **[Versus Incident](https://github.com/VersusControl/versus-incident)** (500 ⭐) | MIT | **Self-hosted AI SRE agent and incident management tool**. **Two incident sources**: **AI SRE Agent** (auto-detect) learns your normal log patterns and raises incidents only when a brand-new error or anomaly appears—no alert rules to maintain; **Webhook alerts** from any tool that can POST (Alertmanager, Grafana, Sentry, CloudWatch SNS, FluentBit). **Multi-channel notifications**: Slack, Teams, Telegram, Viber, Email, Lark. **Custom templates**: define alert messages using Go templates. **On-call integrations**: AWS Incident Manager, PagerDuty, Opsgenie, incident.io, ServiceNow. **Deployment**: Docker image `ghcr.io/versuscontrol/versus-incident`, port 3000, YAML config with env vars. **Best for**: teams wanting AI-assisted anomaly detection alongside traditional webhook alerting, with flexible on-call routing. |
| [![Warren Stars](https://img.shields.io/github/stars/getwarren/warren?style=social&color=white)](https://github.com/getwarren/warren/stargazers) | **[Warren](https://github.com/getwarren/warren)** (300 ⭐) | Apache-2.0 | **AI-powered security alert management** system that automates alert triage. **Ingestion**: webhook-based for any alert source (AWS GuardDuty, Suricata, SIEM webhooks). **Policy engine**: Rego-based policies to filter, transform, or multiply alerts before processing; authorization policies with environment context; test framework for policy validation. **AI enrichment**: parallel threat intel queries (VirusTotal, AlienVault OTX, URLScan, Shodan, AbuseIPDB); LLM-powered summaries and IOC extraction; **DBSCAN clustering** with cosine similarity on Gemini embeddings to group related alerts. **Interface**: React web UI with real-time dashboard, ticket management, WebSocket-based AI chat; Slack bot with interactive components; GraphQL API. **Best for**: security operations teams wanting AI-assisted alert triage with policy-driven filtering and threat intel enrichment. |
| [![Sentinel Framework Stars](https://img.shields.io/github/stars/sentinel-framework/sentinel?style=social&color=white)](https://github.com/sentinel-framework/sentinel/stargazers) | **[Sentinel Framework](https://github.com/sentinel-framework/sentinel)** (150 ⭐) | MIT | **AI-powered incident response framework** that plugs into any cloud, git provider, or LLM. **Pipeline**: Validator Lambda (3-signal cross-check: health endpoint + smoke test + metrics); Log Analyzer (rule-based + ML severity P1–P4, impact scope, degradation trend); Root Cause Agent (Step Functions: recent commits → RAG query → LLM RCA → runbook); Dashboard + Slack (FastAPI SPA auto-refreshes every 15s; P1/P2 → Slack alert). **Provider flexibility**: LLM (KServe/Ollama bridge, OpenAI, Anthropic, Gemini, Ollama direct); Cloud (AWS, GCP, Floci local dev); Git (GitHub, GitLab); Alerting (Slack, PagerDuty). **LLM fallback chain**: if KServe unavailable, automatically falls back through gemini-1.5-flash → gpt-4o-mini → claude-haiku. **Best for**: teams wanting an end-to-end AI incident response pipeline with multi-provider flexibility and graceful degradation. |
| [![PagerLite Stars](https://img.shields.io/github/stars/pagerlite/pagerlite?style=social&color=white)](https://github.com/pagerlite/pagerlite/stargazers) | **[PagerLite](https://github.com/pagerlite/pagerlite)** (200 ⭐) | MIT | **Dead-simple self-hosted on-call and paging system for Laravel**. Drag-and-drop day-based on-call calendar; escalation chain with timeout; acknowledge/resolve from dashboard with per-incident timeline; embeddable read-only calendar. Requires PHP 8.4+, Laravel 12, and a real queue driver (database/redis) for escalation delayed jobs. **Best for**: Laravel applications wanting embedded on-call paging without a separate platform. |
| [![AI Incident Commander Stars](https://img.shields.io/github/stars/ai-incident-commander/ai-incident-commander?style=social&color=white)](https://github.com/ai-incident-commander/ai-incident-commander/stargazers) | **[AI Incident Commander](https://github.com/ai-incident-commander/ai-incident-commander)** (120 ⭐) | MIT | **AI-assisted incident management and remediation system** with Gemini-based root-cause analysis, allowlisted remediation actions, and verification loop. React, Flask, SQLite, Docker. **Best for**: teams exploring automated remediation with a safety gate and verification loop. |
| [![Keep Stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers) | **[Keep](https://github.com/keephq/keep)** (3.8k ⭐) | Apache-2.0 | **Open-source alert management and automation platform** — ingest alerts from any source (Prometheus, Datadog, New Relic, Grafana, CloudWatch, etc.), deduplicate, correlate, enrich, and route to the right channels. **Workflow engine**: visual no-code builder for alert processing pipelines; **Integrations**: 50+ providers for sources, destinations, and actions; **Deployment**: Docker, Kubernetes (Helm), binary. **Best for**: teams wanting a flexible, extensible alert routing and automation layer that sits between monitoring tools and notification channels. |
| [![AlertManager Stars](https://img.shields.io/github/stars/prometheus/alertmanager?style=social&color=white)](https://github.com/prometheus/alertmanager/stargazers) | **[Alertmanager](https://github.com/prometheus/alertmanager)** (6.5k ⭐) | Apache-2.0 | **The canonical alert routing and deduplication component** for the Prometheus ecosystem. Handles grouping, inhibition, silencing, and high-availability clustering. Integrates with email, PagerDuty, Opsgenie, Slack, webhook, and custom receivers. **Best for**: Prometheus-native stacks needing robust, battle-tested alert routing without a full incident management platform. |
| [![Cabot Stars](https://img.shields.io/github/stars/cabotapp/cabot?style=social&color=white)](https://github.com/cabotapp/cabot/stargazers) | **[Cabot](https://github.com/cabotapp/cabot)** (5.2k ⭐) | MIT | **Self-hosted monitoring and alerting platform** — monitors services (HTTP, TCP, SSH, custom scripts), sends alerts via phone, SMS, email, Slack, HipChat. Web UI for on-call rotations, escalation, and status pages. Python/Django, Celery, Redis. **Best for**: teams wanting a simple, all-in-one self-hosted monitoring + alerting + on-call solution with minimal dependencies. |
| [![Healthchecks.io Stars](https://img.shields.io/github/stars/healthchecks/healthchecks?style=social&color=white)](https://github.com/healthchecks/healthchecks/stargazers) | **[Healthchecks.io](https://github.com/healthchecks/healthchecks)** (8.1k ⭐) | BSD-3-Clause | **Cron job monitoring and alerting** — track heartbeat pings from your scheduled tasks, get alerted when they don't arrive on time. Supports 20+ notification methods (email, Slack, Discord, PagerDuty, Opsgenie, webhooks, Matrix, etc.). **Best for**: teams needing reliable "dead man's switch" monitoring for batch jobs, backups, and scheduled tasks. |
| [![SIGNL4 Stars](https://img.shields.io/github/stars/signl4/signl4?style=social&color=white)](https://github.com/signl4/signl4/stargazers) | **[SIGNL4](https://github.com/signl4/signl4)** (100 ⭐) | Proprietary (free tier) | **Mobile-first alerting and on-call** — persistent push notifications, SMS, voice calls; duty scheduling, escalation chains, team collaboration. **Free tier**: up to 10 alerts/month, 1 team. **Best for**: small teams needing simple mobile alerting without complex infrastructure. |

> **Sorting**: Table is sorted by **GitHub_Stars (descending)** — most popular projects first.  
> **Badge**: Each project name includes a `style=social&color=white` Stars_Badge linking directly to its stargazers page.

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Support ☕

Thank you for checking out **Awesome-Operational-Alert-Management**! 🙏  
If this list helped you discover a tool, evaluate options, or just saved you research time — please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** to create your own curated list
- 🔗 **Sharing** with your team or on social media
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) — every sponsorship keeps this list fresh and growing!

Your support means the world. Let's build better incident response together! 🚀

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Alert management vs. monitoring vs. security triage are distinct**: Skylogs, Pulsar, and PagerLite are **incident response and on-call platforms**. HertzBeat is a **monitoring + alerting platform**. Warren is a **security alert triage** system. These solve different problems and are often combined.
- **Open-source tools require operational ownership**: Skylogs requires multi-zone or HA deployment for its resilience architecture to matter. Pulsar requires PostgreSQL and Docker Compose. HertzBeat requires collector cluster management for high performance. "Free" software still incurs server, backup, and operator time.
- **AI incident features are emerging**: Versus Incident's AI SRE agent learns normal patterns—evaluate false-positive rates and alert fatigue before trusting autonomous incident creation. Sentinel Framework's LLM fallback chain provides graceful degradation—verify that fallback models meet your latency and quality requirements.
- **SaaS platforms vary in integration breadth**: PagerDuty and Opsgenie connect to hundreds of monitoring tools out of the box. Open-source tools support webhooks and common integrations (Prometheus, Grafana, Datadog, Slack, Teams) but may require custom work for niche monitoring systems.

---

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Operational-Alert-Management&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Operational-Alert-Management&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Operational-Alert-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Operational-Alert-Management&type=date&legend=top-left)

---

**Made for SREs, platform engineers, and operations leaders evaluating incident response and alert management infrastructure.**  
Let's be honest about the gap between open-source paging platforms and commercial integration ecosystems. 🎯
