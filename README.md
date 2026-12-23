# Awesome-IT-Event-Management

# Awesome-IT-Event-Management

# Top IT Event Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on AIOps Event Correlation, Alert Deduplication & Noise Reduction, Incident Lifecycle Orchestration, On-Call Routing & Runbook Automation*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **IT Event Management**. These systems ingest high-volume infrastructure, APM, log, and cloud monitoring alerts—applying topology-aware event correlation, deduplication, alert noise suppression, root-cause grouping, automated enrichment, and on-call escalation workflows to turn alert storms into actionable incidents.

**Examples** include Dynatrace Event Management, BigPanda, Moogsoft, Datadog Event Management, PagerDuty AIOps, ServiceNow Event Management, Splunk ITSI, Rootly, Incident.io, and Opsgenie (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source AIOps alert correlation and deduplication (`Keep`, `Alertmanager`, `Karma`, `Alerta`), incident response and war-room orchestration (`Dispatch`, `OneUptime`, `Grafana OnCall OSS`, `GoAlert`, `Incidental`), event-driven remediation engines (`StackStorm`, `Robusta`, `Argo Events`), and AI root-cause agents (`Aurora`, `NudgeBee`) — ideal for SREs, NOC engineers, DevOps teams, and platform architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Event Management (Davis AI)](https://dynatrace.com)**  
  AI-powered event management and root-cause analysis engine correlating millions of infrastructure, APM, and log events using real-time Smartscape dependency topology.

- **[BigPanda](https://bigpanda.io)**  
  Enterprise AIOps event correlation and automation platform ingesting alerts from fragmented monitoring tools to suppress noise and accelerate incident triage.

- **[Moogsoft (Dell Technologies)](https://moogsoft.com)**  
  AI-driven observability and event correlation platform clustering anomalous alerts into unified incidents with automated root-cause suggestions.

- **[Datadog Event Management](https://datadoghq.com)**  
  Unified event correlation and alert aggregation engine consolidating signals across Datadog monitors, CloudWatch, Prometheus, and third-party tools into single incidents.

- **[PagerDuty AIOps](https://pagerduty.com)**  
  Real-time event intelligence and noise-reduction platform applying machine learning alert grouping, probable-origin detection, and automated runbook triggers.

- **[ServiceNow Event Management (ITOM Health)](https://servicenow.com)**  
  Enterprise ITOM platform binding infrastructure monitoring events to CMDB service maps to pinpoint business-service impact and auto-create incidents.

- **[Splunk IT Service Intelligence (ITSI)](https://splunk.com)**  
  AIOps and service monitoring solution featuring Event Analytics, adaptive thresholding, predictive health scores, and automated alert aggregation episodes.

- **[Rootly](https://rootly.com)**  
  Modern incident management and on-call automation platform orchestrating Slack/Teams war rooms, automated timelines, retrospectives, and alert routing.

- **[Incident.io](https://incident.io)**  
  Slack-native incident response and on-call platform streamlining alert grouping, escalation schedules, status updates, and AI post-incident reviews.

- **[Opsgenie (Atlassian / Jira Service Management)](https://atlassian.com)**  
  Alerting and on-call event routing platform supporting deduplication rules, maintenance windows, escalation policies, and incident war-room coordination.

## Open-Source GitHub Projects

- **[Keep (`keephq/keep`)](https://github.com)**  
  Apache-2.0 open-source AIOps and alert management platform deduplicating, correlating, and enriching events across Prometheus, Datadog, Sentry, Grafana, and PagerDuty with declarative YAML workflows.

- **[Prometheus Alertmanager (`prometheus/alertmanager`)](https://github.com)**  
  Apache-2.0 CNCF industry-standard alert router handling grouping, deduplication, inhibition (suppressing downstream alerts during root-cause outages), silencing, and webhook dispatch.

- **[Alerta (`alerta/alerta`)](https://github.com)**  
  Apache-2.0 distributed monitoring event aggregator consolidating alerts from Nagios, Zabbix, Prometheus, Sentry, and cloud webhooks into a single deduplicated NOC console.

- **[Dispatch (`Netflix/dispatch`)](https://github.com)**  
  Apache-2.0 crisis and incident management orchestration framework created by Netflix automating Slack channels, Jira tickets, Google Docs, Zoom bridges, and on-call participant paging.

- **[OneUptime (`oneuptime/oneuptime`)](https://github.com)**  
  Apache-2.0 all-in-one observability, event alerting, on-call duty rotation, incident management, and public status page platform.

- **[Grafana OnCall OSS (`grafana/oncall`)](https://github.com)**  
  AGPL-3.0 developer-friendly incident response and event grouping platform supporting alert deduplication, escalation chains, Slack/Telegram/phone alerts, and mobile apps.

- **[GoAlert (`target/goalert`)](https://github.com)**  
  Apache-2.0 open-source on-call scheduling, automated escalation, and multi-channel event notification system (voice, SMS, Slack, webhooks) built in Go by Target.

- **[Karma (`prymitive/karma`)](https://github.com)**  
  Apache-2.0 alert dashboard and aggregation UI uniting multiple Prometheus Alertmanager clusters with smart label grouping, silence management, and noise filtering.

- **[StackStorm (`StackStorm/st2`)](https://github.com)**  
  Apache-2.0 event-driven automation platform wiring infrastructure monitoring events and webhooks to automated enrichment and self-healing remediation rules.

- **[Robusta (`robusta-dev/robusta`)](https://github.com)**  
  MIT-licensed Kubernetes event and alert automation engine intercepting Prometheus alerts to enrich them with pod logs/graphs and run automated remediation playbooks.

- **[Aurora (`Arvo-AI/aurora`)](https://github.com)**  
  Open-source AI-powered agentic incident management and root-cause analysis platform using LangGraph agents to investigate AWS, Azure, GCP, and Kubernetes events.

- **[NudgeBee (`nudgebee/nudgebee`)](https://github.com)**  
  Open-source agentic ops platform for SRE and DevOps teams automating event triage, root-cause diagnostics, and approval-gated runbooks across Kubernetes and multi-cloud stacks.

- **[Incidental (`incidentalhq/incidental`)](https://github.com)**  
  Open-source incident management and response platform built with Python and React integrating directly with Slack war rooms and event timelines.

- **[HolmesGPT (`robusta-dev/holmesgpt`)](https://github.com)**  
  MIT-licensed open-source AI troubleshooting agent investigating Prometheus alerts, Kubernetes events, and cloud logs to deliver automated root-cause analysis inside Slack and Alertmanager.

- **[Kestra (`kestra-io/kestra`)](https://github.com)**  
  Apache-2.0 event-driven declarative YAML workflow orchestrator reacting to infrastructure webhooks, Kafka streams, and monitoring triggers to automate incident pipelines.

- **[Apache Kafka (`apache/kafka`) & Benthos / Redpanda Connect (`redpanda-data/connect`)](https://github.com)**  
  Open-source event streaming and declarative stream-processing backbone widely used to normalize, enrich, and route high-volume IT telemetry events before correlation.

- **[ntfy (`binwiederhier/ntfy`) & Gotify (`gotify/server`)](https://github.com)**  
  Open-source self-hosted push notification servers with native Android/iOS apps delivering instant critical alert overrides from Alertmanager, Keep, and Zabbix.

### Additional Strong Open-Source Options

- **[Zabbix (`zabbix/zabbix`)](https://github.com)** for a GPL-2.0 enterprise infrastructure monitoring platform featuring built-in event correlation rules, root-cause dependency trees, and automated escalations.
- **[kwatch (`abahmed/kwatch`)](https://github.com)** for a lightweight Go Kubernetes event watcher monitoring clusters for `CrashLoopBackOff` and `OOMKilled` events with instant webhook alerts.
- **[Grafana IRM / Incident (`grafana/grafana`)](https://github.com)** for unifying Prometheus/Loki alert rules with incident timelines and post-mortem workflows.
- **[Cabot (`arachnys/cabot`)](https://github.com)** for a self-hosted Python/Django infrastructure monitoring and telephone/SMS/Slack incident alerting service.
- **[Riemann (`riemann/riemann`)](https://github.com)** for an EPL-1.0 low-latency event stream processor aggregating and correlating distributed system events in real time using Clojure.

**Frameworks for building custom systems**: Combine **Prometheus Alertmanager + Keep** (for alert deduplication & AIOps correlation) with **HolmesGPT / Aurora** (for AI root-cause enrichment), **Dispatch / OneUptime / GoAlert** (for incident war rooms & on-call rotations), and **StackStorm / Robusta** (for self-healing remediation) for a complete, vendor-independent IT event management stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
