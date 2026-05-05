# Agent Readiness Score — razorpay/ifsc-api

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-06_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 28.6% | Not Ready |
| Testing | 0 | /27 | 0% | Not Ready |
| CI/CD | 2 | /12 | 16.7% | Not Ready |
| **Aggregate** | **6** | **/53** | **11.3%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no E2E runs in 7-day window, excluded from denominator)`

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 20 script failures (>12); no AGENTS.md, no .agents/, no .claude/, no repo-skill — agent-ready plugin not installed |
| C2 | Codebase navigability | 4 | 4 | No qualifying subdirs (repo is small/flat — `app.rb`, `metrics.rb`, `init.rb` at root); 100% navigability coverage |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with frontmatter; agent-ready plugin not run |
| T1 (UT) | Unit test coverage | 0 | 3 | 0% — no SonarQube project key found; Ruby test suite exists in `test/test.rb` but not integrated with SonarQube |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | 0% — not onboarded to MCC; no MCC logs found in 30-day Coralogix window (both `slit-ifsc-api-*` and `ifsc-api-slit-*` patterns) |
| T1 (E2E) | E2E coverage | 0 | 5 | 0% — not onboarded to MCC; no E2E workflow in CI; no MCC logs found in 30-day window |
| T2 | API & gRPC contract docs | 0 | 5 | Ruby/Sinatra REST API; no OpenAPI/Swagger spec committed; endpoints (`GET /:code`, `GET /search`, `GET /places`) undocumented; no gRPC |
| T3 | Devstack v2 readiness | 0 | 5 | No devstack support — no `dev/ifsc-api/` in kube-manifests, no helmfile.yaml in service repo |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | N/A — no devstack deployment; no kube data for ifsc-api in dev-serve cluster (7d window) |
| T4 (E2E SR) | E2E test success rate | N/A | — | N/A — no E2E runs in argo-workflows in last 7 days; excluded from denominator |
| D1 | Agent skill coverage in CI | 0 | 4 | No `.agents/skills/` directory; none of the 5 agent skills present; no skill references in CI workflows |
| D2 | Deployment automation | 0 | 4 | Not found in spinacode — v3 exact, v1 exact, app.json name match, and generic grep all returned no results |
| D3 | CI speed & build hygiene | 2 | 3 | p50 ~4.2 min (250s) across last 5 PRs; parallel jobs (Ruby matrix 2.7/3.0/3.1 + docker-tests); uses `docker/build-push-action@v6` (not `razorpay/actions/docker-image-build-push`); no harbor-cache; no path filters |
| D4 | Take-it-live config | 0 | 1 | `take-it-live.yaml` not present |
| D5 | Baseline-monitoring | 0 | 2 | No baseline metrics detected (d5 script: no relevant HTTP/gRPC/worker surfaces; Prometheus `bank_lookups` counter present but not baseline-compliant); no dashboard in vajra-iac; no alert-rules input |

## Summary

`ifsc-api` is a small, flat Ruby/Sinatra IFSC lookup service with **11.3% aggregate readiness** (Not Ready band). 

**Strengths:**
- C2 = 4/4: The service is small and flat enough (root-level `app.rb`, `metrics.rb`, `init.rb`) that an agent can read the full codebase in one pass — no navigability gaps
- D3 = 2/3: CI p50 is fast (~4 min) with parallel Ruby version matrix tests (2.7, 3.0, 3.1)

**Critical gaps:**
- **Testing (0/27):** No SonarQube project, no MCC SLIT/E2E tracking, no devstack deployment — agents cannot validate changes or run against a live environment
- **Agent-ready plugin (C1=0):** 20 validation failures; no AGENTS.md, no `.agents/`, no extracted knowledge files
- **No spinacode pipelines (D2=0):** Manual deployment; no automated staging or canary rollout
- **No API spec (T2=0):** REST endpoints inferred from handler code only

**Highest-leverage fixes:**
1. Install the [agent-ready plugin](https://github.com/razorpay/claude-plugins/tree/master/plugins/agent-ready) → unlocks C1 (+4 to +6) and C3 (+4)
2. Onboard to devstack v2 (`kube-manifests/dev/ifsc-api/`) → unlocks T3 (+2 to +5) and T4-Uptime (+1 to +3)
3. Onboard to `razorpay/spinacode` v3 with templated pipelines → unlocks D2 (+2 to +4)
4. Add OpenAPI 3.x spec for REST endpoints → unlocks T2 (+1 to +5)
5. Integrate with SonarQube and MCC for coverage reporting → unlocks T1 (+1 to +14)

---

*Scored by Claude Code (claude-sonnet-4-6) using Agentic SDLC Scorecard v1.5*  
*Run `/agent-readiness-score razorpay/ifsc-api` to regenerate.*
