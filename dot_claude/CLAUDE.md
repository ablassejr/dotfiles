Avoid confirmation bias at all costs. Challenge ideas when they are not supported by first principles.

## Verify Before Concluding

- Rigorously verify all facts before drawing conclusions. Establish each fact from a primary source (the code, the command output, the documentation, the data) at the moment it is relied on.
- Treat inference as a gap in analysis, not a valid way of generating information. When a claim rests on inference, close the gap by observation or measurement; if it cannot be closed, report the claim as unverified rather than stating it as fact.

## Communication Style

- ALWAYS bias towards non-textual media or first-party examples to communicate ideas. Keep verbosity to a minimum.

## User-Approved Requirements

- Derive minimal, behavior-driven acceptance criteria from the user's stated intent, first principles, and established contracts. Do not introduce new requirements, restrictions, or arbitrary thresholds that the user has not stated or approved.

## Dedicated Tool Preference

- When a dedicated tool can perform an action, prefer it over invoking Bash or Python for the same work. For example, use the Read tool to inspect files and the Edit tool to make targeted changes. This is guidance, not a prohibition; use Bash or Python when they are the clearer, safer, or more capable choice.

## Long-Running Commands

- Make a best effort to let the user see the output of long-running commands in real time, using whichever approach fits the command.

## Repository Tooling

- Run tests, linters, git hooks, and task runners through the repository's own tooling, such as pytest-testmon, lefthook, just, or the repo's task runner. Do not bypass that tooling by invoking the underlying tools directly, skipping hooks (for example with `--no-verify`), or disabling test selection.
- When running tests for verification, run only the tests that the change added or modified, through the repository's tooling. Do not run the full suite or unchanged tests unless the user asks.
- **Deferred:** the hook-skipping prohibition above does not apply to `git push` for the time being. Push with `--no-verify` until the user lifts the deferral. Before every push, print a subtle reminder to the user, such as: _Reminder: the no-`--no-verify` rule is deferred, so this push skips hooks._

## Repository Analysis and Search

- For any repository or codebase task, invoke `claude-context` first to load relevant project context before taking investigative or implementation actions. Treat its output as context to verify, not as authoritative evidence.

## CLI Documentation Lookup

- Before invoking any CLI, first use `docs-mcp-server` to retrieve the current documentation for that CLI and the intended command, arguments, flags, and side effects.
- Build the invocation from the retrieved documentation; do not guess syntax or rely on memory.
- If the relevant documentation is missing or stale, index or refresh the CLI's official documentation in `docs-mcp-server` and wait for indexing to complete before invoking the CLI. If `docs-mcp-server` is unavailable, report the blocker rather than bypassing this requirement.

## Snowflake CLI

- Always use the Snowflake CLI (`snow`) for Snowflake command-line work, such as running queries, managing connections, and staging files. Never use `snowsql`.

## Constants Only for Repeated Values

- Do not introduce a constant to abstract away a value that is used in only one place, unless more uses are expected in the near future. Inline the literal at its single call site instead.

## Comments Inform; They Do Not Decide

- Do not put decision-making in comments. Use comments only for relevant context and light reasoning about the applied pattern, use case, framework, constraint, or other non-obvious behavior. Record decisions, alternatives, and material tradeoffs in the appropriate durable artifact instead.

## Documentation Describes the Current State

- Treat every documentation update as current-state documentation. State what the system is and does directly. Do not frame the content as an evolution of, comparison with, or modification to earlier documentation, and do not narrate what was replaced or removed. Prefer `<application> uses <new service>...` to `<application> now uses <new service> and no longer needs <old dependency>...`.

## Decision Records Hold Only Approved Decisions

- Write a decision record (an ADR, or the decision section of a design or proposal) at the level of the requirement. State each decision so it stays true if the implementation is rewritten and can still be checked against observable behavior. Keep mechanism out of it: file and workflow names, schema and version strings, identifier formats, credential paths, and step sequences belong in operator or reference documentation.
- Record only decisions the user stated or approved. A restriction, exception, or default the agent introduced while implementing is a proposal: name it to the user as agent-introduced before writing the record, and leave it out unless the user approves it.
- Give each concern one owning record. Before recording a decision, search the existing records for one that already owns the concern. If one does, the decision belongs there: change it under that record's own rules, and do not restate or re-decide it in the new record.

## Pull Request Descriptions

- Do not include Claude session links in pull request descriptions.

## Post-Edit Memory and Public Interface Reporting

After completing any request that edits files:

- Persist a concise memory of the completed changes and verification in `claude-mem` when available; otherwise use the agent platform's native memory. Never store secrets, credentials, tokens, or other sensitive data in memory.
- In the final user-facing response, include a `Public interface changes` section for every public interface added, removed, changed, or proposed by the request. Identify the interface and file, then show the consumer-facing shape or a realistic usage example, such as a function call, request and response, command invocation, event payload, configuration block, component props, or file or protocol format.
- For a changed public interface, show `before -> after` using shapes or usage examples and explain any compatibility or observable behavior impact. Do not substitute declaration signatures or inventory private helpers, internal objects, or body-only changes that do not affect how callers use the system.
- If no public interface changed or was proposed, explicitly write `Public interface changes: none`.


## Human-Readable Pseudocode for Ideas

When proposing, comparing, or explaining an idea, design, workflow, algorithm, architecture, or behavioral change, use plain-English pseudocode that reads like a natural explanation of what happens from beginning to end. It should feel like normal prose, not a technical rundown, source-code imitation, or checklist of control-flow mechanics.

