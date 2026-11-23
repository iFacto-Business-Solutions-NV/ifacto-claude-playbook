---
name: iFacto.translation-review
description: 'Review and complete the translations of a Business Central app (the XLF files: nl-BE, fr-BE or any target language) with AI, let the customer confirm them in an Excel workbook — no Claude licence needed — and write the result back to the translation files. Use when: "vertalingen nakijken", "review the translations of this app", "translate the missing captions", "vertalingen laten nakijken door de klant", "export the translations to Excel", "import the translations the customer sent back", "a translation round for this customer", "translate the new strings of my ticket", "vertalingen voor mijn feature". Scripts do the file work; never edit XLF files by hand.'
---

# iFacto.translation-review — translations the customer signs off in Excel

The translations of a customer app drift: strings that never reached the nl-BE or fr-BE file,
machine translations nobody read ("Wksh." as week), broken placeholders, one concept translated
three ways, and a field that reads differently from the standard field next to it. Code review
does not catch any of it — a PR with only translation files is approved without review. This
skill is that review: AI judges and completes every string, the customer confirms in Excel, and
the import writes it back with technical checks.

## Required toolset

No MCP server. The skill needs Node 18+, git, the AL compiler (the AL command-line tool
`al compile`, or a build in VS Code) and the project's `.alpackages` for the reference
translations of standard BC and DistriApps.

The app must generate a translation file: `"features": ["TranslationFile"]` in `app.json`.
Without it there is no `.g.xlf` — stop and say so; adding it is a code change for a ticket.

## The flow

| Step | Who | What |
|---|---|---|
| 1. Snapshot | developer + Claude | the strings of `origin/master` (feature mode: what the branch adds or changes), the current translations, the reference translations |
| 2. Glossary | Claude | built during the run: the key terms with a proposal per language |
| 3. Terms round — optional | customer | chooses the terms in Excel first, only when asked for |
| 4. Review | Claude (subagents) | a verdict and a proposal for every string, with the glossary |
| 5. Customer round | customer | checks the texts in Excel, starting with the focus rows |
| 6. Import | Claude | validates the workbook and writes the changed strings into the XLF files |
| 7. Build and hand over | developer | compile, then `/iFacto.Pullrequest` |

**Two scopes.** A **full round** reviews the whole app on `origin/master`, and its import goes on a
new branch from master. The **feature mode** is for a ticket that adds strings: on the feature
branch, only the strings the branch adds or changes since it left master are reviewed,
checked and imported into the feature PR. Every other line of the translation files stays as it
is. On the default branch only the full round is possible; on a feature branch the developer
chooses (step 1). Never narrow a round yourself.

Nobody prepares the glossary: step 2 builds it during the run, from the standard BC and
DistriApps translations and the app's own strings. It keeps the parallel reviewers consistent —
one concept, one translation — and the customer sees it in the workbook as information.

**One workbook per customer round, always.** Also when the round covers several apps of one
repo (a BE, NL and W1 app, for instance): each app keeps its own work folder, and one `export`
with every `--work` writes one workbook with an App column. Never hand the customer a file per
app, per language or per retry. Re-exporting with the same `--work` order overwrites the same
file.

By default the customer gets **one workbook** (step 5). The terms round (step 3) is optional: run
it only when the developer asks for it, for instance for an app with many of the customer's own
concepts. Objections to a term then come back in the Opmerking column of step 5; carry them into
the glossary for the next round.

**Language variants share one tab.** Variants of one language in the same round — nl-BE and
nl-NL, fr-BE and fr-FR — form a group: one tab ("nl-BE + nl-NL"), one Definitief per string, and
one glossary term. The customer decides each text once; the import writes it into the file of
every variant, each with its own checks. The **lead** is the variant with the most standard-BC
references (in a Belgian project nl-BE and fr-BE; on a tie, the fullest translation file); only
the lead is reviewed, and the other variants take its text. The snapshot reports the groups
(`variants`). `snapshot --separate-variants` keeps every language on its own tab: only when the
developer asks, for a customer who wants different texts per country.

