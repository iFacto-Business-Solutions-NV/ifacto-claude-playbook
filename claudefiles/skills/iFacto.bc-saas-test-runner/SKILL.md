---
name: iFacto.bc-saas-test-runner
description: 'Run AL unit tests against a BC SaaS sandbox using the `al runtests` CLI command. Use when: executing test codeunits after implementation, validating a feature against tests, running Red or Green phase of TDD. SaaS sandbox only — OnPrem and Production configurations are rejected.'
---

# BC SaaS Test Runner

Runs one or more AL test codeunits against a Business Central **SaaS sandbox** using the `al runtests` command from the `microsoft.dynamics.businesscentral.development.tools` dotnet CLI tool. Reads connection settings from `launch.json`, executes tests synchronously, and reports pass/fail per method.

> ⛔ **SaaS sandbox only.** This skill runs tests exclusively against a launch configuration with `"environmentType": "Sandbox"`. OnPrem and Production configurations are hard stops — see Step 1.

## When to Use

- After implementing code — run tests to confirm Green
- After writing test codeunits — publish them and run to confirm Red (TDD workflow)
- Before handing off to code review — confirm all tests pass
- Spot-checking a specific test codeunit after a bug fix

> **TDD Red Phase:** "Red" means the test codeunit **compiles, deploys, and runs** — but the test method returns FAIL. A compile error or deploy failure is **not** a valid Red state; fix the build first before considering the test Red.

## Prerequisites

- **`al` CLI tool installed** — `microsoft.dynamics.businesscentral.development.tools` must be installed as a dotnet global tool (`dotnet tool list --global` should show it). Install with: `dotnet tool install --global microsoft.dynamics.businesscentral.development.tools --prerelease`
- **App must already be deployed** to the target environment — use the `al-build-validation` skill to build and publish before running tests. This applies in both Red and Green phases: the test app must compile and deploy successfully before `al runtests` can be used
- **`.vscode/launch.json` must exist** in the project root and contain a **SaaS sandbox** configuration (`"environmentType": "Sandbox"` + `"environmentName"`)

## Command Reference

```
al runtests <codeunitId> [options]

Arguments:
  <codeunitId>               The test codeunit ID to run (e.g., 50100)

Key Options:
  --testmethods <methods>    Specific test method name(s) to run (runs all if omitted)
  --testgroups <file>        JSON file with several codeunits (and methods) to run over ONE connection;
                             replaces <codeunitId> and --testmethods
  --project <path>           AL project folder path — used to locate launch.json
  --company <name>           Company name (e.g., 'CRONUS International Ltd.')
  --environmentname <name>   Sandbox environment name (e.g., 'sandbox')
  --environmenttype <type>   Always 'Sandbox' for this skill
  --tenant <tenantId>        Tenant ID for multi-tenant environments
  --authentication <method>  'AAD' (default)
  --nocache                  Force re-authentication (bypass cached tokens)
  --raw                      Raw server log + text summary instead of the default structured JSON
```

The CLI also accepts `--server` / `--serverinstance` / `--authentication Windows` for OnPrem. **Do not use them** — this skill does not run OnPrem tests.

## Procedure

### Step 1: Validate the Environment

Read `.vscode/launch.json` from the project root.

**Only `"environmentType": "Sandbox"` is accepted.** Every other configuration is a hard stop — do not fall back, do not improvise a command, do not ask the user whether to continue anyway.

| `launch.json` configuration | Verdict |
|---|---|
| The **first** `"environmentType": "Sandbox"` configuration has `QA` (any casing) in its `"environmentName"` or `"name"` | 🛑 QA — STOP, also when it is a Sandbox |
| Has `"environmentName"` + `"environmentType": "Sandbox"` | ✅ SaaS Sandbox — proceed |
| Has `"environmentType": "Production"` | ⛔ Production — STOP |
| Has `"server"` / `"serverInstance"`, or no `"environmentType"` | ⛔ OnPrem — STOP |
| No configuration with `"environmentType": "Sandbox"` | ⛔ STOP |

