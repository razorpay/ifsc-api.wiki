# Agent Readiness Score — razorpay/ifsc-api

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-06_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 28.6% | Not Ready |
| Testing | 0 | /30 | 0.0% | Not Ready |
| CI/CD | 1 | /14 | 7.1% | Not Ready |
| **Aggregate** | **5** | **/58** | **8.6%** | **Not Ready** |

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 20+ failures; AGENTS.md and .agents/ both absent |
| C2 | Codebase navigability | 4 | 4 | No qualifying subdirectories (≥15 src files); 100% coverage |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with frontmatter; Freshness 0/4 |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no Sonar project found for ifsc-api |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — not onboarded to MCC |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — not onboarded to MCC |
| T2 | API & gRPC contract docs | 0 | 5 | Ruby/Sinatra service; no swagger, OpenAPI, or gRPC specs |
| T3 | Devstack v2 readiness | 0 | 5 | No dev/ifsc-api/ in kube-manifests; no v1 helmfile in repo |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: no data (not on devstack) |
| T4 (E2E SR) | E2E test success rate | 0 | 3 | E2E SR: no data (no E2E runs in 7d) |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/; no agent skills wired in CI |
| D2 | Deployment automation | 0 | 4 | spinacode: not found (no v3/ifsc-api/ or app.json match) |
| D3 | CI speed & build hygiene | 1 | 3 | p50: ~246s (~4 min); no razorpay/actions/docker-image-build-push; no path filters |
| D4 | Take-it-live config | 0 | 1 | absent (Ruby service — no take-it-live.yaml) |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (no relevant surfaces detected), dashboard: no, alert: no |

## Summary

ifsc-api is a compact Ruby/Sinatra lookup service that earns full C2 marks due to its small, flat codebase requiring no per-directory navigation aids. The Testing pillar is entirely unscored (0/30): the service has no Sonar project, no MCC onboarding for SLIT or E2E, and no API contract documentation. CI is naturally fast (~4 min p50 with parallel matrix ruby+docker jobs) but lacks the central Razorpay docker action and path filters needed for full hygiene credit. The single highest-leverage fix is onboarding to devstack v2 (adding `dev/ifsc-api/` in kube-manifests) and creating a Spinnaker pipeline in spinacode — these two steps would immediately unlock T3, T4-Uptime, and D2 scoring.

---

*Cloned to `/tmp/agent-readiness-score-ifsc-api` — re-run after changes are pushed.*
