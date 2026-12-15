---
name: blend-in
description: Make new or changed code look like it was always part of the codebase it lives in, whatever the repo or language. Match the conventions of its neighbours (naming, file layout, imports, logging, error handling, types, comments, wiring, test style, formatting) and rewrite anything that reads as "bolted on". Use when asked to "make it consistent with existing code", "make it look native", "match the house style", "does this fit in", "blend this in", or as a final polish pass on a branch before a PR/MR.
---

# Blend new code into the codebase

Goal: a reviewer reading the diff should not be able to tell which lines are new. This is a style
and structure pass, **not** a bug hunt (use /code-review) and **not** a refactor of old code. Change
only the lines the branch adds or touches; never "fix" the neighbours to match the new code.

Use judgement like a senior engineer, not a style linter. Conventions win on things that are
**arbitrary** (naming, file layout, import order, logger setup, comment tone, test scaffolding): there,
match the neighbours even if you'd personally choose differently. But **never make the code worse to
fit in.** Keep the better choice, and say why, when following the neighbours would mean:

- copying a bug, a slip or an anti-pattern (wrong logger name, swallowed errors, `any` where a real
  type exists, sequential I/O that is safely parallel, N+1 queries, magic strings next to an enum);
- dropping something that makes the code safer, clearer or easier to test (a fallback, a narrower
  type, a small well-named helper, a test that pins behaviour);
- following a pattern the repo is visibly moving away from (newer files do it the better way).

The test for every edit: would a senior reviewer who knows this codebase call it an improvement?
"It matches the file next door" is a reason only when both options are equally good.

## 1. Get the scope

- Work in the repo that holds the changes (`git rev-parse --show-toplevel`).
- Diff: `git diff --cached` if changes are staged; otherwise `git diff <base>...HEAD` plus
  `git diff HEAD`, where `<base>` is the repo's main branch (`git symbolic-ref refs/remotes/origin/HEAD`,
  or `develop`/`main`/`master`, whichever exists).
- List every added/modified file. For each, the bar is set by its **closest neighbours**, in this order:
  1. the same file (for modified files),
  2. sibling files in the same folder,
  3. the counterpart of the file in a parallel area (e.g. the same feature on another side of the app,
     the same layer in another module),
  4. the most similar file elsewhere (same suffix or role: service, controller, component, hook, test).

Read 2-3 neighbours fully before judging. Conventions often vary across a repo, so the local one wins
over any repo-wide average.

**Don't copy neighbours' mistakes.** Neighbours contain copy-paste slips (a logger named after another
class, an error message naming the wrong method). Match the neighbour's *pattern*, filled in correctly
for the new code. When neighbours disagree with best practice, the best practice wins (see above).
If a local habit contradicts the dominant repo pattern, count each with
`git grep -c` / `grep -r ... --include='*.ext' | wc -l` (quote globs: zsh expands them otherwise)
before picking.

## 2. Compare dimension by dimension

For each new/changed file, check it against the neighbours on whichever of these apply:

| Dimension | What to compare |
|---|---|
| Naming | file names and suffixes, class/function/variable names, verbs used for the same idea nearby (`get/list/fetch/find`), casing |
| Layout & imports | file section headers, ordering of members, import style (aliases vs relative paths), import grouping and order |
| Logging | logger library and naming scheme, log levels, message format, ad-hoc prints vs the logger |
| Error handling | try/catch (or equivalent) shape, rethrow vs swallow vs fallback, which error types are used nearby |
| Types | annotation density, return types, interfaces vs inline types, reusing existing types/DTOs rather than ad-hoc shapes |
| Comments | density and tone, doc-comment vs line-comment style, ticket keys (only if neighbours use them), no narration of the change ("now", "new", "added for") |
| Framework wiring | how siblings register/inject things (modules, providers, routes, DI, decorators), their ordering and naming |
| Tests | test setup style, naming of `describe`/`it` (or equivalents), mocks and fixtures, helpers, cleanup hooks |
| Formatting | the formatter is necessary but not sufficient: blank-line rhythm, early returns, ternaries vs ifs |

Also flag **tells of added code**: comments that explain the ticket rather than the code, defensive
checks the neighbours don't do, helpers named differently from identical helpers nearby, and a
different idiom for something the neighbours already do one way.

## 3. Decide, then edit

- For each mismatch, first ask whether the new code or the neighbour has the better form. Align
  only where the neighbour's form is at least as good; otherwise keep the new code and note why.
- Make each alignment with the smallest edit that matches the neighbour's form.
- **Never change behaviour.** If matching a convention would change behaviour, an API contract,
  or a test's meaning, skip it and say why.
- When neighbours disagree with each other, follow the nearest one and mention the split.
- Respect the project's own rules (CLAUDE.md, contributing docs, lint config, memory).

## 4. Verify and report

- Use the repo's own tooling, found in its package manifest, Makefile or CI config: formatter and
  linter on the touched files, the type checker if there is one, and **only** the tests for the
  touched code. Don't run the whole suite unless the user asks.
- If the work was staged, restage the same files (don't stage unrelated untracked files).
- Report briefly: what was aligned (grouped by dimension, with the neighbour it now matches), what
  deliberately stays different because it is better (and why), and what was skipped and why. No before/after code dumps unless asked.
