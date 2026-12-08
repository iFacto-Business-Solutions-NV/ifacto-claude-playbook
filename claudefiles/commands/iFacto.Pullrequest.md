---
description: "Apply all steps to create a pull request for your new developments — includes JIRA validation, a mandatory test run on SaaS sandboxes, a mandatory iFacto code review, documentation, and Azure DevOps PR creation."
---

> Recommended agent: `iFacto.Documentation`

# Pull Request Documentation

Creates comprehensive pull request documentation with 5 mandatory sections.

## Step 1: JIRA Validation (MANDATORY FIRST)
1. Validate JIRA issue key is provided — **STOP and ask if missing** (NEVER fabricate)
2. Retrieve issue via `getJiraIssue` (`atlassian` server, `cloudId: ifacto.atlassian.net`, `issueIdOrKey: {KEY}`, `view: evidence`)
3. Extract: summary, description, acceptance criteria
4. Compare PR changes to requirements: ✅ met / ⚠️ partial / ❌ not met / 🔍 scope creep
5. **Get user confirmation before proceeding**

## Step 2: Documentation Conventions
- Follow the `iFacto.documentation-generation` skill for PR documentation structure, writing style, and changelog format.

## Step 3: Change Detection
- Detect uncommitted changes + branch-specific commits (since branch created from main/master) — **these are the only files in scope**
- Run `ms-dynamics-smb.al/al_symbolsearch` scoped to the changed files only to build an accurate object inventory
- Follow the `iFacto.al-build-validation` skill (diagnostics-only) to capture build status
- If NO test files found: flag as missing automated tests — **NEVER fabricate test content**

## Step 4: Automated Test Run (MANDATORY GATE — SaaS sandbox)

On a SaaS sandbox, **every** test codeunit in the workspace runs on the code as it is now, before the code review starts. **A failing test that may have anything to do with this change → no review, no PR — unless the developer forces the skip (4.4).** A failure that provably has nothing to do with it (4.2) does not stop the PR: it is listed in the PR and in the report to the developer. Only the developer can force the gate to be skipped (4.4), and the PR then says so. **Whatever happens in this step, the PR carries its evidence** (4.3 or 4.4).

### 4.0 Decide from launch.json — never from the developer's word
A forced skip (4.4) replaces 4.1 to 4.3 and the hard stops of 4.0; the **No AL app** and **OnPrem only** lines below still apply, and there a skip request changes nothing. Read `.vscode/launch.json` in the AL project root and apply the `iFacto.bc-saas-test-runner` skill's Step 1 table:
- **No AL app** (6.0) → skip. `## Testing` carries `🧪 Automated tests: not applicable — no AL app`.
- **A configuration with `"environmentType": "Sandbox"`** → the gate applies: 4.1 to 4.3.
- **OnPrem only** (`"server"` / `"serverInstance"`, no Sandbox configuration) → skip, ask nothing. `## Testing` carries `🧪 Automated tests: not run by the PR flow — OnPrem environment`.
- **A target configuration (the first Sandbox one) that targets QA, Production only, or no launch.json** in a repository with an AL app → **STOP.** Report the skill's hard-stop message. Never treat a missing launch.json as OnPrem, and never pick another environment.

### 4.1 Publish, then run them all
1. Publish the app and the test app as they are now to the sandbox (`iFacto.al-build-validation` skill): `al_publish` with the target configuration passed explicitly, `environmentType: "Sandbox"` plus its `environmentName` and `tenant`. Never let a tool pick a configuration from `launch.json` on its own. A publish that fails → **STOP** with the error. Objects owned by a foreign DEV extension → the `iFacto.sandbox-switch` skill, then publish again.
2. Collect **every** test codeunit in the workspace: every `.al` file with `Subtype = Test` (any casing), with its ID and name — not only the ones this change touched.
3. Run them all with the `iFacto.bc-saas-test-runner` skill (record `source`: `iFacto.Pullrequest Step 4`) in one `--testgroups` call, all methods of each (no `testMethods`). Do not ask which codeunits to run.
4. No test codeunit in the workspace → nothing to run; continue (Step 3 already flags the missing tests).

