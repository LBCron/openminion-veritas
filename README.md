# OpenMinion Veritas

**Autonomous Repository QA, Regression Triage & Patch Verification Agent powered by the OpenMinion 0.1 Python SDK (`openminion`)**

Built for **Cortensor Hackathon #5 (`OpenMinion 0.1 Python SDK`)** — tested and verified against **`openminion` `0.1.20` -> `0.1.25` / `dev`**, including native **`CortensorProvider`** execution and the **`0.1.25` Turn-Closure Gate (`ClosureJudgment`)**.

- **Building Blocks Matrix & Analysis**: [`BUILDING_BLOCKS_TESTED.md`](BUILDING_BLOCKS_TESTED.md)
- **SDK Findings, 16 Merged Upstream PRs & Product Feedback**: [`WHAT_WE_LEARNED.md`](WHAT_WE_LEARNED.md)
- **Flagship SDK Bug Reports**:
  - [`openminion/openminion#703`](https://github.com/openminion/openminion/issues/703) — *`subagent(parent, tools=[...])` crashes with `TypeError` when passed `@tool`-decorated functions* (fixed & shipped in `openminion==0.1.20` via PR [`#704`](https://github.com/openminion/openminion/pull/704))
  - [`openminion/openminion#1043`](https://github.com/openminion/openminion/issues/1043) — *`0.1.25` turn-closure guard `_has_successful_mutation_tool_evidence` rejects `file.trash`/`file.mkdir`/`file.copy` and custom mutating `@tool(dangerous=True)` calls* (discovered directly while upgrading Veritas to `0.1.25`)

---

## 1. Upstream OpenMinion Contributions (16 Merged PRs + 6 Open Reviewed/Ready PRs)

Building and stress-testing **OpenMinion Veritas** across the embedded Python SDK, runtime, tools, policy, gateway, storage, memory, context, A2A, and CLI surfaced **22 upstream PRs** on [`openminion/openminion`](https://github.com/openminion/openminion/pulls?q=author%3ALBCron):

| Status | PR | Area | Summary |
|---|---|---|---|
| **MERGED** | [`#704`](https://github.com/openminion/openminion/pull/704) | `api` | Resolve `@tool`-decorated callables in `subagent()` `tool_allowlist` (fixes `#703`) |
| **MERGED** | [`#706`](https://github.com/openminion/openminion/pull/706) | `brain` | Read `_memory_write_allowed_for_turn` directly (Refs `#647`) |
| **MERGED** | [`#798`](https://github.com/openminion/openminion/pull/798) | `tools` | Reject missing or malformed Kubernetes exec exit status |
| **MERGED** | [`#799`](https://github.com/openminion/openminion/pull/799) | `tools` | Reject malformed pending RPC nonces in prepare and send |
| **MERGED** | [`#800`](https://github.com/openminion/openminion/pull/800) | `storage` | Restrict `BlobStoreFS` digest lookup to owned payloads |
| **MERGED** | [`#801`](https://github.com/openminion/openminion/pull/801) | `brain` | Close pending tool transcript calls on interrupted turns |
| **MERGED** | [`#802`](https://github.com/openminion/openminion/pull/802) | `brain` | Report bounded truncation facts in tool messages |
| **MERGED** | [`#816`](https://github.com/openminion/openminion/pull/816) | `context` | Accept `memory` and `self_awareness` prompt block kinds |
| **MERGED** | [`#817`](https://github.com/openminion/openminion/pull/817) | `storage` | Check base engine tables and competing schema starts |
| **MERGED** | [`#818`](https://github.com/openminion/openminion/pull/818) | `cli` | Show `/model` setup review inside save confirmation prompt |
| **MERGED** | [`#822`](https://github.com/openminion/openminion/pull/822) | `tools` | Reject malformed IPv6, ports, and control chars in fetch URLs |
| **MERGED** | [`#828`](https://github.com/openminion/openminion/pull/828) | `tools` | Validate SSM command and terminal invocation status |
| **MERGED** | [`#829`](https://github.com/openminion/openminion/pull/829) | `memory` | Compare `expires_at` as an instant in `purge_soft_deleted` |
| **MERGED** | [`#830`](https://github.com/openminion/openminion/pull/830) | `storage` | Validate OMX import paths, SQL identifiers, and verification |
| **MERGED** | [`#831`](https://github.com/openminion/openminion/pull/831) | `context` | Preserve subdirectory and persisted symbols in `RepoMapCache` |
| **MERGED** | [`#832`](https://github.com/openminion/openminion/pull/832) | `session` | Compare structural branch projections and preserve summary refs |
| **OPEN (Source Accepted)** | [`#866`](https://github.com/openminion/openminion/pull/866) | `runtime` | Reject malformed explicit plugin `contract_version` before loading (Refs `#859`) |
| **OPEN (Reviewed)** | [`#820`](https://github.com/openminion/openminion/pull/820) | `tools` | Bound literal and overflowed results in `calculate_expression` (Refs `#819`) |
| **OPEN (Reviewed)** | [`#867`](https://github.com/openminion/openminion/pull/867) | `gateway` | Recover verified pre-`#848` completed idempotency receipts (Refs `#858`) |
| **OPEN (New)** | [`#1047`](https://github.com/openminion/openminion/pull/1047) | `policy` | Preserve persistent `DENY` grants for policy-authorization tools (Refs `#1044`) |
| **OPEN (New)** | [`#1048`](https://github.com/openminion/openminion/pull/1048) | `tools` | Block non-global CGNAT IPs, port `:0`, and non-finite timeouts in `request_public_https` (Refs `#1045`) |
| **OPEN (New)** | [`#1049`](https://github.com/openminion/openminion/pull/1049) | `a2a` | Harden A2A HTTP origin, body bounds, and job error envelopes (Refs `#1046`) |

---

## 2. What OpenMinion Veritas Does

**OpenMinion Veritas** is an autonomous software QA and patch-verification orchestrator built directly on the **OpenMinion 0.1 Python SDK**. Given a target Python repository with failing tests, Veritas executes a 7-stage governed engineering workflow:

1. **Baseline Regression Triage (`@tool run_pytest_slice`)**: Runs the target `pytest` suite to establish baseline pass/fail counts before any agent mutation.
2. **Bounded Security Subagent (`subagent` + `DelegatedMemoryReadRequest`)**: Spawns an isolated child agent (`security_subagent`) with a single-hop `SubagentRunContext`, a `@tool` allowlist (`scan_security_surface`), and a scoped read-only memory grant (`MemoryNamespace(agent_id="veritas_lead")`) to verify no hardcoded secrets or unsafe `eval`/`exec` constructs exist.
3. **Static AST Defect Analysis (`@tool inspect_source_ast`)**: Parses the target Python module's Abstract Syntax Tree to pinpoint arithmetic defects and broad exception anti-patterns (`except Exception:`).
4. **Operator-Gated Surgical Patching (`@tool(dangerous=True)` + `approval_callback`)**: Proposes a minimal code patch (`apply_surgical_patch`) classified as `DESTRUCTIVE` / `default_confirm=True` by OpenMinion's `PolicyCtl`, requiring explicit operator approval via `approval_callback(tool_name, args, approval_id)` and recording a tamper-evident `ApprovalAuditRecord`.
5. **Peer Reviewer Handoff (`Handoff` -> `transfer_to_patch_reviewer`)**: Delegates independent regression sign-off to a peer `patch_reviewer` agent via OpenMinion's `Handoff` primitive, validating the result against `output_type=PatchVerificationResult` (and OpenMinion `0.1.25+` `ClosureJudgment` turn-closure verification).
6. **Multi-Turn Session Continuity & Streaming (`session_id`, `thread_id`, `Agent.run_stream`)**: Streams a follow-up executive summary over the same `session_id` and `thread_id` while capturing real-time `on_delta` chunks.
7. **Portable Memory Bundle & Runtime Self-Model (`MemoryBundle`, `APIRuntime` Diagnostics)**: Exports the QA verdict, subagent security finding, and operator approval audit trail into a versioned `MemoryBundle` (`direct` and `candidate` trust modes) and captures `APIRuntime` diagnostics (`tool_inventory_report`, `capability_report`, `runtime_posture`, `runtime_self_model`).

---

## 3. Architecture & OpenMinion 0.1 SDK Workflow

```mermaid
flowchart TD
    CLI["CLI: python -m openminion_veritas demo [--provider cortensor-local|cortensor|local]"] --> Orch["VeritasOrchestrator"]
    Orch --> Cfg["OpenMinionConfig (OpenAI or Native CortensorProvider) + APIRuntime.from_config"]
    Cfg --> Sub["Stage 2: subagent(lead_agent, name='security_subagent', tools=[scan_security_surface], memory=DelegatedMemoryReadRequest)"]
    Sub --> SecOut["Typed Output: SecuritySubagentFinding"]
    Cfg --> Lead["Stage 3: Agent(name='veritas_lead', tools=[inspect_source_ast, apply_surgical_patch, run_pytest_slice], output_type=QAVerdictReport)"]
    Lead --> Gate["PolicyCtl + approval_callback(tool_name, args, approval_id)"]
    Gate -->|APPROVED| Patch["apply_surgical_patch (@tool dangerous=True)"]
    Gate -->|DENIED| Deny["NEEDS_REVIEW Verdict + Audit Record"]
    Patch --> HandoffCoord["Stage 4: Handoff(target=Agent(name='patch_reviewer'))"]
    HandoffCoord --> RevOut["Typed Output: PatchVerificationResult (+ 0.1.25 ClosureJudgment Gate)"]
    RevOut --> Stream["Stage 5: Agent.run_stream(session_id=..., thread_id=..., on_delta=...)"]
    Stream --> Mem["Stage 6: MemoryBundle (export_bundle / save_bundle / load_bundle / import_bundle)"]
    Mem --> Diag["Stage 7: APIRuntime Diagnostics (tool_inventory_report / capability_report / runtime_posture / runtime_self_model)"]
```

---

## 4. Quickstart & 1-Command Runnable Demo

### Prerequisites
- Python `>=3.11`
- `openminion>=0.1.20` (verified on both `0.1.20` and `0.1.25` / `dev`)

### Installation
```bash
git clone https://github.com/LBCron/openminion-veritas.git
cd openminion-veritas
pip install -e ".[dev]"
```

### Run the 1-Command End-to-End Demo
By default, `openminion-veritas demo` starts an in-process deterministic OpenAI/Cortensor-compatible `/v1/chat/completions` server (`VeritasLocalModelServer`) supporting both tool calls and OpenMinion `0.1.25`'s `ClosureJudgment` turn-closure gate, so judges can verify the **entire real `APIRuntime` + `ProviderHTTPClient` + `PolicyCtl` + `subagent` + `Handoff` + `MemoryBundle` stack** offline with zero external API keys required:

```bash
python -m openminion_veritas demo
```

Run the **entire workflow through OpenMinion's real native `CortensorProvider` adapter** offline (zero API key needed):
```bash
python -m openminion_veritas demo --provider cortensor-local
```

Emit the full structured JSON execution artifact:
```bash
python -m openminion_veritas demo --json
```

Simulate an operator denying the `@tool(dangerous=True)` patch via `approval_callback`:
```bash
python -m openminion_veritas demo --deny-dangerous
```

Run against a live **Cortensor Router / Portal node** (supports both `CORTENSOR_API_URL` and `CORTENSOR_BASE_URL`, plus `CORTENSOR_SESSION_ID` and `CORTENSOR_API_MODE`):
```bash
export CORTENSOR_API_URL="http://127.0.0.1:5010/v1"
export CORTENSOR_API_KEY="your-cortensor-key"
export CORTENSOR_MODEL="gpt-oss-20b"
export CORTENSOR_SESSION_ID="1"
python -m openminion_veritas demo --provider cortensor
```

### Reproduce Upstream Issue #703 / PR #704
```bash
python repro_issue_703.py
```

---

## 5. Running the Test Suite

```bash
pytest -v
```

All **7 end-to-end and unit tests** pass on `openminion 0.1.25 / dev`:
- `test_ast_inspection_detects_billing_defects` — Static AST defect & broad-exception detection
- `test_pytest_slice_runner_and_surgical_patch` — Bounded `pytest` slice execution & surgical patching
- `test_issue_703_subagent_accepts_decorated_tool` — Upstream Issue `#703` / PR `#704` `@tool` allowlist resolution in `subagent()`
- `test_veritas_orchestrator_end_to_end_approved` — Full 7-stage `VeritasOrchestrator` execution with operator approval & `0.1.25` closure-gate verification
- `test_veritas_orchestrator_policy_denial` — Operator policy denial (`approve_dangerous=False`) halting file mutation and recording `"DENIED"`
- `test_veritas_cortensor_native_provider_mode` — Full 7-stage workflow executed through OpenMinion's native `CortensorProvider` (`config.providers.cortensor`)
- `test_cli_demo_json_output` — CLI `--json` structured artifact output

---

## 6. Repository Structure

```text
openminion-veritas/
├── BUILDING_BLOCKS_TESTED.md          # Matrix & deep dive of all 12 OpenMinion SDK primitives tested
├── WHAT_WE_LEARNED.md                 # Technical findings, 16 merged PRs, and SDK recommendations
├── README.md                          # Architecture, setup, and runnable demo guide
├── pyproject.toml                     # Package metadata and pytest/ruff configuration
├── repro_issue_703.py                 # Standalone reproducer for openminion/openminion#703 & PR #704
├── src/
│   └── openminion_veritas/
│       ├── __init__.py                # Public package exports
│       ├── __main__.py                # `python -m openminion_veritas` entrypoint
│       ├── cli.py                     # Rich CLI table & JSON output runner
│       ├── engine.py                  # 7-stage VeritasOrchestrator (OpenAI + native CortensorProvider)
│       ├── local_provider.py          # Deterministic OpenAI/Cortensor server (+ 0.1.25 ClosureJudgment)
│       ├── models.py                  # Pydantic v2 schemas for typed Agent(output_type=...) validation
│       └── tools.py                   # Custom @tool and @tool(dangerous=True) definitions
└── tests/
    └── test_veritas.py                # 7 end-to-end and unit pytest tests
```