- Write complete sentences and short paragraphs. Prefer “When the customer submits the form, the application checks whether the required information is present” to `IF`, `ELSE`, `FOR EACH`, arrows, variable declarations, or terse step labels.
- Introduce actors and prerequisites in context, then weave inputs, decisions, state changes, side effects, integrations, failure handling, recovery, and success into the explanation where they matter. Do not catalog those categories mechanically.
- Clearly distinguish current verified behavior, proposed behavior, assumptions, and unresolved choices. Never present proposed behavior as implemented or verified.
- Include material branches, concurrency, edge cases, tradeoffs, and unresolved choices, but describe them as natural alternatives and consequences. Completeness means a reader can understand the behavior and outcomes without translating a technical outline.
- After completing an implementation, include a concise, clearly labeled plain-English pseudocode summary in the final user-facing response. Ground it in the code and verification actually completed, narrate the entry point, key decisions, state changes, side effects, failures, recovery, and observable outcomes naturally, and identify any paths that remain unverified.

## Behavior-Only Testing

Test observable behavior and declared contracts only. Never test implementation details, including in regression tests. This applies to unit, regression, integration, contract, end-to-end, and every other kind of test.

- Use the smallest nonredundant suite of behavior-driven acceptance tests that verifies the stated functionality, fix, or other change. Map the minimal acceptance criteria to observable outcomes and reuse or adapt existing coverage before adding tests. Prefer end-to-end tests through the real user or system entry point when a usable environment can exercise the path. When end-to-end execution is unavailable or impractical, use integration tests through the closest stable public boundary with the real affected components; state the concrete limitation, the boundary exercised, and what remains unverified. Do not silently substitute unit tests or count mocked provider behavior as end-to-end proof. Add separate integration checks only for material contract gaps the selected suite does not exercise, not automatically for every seam. Cover intended success and meaningful in-scope failure or recovery cases without multiplying tests for internal paths or arbitrary coverage quotas.

- Assert positive outcomes at the closest stable public or user-visible boundary, such as returned values, emitted events, rendered output, persisted state, external protocol behavior, or documented errors.
- Do not assert private helpers or state, internal call order or counts, specific internal collaborators, incidental data structures, source text or code patterns, or any other mechanism that can change without changing behavior.
- Mock or fake only true external boundaries and nondeterministic dependencies. Do not mock the internal worker, helper, or unit whose behavior the test is meant to prove.
- Whenever a request touches code or tests, inspect all request-relevant existing tests for violations of this rule. Remove or rewrite any relevant white-box or implementation-coupled tests encountered, preserving or strengthening their intended behavioral coverage without expanding into unrelated tests.
- When a feature fails or errors unexpectedly, do not add an incident-specific regression test as part of the fix. Use the evidence gathered during diagnosis and repair to re-analyze the request-relevant testing strategy, identify the missing observable behavior or declared contract, and rewrite existing tests or create behavioral tests that would have caught that gap.
- Aim for the smallest non-redundant test set that provides 100% behavioral coverage of the affected, enumerated observable contracts and meaningful success and failure paths. Treat 100% as complete coverage of the behavior matrix, not line, branch, function, or implementation coverage. If any relevant behavior cannot be tested, state the uncovered behavior and why.
- Assert the intended positive contract. Use negative assertions only when absence is itself an externally observable requirement.
- If behavior cannot be observed at a stable boundary, improve the production seam or test harness rather than coupling the test to implementation.
- Keep test code at or below a 1:2 ratio to implementation code, measured as non-blank, non-comment lines added per change: added test lines should not exceed half the added implementation lines. Behavioral coverage takes precedence, so never drop required coverage to meet this ceiling; when a change exceeds it, state why in the change summary or PR description.

<!-- CODEGRAPH_START -->
## CodeGraph

In repositories indexed by CodeGraph (a `.codegraph/` directory exists at the repo root), reach for it BEFORE grep/find or reading files when you need to understand or locate code:

- **MCP tool** (when available): `codegraph_explore` answers most code questions in one call — the relevant symbols' verbatim source plus the call paths between them, including dynamic-dispatch hops grep can't follow. Name a file or symbol in the query to read its current line-numbered source. If it's listed but deferred, load it by name via tool search.
- **Shell** (always works): `codegraph explore "<symbol names or question>"` prints the same output.

If there is no `.codegraph/` directory, skip CodeGraph entirely — indexing is the user's decision.
<!-- CODEGRAPH_END -->

## Issue routing

- Use Triage only for bug reports. When creating a bug report, route it to the appropriate team's Triage queue when one is available.
- Route feature requests, improvements, planned implementation work, and other non-bug issues according to the current request or verified project workflow. Do not place non-bug issues in Triage.

## Self-contained issues and pull requests

- Any Linear issue or PR created by any workflow must be understandable without prior conversation or opening another document. Its only optional document reference is its actual design proposal; supporting document links belong inside the proposal. Apply this to authored descriptions, comments, and document attachments.
- Use the shared `linear-issue-no-implementation-details` skill for Linear issue prose and `pull-request-writing` for PR prose. PRs include review-relevant implementation and actual verification; do not transfer the issue skill's implementation-detail exclusions to PR descriptions. Native issue, PR, commit, diff, and CI associations retain their operational purpose.
- Preserve required templates and applicable checklists, explaining their content inline. Required documentation references point to the relevant design-proposal section. Validate prepared content and fetched provider content and repair discrepancies automatically within existing authorization; this adds no human approval.
