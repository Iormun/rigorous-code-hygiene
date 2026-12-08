# Static analysis policy and agent-oriented remediation

Use repository-supported linters and language-aware analyzers. In review mode, report; in fix mode, make scoped fixes; in enforce mode, propose or implement an incremental baseline only with authorization for configuration changes. Never install dependencies, modify CI, or change lockfiles without permission.

## Checks

| Check | Detection | Agent remediation | Exceptions |
| --- | --- | --- | --- |
| Lint/type suppressions | Inspect `# noqa`, `# type: ignore`, `# pyright: ignore`, `# pylint: disable`, `# noqa: F...`, `# ruff: noqa`, `# fmt: off`, `# type: ignore[...]`, and language equivalents with syntax-aware tools. Also inspect global exclusion rules. | Identify suppressed rule, reproduce underlying diagnostic if feasible, correct root cause, remove suppression, rerun checks. | Allow documented, narrowly scoped, code-specific exceptions where tooling has a verified false positive or external API constraint; never remove directives without checking semantics. |
| Circular imports/dependencies | Build module/package dependency graph with the project's established tooling; report strongly connected components and concrete cycle path. In Go, inspect package import graph (Go compiler rejects package import cycles). | Separate shared interfaces/types into a lower-level package, invert dependency, or merge inappropriate layers; preserve initialization semantics. | Self-reference inside a package is not an import cycle. Avoid introducing abstraction solely to silence tooling. |
| Dead code | For Python, run `vulture <scope>` if installed, optionally `--min-confidence 100` for high-confidence triage. Cross-check entrypoints, reflection, frameworks, exports, and tests. | Remove only proven unused code, update tests, rerun checks. | Dynamic registration and public/plugin APIs commonly yield false positives. Vulture confidence is heuristic except for certain constructs. |
| Dependency hygiene | For Python, run `deptry .` from project root in its environment if installed. Investigate missing, unused, transitive and miscategorized dependencies. | Align declared dependencies with actual direct imports and runtime/dev usage; validate packaging and lockfiles if authorized. | Extras, plugins, dynamic imports, CLI/runtime-only dependencies require manual verification. |
| Unsafe typing shortcuts | Locate Python `Any`, `typing.cast`, `# type: ignore`, unvalidated coercions; equivalents in TS (`any`, assertions) and other typed languages. | Prefer precise types, generics, protocols, narrowing, parsing and runtime validation at trust boundaries. | `Any` at intentionally dynamic boundaries and casts backed by proven invariants can be legitimate; avoid a global prohibition without a policy. |
| Over-mocking | Inspect tests that mock internals, assertions on call order, excessive patching, or bypass real validation. | Prefer behavior-based tests, fakes for true external boundaries, and realistic contract/integration coverage. | Mocks are appropriate for nondeterministic, slow, costly, or unsafe external effects. |

## Agent-facing diagnostics

Do not merely dump linter stderr. Translate each verified diagnostic into actionable instructions:

1. `Where`: path:line, rule/tool, observed evidence.
2. `Why`: impact and whether it is a confirmed defect or a candidate.
3. `Do`: minimal, specific corrective action, with constraints.
4. `Verify`: exact local check/test to run.
5. `Exception`: if justified, document narrowly and add to an explicit baseline, not a broad disable.

Example:

`src/api.py:42 [PY-TYPE-SUPPRESSION]` — A broad `# type: ignore` masks a return-type mismatch. Change the function's return annotation or validate the external value before returning; then remove the suppression. Run the existing type checker and relevant API tests. If the third-party stub is demonstrably incorrect, use a code-specific ignore with a short rationale and tracked follow-up.

## Enforcement strategy

- First detect existing violations and capture a reproducible baseline, with tool versions and scope.
- Block only newly introduced violations; require a downward trend in existing violations.
- Prefer existing Ruff, mypy, pyright, pylint, dependency and import graph rules to custom regex. Check tool support before suggesting config keys or commands.
- For new suppressions, require a narrow rule code and documented justification. For legacy suppressions, triage rather than mass-delete.
- Mark tool unavailable as `not run`, not `passed`; never fabricate results.
- Separate deterministic lint failures from subjective architecture and mock-quality review findings.

Tools: https://github.com/jendrikseipp/vulture and https://github.com/osprey-oss/deptry .