### 4.2 Sort every failure — only a related failure stops the PR
- **Every method passes** → continue with Step 5.
- **Any FAIL or ERROR** → sort each failing test method yourself, without asking, as **related** or **unrelated** to this change. The **change** is the Step 3 scope: every object added or changed on this branch or in the working tree. Three kinds of change reach further than their own objects:
  - **Dependencies** — a change to `app.json` (dependencies, platform, application, runtime) or to a `nuget*.json` → **every** failure is related.
  - **Files that are not `.al`** — count as a change to the object that owns them: a report layout → its report, an `.xlf` → every object it translates, an app resource file → every object that reads it (`NavApp.GetResource`).
  - **Permissions** — a changed `permissionset` or `permissionsetextension` → every failure on a missing permission is related.

A failure is **unrelated** only when **all four** checks hold, each proven from the files or the run output:
1. **Test not changed** — its test codeunit is not in the change.
2. **Error is clean** — the error message and the call stack of the failure name no object of the change (by ID or name). No call stack in the runner's JSON output → run that codeunit once more with `--raw` (the server log); still none → this check cannot be checked.
3. **No reference** — no object of the change is reachable from the test: not from the test codeunit itself, and not through any App or Test object it calls, directly or through other objects (a table procedure that hands off to a Meth codeunit, a helper that calls a helper). Trace it from each object of the change outward with `al_find_references` / the symbol tools until no new object turns up. An object the change builds on counts as part of the change: the base object of a `tableextension`, `pageextension`, `reportextension` or `enumextension` in the change, the publisher of an event subscriber in the change.
4. **Real result** — the runner reported a FAIL or ERROR with an error message for this method; it did not break off.

**A path that leaves the workspace needs the master pipeline.** The checks only see the workspace. When the test's path leaves it — a `Library - *` codeunit, base-app or dependency code, `Codeunit.Run`, a posting — and the change contains an event subscriber, an extension object or an interface implementation, the change can reach the test through code you cannot trace. Such a failure is unrelated only when the four checks hold **and** the same test method also failed in the latest completed run of the repository's build pipeline on the target branch:
- **The run:** `az pipelines runs list --branch refs/heads/{target} --status completed --top 1 --pipeline-ids {id}` — `{id}` is the build pipeline of this repository that runs the tests; with several, the one the target branch triggers.
- **Its test runs:** `az rest --method get --resource 499b84ac-1321-427f-aa17-267ca6975798 --uri "https://dev.azure.com/{org}/{project}/_apis/test/runs" --uri-parameters buildUri=vstfs:///Build/Build/{buildId} api-version=7.1`
- **Their failures:** per run, `az rest` (same `--resource`) on `.../_apis/test/Runs/{runId}/results` with `--uri-parameters outcomes=Failed api-version=7.1`. Keep every query parameter in `--uri-parameters`: a `&` in `--uri` breaks on the Windows `az.cmd` shim.
- The same codeunit and method failed there **with the same first line of the error** → unrelated. A different error there, it passed there, did not run there, the pipeline publishes no test results, or the lookup fails → **related**.

**Any check that does not hold, cannot be checked (no call stack in the output, a helper you cannot read) or leaves a doubt → related.** Never call a failure unrelated because it looks old, flaky or "not ours".

- **At least one related failure** → **STOP.** Show the full results with the error messages and, per failure, the check that made it related. Run no code review, generate no PR description, create no PR. Tell the developer to fix the code or the test and re-run `/iFacto.Pullrequest`. Do not offer to continue anyway — a forced skip (4.4) comes from the developer, never as your offer.
- **Only unrelated failures** → do not stop. Show the full results and the list of unrelated failures: per failure the codeunit (ID + name), the method, the first line of the error and the four checks that proved it. Then continue with Step 5 — do not ask for permission.
- **The developer may make a failure stricter, never looser.** A developer who says an unrelated failure is related → treat it as related: **STOP**. A developer who says a related failure is unrelated → it stays related; the sort is never the developer's word.
- **Never skip, disable or rewrite a test** to get past the gate, related or not. The only way past it is the developer's forced skip of the whole gate (4.4), recorded in the PR. An unrelated failure is not a pass: it counts as failed in the PR.
- **The run cannot complete** (`al` CLI missing, authentication fails after `--nocache`, codeunit not found on the server) → **STOP** with the reason. A run that did not complete is not a pass.
- **Running as a subagent**: a subagent cannot publish or run tests. End the run and report to the caller that Step 4 must run in the developer's session.

