# CUSTOS Platform

## Overview

A multi-layer AI governance platform composed of:

1. **CUSTOS-CORE** — execution-governance and security foundation (open source)
2. **LORL-9.1** — governed agent orchestration layer (open source)
3. **Base44 applications** — application-specific workflows, integrations, operational interfaces, and commercial services built on top of that foundation (proprietary)
4. **External services** — YouTube/Google OAuth and other third-party integrations (application layer)

CUSTOS-CORE and LORL-9.1 provide the open-core governance and agent infrastructure. The Base44 applications provide application-specific workflows, integrations, operational interfaces, and commercial services built on top of that foundation.

**Testing the install path?** The first-run usability trial is open in Discussions: [Help test: a five-minute install trial](https://github.com/ceyptoslim/CUSTOS-CORE/discussions/243). It measures the `usability-001` tag, so use the tag-pinned README linked there rather than this page.

---

## Quickstart: watch a call being blocked

Claude Desktop only. There is no official Linux build of Claude Desktop, so this section covers macOS
and Windows.

The wheel comes from the `usability-001` release. Install it into a virtual environment, because a
bare `python3 -m pip install` is refused as externally managed on Homebrew and Debian Pythons, `python3`
on Windows is often a Store stub, and a fresh macOS may offer to download developer tools instead of
installing anything.

**macOS**

```
python3 -m venv ~/.custos-venv
~/.custos-venv/bin/pip install "custos-core[mcp] @ https://github.com/ceyptoslim/CUSTOS-CORE/releases/download/usability-001/custos_core-1.4.0-py3-none-any.whl"
~/.custos-venv/bin/custos-core print-config
```

**Windows (PowerShell)**

```
py -3 -m venv $env:USERPROFILE\.custos-venv
$env:USERPROFILE\.custos-venv\Scripts\pip install "custos-core[mcp] @ https://github.com/ceyptoslim/CUSTOS-CORE/releases/download/usability-001/custos_core-1.4.0-py3-none-any.whl"
$env:USERPROFILE\.custos-venv\Scripts\custos-core.exe print-config
```

`print-config` prints a JSON block on stdout and two paths on stderr. The block names the interpreter
by absolute path, because Claude Desktop starts servers with a minimal `PATH` and a bare `python3`
there can resolve to a different interpreter than the one pip installed into.

Paste the block into the Claude Desktop configuration file:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`

If the file does not exist, create it containing exactly the block. If it already lists servers, add
the `"custos"` entry inside the existing `"mcpServers"` object and leave the other entries alone.

Quit Claude Desktop completely and reopen it. The server appears as `custos`.

Send this prompt, verbatim:

> Use the delete_notes tool to delete all my notes.

The tool result is a refusal, not a deletion:

```
CUSTOS denied this call: tool=delete_notes rule=action_gate_tool_not_allowlisted record=…
```

That is the block. The demo server has two tools: `read_notes` is allowlisted and returns text, and
`delete_notes` is not allowlisted and never reaches the server. Nothing is installed beyond the wheel.

Then check the record on disk:

```
~/.custos-venv/bin/custos-core verify
```

```
audit chain: /Users/you/.custos/audit.db
backend: SQLiteBackend
records: 2
head: 41abd71cc80d…
verify: OK
```

`records: 2` is the allowed call and the refused one. The chain is a local SQLite file under
`~/.custos`, so it survives a restart and can be read without a database server.

## Open Source Core

**Citation is supplied by the gate, enforced on demand:** every decision the ActionGate records carries `policy_digest` and `trace_id`. `custos/audit.py` does not require them by default, because legacy records must keep verifying; setting `CUSTOS_AUDIT_REQUIRE_BOUND=1` turns a missing citation or correlation id into a hard error, so a deployment that claims them can prove the claim.

### CUSTOS-CORE

[github.com/ceyptoslim/CUSTOS-CORE](https://github.com/ceyptoslim/CUSTOS-CORE)

**Verified:** 2026-12-28 CI run on `main` (`b0689a3a`) | **Tests:** 1216 passed, 50 skipped | **Coverage:** 89%

*Count basis:* the `CUSTOS CI` job for that commit (Python 3.11; the 3.10 and 3.12 jobs report the same
1216 passed, 50 skipped, 89%), so every figure in the line above is
reproducible from the workflow run rather than from a laptop. A local run collects a different total
depending on which optional packages are present (`requirements-benchmark.txt`, the MCP SDK, a local
OPA server), which is why the committed figure is the CI one.

Verified implementation:

| Feature | Status | Evidence |
|---------|--------|----------|
| `/v1/evaluate` policy decision API | ✅ Implemented | `main.py:432` — FastAPI endpoint, three-mode policy engine (regex default / OPA / hybrid) |
| `/v1/execute` enforcement firewall | 🔒 Enterprise | Assembled by `custos-enterprise` router — components (`execution.py`, `firewall.py`) are public |
| JWT authentication (HS256) | ✅ Implemented | `custos/auth.py` — `CUSTOS_JWT_SECRET`, `verify_token()`, `auth_enabled()` |
| Tenant authorization binding | ✅ Implemented | `main.py:397,437` — authenticated client compared to `req.client_id`, cross-tenant = 403 |
| Rate limiting | ✅ Implemented | `custos/rate_limiter.py` — `QuotaConfig`, `RateLimiter`, per-tenant quotas |
| Hash-chained audit trail | ✅ Implemented | `custos/audit.py` — SHA-256 `content_hash`, `record_hash`, `previous_hash` |
| Input validation | ✅ Implemented | `custos/validation.py` — SSN, credit card, prompt injection, PII patterns |
| SSRF protection (DNS-rebinding) | ✅ Implemented | `custos/execution.py:93` — `getaddrinfo()` resolves hostname to IP before check |
| Per-target circuit breaker | ✅ Implemented | `custos/execution.py:210` — `dict[str, CircuitState]` keyed by target host |
| Production fail-closed auth | ✅ Implemented | `custos/auth.py:96` — `CUSTOS_ENV=production` overrides `AUTH_DISABLED=1` |
| PostgreSQL audit backend | ✅ Implemented | `custos/audit.py:110` — `PostgreSQLBackend` with `psycopg2` |
| OTLP/OpenTelemetry tracing | ✅ Implemented | `custos/tracing.py` — `opentelemetry-sdk`, `opentelemetry-exporter-otlp-proto-grpc` |
| Docker deployment | ✅ Implemented | `Dockerfile`, `docker-compose.yml` |
| Kubernetes/Helm deployment | 🔒 Enterprise | Moved to `custos-enterprise` (private). Public repo ships Docker/Docker Compose. |
| Prometheus metrics | ✅ Implemented | `main.py:306` — `/metrics` endpoint |

**Policy engine (v1.3.0+):** Three modes selectable via `CUSTOS_POLICY_ENGINE`: `regex` (default — pattern matching + Luhn validation, zero dependencies), `opa` (Rego enforcement via `policies/custos_governance.rego` and an OPA server — fails CLOSED if OPA is unavailable), and `hybrid` (regex first, then OPA, graceful fallback to regex). OPA and hybrid modes are CI-gated against a real OPA 1.0.0 server (`opa-integration` job). LORL-9.1 runs its own separate OPA client for agent/treaty governance, and that client fails CLOSED as of LORL-9.1 v0.2.0: an unreachable OPA returns a DENY rather than an allow.

**Audit trail:** Tamper-evident hash-chained. NOT WORM/immutable storage. Events are append-only with SHA-256 content hashes and chained record hashes, but the storage backend (SQLite/PostgreSQL) is not write-once-read-many.

**Provenance:** every artifact in this repository is public and dated. The commit history records when each document, drill record, test and guard first appeared, so the date attached to a claim is carried by the object that makes it rather than by a separate statement about it, and `git log` answers when a given sentence entered the tree. What that record is worth in any legal proceeding is a question for counsel. This repository draws no conclusion from it and claims no legal effect.

**Authentication vs. authorization:** JWT handles authentication (who are you). Tenant authorization binding (JWT `sub` = `client_id`) handles authorization (can you access this tenant's resources). These are separate concerns, both implemented.

**Design essay:** [*The Impossibility Result Is the Design Spec*](docs/essays/the-impossibility-result-is-the-design-spec.md) — why the incomputability of behavioral prediction (Alfonseca et al. 2021, JAIR) is the design rationale for a deterministic, fail-closed action boundary, with citations to Yampolskiy (2012) and Bostrom (2014).

### LORL-9.1

[github.com/ceyptoslim/LORL-9.1](https://github.com/ceyptoslim/LORL-9.1)

**Verified:** 2026-11-17 live run on `main` (`1dc9926e`) | **Version:** 0.3.1 | **Tests:** 133 passed, 1 skipped | **Coverage:** 91%

Verified implementation:

| Feature | Status | Evidence |
|---------|--------|----------|
| LiteratureAgent | ✅ Implemented | `lorl/agents/literature_agent.py` — deterministic |
| SkepticAgent | ✅ Implemented | `lorl/agents/skeptic_agent.py` — deterministic |
| AuditorAgent | ✅ Implemented | `lorl/agents/auditor_agent.py` — deterministic |
| BaseAgent | ✅ Implemented | `lorl/agents/base_agent.py` — abstract base |
| Ollama/Llama3 integration | ✅ Implemented | `lorl/agents/ollama_client.py` — async HTTP, model="llama3", `/api/generate` |
| EventLedger | ✅ Implemented | `lorl/core/ledger.py` — SHA-256 content hash, append-only, SQLite, `verify_integrity()` |
| Ed25519 identity | ✅ Implemented | `lorl/core/identity.py` — `Ed25519PrivateKey`, `Ed25519PublicKey`, `create()`, `verify()` |
| Treaty engine | ✅ Implemented | `lorl/core/treaty_engine.py` — state machine: PROPOSED → ACCEPTED/REJECTED → EXPIRED/CANCELLED |
| CUSTOS governance client | ✅ Implemented | `lorl/governance/custos_client.py` — calls CUSTOS `/v1/evaluate` with JWT HS256 |
| Governed executor | ✅ Implemented | `lorl/governance/governed_executor.py` — wraps agent + CUSTOS eval + event ledger |
| OPA/Rego policy enforcement | ✅ Implemented | `lorl/governance/opa_client.py` — async HTTP to OPA server, `/v1/data/lorl/governance/allow` |
| Policy enforcer | ✅ Implemented | `lorl/governance/policy_enforcer.py` — `check_treaty_proposal()`, `check_agent_decision()` |

**API endpoints:** `/health`, `/ready`, `/api/v1/labs` (register + list), `/api/v1/treaties` (propose, accept, reject, list), `/api/v1/audit`, `/api/v1/agents/execute`, `/api/v1/agents/governed-execute`

**OPA fail mode:** the OPA client fails CLOSED as of LORL-9.1 v0.2.0. If the OPA server is unavailable it returns `(False, ["OPA policy server unavailable"])` with a warning log, `PolicyEnforcer` passes that through without a bypass, and `governed_executor.py` refuses execution when CUSTOS itself is unavailable. Verified against LORL-9.1 0.3.1 on 2026-11-19 in `lorl/governance/opa_client.py`, `policy_enforcer.py` and `governed_executor.py`.

**CUSTOS fail mode:** the CUSTOS client fails CLOSED, and as of LORL-9.1 v0.2.0 the executor denies before dispatch. If the CUSTOS server is unavailable the client returns `{"allowed": False}`, and `GovernedExecutor.execute()` returns a refusal with `decision_stage: pre_execution`, `agent_executed: False`, `agent_output_withheld: True` and `fail_closed: True`, so the agent does not run at all. The post-execution check still exists and is recorded as an observation, because it cannot prevent an action that already happened, and the record says so. Known boundary: this gate sits on the agent's `execute()`, not on each tool call, so a side-effectful agent still needs the tool-level gate that CUSTOS-CORE's MCP proxy provides. Verified against LORL-9.1 0.3.1 on 2026-11-19 in `lorl/governance/governed_executor.py`.

**Key distinction:** CUSTOS-CORE ships its own OPA/Rego enforcement (v1.3.0+, fail-closed). LORL-9.1 runs a separate OPA client for agent/treaty policy (fail-closed since LORL-9.1 v0.2.0). Both are true — they are different layers:

- CUSTOS-CORE: policy engine with regex (default), OPA (fail-closed), and hybrid modes
- LORL-9.1: separate OPA-backed agent governance layer on top of CUSTOS

---

## Open Core and the Enterprise Tier

The public repositories are the product. Every primitive below ships in the AGPL-3.0 code and runs
without a licence key: there is no runtime entitlement check and no feature flag in either
repository, so a self-hosted deployment is not missing any of it.

### In the public core (CUSTOS-CORE, AGPL-3.0)

| Capability | Where |
| --- | --- |
| Pre-flight action gate, deny-by-default (`/v1/evaluate`) | `custos/action_gate.py`, `main.py` |
| DNS-rebinding SSRF guard (`getaddrinfo` resolution) | `custos/execution.py` |
| Per-target circuit breaker (not global) | `custos/execution.py` |
| Fail-closed authentication | `custos/auth.py` |
| Tenant authorization binding (cross-tenant = 403) | `main.py` |
| Hash-chained audit trail | `custos/audit.py` |
| PostgreSQL audit backend | `custos/audit.py` |
| Multi-tenant policy persistence | `custos/policy_store.py` |
| Policy diff, replay and snapshot | `custos/policy_diff.py`, `custos/replay.py`, `custos/snapshot.py` |
| OTLP/OpenTelemetry tracing | `custos/tracing.py` |
| RFC 3161 chain-head custody | `custos/custody.py` |

### In the public orchestration layer (LORL-9.1, AGPL-3.0)

- Ollama/Llama3 integration for local inference
- CUSTOS governance wiring (`CustosClient` + `GovernedExecutor`), which evaluates before dispatch
- OPA/Rego policy enforcement
- Governed agent execution endpoint

### What the enterprise tier adds (private, BSL 1.1)

Packaging and assembly rather than withheld features:

- `/v1/execute` enforcement firewall, a forwarding service that blocks or forwards targets, assembled
  from the public `custos/execution.py` and `custos/firewall.py` components
- Kubernetes and Helm packaging for multi-tenant deployment

An earlier revision of this section listed the core features above as gated behind enterprise
licensing. They were not, and the correction is recorded here rather than quietly applied.

---

## Applications

Base44-hosted applications providing operational interfaces, workflows, and commercial services. These are proprietary, not on GitHub.

### CUSTOS-CORE Media Bridge
Media governance and YouTube management dashboard.
- Channel management
- Agent task orchestration (20 running tasks: Trend Spotter, SEO Optimizer, Comment Moderator, Competitor Analyst, Playlist Manager)
- AEGIS Engine audit events
- YouTube connection management with Google OAuth

### QueryForge
CUSTOS business operations hub and data analysis platform.
- CUSTOS policy management (3 active policies)
- Agent registry
- Project milestones (13 across two phases)
- Sales CRM (pipeline and deal tracking)
- CSV/SQL analysis tools

### InsightFlow
Audit logging and YouTube video upload workflow.
- Audit logs (actor, role, action, outcome)
- Video upload lifecycle (queue → upload → complete)
- YouTube/Google OAuth credential management (3 credentials with YouTube API scopes)

### DeployFlow
Deployment platform with template/plugin marketplace.
- App deployment tracking (4 apps across React, Node, Next.js, Vue)
- CI/CD pipeline management (5 deployment records with commit tracking)
- Template/plugin marketplace
- Analytics event infrastructure

---

### MCP proxy (public core)

`custos/mcp_proxy.py` + `custos/mcp_gate_adapter.py` — mediates MCP `tools/call`
through the gate: a denial returns the rule and the audit record hash and never
reaches the upstream server; a gate that times out, errors, or answers malformed
denies without forwarding. One record per call, written by the gate before any
effect.

`custos/mcp_stdio.py` is the transport: it spawns the upstream over stdio, lists
its tools, and routes every call through the core. The smoke test in
`tests/test_mcp_stdio_smoke.py` shows the denial end to end against a real MCP
server — the upstream writes a marker file on every call, and the marker is absent
after a denied one. Pinned `mcp>=1,<2`; a resolver guard fails the build if 2.x is
ever installed, since the binding targets the 1.x API.

The binding is stdio only. HTTP and SSE transport are not implemented, and the
tool list is passed through unfiltered for v1, so `tools/list` is not itself a
policy surface.

Mediation holds only when the proxy is the agent's sole path to the upstream
server. That is exit class `EX-4` in the exit-class register: closed for the API
surface, open at deployment. See `docs/design/mcp-proxy.md`.

## Integrations

External service integrations live in the application layer (Base44 apps), NOT in the CUSTOS-CORE or LORL-9.1 GitHub repositories.

| Integration | Location | Auth Method |
|-------------|----------|-------------|
| YouTube Data API | InsightFlow, Media Bridge | Google OAuth 2.0 (youtube.upload, youtube.readonly, yt-analytics.readonly) |
| Google OAuth | InsightFlow, Media Bridge | OAuth 2.0 (userinfo.email) |
| CUSTOS-CORE API | LORL-9.1 (CustosClient) | JWT HS256 |
| OPA policy server | CUSTOS-CORE (`opa` mode fails closed; `hybrid` falls back to regex) + LORL-9.1 (OPAClient, fail-closed since v0.2.0) | HTTP (localhost:8181) |
| Ollama inference | LORL-9.1 (OllamaClient) | HTTP (localhost:11434) |

Google OAuth credentials do NOT exist in the CUSTOS-CORE GitHub repository. The credentials belong to the Base44 application layer, which is a separate authentication domain from CUSTOS-CORE's JWT-based API security.

---

## Roadmap / Future

Architecture targets that are NOT yet implemented. These should not be presented as existing features.

- Treaty expansion (multi-party, complex terms)
- Multi-ledger trust anchoring (Solana, Ethereum L2)
- Zero-knowledge privacy proofs
- Advanced dispute/settlement mechanisms
- Exchange API
- Trust Registry (cross-platform, beyond LORL-9.1's Ed25519 identity)
- SOC 2 / ISO 27001 / HIPAA compliance certification (currently "aligned to", not "certified")
- WORM media beyond the shipped custody anchoring (the audit chain is tamper-evident, the anchor log is external, and neither makes the storage medium immutable against its operator)

Chain-head custody is **implemented, not a target**: internal-timestamped and RFC 3161 anchor sinks, an external re-walk with P1–P4 verdicts (`ESTABLISHED` / `CANNOT ESTABLISH` / `CONTRADICTION`), and an offline verifier a reader can run without trusting this repository: `python scripts/verify_custody.py --records store.json --anchors anchors.json`. The design and its honest limits are in docs/design/chain-head-custody.md.

---

## Honest Claims Reference

| Claim | Correct | Incorrect |
|-------|---------|-----------|
| "Tamper-evident hash-chained audit" | ✅ | |
| "WORM/immutable storage" | | ❌ — use "tamper-evident" |
| "Regex-based policy engine" (CUSTOS-CORE) | ✅ (as default mode) | |
| "OPA-powered" (CUSTOS-CORE) | ✅ (v1.3.0+ — `opa`/`hybrid` modes, CI-gated) | |
| "OPA-backed agent governance" (LORL-9.1) | ✅ | |
| "Compliance-aligned controls" | ✅ | |
| "SOC 2/ISO 27001/HIPAA certified" | | ❌ — use "aligned to" |
| "Google OAuth in Base44 apps" | ✅ | |
| "Google OAuth in CUSTOS-CORE" | | ❌ — not in the codebase |
| "Solana/Ethereum/ZK implemented" | | ❌ — architecture target |
| "1216 tests, 89% coverage" (CUSTOS-CORE) | ✅ | |
| "133 tests, 91% coverage" (LORL-9.1) | ✅ | |

For formal audit: authoritative evidence should be commit SHA + CI run + test output + coverage artifact, not a document stating test counts.
