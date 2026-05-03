# Agent Readiness Score — razorpay/ifsc-api

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-03_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /24 | 17% | Not Ready |
| Testing | 0 | /20 | 0% | Not Ready |
| CI/CD | 3 | /15 | 20% | Not Ready |
| **Aggregate** | **7** | **/59** | **12%** | **Not Ready** |

> T3 and T4 excluded from denominator (no devstack; no E2E data). Adjusted T_MAX = 20.

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 20 fails, 2 warnings — AGENTS.md, CLAUDE.md, .agents/, .claude/, repo-skill all missing |
| C2 | Codebase navigability | 4 | 4 | No qualifying subdirectories (no dir with ≥15 source files at depths 2–7) — small focused service |
| C3 | Context freshness | 0 | 4 | No repo-skill docs found |
| T1 (UT) | Unit test coverage | 0 | 3 | No sonar.projectKey in workflows or sonar-project.properties; UT: N/A |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | No Sonar project; SLIT: N/A |
| T1 (E2E) | E2E coverage | 0 | 5 | No Sonar project; E2E: N/A |
| T2 | API & gRPC contract docs | 0 | 5 | Sinatra Ruby REST API with no swagger/openapi spec; no gRPC |
| T3 | Devstack v2 readiness | 0 | 6 | Not present in kube-manifests/dev/ifsc-api/ |
| T4 (Uptime) | Devstack deployment SR | N/A | — | No devstack namespace in dev-serve cluster (excluded) |
| T4 (E2E SR) | E2E test success rate | N/A | — | No argo E2E runs for service=ifsc-api (excluded) |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/; no agent skills in workflows |
| D2 | Deployment automation | 0 | 4 | Not found in spinacode (v3 or legacy) |
| D3 | CI speed & build hygiene | 3 | 3 | CI completes in ~4 min (Ruby Tests: 2–3 min, Docker build: 4 min); no path filters needed for small repo |
| D4 | Take-it-live config | 0 | 1 | absent |

## Summary

`ifsc-api` is a small, focused Sinatra Ruby microservice providing IFSC bank code lookups. It scores 12% aggregate (Not Ready) — the C2 score of 4 reflects its clean, flat structure with no large subdirectories, and D3 scores 3 for fast CI (sub-5-minute checks). The critical gaps are the complete absence of agent scaffolding (AGENTS.md, CLAUDE.md, .agents/, repo-skill), no Sonar coverage registration, no REST API schema (OpenAPI/Swagger) despite having a well-defined REST interface, and no devstack or spinacode deployment pipeline. The highest-leverage fixes are: (1) adding AGENTS.md and CLAUDE.md (immediate C1 gain), (2) registering a Sonar project to capture the existing Ruby test suite's coverage, and (3) generating an OpenAPI spec from the Sinatra routes (T2 gain to score 2–4).
