![Awesome IT Event Management](assets/banner.svg)

<p align="left">
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-IT-Event-Management

## 🌐 Top IT Event Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on AIOps Event Correlation, Alert Deduplication & Noise Reduction, Incident Lifecycle Orchestration, On-Call Routing & Runbook Automation*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **IT Event Management**. These systems ingest high-volume infrastructure, APM, log, and cloud monitoring alerts—applying topology-aware event correlation, deduplication, alert noise suppression, root-cause grouping, automated enrichment, and on-call escalation workflows to turn alert storms into actionable incidents.



**Examples** include Dynatrace Event Management, BigPanda, Moogsoft, Datadog Event Management, PagerDuty AIOps, ServiceNow Event Management, Splunk ITSI, Rootly, Incident.io, and Opsgenie (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source AIOps alert correlation and deduplication (`Keep`, `Alertmanager`, `Karma`, `Alerta`), incident response and war-room orchestration (`Dispatch`, `OneUptime`, `Grafana OnCall OSS`, `GoAlert`, `Incidental`), event-driven remediation engines (`StackStorm`, `Robusta`, `Argo Events`), and AI root-cause agents (`Aurora`, `NudgeBee`) — ideal for SREs, NOC engineers, DevOps teams, and platform architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📚 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global IT Event Management & AIOps market is estimated at **$15B–$20B+ annually** (growing ~15–20% YoY), driven by cloud-native complexity, microservices telemetry, and AI-assisted incident response. The sector is **moderately fragmented**: enterprise observability and ITSM giants (ServiceNow, Datadog, Dynatrace, Splunk/Cisco) hold strong multi-product footholds, while specialized incident/on-call platforms (PagerDuty, BigPanda, Incident.io, Rootly) and vibrant open-source ecosystems compete aggressively on noise reduction and developer workflow integration.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[ServiceNow Event Management (ITOM Health)](https://servicenow.com)** | Enterprise ITOM platform binding infrastructure monitoring events to CMDB service maps to pinpoint business-service impact and auto-create incidents. | Est. $8,000–$25,000+/yr (or ~$1,200–$1,800/node/yr) | Guided 30–60 day PoC via sales (node/event caps per eval agreement) | ~$150B+ market cap (NYSE: NOW) |
| **[Datadog Event Management](https://datadoghq.com)** | Unified event correlation and alert aggregation engine consolidating signals across Datadog monitors, CloudWatch, Prometheus, and third-party tools into single incidents. | $15/host/mo (Infra, annual); Logs $0.10/GB + $1.70/1M events | Free forever up to 5 hosts, 1-day retention, no containers; 14-day full trial | ~$70B–$73B market cap (~$4.5B revenue, NASDAQ: DDOG) |
| **[Opsgenie (Atlassian / Jira Service Management)](https://atlassian.com)** | Alerting and on-call event routing platform supporting deduplication rules, maintenance windows, escalation policies, and incident war-room coordination. | $21.50/agent/mo (JSM Standard, monthly) | Free forever up to 3 agents (1,250 automation steps/mo); 7-day paid trial | ~$31B–$32B market cap (~$6.57B revenue, Atlassian NASDAQ: TEAM) |
| **[Splunk IT Service Intelligence (ITSI)](https://splunk.com)** | AIOps and service monitoring solution featuring Event Analytics, adaptive thresholding, predictive health scores, and automated alert aggregation episodes. | $1,800/yr base (1 GB/day) + ITSI add-on | 30-day enterprise trial via sales (no standalone free tier for ITSI) | $28B acquisition by Cisco |
| **[Dynatrace Event Management (Davis AI)](https://dynatrace.com)** | AI-powered event management and root-cause analysis engine correlating millions of infrastructure, APM, and log events using real-time Smartscape dependency topology. | ~$0.01/host-hr (~$7/mo/host Foundation) or $0.04/host-hr (~$29/mo Infra) | 15-day free trial (full feature evaluation, no permanent free tier) | ~$14B–$15B market cap (~$2.02B revenue, NYSE: DT) |
| **[PagerDuty AIOps](https://pagerduty.com)** | Real-time event intelligence and noise-reduction platform applying machine learning alert grouping, probable-origin detection, and automated runbook triggers. | $2,800/yr (Reliability Starter, ~10 seats) or $21/user/mo (Pro) | Free forever up to 5 users, 1 schedule, 100 SMS/phone/mo; 14-day trial | ~$1.2B–$1.3B market cap (~$493M revenue, NYSE: PD) |
| **[BigPanda](https://bigpanda.io)** | Enterprise AIOps event correlation and automation platform ingesting alerts from fragmented monitoring tools to suppress noise and accelerate incident triage. | Est. $6,000/user/yr (20,000 universal credit minimum) | ~4-week guided Proof of Value (POV) via sales (no self-serve trial) | $1.2B valuation (Series E) |
| **[Incident.io](https://incident.io)** | Slack-native incident response and on-call platform streamlining alert grouping, escalation schedules, status updates, and AI post-incident reviews. | $15/user/mo (Team, annual) / $19/user/mo (monthly) | Free forever Basic (1 on-call schedule, 1 workflow, 2 integrations, no API) | ~$400M valuation (~$10M–$20M est. ARR, Series B) |
| **[Rootly](https://rootly.com)** | Modern incident management and on-call automation platform orchestrating Slack/Teams war rooms, automated timelines, retrospectives, and alert routing. | $20/user/mo per product (or $1/yr for <25 employees) | 14-day free trial (no upfront payment required) | ~$50M–$188M est. valuation (Series A / growth est.) |
| **[Moogsoft (Dell Technologies)](https://moogsoft.com)** | AI-driven observability and event correlation platform clustering anomalous alerts into unified incidents with automated root-cause suggestions. | Est. $833/mo baseline (custom Dell APEX AIOps quotes) | Guided PoC upon request via Dell sales (no public self-serve trial) | Acquired by Dell Technologies (undisclosed; ~$94M VC raised) |



## 🛠️ Open-Source GitHub Projects

- **[Grafana IRM / Incident (`grafana/grafana`)](https://github.com/grafana/grafana)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Apache-2.0 observability and incident response platform unifying Prometheus/Loki alert rules with incident timelines and post-mortem workflows.

- **[ntfy (`binwiederhier/ntfy`)](https://github.com/binwiederhier/ntfy)** [![GitHub Repo stars](https://img.shields.io/github/stars/binwiederhier/ntfy?style=social&color=white)](https://github.com/binwiederhier/ntfy/stargazers)  
  Apache-2.0/GPL-2.0 self-hosted push notification server with native Android/iOS apps delivering instant critical alert overrides from Alertmanager, Keep, and Zabbix.

- **[Apache Kafka (`apache/kafka`)](https://github.com/apache/kafka)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)  
  Apache-2.0 distributed event streaming backbone widely used to normalize, enrich, and route high-volume IT telemetry events before correlation.

- **[Kestra (`kestra-io/kestra`)](https://github.com/kestra-io/kestra)** [![GitHub Repo stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Apache-2.0 event-driven declarative YAML workflow orchestrator reacting to infrastructure webhooks, Kafka streams, and monitoring triggers to automate incident pipelines.

- **[Gotify (`gotify/server`)](https://github.com/gotify/server)** [![GitHub Repo stars](https://img.shields.io/github/stars/gotify/server?style=social&color=white)](https://github.com/gotify/server/stargazers)  
  MIT-licensed self-hosted simple server for sending and receiving real-time alert notifications via WebSocket and REST APIs.

- **[Keep (`keephq/keep`)](https://github.com/keephq/keep)** [![GitHub Repo stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers)  
  Apache-2.0 open-source AIOps and alert management platform deduplicating, correlating, and enriching events across Prometheus, Datadog, Sentry, Grafana, and PagerDuty with declarative YAML workflows.

- **[Redpanda Connect (`redpanda-data/connect`)](https://github.com/redpanda-data/connect)** [![GitHub Repo stars](https://img.shields.io/github/stars/redpanda-data/connect?style=social&color=white)](https://github.com/redpanda-data/connect/stargazers)  
  Apache-2.0 declarative stream processor for normalizing, enriching, and routing high-volume IT events and alerts.

- **[Prometheus Alertmanager (`prometheus/alertmanager`)](https://github.com/prometheus/alertmanager)** [![GitHub Repo stars](https://img.shields.io/github/stars/prometheus/alertmanager?style=social&color=white)](https://github.com/prometheus/alertmanager/stargazers)  
  Apache-2.0 CNCF industry-standard alert router handling grouping, deduplication, inhibition (suppressing downstream alerts during root-cause outages), silencing, and webhook dispatch.

- **[OneUptime (`oneuptime/oneuptime`)](https://github.com/oneuptime/oneuptime)** [![GitHub Repo stars](https://img.shields.io/github/stars/oneuptime/oneuptime?style=social&color=white)](https://github.com/oneuptime/oneuptime/stargazers)  
  Apache-2.0 all-in-one observability, event alerting, on-call duty rotation, incident management, and public status page platform.

- **[Zabbix (`zabbix/zabbix`)](https://github.com/zabbix/zabbix)** [![GitHub Repo stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers)  
  GPL-2.0 enterprise infrastructure monitoring platform featuring built-in event correlation rules, root-cause dependency trees, and automated escalations.

- **[StackStorm (`StackStorm/st2`)](https://github.com/StackStorm/st2)** [![GitHub Repo stars](https://img.shields.io/github/stars/StackStorm/st2?style=social&color=white)](https://github.com/StackStorm/st2/stargazers)  
  Apache-2.0 event-driven automation platform wiring infrastructure monitoring events and webhooks to automated enrichment and self-healing remediation rules.

- **[Dispatch (`Netflix/dispatch`)](https://github.com/Netflix/dispatch)** [![GitHub Repo stars](https://img.shields.io/github/stars/Netflix/dispatch?style=social&color=white)](https://github.com/Netflix/dispatch/stargazers)  
  Apache-2.0 crisis and incident management orchestration framework created by Netflix automating Slack channels, Jira tickets, Google Docs, Zoom bridges, and on-call participant paging.

- **[Cabot (`arachnys/cabot`)](https://github.com/arachnys/cabot)** [![GitHub Repo stars](https://img.shields.io/github/stars/arachnys/cabot?style=social&color=white)](https://github.com/arachnys/cabot/stargazers)  
  MIT-licensed self-hosted Python/Django infrastructure monitoring and telephone/SMS/Slack incident alerting service.

- **[Riemann (`riemann/riemann`)](https://github.com/riemann/riemann)** [![GitHub Repo stars](https://img.shields.io/github/stars/riemann/riemann?style=social&color=white)](https://github.com/riemann/riemann/stargazers)  
  EPL-1.0 low-latency event stream processor aggregating and correlating distributed system events in real time using Clojure.

- **[HolmesGPT (`robusta-dev/holmesgpt`)](https://github.com/robusta-dev/holmesgpt)** [![GitHub Repo stars](https://img.shields.io/github/stars/robusta-dev/holmesgpt?style=social&color=white)](https://github.com/robusta-dev/holmesgpt/stargazers)  
  MIT-licensed open-source AI troubleshooting agent investigating Prometheus alerts, Kubernetes events, and cloud logs to deliver automated root-cause analysis inside Slack and Alertmanager.

- **[Grafana OnCall OSS (`grafana/oncall`)](https://github.com/grafana/oncall)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/oncall?style=social&color=white)](https://github.com/grafana/oncall/stargazers)  
  AGPL-3.0 developer-friendly incident response and event grouping platform supporting alert deduplication, escalation chains, Slack/Telegram/phone alerts, and mobile apps.

- **[Robusta (`robusta-dev/robusta`)](https://github.com/robusta-dev/robusta)** [![GitHub Repo stars](https://img.shields.io/github/stars/robusta-dev/robusta?style=social&color=white)](https://github.com/robusta-dev/robusta/stargazers)  
  MIT-licensed Kubernetes event and alert automation engine intercepting Prometheus alerts to enrich them with pod logs/graphs and run automated remediation playbooks.

- **[GoAlert (`target/goalert`)](https://github.com/target/goalert)** [![GitHub Repo stars](https://img.shields.io/github/stars/target/goalert?style=social&color=white)](https://github.com/target/goalert/stargazers)  
  Apache-2.0 open-source on-call scheduling, automated escalation, and multi-channel event notification system (voice, SMS, Slack, webhooks) built in Go by Target.

- **[Argo Events (`argoproj/argo-events`)](https://github.com/argoproj/argo-events)** [![GitHub Repo stars](https://img.shields.io/github/stars/argoproj/argo-events?style=social&color=white)](https://github.com/argoproj/argo-events/stargazers)  
  Apache-2.0 event-driven workflow automation framework for Kubernetes triggering remediation and pipelines from webhooks, S3, Kafka, and monitoring alerts.

- **[Karma (`prymitive/karma`)](https://github.com/prymitive/karma)** [![GitHub Repo stars](https://img.shields.io/github/stars/prymitive/karma?style=social&color=white)](https://github.com/prymitive/karma/stargazers)  
  Apache-2.0 alert dashboard and aggregation UI uniting multiple Prometheus Alertmanager clusters with smart label grouping, silence management, and noise filtering.

- **[Alerta (`alerta/alerta`)](https://github.com/alerta/alerta)** [![GitHub Repo stars](https://img.shields.io/github/stars/alerta/alerta?style=social&color=white)](https://github.com/alerta/alerta/stargazers)  
  Apache-2.0 distributed monitoring event aggregator consolidating alerts from Nagios, Zabbix, Prometheus, Sentry, and cloud webhooks into a single deduplicated NOC console.

- **[kwatch (`abahmed/kwatch`)](https://github.com/abahmed/kwatch)** [![GitHub Repo stars](https://img.shields.io/github/stars/abahmed/kwatch?style=social&color=white)](https://github.com/abahmed/kwatch/stargazers)  
  MIT-licensed lightweight Go Kubernetes event watcher monitoring clusters for `CrashLoopBackOff` and `OOMKilled` events with instant webhook alerts.

- **[Incidental (`incidentalhq/incidental`)](https://github.com/incidentalhq/incidental)** [![GitHub Repo stars](https://img.shields.io/github/stars/incidentalhq/incidental?style=social&color=white)](https://github.com/incidentalhq/incidental/stargazers)  
  Open-source incident management and response platform built with Python and React integrating directly with Slack war rooms and event timelines.

- **[NudgeBee (`nudgebee/nudgebee`)](https://github.com/nudgebee/nudgebee)** [![GitHub Repo stars](https://img.shields.io/github/stars/nudgebee/nudgebee?style=social&color=white)](https://github.com/nudgebee/nudgebee/stargazers)  
  Open-source agentic ops platform for SRE and DevOps teams automating event triage, root-cause diagnostics, and approval-gated runbooks across Kubernetes and multi-cloud stacks.

- **[Aurora (`Arvo-AI/aurora`)](https://github.com/Arvo-AI/aurora)** [![GitHub Repo stars](https://img.shields.io/github/stars/Arvo-AI/aurora?style=social&color=white)](https://github.com/Arvo-AI/aurora/stargazers)  
  Open-source AI-powered agentic incident management and root-cause analysis platform using LangGraph agents to investigate AWS, Azure, GCP, and Kubernetes events.

**Frameworks for building custom systems**: Combine **Prometheus Alertmanager + Keep** (for alert deduplication & AIOps correlation) with **HolmesGPT / Aurora** (for AI root-cause enrichment), **Dispatch / OneUptime / GoAlert** (for incident war rooms & on-call rotations), and **StackStorm / Robusta** (for self-healing remediation) for a complete, vendor-independent IT event management stack.

## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Open a pull request.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-IT-Event-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-IT-Event-Management&type=date&legend=top-left)

## 💖 Support

Thank you for visiting **Awesome-IT-Event-Management**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your SRE, DevOps, and platform engineering community

[![Sponsor](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Sponsor%20on%20GitHub-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)

## ⚠️ Disclaimer

All trademarks, logos, and brand names are the property of their respective owners. Pricing, free tier limits, and valuations are compiled from public sources and may change over time.

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-IT-Event-Management&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-IT-Event-Management_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-IT-Event-Management_growth.svg">
  </picture>
</a>