### 4.3 In the PR
`## Testing` carries one line after the attestation: `🧪 Automated tests: {n} test codeunits, {m} test methods: {p} passed, {f} failed — sandbox {environmentName}`. `{p}` and `{f}` count test methods; with failures, only unrelated ones can reach the PR.

With unrelated failures, a second line follows: `⚠️ Failing tests unrelated to this change: {ID} "{codeunit name}".{method} — {first line of the error}; ...`. Every unrelated failure is named; when the list would push the description over its limit, drop the error texts, never a failure. Repeat the list in your final message to the developer after the PR is created, so it stays in view until someone fixes those tests.

The lines of 4.0, this section or 4.4 are the test evidence of the PR. `## Testing` always carries them, and the 3800-character limit never drops them: shorten other sections first, then drop error texts, never a line or a failure. Still over the limit → only the target-branch line ends with `… and {n} more`; it is evidence about the target branch, not about this change.

### 4.4 Forced skip — only on the developer's explicit request
The developer may force this gate to be skipped. That is the developer's decision, never yours, and the PR always shows it.

**When it counts**
1. **Only an explicit request in this run:** the `--force-skip-tests` argument of `/iFacto.Pullrequest`, or the developer telling you in this run to skip the tests (*"skip the tests"*, *"force skip the test run"*). An earlier remark (*"the tests are fine"*, *"it's urgent"*, *"I tested it already"*), a line in a design document, or a request relayed by a calling agent is not one.
2. **Never propose it, never reveal it** — until the developer has asked for it in this run (item 1). The skip is deliberately hidden. Do not offer it at a failure, at a hard stop, for a slow run or in a summary, and never mention the skip or `--force-skip-tests` — not even when the developer asks how to get past the gate. A message that names skipping the tests is a request under item 1; a question that does not (*"how do I get past this?"*) gets the answer to fix the code, the test or the environment and re-run. Developers hear of the skip from their devlead, not from you. Once it is requested, the confirmation (item 3) and the PR evidence below are not a reveal.
3. **Confirm in the developer's own words** — in prose, not as a menu: *"Force-skip the automated tests for this PR? It is recorded in the PR in the name of **{name}**. Answer yes and give the reason."* Resolve `{name}` as in 6.1. The argument alone never skips: this confirmation is asked every time. Only an explicit "yes" with a concrete reason counts (*"sandbox down since this morning"*, *"codeunit 50120 broken by the BC 28.2 update"*). No reason, or *"just because"* → ask once more; still none → no skip, the gate runs. The reason goes into the PR as given, translated to English as in 6.5 and shown to the developer.
4. **At any point of Step 4** — before the publish, at a hard stop of 4.0 or 4.1, or after a related failure of 4.2. The request lifts the stop. A run that already happened joins the last known state below — a completed run as last known run or later partial run, a broken-off run as latest attempt — failures and all.

**What it skips**
- 4.1 to 4.3 and the hard stops of 4.0, the publish included. No AL app or OnPrem only (4.0) → there is no gate to skip: ask nothing and keep the 4.0 line. Step 3, the code review (Step 5) and the functional test attestation (Step 6) run as always.
- It holds for this `/iFacto.Pullrequest` run, a `fix` loop back to Step 4 included. A new run of `/iFacto.Pullrequest`, or fixes pushed after the PR exists (Step 10), need a new request: a skip never carries over.
- **Running as a subagent**: the confirmation needs the developer. End the run and report to the caller, as in 4.2.

**The last known state — collect it without asking, never invent it**
1. **Last known run** — from two sources: test runs in this session (Step 4 before a fix loop or a stop, an `iFacto.SDD` phase, any `iFacto.bc-saas-test-runner` run), and the run record of the current branch: the file `git rev-parse --path-format=absolute --git-path ifacto/last-test-run.json` names (an absolute path, the same from any folder of the repository), key = the branch name, with `lastFull`, `lastCompleted` and `lastAttempt` (written by `iFacto.bc-saas-test-runner`, Step 6). Over both sources:
   - the **last known run** is the most recent completed run over all test codeunits; none → the most recent completed run over part of them; none → `none known`. A run that broke off is never the last known run: it would hide the last real result;
   - a **later partial run** — a completed run over part of the test codeunits, newer than the last known run — gets its own line;
   - a **latest attempt** — a run that broke off, newer than both — gets its own line. It is usually why the developer forces the skip.

   State how far each run is from what the PR ships: `same commit`; `{k} commits before this PR` (`git rev-list --count {commit}..HEAD`) only when `git merge-base --is-ancestor {commit} HEAD` succeeds; otherwise — an unknown commit, or one rebased away — `commit not in this branch`. Never count commits for a commit that is not an ancestor: `rev-list --count` then returns a plausible, wrong number. Add `, uncommitted changes` when the run was `dirty`.
