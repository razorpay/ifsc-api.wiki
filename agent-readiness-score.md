# Agent Readiness Score — razorpay/ifsc-api

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-03_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /24 | 16.7% | Not Ready |
| Testing | 0 | /28 | 0.0% | Not Ready |
| CI/CD | 3 | /15 | 20.0% | Not Ready |
| **Aggregate** | **7** | **/67** | **10.4%** | **Not Ready** |

> Exceptions applied: T4-E2E (N/A — no E2E runs in last 7 days, excluded from denominator)

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | No .agents/ directory or AGENTS.md present (20 fails) |
| C2 | Codebase navigability | 4 | 4 | No large subdirs; 100% nav trivially |
| C3 | Context freshness | 0 | 4 | No source frontmatter on any docs |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: N/A |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: N/A |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: N/A |
| T2 | API & gRPC contract docs | 0 | 5 | No buf.yaml or API contract definitions found |
| T3 | Devstack v2 readiness | 0 | 6 | No helmfile chart entry in kube-manifests |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | No devstack v2 |
| T4 (E2E SR) | E2E test success rate | N/A | — | No E2E runs in 7d |
| D1 | Agent skill coverage in CI | 0 | 4 | No agent skills present or CI-wired |
| D2 | Deployment automation | 0 | 4 | No Spinnaker/spinacode pipeline found |
| D3 | CI speed & build hygiene | 3 | 3 | p50: ~261s (<5min band) |
| D4 | Take-it-live config | 0 | 1 | No take-it-live.yaml present |

## Summary

ifsc-api is a small, focused service with fast CI (~261s p50) and a trivially navigable codebase, but lacks virtually all agent-readiness signals. There is no `.agents/` directory or AGENTS.md, no unit/integration/E2E test infrastructure, no API contracts, no Spinnaker deployment pipelines, and no devstack v2 integration. The highest-impact actions are: add an `.agents/` directory with AGENTS.md/CLAUDE.md and supporting context files (unlocks C1), register a Sonar project to capture existing test coverage (T1), set up API contract definitions if the service exposes endpoints (T2), and onboard to devstack v2 and a Spinnaker pipeline (T3, D2).

---

*Cloned and scored on 2026-05-03 — re-run `/agent-readiness-score ifsc-api` after changes are pushed.*