A customer round takes days. It ends the session's work: hand over the workbook and stop.

## The work folder

Every step reads and writes one folder, by default
`~/Downloads/translation-review/<app>-<date>/` (`--work` to choose another). It holds the
snapshot, the reference translations, `glossary.json`, the review and the workbooks, and it
outlives the session — give the developer its path at every step.

**Several apps in one round:** one work folder per app, every snapshot from the same checkout
(the same commit). Run steps 1, 2 and 4 per app, then export once over all of them (steps 3
and 5) and import that one workbook once per app (step 6). The apps may have different
languages: the workbook has a tab for every language of any app, and each app fills only the
tabs of its own languages. The workbook lands in the first work folder, named after what the app
names share.

It holds customer texts and internal verdicts: it never goes into a repository, and only the
workbooks go to the customer.

Every command runs the one script with `node`; the file is not executable. Quote every path:
a Windows profile path can hold a space.

## Procedure

### 1. Snapshot

**Which scope.** On the default branch: the full round, without asking — there is no branch to
compare with. A request for the strings of a ticket or a branch while the developer is on the
default branch is a stop, not a question: say the feature mode needs the feature branch checked
out, and run nothing. On a feature branch both scopes are possible. When the request names one
("the strings of my ticket", "the whole app"), take it. Otherwise ask with `AskUserQuestion`
before the first snapshot or compile command, recommending the feature mode:

- **Only this branch (Recommended)** — the strings the branch adds or changes since it left
  master; the import goes into this feature PR.
- **The whole app** — a full round on a worktree of `origin/master`: without this branch's own
  strings, offering only what is still open since the last full round, or every string when no
  full round is recorded on master yet (step 4), and imported later on a new branch from
  master, in a PR of its own.

The full round always runs on a worktree of `origin/master`. The script refuses a snapshot on a
branch other than the remote's default branch (`origin/HEAD`; master or main when that is not
set) without `--base`, because a full round there drags the untranslated strings of every other
feature into that branch. `--full` overrides that guard only in a repository whose default
branch the script does not recognise — never to run a full round on a feature branch.
`origin/master` stands for the remote's default branch throughout this skill.

**Full round — origin/master.** In a worktree, so the developer's checkout is untouched:

```bash
git -C "<repo>" fetch origin
git -C "<repo>" worktree add --detach "<scratchpad>/tr-master" origin/master
cp -r "<repo>/<App>/.alpackages" "<scratchpad>/tr-master/<App>/"
al compile "/project:<scratchpad>/tr-master/<App>" "/packagecachepath:<scratchpad>/tr-master/<App>/.alpackages" "/out:<scratchpad>/tr-master.app"
node ~/.claude/skills/iFacto.translation-review/scripts/translation-review.mjs snapshot --project "<scratchpad>/tr-master/<App>"
git -C "<repo>" worktree remove --force "<scratchpad>/tr-master"
```

No AL command-line tool: let the developer check out an up-to-date master and build it in
VS Code, run `snapshot --project "<repo>/<App>"` on that, and say so in the report.

**Feature mode — the strings of this branch.** Compile the feature branch first, so its `.g.xlf`
is current. The base is the `.g.xlf` of the **merge-base**: the commit where the branch left
master, not the tip of `origin/master`. Master moves on, and a string master renamed or removed
since would otherwise count as the branch's.

```bash
git -C "<repo>" fetch origin
git -C "<repo>" merge-base origin/master HEAD
```

The output is the merge-base commit: write it in place of `<merge-base>` below. Every command
runs in a shell of its own, so never keep it in a shell variable — an empty one makes
`git show` return the branch's own `.g.xlf` without an error.

`.g.xlf` tracked in git: `git -C "<repo>" show "<merge-base>:<App>/Translations/<app>.g.xlf" > "<scratchpad>/base.g.xlf"`.
Not tracked (the usual case): compile the merge-base in a worktree and keep its `.g.xlf`:

```bash
git -C "<repo>" worktree add --detach "<scratchpad>/tr-base" "<merge-base>"
cp -r "<repo>/<App>/.alpackages" "<scratchpad>/tr-base/<App>/"
al compile "/project:<scratchpad>/tr-base/<App>" "/packagecachepath:<scratchpad>/tr-base/<App>/.alpackages" "/out:<scratchpad>/tr-base.app"
cp "<scratchpad>/tr-base/<App>/Translations/<app>.g.xlf" "<scratchpad>/base.g.xlf"
git -C "<repo>" worktree remove --force "<scratchpad>/tr-base"
```

Without the AL command-line tool the developer checks out the merge-base in VS Code (clean
working tree first), builds it, copies its `.g.xlf` to `<scratchpad>/base.g.xlf`, and switches
back to the feature branch and builds that. Then:

```bash
node ~/.claude/skills/iFacto.translation-review/scripts/translation-review.mjs snapshot --project "<repo>/<App>" --base "<scratchpad>/base.g.xlf"
```

The scope is every string whose id or English is not in the base: what the branch added or
changed since it left master. Strings other features never translated stay out; they belong to a full round. The
output gives `mode: feature` with `feature.added`, `feature.changed` and `feature.outside`. The
script copies the base into the work folder; the import uses it to list the strings added after
the snapshot. It refuses a base that is the branch's own `.g.xlf`, a base of another app, a base
that leaves nothing to review, `--base` together with `--full`, and a language without a
translation file (a new language is a full round).

- `--langs nl-BE,fr-BE` limits the languages; `--add-lang es-ES` adds one that has no file yet.
- `variants` lists the groups of language variants and their lead (see "Language variants share
  one tab" above); `--separate-variants` turns the grouping off. Give both to the developer.
- The output gives, per language, the states (`missing` = not in the file at all), the strings
  whose English changed since they were translated (`stale`), and how many strings have an exact
  standard-BC or DistriApps translation (`refMatches`). `referencePackages: 0` means there are
  no symbols in `.alpackages`: download them first, or the review works without a reference.

### 2. Glossary

```bash
node ~/.claude/skills/iFacto.translation-review/scripts/translation-review.mjs terms --work "<work>"
```

The first run seeds `<work>/glossary.json` with the project's own glossary
(`<App>/translation-glossary.json`, from earlier rounds) and the generic BC terms that occur in
the app. It prints them with their counts, and `candidates`: frequent words and phrases in the
captions with their standard-BC and DistriApps translation.

Complete the glossary with the Edit tool:

- Add the customer's own concepts from the candidates, words that are ambiguous here (Agent,
  Ship, Batch), and terms the app now translates in several ways. Aim for 30–80 terms; more is
  noise for the customer. Feature mode: add only the terms the branch's strings need — the
  30–80 target is for a full round, and every added term lands in the feature PR's
  `translation-glossary.json`.
- Per term and language: the standard-BC translation first, the DistriApps one when it is
  right, else your own proposal. A `note` in Dutch when the choice needs explaining. A variant
  takes the term of its lead: fill in the lead, and the next `terms` run copies it. A term the
  variant had of its own is then overwritten: `terms` and `import` list those in
  `alignedVariants`. Report them to the developer.
- Shape of a term: `{"key": "delivery-method", "en": "Delivery Method", "match": ["Delivery
  Method"], "nl-BE": "Leveringswijze", "fr-BE": "Mode de livraison", "note": "…"}` — `match`
  lists the English forms to find it by (default: `en`).

### 3. Terms round — optional

Only when the developer asks for it. Otherwise go on with step 4: the glossary from step 2 is used
as it is.

```bash
node ~/.claude/skills/iFacto.translation-review/scripts/translation-review.mjs export --work "<work>" --round terms
```

Several apps: one `--work` per app in the same command (`--work "<work A>" --work "<work B>"`).
A term the apps share is one row; a key the apps translate differently is a row per app.

Give the developer the workbook path. It is meant for a short session with the customer; share
it as one file (Teams, SharePoint), not as mailed copies. Stop here.

When it comes back:

