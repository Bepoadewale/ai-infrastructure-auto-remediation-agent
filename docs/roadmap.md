# Roadmap and validation boundaries

Executed locally: kind workload remediation, Prometheus alert evaluation, Kubernetes API evidence collection, SQLite-backed incident/plan/approval/audit state, bounded Kubernetes actions, readiness and image-pull recovery, stale-plan rejection, and clean-room reproducibility.

P1 hardening: Alertmanager notification delivery, additional dependency/CPU/CrashLoop scenarios, OPA integration, a CLI, dashboards/traces, and optional LLM schema adapter. Multi-cluster and cloud incident-system integrations remain production adapters; no LLM execution is claimed.

## Proposed operations automation stages

This is a later, role-dependent extension to the existing locally executed remediation story; integrations and time savings below are not yet demonstrated.

1. Define a repeatable manual baseline and structured operational events with safe synthetic data.
2. Add one real, narrowly scoped integration with idempotent processing, retries, dead-letter handling and a visible run history.
3. Enrich events with evidence, propose only allowlisted actions and preserve separate approval, stale-state checks, escalation and durable audit.
4. Compare completion time and correctness against the manual baseline; publish error cases and outcomes without claiming savings before measurement.
5. Add further integrations only if they support a concrete workflow and protect credentials and tenant boundaries.
