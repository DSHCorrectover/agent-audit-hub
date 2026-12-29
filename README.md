# 🛡️ Agent Audit Hub — Framework Audit & Hardening · Trusted Data Supply

<p align="center"><img src="assets/social-preview.png" alt="Correctover — independently verifiable verdict data for AI agent actions" width="720"></p>

**Correctover = AI Reliability.** We audit agent frameworks for authorization integrity, harden them with replayable POCs, and supply independently verifiable agent-security data. Every deliverable ships with evidence a third party can check — without trusting our systems.

## What we do

### 1. Framework Audit & Hardening
We find authorization gaps (default-approve paths, missing per-tool opt-in, approval-state races), report them upstream with minimal reproducible POCs, and help maintainers verify fixes.

- Evidence bar: real-source replay (exit-code recorded), fixed vectors, upstream issue tracking
- Track record: Cline (official CLINE-3823), deer-flow (fix PR merged), goose (maintainer-acknowledged), mcp-use (RFC adopted), gemini-cli (ongoing), openai-agents-python

### 2. Trusted Data Supply
Judgment conclusions + replayable evidence, registered and licensed:

- `verifier-divergence-corpus` — Ed25519 verifier divergence matrix, fixed vectors (CC0 vectors / MIT checker)
- `ccs-verifier` (npm) — explicit small-order rejection, deterministic semantics
- G-Trusted Data Center — 229,827 measured vectors, 215-class taxonomy, government-registered data asset
- IETF draft-correctover-ccs rev10 — CCS evidence discipline

## How to request

Open an issue using the templates:
- **🧪 Audit Request** — your framework gets an authorization-integrity review; findings come with replayable POCs, disclosed upstream first
- **📦 Data Request** — license corpus slices / verdict datasets for benchmarks, compliance tooling, or procurement acceptance

## Principles
1. Independent verification: outputs are checkable by third parties, no dependence on our infrastructure
2. Disclose upstream first; blame-free reports
3. Signature validity ≠ authorization validity — we verify the authorization chain
4. Nothing ships without evidence

---
中文说明：本社区提供 ①框架审计加固（授权完整性审查+可重放 POC+上游协同修复）②可信数据供给（判定结论+可复现证据，含政府登记数据资产）。点 Issues 用模板发起请求。

---

**Want an independent verdict on your agent's actions?** [Open an Audit Request](https://github.com/DSHCorrectover/agent-audit-hub/issues/new?template=audit-request.yml) or a [Data Request](https://github.com/DSHCorrectover/agent-audit-hub/issues/new?template=data-request.yml) — offline-replayable evidence packs, no opinions. First-time audit requests are free while the registry is in beta.