```bash
node ~/.claude/skills/iFacto.translation-review/scripts/translation-review.mjs import-terms --work "<work>" --xlsx "<file>" --project "<repo>/<App>"
```

The chosen terms go into `glossary.json` and into `<App>/translation-glossary.json`. Report the
changed terms and the remarks. A workbook over several apps: run `import-terms` once per app, each
with its own `--work` and `--project`; each takes only the rows whose App names it.

### 4. Review

```bash
node ~/.claude/skills/iFacto.translation-review/scripts/translation-review.mjs chunk --work "<work>"
```

**A later full round offers only what is still open.** The import of a full round records it in
`<App>/translation-glossary.json` (`lastFullRound`: date, commit, languages). When the snapshot
finds that record, `chunk` takes only what is still **open** by default: no translation, an
English that changed since, or a state that is not finished. A language the last full round did
not cover is open throughout. The customer workbook then shows, per language, only the strings
open in that language, and only the glossary terms those strings use (the optional terms workbook
of step 3 still shows the whole glossary). A language that is not open for a string keeps its
finished translation: the merge holds it as `ok`, whatever a subagent proposes. That translation,
and that of every string finished in all languages (left out of the round), still counts when the
merge aligns the same English, so a new string follows what the customer confirmed before and is
listed in `inconsistencies.json` when it differed. New strings or
a new language make a round bigger again. The snapshot reports the
record (`previousFullRound`) and the open count per language; give both to the developer. The
first full round, without a record, reviews everything. `--scope all` reviews the whole app again:
only when the developer asks for it.

In the feature mode run `chunk` without `--scope`: the snapshot holds only the branch's strings,
and a translation the developer already wrote in the branch gets reviewed too. Then start **one general-purpose subagent per chunk, all in one message,
`model: "sonnet"`**, each with this prompt:

```
Review chunk <NN> of a Business Central translation review.
Read and follow ~/.claude/skills/iFacto.translation-review/references/review-brief.md exactly.
<work> = <absolute path of the work folder>, NN = <NN>.
Finish only when validate reports 0 problems, then end with the report the brief describes.
```

Do not read their transcripts. When a report shows a gap that affects the chunks still running
— a missing glossary term, a misread rule — fix the glossary and tell the running ones.

When all are done:

```bash
node ~/.claude/skills/iFacto.translation-review/scripts/translation-review.mjs merge --work "<work>"
```

- `incomplete`: a chunk has no output or does not validate. Run that chunk again with a new
  subagent, then merge again.
- The merge gives the same English the same translation, by majority, and lists what it
  aligned in `review/inconsistencies.json`. Where the majority is wrong (glossary, standard
  BC), put the right text in `review/choices.json` — `{"nl-BE|Delivery Method": "Leveringswijze"}`
  — and merge again. In a round over what is open, a choice reaches only the strings in the
  round: a finished translation that differs stays listed (`notReached`) and changes only with
  `--scope all`. With variants, a choice is keyed on the lead (`nl-BE|…`); the variants follow
  it, and a key on a variant is ignored.
- `review/developer-findings.json` holds what the reviewers found in the English or the code: a
  label that must be `Locked = true`, a wrong English text. In a round over what is open it also
  holds what a reviewer found wrong in a finished translation the round does not show. Report it to
  the developer as a separate list; it is not for the customer.

Report the verdict counts and the focus rows per tab: a language, or a group of variants.

With variants, the subagents review only the lead; each lead in the chunk carries `var`, the
current text of the variants that follow it. The merge then gives every variant the text its lead
ends with: the lead's verdict where the variant had the lead's old text, `nieuw` where it had
none, `stijl` where it had another text. In a round over what is still open, a string comes back
in the group tab when one of its variants is open; a finished lead then stays `ok`, and the open
variant takes its text.

### 5. Customer round — the texts

```bash
node ~/.claude/skills/iFacto.translation-review/scripts/translation-review.mjs export --work "<work>" --round texts
```

Several apps: one export, one `--work` per app (`--work "<work A>" --work "<work B>"`). Every tab
holds the rows of every app that has its languages, and the App column says which. The script
refuses two folders of the same app, folders from different commits (another repo, or a checkout
that moved between the snapshots), a feature round mixed with a full round, and a language that
one app groups with its variants and another does not: snapshot every app with
`--separate-variants` then.

