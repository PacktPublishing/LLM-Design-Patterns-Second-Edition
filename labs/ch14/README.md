# Chapter 14 Lab: Deploy and Recover the PolicyOps Service

This lab turns the cumulative PolicyOps implementation into an operable production-shaped system. The fixture verifier models the key reliability contracts locally so readers can test failure behavior without paid model credentials.

## GitHub evidence

- Source implementation: [src/policyops/deployment](https://github.com/kenhuangus/llm-design-patterns-hands-on/tree/main/src/policyops/deployment)
- Primary tests: [tests/deployment/test_deployment.py](https://github.com/kenhuangus/llm-design-patterns-hands-on/blob/main/tests/deployment/test_deployment.py)
- Recorded verification evidence: [build/ch14](https://github.com/kenhuangus/llm-design-patterns-hands-on/tree/main/build/ch14) | [junit.xml](https://github.com/kenhuangus/llm-design-patterns-hands-on/blob/main/build/ch14/junit.xml) | [result.json](https://github.com/kenhuangus/llm-design-patterns-hands-on/blob/main/build/ch14/result.json) | [scorecard.json](https://github.com/kenhuangus/llm-design-patterns-hands-on/blob/main/build/ch14/scorecard.json)

Specs: [PRD](../../docs/implementation-plans/chapters/ch14-policyops-deployment-recovery/prd.md) · [Architecture](../../docs/implementation-plans/chapters/ch14-policyops-deployment-recovery/architecture.md) · [Design](../../docs/implementation-plans/chapters/ch14-policyops-deployment-recovery/design.md)

## What you build

- A declared API, worker, database, model gateway, sandbox, egress, ticket, telemetry, release, and backup topology.
- A bounded admission controller and durable queue.
- Worker claims with fencing and idempotent effect delivery.
- Retry classification, circuit breakers, provider fallback, and explicit degraded/unavailable modes.
- Liveness, startup, readiness, dependency, and safe-to-resume health reports.
- Migration, image, canary rollback, backup, restore, load, chaos, and runbook evidence.

## Run

First sync the locked environment from the repository root (tested with `uv 0.11.7`, Python 3.12+/3.13, where `[dependency-groups] dev` is installed by default):

```bash
uv sync --frozen
uv run policyops verify ch14 --profile fixture --junit build/ch14/junit.xml --evidence build/ch14
uv run policyops fault ch14 --scenario all
```

## Implementation notes

- **Deadline propagation and lease heartbeats:** `Deadline.child_timeout_ms()` returns `None` when remaining budget falls below `min_useful_ms` so downstream hops do not start doomed work, and `DurableWorkQueue.heartbeat()` renews active worker leases while enforcing monotonic `fencing_token` ownership.
- **Cost reservations and open circuits:** `CostBudgetController` accounts for `max_output_tokens`, cached-input token pricing, and reservation TTL expiry, and releases any reservation immediately when `admit()` observes an open circuit breaker.
- **Realistic load testing:** Local fixture runs validate bounded admission and chaos invariants deterministically. Before production cutover, pair the load driver with a mock provider that simulates prefill and decode latency (TTFT/TPOT), streaming backpressure, TPM HTTP 429 bursts, and long-tail latency spikes.

## Evidence

The verification command writes:

- `topology.json`
- `admission_queue.json`
- `retry_breaker_policy.json`
- `model_route.json`
- `health_reports.json`
- `migration_reports.json`
- `image_records.json`
- `canary_report.json`
- `backup_catalogs.json`
- `restore_reports.json`
- `load_report.json`
- `chaos_results.json`
- `operator_runbooks.json`
- `deployment_scorecard.json`

## Production lesson

Production readiness is not a successful demo. The system must reject overload before it becomes durable work, preserve one business effect under redelivery, route degraded model behavior honestly, distinguish health from safe recovery, roll back bad images, and prove that backups restore before trusting them.