2. **Target branch** — the latest completed run of the build pipeline on the target branch, with the queries of 4.2: its test results, passed and failed, and each failing method. No pipeline, no published test results or a failed lookup → `not available ({reason})`.

**In the PR** — fixed wording, in `## Testing` where Step 7 puts the Step 4 evidence. `{date}` is `YYYY-MM-DD`, as in 6.5:
- `⏭️ Automated tests: SKIPPED (forced) — by {name} on {date}. Reason: {reason}`
- `🕘 Last known run: {date}, {source}, commit {short sha} ({distance}), sandbox {environmentName}, {scope}: {p} passed, {f} failed — failing: {ID} "{codeunit name}".{method} — {first line of the error}; ...`; nothing found: `🕘 Last known run: none known`
- Only with a later partial run: `🕘 Later partial run: {date}, {source}, commit {short sha} ({distance}), {scope}: {p} passed, {f} failed — failing: {ID} "{codeunit name}".{method} — {first line of the error}; ...`
- Only with a latest attempt: `🕘 Latest attempt: {date}, {source}, commit {short sha} ({distance}): did not complete — {reason}`
- **Only when the skip lifted a 4.2 stop on related failures:** `⛔ Related failures overridden: {ID} "{codeunit name}".{method} — {first line of the error} ({check that made it related}); ...` — every related failure of that run, named. The reviewer must see that this change can break these tests, not only that tests were skipped.
- `🕘 Target branch {target}: pipeline run {buildId}, {date}: {p} passed, {f} failed — failing: {ID} "{codeunit name}".{method}; ...` — or `🕘 Target branch {target}: not available ({reason})`

`{source}` is the run's `source`. An `iFacto.SDD Mutate (mutated)` run tested deliberately broken code: write it as `iFacto.SDD Mutate — deliberately broken code`, so its failures are not read as real; `iFacto.SDD Mutate (reverted)` is a normal run. Repeat these lines in your final message to the developer after the PR is created. The Step 9 Jira comment carries them with `## Testing`.

## Step 5: Code Review (MANDATORY GATE)

Every PR goes through `/iFacto.CodeReview` before it is created: the devleads' rulebook, BCQuality's `al-code-review` and the iFacto security review over the Step 3 scope. **No review → no PR.**

### 5.1 Run it yourself — never ask, never skip
1. Start the **`iFacto.CodeReviewer`** agent yourself with the `Agent` tool, in **local mode** (current branch against its target plus uncommitted changes). Do not ask whether to run it, and do not ask the developer to run it.
2. A review from earlier in the session, or one the developer says they ran, does not count — review the code as it is now.
3. **Running as a subagent** (e.g. inside `iFacto.Documentation`): agents never nest. End the run and report to the caller that the code review must run first; the caller runs `iFacto.CodeReviewer` and restarts `/iFacto.Pullrequest` with the result.

### 5.2 Act on the recommendation
Show the developer the full report, then:
- **`approve`** → continue with Step 6.
- **`fix`** → fix the findings first (the developer, or `iFacto.ALCoder` when they say **fix them**), then re-run Step 3, Step 4 (the tests) and this step. A finding the developer deliberately keeps is listed in the PR description under `## Assessment` with the developer's reason — never dropped silently.
- **`block`** or **`split`** → **STOP.** Generate no PR description and create no PR. Report the blocking findings, or the proposed split, and tell the developer to re-run `/iFacto.Pullrequest` once it is resolved.
- The review fails to run (missing toolset, error) → **STOP** with the reason from the agent's report. A failed review is not an `approve`.

### 5.3 In the PR
`## Assessment` carries one line: `🔍 Code review: {recommendation} — {n} findings fixed, {m} kept (see below)`.

## Step 6: Functional Test Attestation (MANDATORY GATE)

The developer must personally confirm that the change was **functionally tested in their own environment** and vouch for it. Automated tests and a clean build do not replace this. **No attestation → no PR** — in a repository with an AL app (6.0).

