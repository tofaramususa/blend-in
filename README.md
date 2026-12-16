# blend-in

A [Claude Code](https://code.claude.com) skill that makes new or changed code look like it was always part of the codebase it lives in, in any repo and any language.

The goal: someone reading the diff can't tell which lines are new.

## Why

AI-written code (and rushed human code) often works but reads as bolted on: a different logger, different naming for the same idea, defensive checks nobody else does, comments that narrate the ticket. Reviewers notice, and the codebase slowly drifts into several styles. `blend-in` is a final polish pass that fixes that.

## What it does

1. **Scopes to your change.** It only touches lines your branch adds or changes, never the surrounding old code.
2. **Finds the closest neighbours** for each file, in this order: the same file, its sibling files, the same file in a parallel module, then the most similar file elsewhere. It reads them fully before judging.
3. **Compares them on:** naming, layout and imports, logging, error handling, types, comments, framework wiring, tests and formatting. It also flags tells that code was added later.
4. **Uses judgement, not a linter's rules.** Neighbours win on arbitrary choices (naming, import order, comment tone). It **never makes code worse to fit in**: it won't copy a bug, drop a safer type, or follow a pattern the repo is moving away from. It keeps the better version and says why.
5. **Never changes behaviour.** It runs the repo's own formatter, linter, type checker and the affected tests, then reports what it aligned, what it deliberately left different, and what it skipped.

## Install

### As a plugin (recommended)

In Claude Code:

```
/plugin marketplace add tofaramususa/blend-in
/plugin install blend-in@blend-in
```

Or from your shell:

```sh
claude plugin marketplace add tofaramususa/blend-in
claude plugin install blend-in@blend-in
```

### Manually

```sh
git clone https://github.com/tofaramususa/blend-in
cp -r blend-in/skills/blend-in ~/.claude/skills/    # every project
# or
cp -r blend-in/skills/blend-in .claude/skills/      # this project only
```

## Usage

Ask in plain words, for example:

- "Blend this in"
- "Make it consistent with the existing code"
- "Does this fit in with the rest of the repo?"
- "Final polish before I open the PR"

You can also run it directly with `/blend-in` (or `/blend-in:blend-in` when it's installed as a plugin).

It pairs well with a bug-focused review: `blend-in` handles style and structure, not correctness.

## Example

Run on a search-parser fix (trimmed):

> **Aligned**
> - Layout: moved the new `PAPER_PHRASE` regex constants up to the constants block, matching `SESSION_MAPPINGS` and `LEVEL_KEYWORDS`.
> - Tests: renamed `describe('paper numbers')` to `describe('parseQuery: paper numbers')`, matching how every other test file names blocks after the function under test.
>
> **Deliberately left different**
> - The new tests stay standalone instead of joining the table of test cases: the table can't check that a filter is absent ("no year"), so merging them would weaken the tests.
>
> **Checks:** query-parser tests: 23 pass.

## Layout

```
.claude-plugin/
  plugin.json          plugin manifest
  marketplace.json     lets this repo act as a one-plugin marketplace
skills/blend-in/
  SKILL.md             the skill
```

## License

[MIT](LICENSE)