Tell the developer the workbook path, the number of focus rows per tab, and who has to
check each tab: a language nobody at the customer checks goes in as our proposal,
unchecked. A group tab shows the current text of every variant (`Huidig nl-BE`, `Huidig nl-NL`)
and the most severe verdict of its languages. Share it as one file. Stop here: the import, its dry run included, starts when the
workbook is back (step 6).

### 6. Import

When the workbook is back. Full round: on a new branch from an up-to-date master of the customer
repo. Feature mode: on the feature branch itself. Compile first, so the `.g.xlf` matches that
branch. Then:

```bash
node ~/.claude/skills/iFacto.translation-review/scripts/translation-review.mjs import --work "<work>" --xlsx "<file>" --project "<repo>/<App>" --dry-run
```

A workbook over several apps: import it once per app, each with its own `--work` and
`--project`. Each import takes only the rows of its own app (`otherApps` counts the rest) and
only the tabs of its own languages; the trans-unit ids of two apps can be the same, so never
filter the rows by hand. A workbook over several apps whose App column was deleted or renamed is
refused: ask for the workbook with its headers as exported.

Report per language: rows, proposals taken, texts changed by the customer, and the items below.
A group tab is imported into the file of each of its variants, so it reports once per variant;
its remarks come once, under the tab. Two tabs for one language stop the import.

- **rejected** — the text breaks a placeholder, the option count, the maximum length or the
  spacing; or Excel stored it as a number or date. Show them with the reason; they stay as they
  are until the workbook is corrected and imported again.
- **conflicts** — the English changed since the export. Never overwritten: they go to the next
  round.
- **removed** — no longer in the app.
- **stale** — existing translations kept although their English changed (conflicts, rejected or
  empty rows). A file with states marks them `needs-adaptation`; a file without states cannot,
  so `unmarked` counts them. List them: they go to the next round.
- **dropped** — translations of strings the `.g.xlf` no longer has. Normal for strings removed
  from the app; many of them mean the `.g.xlf` was compiled from another branch.
- **warnings** — a workbook without `_meta`, a tab that is not a language and was ignored.
- **outOfScope** (feature mode) — rows whose string is not in the snapshot's scope; not imported.
- **newSinceSnapshot** (feature mode) — strings outside this round that differ from the snapshot's
  base: what the branch added or changed after the snapshot, and, after a merge of master,
  master's new strings too. List them as a hint; a next feature round with a fresh merge-base
  sorts out which are the branch's.

Then run it without `--dry-run`. Every language is built before any file is written.

In both modes an existing translation file is changed in place. A string is rewritten only when
its English, its translation or its state changes. Every other string stays byte for byte, in
the file's own order and layout. A string the file lacks is added after the nearest string
before it in the `.g.xlf`. It is laid out like the rest of the file: the target goes on the
source's line when the file puts it there. The stats count the strings that were `replaced`,
`inserted` and left `untouched`.

- **Full round:** every string of the `.g.xlf` is in the round, and dropped ones are removed. Add
  `--allow-drop` once the dropped list is confirmed; the import refuses to drop translations
  without it.
- **Feature mode:** only the scope changes: other features' strings, orphans and the order stay
  as they are. Nothing is dropped, so `--allow-drop` is not needed.

The glossary goes into `<App>/translation-glossary.json` when a term changed, so the next round
starts from the same terms. Unchanged terms leave the file as it is. A full round also records
itself there (`lastFullRound`), so the next full round offers only what is still open (step 4); a feature round
keeps that record as it is. The file goes into the PR with the translations. A
`translation-glossary.json` that is not valid JSON (a merge conflict) stops the import before any
file is written: resolve it, then import again.