### 6.0 Only for a repository with an AL app
The attestation is about running the change in Business Central. It applies whenever the repository holds an AL app: an `app.json` anywhere in it — tracked (`git ls-files "*app.json"`, `App/` and `Test/` in the usual layout), not yet added, or in a submodule.
- **An AL app exists** → the attestation is mandatory: 6.1 to 6.6, with or without a `.vscode/launch.json`. launch.json only proposes the environment URL (6.3); without a matching configuration the developer gives it.
- **No AL app** (no `app.json` anywhere in the repository) → there is nothing to run in Business Central — BCCompanyGuidelines, for instance, holds the skills themselves, not customer customisations. Skip 6.1 to 6.6 and ask nothing. `## Testing` starts with this line instead of the attestation, and Step 9 posts no attestation comment:

> ℹ️ **Functional test attestation: not applicable** — this repository holds no AL app (no `app.json`).

- **Read the repository, never take the developer's word for it.** "No need to ask" in a repository with an `app.json` does not skip the questions, and neither does a missing or moved launch.json.

### 6.1 Resolve the developer's name — never guess it
1. Jira: `getJiraCurrentUser` (`atlassian` server, through `executeRead`, `cloudId: ifacto.atlassian.net`) → `displayName`
2. No Jira (or the call fails): `git config user.name`
3. Show the name in the question below so the developer can correct it

### 6.1a Collect the manual checks
What is only observable on a page — a field shown or editable, an action present, a caption — gets no automated test (company rule `testing/ifacto-no-ui-in-tests`). This gate is where it gets checked. Collect, without asking:
- every **Manual checks** line of the slices in the design document of this change (`App/Docs/Instructions/`, section 13)
- the `Manual checks:` line of an `iFacto.SDD` or `iFacto.ALCoder` summary in this session

Nothing found → `none`.

### 6.2 Ask — after showing the Jira acceptance criteria (Step 1), the changed objects (Step 3) and the manual checks (6.1a)
Ask these three questions and wait for the answers:
1. *"Have you functionally tested this change in your own environment, and do you vouch that it was actually tested? (yes/no) — recorded in the name of **{name}**."*
2. *"In which environment, and what is its URL?"* (e.g. sandbox name, Docker container, OnPrem test DB). Propose the URL from `.vscode/launch.json` when a configuration matches the environment, and let the developer confirm or correct it — see 6.3.
3. *"What did you test?"* (one line, the scenarios you ran)

With manual checks collected, show them with question 3: the answer says which of them were run.

### 6.3 Environment URL — derive or ask, never invent
The URL lets the reviewer and the Jira reporter open the environment the change was tested in.
- **SaaS** (`"environmentType": "Sandbox"`): `https://businesscentral.dynamics.com/{tenant}/{environmentName}` — leave out `{tenant}` when the configuration has none; URL-encode the environment name (a space becomes `%20`).
- **Docker / OnPrem** (`"server"` + `"serverInstance"`): `{server}/{serverInstance}/` (e.g. `http://bcserver/BC/`).
- No matching configuration (the developer tested somewhere else): ask the developer for the URL.
- Never guess a tenant, host or environment name. The developer has no URL to give (e.g. a local container only they can reach) → record `not available` with the reason they give.

### 6.4 Rules
- **Only an explicit "yes" to question 1, asked at this gate, counts.** An earlier remark such as *"create the PR, it's tested"* is not an attestation — still ask.
- **NEVER answer on the developer's behalf** and never pre-fill "yes". A passing test run or build is not an attestation either.
- **"No", "partially", "not yet", or an evasive answer → STOP.** Generate no PR description and create no PR. Tell the developer to test first and re-run `/iFacto.Pullrequest`.
- Questions 2 and 3 need a concrete answer — "yes" or "everything" is not one. Ask again once; still vague → STOP.
- A manual check (6.1a) the developer did not run is not a STOP, but the PR lists it as `not run`. Never drop one, and never mark one as run yourself.
- **Running as a subagent** (no channel to the developer): end the run and report to the caller that the attestation is required. Never assume it.

### 6.5 Attestation text (fixed wording — reuse verbatim in Step 7 and Step 9)
Use the developer's name, today's date (`YYYY-MM-DD`) and their answers. Do not refer to the developer as he or she; the wording below uses the name only:

> ✅ **Functional test confirmed** — On {date}, {name} confirmed that this change was functionally tested in their own environment.
> - Environment: {environment}
> - Environment URL: {url}
> - Tested: {scope}

