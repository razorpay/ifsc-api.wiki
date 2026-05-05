# Agent Readiness Score — razorpay/ifsc-api

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-06_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 28.6% | Not Ready |
| Testing | 0 | /30 | 0.0% | Not Ready |
| CI/CD | 2 | /14 | 14.3% | Not Ready |
| **Aggregate** | **6** | **/58** | **10.3%** | **Not Ready** |

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 20 failures; AGENTS.md and .agents/ both missing |
| C2 | Codebase navigability | 4 | 4 | No qualifying subdirectories (≥15 src files); 100% coverage |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with frontmatter found |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no Sonar project found for ifsc-api |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — not onboarded to MCC |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — not onboarded to MCC |
| T2 | API & gRPC contract docs | 0 | 5 | Ruby/Sinatra app; no swagger, openapi, or gRPC config |
| T3 | Devstack v2 readiness | 0 | 5 | No helmfile.yaml in repo; no dev/ifsc-api/ in kube-manifests |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: no data (not on devstack) |
| T4 (E2E SR) | E2E test success rate | 0 | 3 | E2E SR: no data (no E2E runs) |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/; no agent skills wired in CI |
| D2 | Deployment automation | 0 | 4 | spinacode: not found (no match in v3/ or generic grep) |
| D3 | CI speed & build hygiene | 2 | 3 | p50: 245s ~4m5s (last 5 PRs); parallel Ruby + Docker jobs; no central docker action, no path filters |
| D4 | Take-it-live config | 0 | 1 | absent |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (no relevant surfaces detected), dashboard: no, alert: no |

## Summary

ifsc-api is a small Ruby/Sinatra service that is fast to test (CI p50 ~4 min with parallel matrix jobs), and its compact codebase requires no per-directory navigation aids — earning full C2 marks. However, the repo is entirely unconnected from the agentic SDLC infrastructure: no AGENTS.md, no repo-skill, no MCC test coverage, no Sonar project, no devstack setup, and no spinacode deployment pipeline. The weakest pillar is Testing (0/30), driven by zero coverage instrumentation across all three dimensions (UT, SLIT, E2E). The single highest-leverage fix is onboarding to devstack v2 (kube-manifests `dev/ifsc-api/`) and setting up a Spinnaker pipeline in spinacode, which would immediately unlock T3, T4, and D2 scoring.
