# What We Learned Building on OpenMinion 0.1 SDK

While building and upgrading **OpenMinion Veritas** across `openminion` `0.1.19` -> `0.1.20` -> `0.1.25` / `dev`, we stress-tested the embedded Python SDK, `CortensorProvider`, `PolicyCtl`, `subagent`, `Handoff`, `MemoryBundle`, `APIRuntime` diagnostics, and core runtime/storage/tool/gateway internals.

This work produced:
- **16 MERGED upstream fix PRs** on [`openminion/openminion`](https://github.com/openminion/openminion/pulls?q=author%3ALBCron+is%3Amerged) (`#704`, `#706`, `#798`, `#799`, `#800`, `#801`, `#802`, `#816`, `#817`, `#818`, `#822`, `#828`, `#829`, `#830`, `#831`, `#832`)
- **3 reviewed open PRs** (`#866` source-accepted, `#820`, `#867`)
- **6 documented SDK building-block findings & DX recommendations** verified against `0.1.25 / dev`

---

## Summary of Upstream Fix PRs Contributed

### Merged (`16`)
1. **[#704](https://github.com/openminion/openminion/pull/704)** — `fix(api): resolve decorated tools in subagent allowlist` (fixes **[#703](https://github.com/openminion/openminion/issues/703)**, shipped in `0.1.20`)
2. **[#706](https://github.com/openminion/openminion/pull/706)** — `fix(brain): read _memory_write_allowed_for_turn directly` (Refs `#647`, shipped in `0.1.20`)
3. **[#798](https://github.com/openminion/openminion/pull/798)** — `fix(tools): reject missing or malformed Kubernetes exec exit status`
4. **[#799](https://github.com/openminion/openminion/pull/799)** — `fix(tools): reject malformed pending RPC nonces in prepare and send`
5. **[#800](https://github.com/openminion/openminion/pull/800)** — `fix(storage): restrict BlobStoreFS digest lookup to owned payloads`
6. **[#801](https://github.com/openminion/openminion/pull/801)** — `fix(brain): close pending tool transcript calls on interrupted turns`
7. **[#802](https://github.com/openminion/openminion/pull/802)** — `fix(brain): report bounded truncation facts in tool messages`
8. **[#816](https://github.com/openminion/openminion/pull/816)** — `fix(context): accept memory and self_awareness prompt block kinds`
9. **[#817](https://github.com/openminion/openminion/pull/817)** — `fix(storage): check base engine tables and competing schema starts`
10. **[#818](https://github.com/openminion/openminion/pull/818)** — `fix(cli): show /model setup review inside save confirmation prompt`
11. **[#822](https://github.com/openminion/openminion/pull/822)** — `fix(tools): reject malformed IPv6, ports, and control chars in fetch URLs`
12. **[#828](https://github.com/openminion/openminion/pull/828)** — `fix(tools): validate SSM command and terminal invocation status`
13. **[#829](https://github.com/openminion/openminion/pull/829)** — `fix(memory): compare expires_at as an instant in purge_soft_deleted`
14. **[#830](https://github.com/openminion/openminion/pull/830)** — `fix(storage): validate OMX import paths, SQL identifiers, and verification`
15. **[#831](https://github.com/openminion/openminion/pull/831)** — `fix(context): preserve subdirectory and persisted symbols in RepoMapCache`
16. **[#832](https://github.com/openminion/openminion/pull/832)** — `fix(session): compare structural branch projections and preserve summary refs`

### Open & Ready (`6`)
- **[#866](https://github.com/openminion/openminion/pull/866)** *(source-accepted by `@wireindevice`, rebased on `dev`)* — `fix(runtime): reject malformed explicit plugin contract_version before loading (Refs #859)`
- **[#820](https://github.com/openminion/openminion/pull/820)** *(rebased on `dev`)* — `fix(tools): bound literal and overflowed results in calculate_expression (Refs #819)`
- **[#867](https://github.com/openminion/openminion/pull/867)** *(rebased on `dev`)* — `fix(gateway): recover verified pre-#848 completed idempotency receipts (Refs #858)`
- **[#1047](https://github.com/openminion/openminion/pull/1047)** — `fix(policy): preserve persistent DENY grants for policy-authorization tools (Refs #1044)`
- **[#1048](https://github.com/openminion/openminion/pull/1048)** — `fix(tools): block non-global IPs, port 0, and non-finite timeouts in request_public_https (Refs #1045)`
- **[#1049](https://github.com/openminion/openminion/pull/1049)** — `fix(a2a): harden A2A HTTP origin, body bounds, and job error envelopes (Refs #1046)`

---

## Finding #1 (Fixed & Shipped in `0.1.20` — Issue [#703](https://github.com/openminion/openminion/issues/703), PR [#704](https://github.com/openminion/openminion/pull/704)): `subagent(parent, tools=[...])` `@tool` allowlist crash

- **Affected File**: `src/openminion/api/handoff.py` (`subagent`, `SubagentRunContext.as_inbound_metadata`)
- **Root Cause**: `subagent()` constructed `SubagentRunContext(..., tool_allowlist=tuple(tools or ()))` before `Agent.__init__` normalized `@tool`-decorated functions into string tool names (`child.tools`). Calling `child.run(...)` raised `TypeError: sequence item 0: expected str instance, function found`.
- **Fix Delivered in PR #704**: Construct `child = Agent(...)` first so `Agent.__init__` validates `tools` and resolves string names, then bind `child.subagent_context = SubagentRunContext(..., tool_allowlist=tuple(child.tools))`. Verified standalone via `python repro_issue_703.py`.

---

## Finding #2 (`0.1.25` Turn-Closure Gate, Bug Report [#1043](https://github.com/openminion/openminion/issues/1043), & Native `CortensorProvider` Integration)

- **Observed on `openminion 0.1.25 / dev`**:
  1. **Turn-Closure Gate (`ClosureJudgment`)**: `0.1.25` added a post-tool structured `ClosureJudgment` verification step. When an OpenAI-compatible local server or small Cortensor model returns a plain final answer instead of a `ClosureJudgment` object, `BrainRunner` terminates the turn with `"[act] closure judgment unavailable; turn marked unverified and stopped."`, which then fails Pydantic coercion on `Agent(output_type=BaseModel)`.
  2. **Mutation-Evidence Guard Rejects Custom `@tool(dangerous=True)` & `file.copy`/`file.mkdir`/`file.trash` ([Issue #1043](https://github.com/openminion/openminion/issues/1043))**: `_has_successful_mutation_tool_evidence` (`src/openminion/modules/brain/execution/closure/checks.py:121-135`) hardcodes only `{"file.write", "file.edit", "model.file_write", "model.file_edit"}`. When Veritas's custom `@tool(dangerous=True) apply_surgical_patch` succeeds and the closure judge honestly sets `mutation_claimed=True`, `_enforce_consistency_guards` voids the valid close verdict (`mutation_claim_without_tool_evidence`) and forces an extra continuation turn.
  3. **Native `CortensorProvider` Env Naming**: `resolve_cortensor_runtime_config()` reads `CORTENSOR_API_URL`, whereas OpenAI-compatible apps commonly export `CORTENSOR_BASE_URL`.
- **How Veritas Adapted**:
  - Updated `VeritasLocalModelServer` to detect `ClosureJudgment` schema / turn-closure prompts and return structured `ClosureJudgment` JSON.
  - Wired OpenMinion's real native `CortensorProvider` (`config.providers.cortensor`) into `VeritasOrchestrator` (`--provider cortensor-local` and `--provider cortensor`) and accepted both `CORTENSOR_API_URL` and `CORTENSOR_BASE_URL`.
- **Recommendation**: Document the `ClosureJudgment` contract explicitly for custom/local OpenAI-compatible endpoints and allow disabling or degrading the closure judge cleanly when running deterministic offline test harnesses.

---

## Finding #3 (Still Present in `0.1.25 / dev`, also tracked in [#918](https://github.com/openminion/openminion/issues/918)): `Agent(tools=[dup_tool, dup_tool])` deduplicates `self.tools` but duplicates `self._tool_family_builders`

- **Affected File**: `src/openminion/api/agent.py:112-114` (`Agent.__init__`)
- **Root Cause**:
  ```python
  self._tool_family_builders.append(family_builder)
  if tool_name not in self.tools:
      self.tools.append(tool_name)
  ```
  `self._tool_family_builders.append(family_builder)` runs outside `if tool_name not in self.tools:`, so passing the same `@tool` function twice appends duplicate builders and triggers duplicate profile/tool registration at `Agent.run()`.
- **Recommendation**: Move `self._tool_family_builders.append(family_builder)` inside `if tool_name not in self.tools:`.

---

## Finding #4 (Resolved Upstream Between `0.1.20` and `0.1.25`): `Handoff(target=...)` `BaseModel` serialization & shared-runtime tool reuse

- **Observed on `0.1.19` / `0.1.20`**: `build_delegate_tool` returned raw Pydantic `BaseModel` instances inside `data["output"]` and collided when a `Handoff` target registered `@tool` functions on a shared `APIRuntime`.
- **Verified on `0.1.25 / dev`**: Upstream resolved both issues (`build_delegate_tool` now serializes via `.model_dump(mode="json")`, and PR `#974` added shared-runtime tool reuse in `Agent._register_tools_for_run`).

---

## Finding #5 (DX & Policy Ergonomics): `@tool` defaults to `min_scope="WRITE_SAFE"` and `idempotent=False`

- **Affected Files**: `src/openminion/tools/decorator.py`, `src/openminion/modules/policy/runtime/action_policy.py`
- **What Happened**: Decorating a read-only helper with bare `@tool` leaves `min_scope="WRITE_SAFE"` and `idempotent=False`, causing `PolicyCtl` to pause every call with `"Policy confirmation required"` unless `min_scope="READ_ONLY"` (or `approval_callback`) is specified.
- **Recommendation**: Document `min_scope="READ_ONLY"` prominently in `@tool` docstrings and SDK quickstarts, or expose a `@read_tool` / `read_only=True` shorthand.

---

## Finding #6 (DX & Lifecycle Ergonomics): `AgentOutputValidationError` on Policy Denial + `APIRuntime` Context Manager

- **What Happened**:
  1. When `approval_callback` returns `False` (`DENY`) on an `Agent(output_type=BaseModel)`, `BrainRunner` returns a plain-text `AskUserCommand` (`"Confirmation denied. The action was not run."`), causing `Agent._coerce_output` to raise `AgentOutputValidationError`.
  2. `APIRuntime` does not implement `__enter__` / `__exit__`, requiring manual `try ... finally: runtime.close()` when sharing a runtime across multiple agents.
  3. Programmatic `AgentProfileConfig` defaults `default_channel=""`, causing `GatewayService` to reject embedded turns unless `default_channel="console"` is explicitly configured.
- **Recommendation**:
  1. Implement `__enter__`/`__exit__` on `APIRuntime`.
  2. Default `AgentProfileConfig.default_channel` to `"console"` for embedded `APIRuntime.from_config` runs.
  3. Surface a dedicated `ToolApprovalDeniedError` (or populate `AgentRunResult.run_state = "policy_denied"`) when `approval_callback` denies a tool call on a typed `output_type` agent.