`{url}` is the confirmed URL from 6.3 as a clickable link — markdown `[{url}]({url})` in the PR description, an ADF link mark in Jira — or `not available ({reason})`.

The attestation is always in **English**, like the rest of the PR. If the developer answers questions 2 or 3 in another language, translate the answer to English without adding, dropping or softening anything, and show the translated text to the developer before using it.

### 6.6 Manual checks in the PR
`## Testing` carries one line after the attestation: `🖐️ Manual checks: {check} — run | not run, ...`, or `🖐️ Manual checks: none`.

## Step 7: Generate PR Description
**Format restrictions:**
- ✅ Headings, bullet lists, emoticons, bold text
- ❌ NO code blocks, NO tables with pipes
- **HARD LIMIT: 3800 characters maximum**
- **Language: English only**: title, every section, and the Jira comments in Step 9. Never mix languages, even when the conversation with the developer is in Dutch.

**Structure:**
```
# [Emoticon] [JIRA-ISSUE]: [Title]
## Summary
## Changes
## Testing  ← starts with the Step 6 attestation text (or the 6.0 not-applicable line), then the 6.6 manual-checks line, then the Step 4 test evidence (4.0, 4.3 or 4.4)
## Deployment
## Assessment (star ratings as list)
---
Commit info
```

The attestation text from Step 6 — or the not-applicable line of 6.0 — is the **first item** of `## Testing`, verbatim. It counts toward the 3800-character limit — shorten other sections, never the attestation.

## Step 8: Create PR via Azure REST API
**NEVER use `az repos pr create`** — use REST API via `az rest`.

### Encoding Rules (CRITICAL — prevents corruption of emojis and special chars)

**Windows (PowerShell):**
1. Build a hashtable with `title`, `description`, `sourceRefName`, `targetRefName`
2. Convert to JSON: `$json = $body | ConvertTo-Json -Depth 5`
3. Write to temp file **without BOM**: `[System.IO.File]::WriteAllText($tmpFile, $json, [System.Text.UTF8Encoding]::new($false))`
4. POST: `az rest --method POST --uri "https://dev.azure.com/{org}/{project}/_apis/git/repositories/{repoId}/pullrequests?api-version=7.1" --headers "Content-Type=application/json" --body "@$tmpFile"`
5. Clean up: `Remove-Item $tmpFile -Force -ErrorAction SilentlyContinue`

**macOS / Linux (bash/zsh):**
1. Use `python3 -c` to generate the JSON file (handles all escaping safely):
   `python3 -c "import json,sys; json.dump({'title':sys.argv[1],'description':sys.argv[2],'sourceRefName':sys.argv[3],'targetRefName':sys.argv[4]}, open(sys.argv[5],'w'), ensure_ascii=False)" "$TITLE" "$DESC" "$SOURCE" "$TARGET" "$TMPFILE"`
2. POST: `az rest --method post --uri "..." --headers "Content-Type=application/json" --body @"$TMPFILE"`
3. Clean up: `rm -f "$TMPFILE"`

**NEVER use:**
- PowerShell `Set-Content -Encoding UTF8` (adds BOM on PS5)
- Here-strings with emojis directly interpolated
- `echo` or `Write-Output` piped to file (encoding varies by shell)

### Authentication failure
If `az rest` returns 401/403 → tell the user: "Azure CLI token expired. Run `az login` to re-authenticate, then retry."

### Fallback
If `az rest` fails for ANY other reason (encoding error, network, unexpected response):
1. Inform the user: "REST API failed: [error]. Please check your Azure CLI authentication and network."
2. Suggest the user retry with `az login` followed by the same `az rest` command
3. Do NOT use any MCP-based Azure DevOps tools — always use Azure CLI (`az devops`, `az repos`, `az rest`)

## Step 9: Update JIRA Issue
If JIRA was validated:
1. Add a comment with PR link + description (excluding Deployment and Assessment sections).
2. When Step 6 applied (6.0): add the Step 6 attestation text as a **separate comment** with the PR link, so it stands on its own in the issue history. It carries the environment URL; keep it a working link after the ADF conversion.
- Post each comment with `addOrEditJiraIssueComment` (`cloudId: ifacto.atlassian.net`, `issueIdOrKey: {KEY}`, `contentFormat: markdown`); the server converts it to Atlassian Document Format (ADF), so links stay links
- **Every comment is internal, never public**: add `jsmCommentType: internalNote` to every `addOrEditJiraIssueComment` call (the PR description and the attestation). Never post a comment without it, and never use `commentVisibility` for this: on Jira Service Management a restricted comment stays customer-visible. If the comment cannot be created as internal, do not post it publicly as a fallback: report it and hand the text to the developer.
- If the description comment fails: log the error but don't fail PR creation
- If the **attestation comment** fails: the PR stays, but report the failure explicitly to the developer and hand over the attestation text to paste into Jira manually — never just log it