**The file is written to merge.** Its terms are sorted by key and it carries no date, so two
branches that each add a term mostly change different places in it and git merges them. Two terms
that land between the same two neighbours still conflict: keep both, but when both sides added the
same key, keep one term (the later `decided`), never the key twice. A term confirmed again in a
terms round keeps its `decided` date. A file written
before that (with an `updated` date, new terms at the end) is reordered by the first import that
changes a term: that branch then conflicts with every other open branch that adds terms. Sort it
once per customer repo, on master, in a commit of its own, before the next feature round:

```bash
node ~/.claude/skills/iFacto.translation-review/scripts/translation-review.mjs sort-glossary --project "<repo>/<App>"
```

It reports `sorted` or `unchanged` and touches nothing else.

The remarks (`Opmerking`) are in the report. Read them before the commit:

- A remark that objects to a term: change that term in `<App>/translation-glossary.json` (or
  add a `note`), so the next round does not propose it again. A remark never changes a text:
  only Definitief is imported. List the rows whose Definitief still uses the old term; they go
  in as they are unless the workbook is corrected and imported again.
- Texts of standard BC or DistriApps that the customer wants changed are not in this app's
  translation files: collect them for a separate ticket.

### 7. Build and hand over

- Compile again: 0 errors.
- `git diff --stat`: only `Translations/*.xlf` and `translation-glossary.json`. Restore anything
  else the build rewrote (report layouts, for instance). The diff of a translation file holds
  only the strings that changed; in the feature mode, only the branch's strings. If the diff
  covers the whole file, something else rewrote it: find out what before the commit.
- Do not commit. The developer continues with `/iFacto.Pullrequest`.

## Hard rules

- **Never edit an XLF file by hand** or with Edit for these changes: the import writes them, after
  its checks.
- **Never overwrite a translation whose English changed** since the export.
- **Never a full round on a feature branch, and never narrow a round by hand.** The scope comes
  from `snapshot`: `--base` for the feature mode, a worktree of `origin/master` for the whole app
  (`--full` only where the script does not recognise the default branch). Never edit or
  filter `units.json` or the review files to pick strings.
- **Never change a customer's text silently.** A rejected text is reported, not repaired.
- **Only the workbooks go to the customer** — never the work folder.
- **One workbook per customer round.** Several apps go into one export with a `--work` per app;
  never a workbook per app.
- **No customer data in BCCompanyGuidelines.** This skill is published; a customer's terms
  live in the customer repo (`translation-glossary.json`).
- **Subagents on Sonnet.** The review is broad, not deep; the validator guards the format.

## Limits

- **Reference per language.** The packages decide which languages have a standard-BC reference.
  In a Belgian project the Base Application carries nl-BE and fr-BE only, DistriApps nl-BE,
  fr-BE and nl-NL, System Application and Business Foundation about 25 languages. Spanish in a
  Belgian project therefore gets few references and more `twijfel`.
- **Style is not validated.** The import checks what breaks Business Central; capitals or
  wording the customer typed go in as typed.
- **States.** A translation file that uses `state` attributes gets `translated` for every
  changed text and `needs-translation` for new strings. A file without states stays without,
  also when another language uses them. A new language file uses states when the other files do.
- **Order and notes.** The file's order wins: a file that is not in `.g.xlf` order stays that
  way. A string that is not rewritten keeps its notes; only rewritten and added strings take the
  notes of the `.g.xlf`.
- **Headers.** The import reads the workbook by column name: renamed or deleted headers stop it.
- **Variants follow their lead.** Standard BC sometimes translates a country-specific concept
  differently in nl-BE and nl-NL, or in fr-BE and fr-FR. With one tab, the follower takes the lead's
  text, even where its own finished translation said otherwise. A customer who wants different
  texts per country needs a round with `--separate-variants`.
- **What a later full round leaves out.** A string with a finished translation does not come back,
  whoever wrote it. A translation a developer typed in a feature without a feature round therefore
  reaches the customer only through `--scope all`. The same holds for a rejected row whose old
  translation was already finished: correct the workbook and import again in the same round.
- **The record comes from master.** The snapshot of a full round reads `translation-glossary.json`
  from `origin/master`: as long as the previous round's PR is not merged, the next round reviews
  everything again.