If the file contains multiple configurations, use the first one with `"environmentType": "Sandbox"` — the **target configuration** — and only that one. The configurations below it (a debug or attach configuration for the customer's QA, for instance) play no part. If none qualifies, stop.

**If the target configuration targets QA** (its `"environmentName"` or `"name"` contains `QA` in any casing): STOP. Do not pick the next configuration, do not ask, do not edit `launch.json`. Report:
> 🛑 **First sandbox configuration targets QA** — configuration `<name>` targets `<environmentName>`. Tests are never run against, and code is never published to, a QA environment. Put the configuration of your development sandbox at the top of `.vscode/launch.json` and re-run. QA configurations below it may stay.

**If OnPrem is detected** (a `"server"` / `"serverInstance"` configuration, or no `"environmentType"`): STOP. Report:
> ❌ **OnPrem environment detected** — this skill runs tests against BC SaaS sandboxes only.
> Add a launch configuration with `"environmentType": "Sandbox"` and an `"environmentName"` to `.vscode/launch.json`.

**If production is detected** (`"environmentType": "Production"`): STOP. Report:
> ❌ **Production environment detected** — Running tests on production is not allowed.
> Switch to a sandbox configuration (`"environmentType": "Sandbox"`) in `launch.json`.

**If no launch.json exists:** STOP. Report:
> ❌ **No launch.json found** — Configure `.vscode/launch.json` with a SaaS sandbox configuration before running tests.

**If `al` CLI is not installed:** STOP. Report:
> ❌ **`al` CLI tool not found** — Install with:
> `dotnet tool install --global microsoft.dynamics.businesscentral.development.tools --prerelease`

### Step 2: Identify Test Scope

Determine what to run based on user input:

| User Input | Action |
|---|---|
| Single codeunit ID (e.g., `50100`) | Run once with that ID |
| Single codeunit name | Resolve the numeric ID from the workspace, then run |
| Multiple codeunit IDs/names | One `al runtests --testgroups` call for all of them (Step 3) |
| Specific test method | Use `--testmethods <methodName>` |
| `/iFacto.Pullrequest` Step 4 (the PR test gate) | Every test codeunit in the workspace (`Subtype = Test`), each run with all methods — do not ask. Report every FAIL or ERROR with its error message and call stack: the PR gate sorts them into related (a hard stop for the PR) and unrelated (listed in the PR) |
| No input / "all" (outside the PR gate) | Ask with `AskUserQuestion` — running all codeunits is not supported in a single call. Offer the 3 test codeunits most likely meant (the ones touched by the current change, or the most recently modified in the workspace), each labelled with ID + name, and let "Other" take a codeunit you did not list |

If a codeunit name cannot be resolved to an ID in the workspace, warn the user and skip it — do not abort.

### Step 3: Build the Command

Construct the `al runtests` command from the validated **Sandbox** configuration in `launch.json`:

```bash
al runtests <codeunitId> \
  --project "<projectFolder>" \
  --environmentname "<environmentName>" \
  --environmenttype Sandbox \
  --tenant "<tenant>" \
  [--company "<companyName>"]
```

`--environmenttype` is always `Sandbox`. Never emit `--server`, `--serverinstance`, or `--authentication Windows` — reaching this step with OnPrem values means Step 1 was skipped.

**Optional:** Add `--testmethods <methodName>` to run a single test method.

**More than one codeunit → one call with `--testgroups`.** Every `al runtests` call signs in and opens a session of its own; `--testgroups` runs the whole set over one connection. Write the set as a JSON array to a temporary file outside the repository (the session scratchpad with the Write tool, or `mktemp` in Bash — PowerShell has no `mktemp`), one entry per codeunit — `testMethods` only when a subset of its methods runs:

```json
[{ "codeunitId": 50100 }, { "codeunitId": 50101, "testMethods": ["MethodA", "MethodB"] }]
```

```bash
al runtests --testgroups "<groupsFile>" \
  --project "<projectFolder>" \
  --environmentname "<environmentName>" \
  --environmenttype Sandbox \
  --tenant "<tenant>" \
  [--company "<companyName>"]
```

`--testgroups` cannot be combined with a `<codeunitId>` or `--testmethods`. Remove the file after the run.

**Every entry must come back.** Match every codeunit of the groups file, and every method it lists, against the result. A codeunit or method missing from the output, or a codeunit that comes back without any method result, means the run did not complete for it: report it as **ERROR (not run)**, never as PASS and never as a RED. A RED, a GREEN or the PR gate is never decided on a part of the scope. An older `al` tool whose `al runtests --help` does not list `--testgroups` → one call per codeunit instead, and collect all outputs.

### Step 4: Execute and Collect Output

Run the command(s) in the terminal. The `al runtests` command runs synchronously — no polling required.

Parse the CLI output for per-method results. The output includes:
- Codeunit name and ID
- Individual test method names
- Result per method: PASS / FAIL / ERROR
- Error messages for failures
- The call stack of each failure, when the output carries one. For the `/iFacto.Pullrequest` gate: a failure without a call stack in the JSON output → run that codeunit once more with `--raw` and take the stack from the server log; still none → report the failure without a stack (the gate then counts it as related)

If authentication fails with a cached token, retry with `--nocache` to force re-authentication.

### Step 5: Report Results

Display results in this format:

```
## Test Results

### [Codeunit Name] (ID: XXXXX)
| Test Method | Result | Error |
|---|---|---|
| TestMethodA | ✅ PASS | — |
| TestMethodB | ❌ FAIL | [error message] |
| TestMethodC | ✅ PASS | — |

**Codeunit total: 2 passed, 1 failed**

---
## Summary
Total: X passed ✅ | Y failed ❌ | Z skipped ⏭ | X codeunits executed
Overall: ✅ ALL PASS / ❌ FAILURES DETECTED
```

For failures, include the full error message from the CLI output.

### Step 6: Record the Run

After every run — passed, failed, or broken off — record it, so a later `/iFacto.Pullrequest` can state the last known test state. Do not ask; it takes one file write.

- **Where:** the path `git rev-parse --path-format=absolute --git-path ifacto/last-test-run.json` prints — absolute, so writer and reader find the same file from any folder (`App/`, `Test/`, the repository root). Never the relative form: it resolves against the current folder. It lies inside the git directory, so it is never committed and never shows up in `git status`; create the `ifacto` folder when it is missing. Outside a git repository → no record.
- **What:** one JSON object, keyed by the branch name (`git branch --show-current`; empty on a detached HEAD → no record), each branch holding up to three runs. Keep the other branches' entries. A broken-off or partial run never wipes out the last full result:
  - `lastAttempt` — replaced by **every** run, broken off or not;
  - `lastCompleted` — replaced by every run with `"completed": true`, any scope;
  - `lastFull` — replaced only by a completed run with `"scope": "all"`.
  - A run with source `iFacto.SDD Mutate (mutated)` tested deliberately broken code: it replaces `lastAttempt` only, never `lastCompleted` or `lastFull`.

```json
{
  "feature/ABC-123-credit-limit": {
    "lastFull":      { "...": "a run, as below" },
    "lastCompleted": { "...": "a run, as below" },
    "lastAttempt": {
      "date": "2026-12-02T14:05:00Z",
      "commit": "<full HEAD sha>",
      "dirty": true,
      "sandbox": "<environmentName>",
      "source": "iFacto.Pullrequest Step 4 | iFacto.SDD Red | iFacto.SDD Green | iFacto.SDD Mutate (mutated) | iFacto.SDD Mutate (reverted) | iFacto.bc-saas-test-runner",
      "scope": "all | <x> of <n> test codeunits",
      "completed": true,
      "reason": "<why the run did not complete — only when completed is false>",
      "codeunits": 4,
      "passed": 37,
      "failed": 1,
      "failures": [
        { "codeunit": "50120 \"Credit Limit Tests\"", "method": "BlockedCustomerCannotPost", "error": "<first line of the error>" }
      ]
    }
  }
}
```

- `date` is the current UTC time in ISO 8601 (`date -u +%Y-%m-%dT%H:%M:%SZ`; PowerShell `(Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH:mm:ssZ')`) — the PR flow picks the most recent run by it.
- `source` is the caller's step: the PR flow passes `iFacto.Pullrequest Step 4`, `iFacto.SDD` its phase — `iFacto.SDD Red`, `iFacto.SDD Green`, and in Mutate `iFacto.SDD Mutate (mutated)` for a run on deliberately broken code, `iFacto.SDD Mutate (reverted)` for the confirmation run after the revert; no caller step → `iFacto.bc-saas-test-runner`.
- `scope` is `all` only when every test codeunit of the workspace ran **with all of its methods** — no `testMethods` in any `--testgroups` entry and no `--testmethods`. Otherwise `<x> of <n> test codeunits`, `<n>` counting every `.al` file with `Subtype = Test` in the workspace, plus `, selected methods` when any methods were filtered. A run over selected methods is never `all`, also when it touched every codeunit.
- `dirty` is `true` when `git status --porcelain` lists any change: the run then tested code that is not in `commit`.
- A run that broke off (authentication, codeunit not found) is recorded as `lastAttempt` with `"completed": false` and its reason — also when a STOP of Step 2 or later ends the procedure: record first, then stop. The Step 1 stops (environment, `al` CLI missing) are no run and leave the record alone.
- Never put secrets, tokens or customer data beyond codeunit names and error first lines in the record.
- Writing the record fails → mention it in one line and carry on; the record never stops a run.

## Failure Handling

| Problem | Action |
|---|---|
| App not deployed | STOP — use `al-build-validation` skill to publish, then retry |
| `al` CLI not found | STOP — provide install command (see Prerequisites) |
| Authentication failure | Retry with `--nocache`; if still failing, record the run (Step 6, `completed: false`), then ask user to re-authenticate manually |
| Codeunit not found on server | Warn — app may not be deployed or codeunit ID is wrong |
| First sandbox configuration targets QA | STOP — never run tests against or publish to QA, also when it is a Sandbox |
| Production environment detected | STOP — do not run tests against production |
| OnPrem environment detected | STOP — do not run tests against OnPrem; require a Sandbox configuration |
| No Sandbox configuration in launch.json | STOP — do not fall back to any other environment type |
| Multiple codeunits requested | One `--testgroups` call (Step 3); one command per codeunit only when the tool has no `--testgroups` |

## Constraints

- **SaaS sandbox only** — will not run against OnPrem, Production or a QA environment; `"environmentType": "Sandbox"` is required in `launch.json`
- **App must be pre-deployed** — this skill does not publish; use `al-build-validation` for that
- **One connection per run** — a single codeunit runs with `<codeunitId>`, several with one `--testgroups` file; never one call per codeunit when `--testgroups` is available
- **Requires `al` CLI prerelease** — `al runtests` is part of `microsoft.dynamics.businesscentral.development.tools` prerelease (`18.x` or later)

## Output Format

```
Test Run Status: ✅ ALL PASS / ❌ FAILURES DETECTED
Codeunit: <name> (ID: <id>)
Tests: X passed | Y failed | Z skipped
```