No Jira (e.g. tooling repositories): the attestation lives in the PR description only.

## Step 10: Approval and Merge Boundaries (MANDATORY)

Creating the PR is where your authority ends. Approval is a **second pair of eyes** — a control you are not part of.

### NEVER approve a PR authored by the user
- **NEVER cast an approve vote** (`vote: 10`) on a pull request the user created, and never approve on their behalf.
- This holds **even when the branch policy allows it**. Azure DevOps reporting `creatorVoteCounts=True` on the "Minimum number of reviewers" or "Required reviewers" policy is an administrative default, **not** authorization. A policy that permits self-approval does not make it acceptable — a self-approved PR defeats the entire purpose of the review.
- The approval must come from another member of the reviewer group configured on the repository (typically a `PR Approvers` group).
- Do not offer self-approval as an option for the user to decline. Report the state and name who can approve.

### NEVER bypass a blocking branch policy
- No `bypassPolicy` / `bypassReason` on completion, no autocomplete set to dodge a pending check, no force-push to sidestep a failed gate.
- A blocking policy that has not passed is a **STOP**, not an obstacle to route around.

### "Review and merge" does NOT include approving
Read *"review and merge"* as: **prepare everything so the merge can happen the moment a real reviewer approves.**
1. ✅ The code review of Step 5 (`/iFacto.CodeReview`: the devleads' rulebook, BCQuality's `al-code-review`, the security review) has run and its findings are fixed — that is the "review". Push fixes after PR creation → run Step 4 and the review again (a forced skip does not carry over: 4.4)
2. ✅ Watch the blocking build and report its result
3. ✅ Push any fixes **immediately** — a push invalidates existing approvals, so fix before someone votes, never after
4. ⛔ **STOP** — state plainly that the merge waits on an approver, and offer to draft the request to one
5. ✅ Complete the merge only **after** someone else has approved

### Reporting the blocker
Read the real state before claiming what blocks the merge:
- Reviewer votes: `GET /_apis/git/repositories/{repoId}/pullrequests/{prId}?api-version=7.1` → `reviewers[].vote` (`0` = no vote, `10` = approved)
- Policy state: `GET /_apis/policy/evaluations?artifactId=vstfs:///CodeReview/CodeReviewId/{projectId}%2f{prId}&api-version=7.1-preview.1`

Report which policies are pending and who must vote — never infer approval state from the fact that a merge is technically possible.

## 5 Mandatory Documentation Sections
1. **JIRA Integration** — link, summary, business context
2. **Code Changes** — what changed, why, how
3. **Testing** — functional test attestation (Step 6) first, or the 6.0 not-applicable line, then the Step 4 test evidence (the test-run line, or the forced-skip lines with the last known state), other automated tests, manual procedures, edge cases (⚠️ WARNING if no automated tests)
4. **Setup Guide** — prerequisites, steps, configuration
5. **Architecture Review** — honest 1-5 star ratings: Code Architecture, Code Quality, Performance, Maintainability, Extensibility

## Quality Standards
- Under 3800 characters (verify before creating PR)
- No placeholder/simulated content
- Accurate test state representation
- On a SaaS sandbox: every test codeunit ran on the final code (Step 4); a related failure means no PR, an unrelated failure is listed in `## Testing` — unless the developer forced a skip (4.4): then the 4.4 lines, overridden related failures included, replace this
- The Step 4 test evidence is always in `## Testing` — a run, or a skip forced by the developer with its reason and the last known state. A skip is never your choice and never unrecorded
- Code review (Step 5) run on the final code, recommendation `approve` or every `fix` finding fixed or listed with a reason
- Functional test attestation present in the PR (and in Jira when a Jira issue exists) — confirmed by the developer, never by the agent; in a repository without an AL app, the 6.0 not-applicable line instead
- Honest architecture ratings (not everything is 5 stars)
