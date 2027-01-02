# Switchyard

**A self-hosted LLM traffic control plane.** Switchyard sits between your applications and LLM providers. Every team gets its own API key, rate limit and monthly budget, calls fail over between providers and keys without the application noticing, and finance sees exactly what each team spends. Applications keep using any OpenAI-compatible SDK.

| Repo | What it owns |
|---|---|
| [switchyard-platform](https://github.com/switchyard-hq/switchyard-platform) | Start here: the contracts between the services, the local stack (Compose, the edge, monitoring), the acceptance tests, the runbooks |
| [llm-gateway](https://github.com/switchyard-hq/llm-gateway) | `/v1/chat/completions`: team keys, rate limits, budgets, the model chain with retries, fallback and breakers |
| [team-manager](https://github.com/switchyard-hq/team-manager) | Teams, their limits and budgets, API keys, the people who may use the console and the audit log |
| [usage-ledger](https://github.com/switchyard-hq/usage-ledger) | Every call's usage, once each; spend reports and each team's month-to-date spend |
| [admin-console](https://github.com/switchyard-hq/admin-console) | The operator's web app |
| [knowledge-base](https://github.com/switchyard-hq/knowledge-base) | Optional. `/v1/knowledge/query`: answers from your company's files, with checked sources; pay and personal data kept out |
| [agent-runner](https://github.com/switchyard-hq/agent-runner) | Optional. `/v1/agents/runs`: AI agents that research a goal in those files and draft a ticket a person approves |
| [go-service-kit](https://github.com/hammadallauddin/go-service-kit) | The library the three Go services share |

The services talk only through the contracts in the switchyard-platform repo: Kafka events and internal HTTP APIs. Each owns its own data.

To run it all on your machine, follow [Getting started](https://github.com/switchyard-hq/switchyard-platform#getting-started). Switchyard is licensed under Apache 2.0.
