# Agent Readiness Score — razorpay/ifsc-api

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-05_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 28.6% | Not Ready |
| Testing | 0 | /27 | 0% | Not Ready |
| CI/CD | 2 | /12 | 16.7% | Not Ready |
| **Aggregate** | **6** | **/53** | **11.3%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no E2E runs in 7-day window)`

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 20 script failures (>12); no AGENTS.md, no .claude/, no repo-skill |
| C2 | Codebase navigability | 4 | 4 | No qualifying subdirs (repo is small/flat — `app.rb`, `metrics.rb`, `init.rb` at root); 100% coverage |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% (no Sonar project key; Ruby test suite exists in `test/test.rb` but not in SonarQube) |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% (not in MCC, no logs in 30d) |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% (not in MCC, no logs in 30d) |
| T2 | API & gRPC contract docs | 0 | 5 | Ruby/Sinatra REST API; no OpenAPI/Swagger spec; no gRPC protos |
| T3 | Devstack v2 readiness | 0 | 5 | No devstack support — no helmfile, no devspace.yaml, no `kube-manifests/dev/ifsc-api/` |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: N/A (no nonprod kube data; no devstack) |
| T4 (E2E SR) | E2E test success rate | N/A | — | E2E SR: N/A (no runs in 7d — excluded from denominator) |
| D1 | Agent skill coverage in CI | 0 | 4 | No `.agents/skills/` directory; none of the 6 checked skills present |
| D2 | Deployment automation | 0 | 4 | spinacode: not found (v3 exact, v1 exact, app.json, generic grep all negative) |
| D3 | CI speed & build hygiene | 2 | 3 | p50: ~4min; parallel jobs (ruby matrix 2.7/3.0/3.1 + docker-tests run concurrently); uses `docker/build-push-action@v6` to Docker Hub; no central razorpay action; no path filters |
| D4 | Take-it-live config | 0 | 1 | absent |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (Prometheus `bank_lookups` counter present but standard baseline HTTP metrics absent; d5 scan shows no relevant surfaces); dashboard: no; alert: no |

## Summary

`ifsc-api` is a small, flat Ruby/Sinatra IFSC lookup service with 11.3% aggregate readiness, in the Not Ready band. The best signal is Context navigability (4/4): the service is small and flat enough (root-level `app.rb`, `metrics.rb`, `init.rb`) that no subdirectory coverage gaps exist, and an agent can read the full codebase directly. CI is fast (p50 ~4 min) with parallel Ruby version matrix tests. However, Testing is at 0/27: no SonarQube project, no MCC SLIT/E2E tracking, and no devstack deployment at all — leaving agents unable to validate changes or run against a live environment. The single highest-leverage fix is installing the agent-ready plugin and AGENTS.md, then onboarding to devstack v2 (kube-manifests/dev/ifsc-api/) to enable live testing workflows, which would collectively unlock T3, T4, and C1/C3 points.
