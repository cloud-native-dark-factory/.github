# Cloud Native Dark Factory

An open-source progressive delivery and automated repair stack built with Kubernetes, Argo CD, Argo Rollouts, Argo Workflows, Quarkus, and LangChain4j.

When a release passes unit tests and health checks but breaks a business outcome under live traffic, the factory investigates the failure with an analysis agent and a System One decision model, decides whether to gather more evidence or repair, generates a test-verified fix inside an isolated Kubernetes sandbox, verifies the fix in CI, and ships it through another canary rollout.

## Architecture

```mermaid
flowchart LR
    Spec["Spec or PR"] --> CI["CI pipeline (Argo Workflows)"]
    CI -->|"POST /analyze"| Agent["kubernetes-aiops-agent"]
    Agent -->|"POST /v1/systemone"| Decider["System One decision model"]
    CI -->|"verified within policy"| Merge["Merge and GitOps sync (Argo CD)"]
    Merge --> Canary["Canary rollout (Argo Rollouts)"]
    Canary -->|"AI metric plugin"| Agent
    Agent -->|"rollback + code defect (A2A)"| Sandbox["sandbox-coding-agent"]
    Sandbox -->|"verified fix PR"| CI
```

## Repositories

| Repository | Stack | Role |
|---|---|---|
| [kubernetes-aiops-agent](https://github.com/cloud-native-dark-factory/kubernetes-aiops-agent) | Java / Quarkus / LangChain4j | Collects pod diagnostics, rollout state, and metrics, analyzes release health, grades conclusions with a System One decision model, escalates disputed decisions, and delegates repairs over A2A. |
| [sandbox-coding-agent](https://github.com/cloud-native-dark-factory/sandbox-coding-agent) | Java / Quarkus / Agent Sandbox | A2A service that runs a swappable coding agent inside a restricted Kubernetes `Sandbox` pod, verifies fixes with the repository test suite, and opens evidence-bearing pull requests or issues. |
| [dark-factory-gitops](https://github.com/cloud-native-dark-factory/dark-factory-gitops) | YAML / Kustomize | GitOps manifests and bootstrap script for OpenShift and Kubernetes (Argo CD, Argo Rollouts, Vault secret sync, agents, and demo workloads). |
| [dark-factory-dashboard](https://github.com/cloud-native-dark-factory/dark-factory-dashboard) | Java / Quarkus | Control room dashboard and demo target application with built-in load generation and failure scenario builds. |
| [argoproj-labs/rollouts-plugin-metric-ai](https://github.com/argoproj-labs/rollouts-plugin-metric-ai) | Go (upstream) | Stateless Argo Rollouts metric provider plugin that sends pod selectors and rollout metadata to an analysis agent over HTTP. |

## Status

The canary analysis pipeline, System One decision grading, second-opinion escalation, uncertainty pause gate, A2A sandboxed remediation, and GitOps Vault bootstrap work end to end (tagged `v1-aiops` in each repository). Active work is adding a self-hosted System One model container, PromQL business-metric queries, CI-agnostic Argo Workflows verification with automated merge budgets, and Argo Rollouts experimentation.
