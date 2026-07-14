# Incident Response Agent

An autonomous agent built with **AutoGen** that monitors production alerts, triages incidents, and executes runbook actions. Uses a ReAct reasoning loop to decide which diagnostic tools to invoke based on alert context.

## What It Does

When a PagerDuty alert fires, this agent:

1. Pulls alert metadata and recent logs from the affected service
2. Correlates with recent deployments and config changes
3. Runs diagnostic checks (health endpoints, resource metrics, error rate queries)
4. Suggests or auto-executes remediation steps from the runbook
5. Posts a summary to the incident Slack channel

The agent supports tool-calling for interacting with external systems: Prometheus queries, kubectl commands, and Slack API calls.

## Architecture

The agent uses AutoGen's multi-agent conversation pattern with three specialized agents:

- **Triage Agent** — classifies severity and identifies affected components
- **Diagnostics Agent** — runs health checks and metric queries
- **Remediation Agent** — executes runbook steps with human-in-the-loop approval

## Environment Variables

- `PAGERDUTY_API_KEY` — required, for reading alert details
- `SLACK_BOT_TOKEN` — required, for posting to incident channels
- `PROMETHEUS_URL` — required, for metric queries
- `KUBECONFIG_PATH` — optional, for kubectl access to the cluster
- `AUTO_REMEDIATE` — optional, set to `true` to skip human approval (default: `false`)

## Getting Started

```bash
pip install -r requirements.txt
export PAGERDUTY_API_KEY=your-key
python main.py
```
