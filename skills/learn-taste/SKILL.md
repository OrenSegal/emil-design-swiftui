---
name: learn-taste
description: Turn a session's SwiftUI design corrections into rules, with their why, in DESIGN.md, a project skill, or a check (a SwiftLint custom rule or a grep script) for an iOS codebase.
disable-model-invocation: true
---

# Learning Taste

> Adapted from Emil Kowalski's [`learn-taste`](https://github.com/emilkowalski/skills/tree/cdc447ac47ade70daa931b5134a56f9ba0b26e95/skills/learn-taste) skill. The design judgment is his. The SwiftUI is this port's, so report problems with it to [emil-design-swiftui](https://github.com/OrenSegal/emil-design-swiftui/issues), not to Emil.

**In a workflow:** the last step of Build Something New. When the user is running one, finish this step, show the result, and name the next step. The workflows are in [`ask-emil`](../ask-emil/SKILL.md#workflows).

Every correction a user makes is taste the agent didn't have. If it isn't written down, the next session makes the same mistake and the user corrects it again. This skill finds those corrections, turns each one into a rule with its reason, and writes it where the next agent will read it.

It does ONE thing: write rules. It never changes view code, and it never adds a rule the user didn't express.

The Swift in this skill uses this port's shared motion tokens (`.emilEaseOut()`, `Spring.emilUI`, `.buttonStyle(.pressable)` and the rest). They live in [`tools/Motion.swift`](https://raw.githubusercontent.com/OrenSegal/emil-design-swiftui/main/Sources/EmilMotion/Motion.swift), which is not installed with the skill, so copy that file into the app first.

## Hard Rules

1. **Only the user's taste.** Every rule traces back to something the user said, edited, or confirmed. Never add a rule because it seems like good practice. That's your taste, and your taste is what the user was correcting.
2. **Never invent a why.** If the user gave no reason, propose one marked *inferred* and get it confirmed before writing. A wrong why is worse than none: the next agent extends the reasoning to cases it doesn't fit.
3. **Propose, then stop.** Present every candidate and write only what the user approves. A wrong rule repeats in every future session, exactly like the mistake would have.
4. **A check beats a sentence.** If a violation can be found by matching code (a banned animation curve, a raw `Color(red:green:blue:)` instead of an asset color, a fixed `.font(.system(size:))` instead of a text style), propose a SwiftLint custom rule, a token restriction, or a test. A check runs every time. A sentence in a long file gets skipped when the agent's context is full.
5. **Write for an agent that wasn't here.** No "like we discussed" or "the card from earlier". Name the class of view, the value, the token, the file.

## Workflow

### Phase 1: Collect corrections

Read the current conversation from the first turn. If the user names earlier sessions and you can read their transcripts (Claude Code stores them as JSONL under `~/.claude/projects/<project>/`), read those too.

Explicit corrections are the minority. Look for all five signals:

| Signal | Example | What it tells you |
| --- | --- | --- |
| Explicit correction | "No, a soft shadow, not a stroke border" | The rule, often with the why |
| Silent edit | User changed `.emilEaseOut(0.4)` to `.emilEaseOut(0.2)` in a file you wrote | Your default was wrong and their value is the rule. Find these through notices that a file changed outside your edits, or by diffing a file against what you last wrote |
| Repeated nudge | "Smaller." → "Still too big." → "Ok" | Your default was off by the total distance. Record where they landed, not the steps |
| Revert or rejection | "Undo that", picking variant B over A in the prototype picker, deleting something you added | What not to do. The why is usually missing, so it goes to Phase 3's questions |
| Confirmed non-obvious choice | "Yes, keep the icon outside the button" | A choice a fresh agent might not repeat. Record it only if a fresh agent would plausibly do otherwise |

For each one, capture the user's exact words (or the diff), what you had done, what they wanted instead, and any reason they gave.

Skip what isn't taste: functional bugs, compiler errors, content specific to one screen ("the title should say Pricing"), and corrections to your understanding of the task.

**Completion criterion:** every turn has been read, and every correction is listed with its source quote or diff.

### Phase 2: Filter

Walk every correction through this tree:

```
Would a fresh agent building a DIFFERENT view in this repo make the same mistake?
├── No (a one-off: this campaign's color, this screen's layout) → Skipped
└── Yes
    ├── Does an existing rule cover it? Check DESIGN.md, CLAUDE.md / AGENTS.md, project skills,
    │   and .swiftlint.yml.
    │   ├── Yes, and it says the same thing → The rule failed. Rewrite it stricter
    │   │   (a number, a token, "never") instead of adding a duplicate.
    │   ├── Yes, and it contradicts → Conflict. Show both; the user picks.
    │   └── No → continue
    ├── Can a violation be found by matching code? → Check candidate.
    │   Keep a one-line rule too, so the why is recorded somewhere.
    └── Did the user say it applies everywhere, not just here? → Ask where their global rules live.
        Otherwise it's a project rule.
```

**Completion criterion:** every Phase 1 correction ends as Skipped, Rewrite, Conflict, Check candidate, or a rule to generalize.

### Phase 3: Generalize and find the why

Pick the narrowest level that would have prevented the mistake on the next, different view:

| Level | Example | Verdict |
| --- | --- | --- |
| Instance | "The pricing card gets a shadow, not a border" | Too narrow: it only protects this card |
| Class | "Raised surfaces (cards, custom popovers, floating menus) separate from the background with the `.raised` shadow token, never a `strokeBorder`" | Write this |
| Universal | "Never use borders" | Too broad: breaks text fields, separators, focus rings |

If the same correction came up on two or more different views, that's evidence for the class level. If two levels both seem right, ask.

Write the rule strictly: values and token names from this codebase, "always" or "never", no "prefer" or "try to". Use softer wording only when the user framed it as a preference.

Then the why. Use the user's reason, in their words, when they gave one. Otherwise write your best candidate, mark it *inferred*, and put it in the questions for the user.

**Self-test before proposing:** read only the rule and its why, then picture the original task. Would an agent that knows nothing else produce what the user wanted? If it could still produce the wrong version, the rule is too vague. Add the value, the token, or the exception.

**Completion criterion:** every kept rule has a level and a why marked as the user's or *inferred*.

### Phase 4: Decide where it goes

```
Check candidate?
├── Yes → SwiftLint custom rule (or a grep script if the project has no SwiftLint),
│         a token restriction, or a test, plus a one-line rule in DESIGN.md
└── No
    ├── Is DESIGN.md's section for this aspect over ~40 lines, AND relevant to only some tasks
    │   (motion rules don't matter when building a settings Form)?
    │   └── Yes → move the whole section into a project skill and leave a one-line pointer in DESIGN.md
    └── Default → DESIGN.md at the repo root, under the matching section:
        Surfaces · Color · Typography · Spacing & layout · Motion · Interaction · Copy
```

Create DESIGN.md or the section if it's missing.

**Make sure it gets read.** A DESIGN.md that no agent loads changes nothing. If neither CLAUDE.md nor AGENTS.md points to it, propose adding this line to whichever one the project uses: `Before building or changing UI, read DESIGN.md.`

Entry format:

```md
## Surfaces

- **Raised surfaces (cards, custom popovers, floating menus) use the `.raised` shadow token, never a `strokeBorder`.**
  Why: a solid stroke makes a raised surface look flat and heavy; a soft shadow separates it from the background and adapts to both appearances.
  <!-- 2026-11-12: "no, a soft shadow, not a stroke border" -->
```

The comment holds the date and the user's words. When a later correction conflicts, it shows which rule is newer and what the user actually said.

#### What a check looks like

SwiftLint custom rules are regular expressions, not syntax-tree rules. Two things follow. Use `match_kinds` so the rule ignores comments and strings, and keep each regex narrow enough that it can't fire on a neighbor (`.easeIn` must not match `.easeInOut`). This config was run with SwiftLint 0.65.1 on a sample file. Both rules fired on the intended lines, `no_ease_in` skipped a comment that mentioned `.easeIn`, and `excluded` kept the raw color in `DesignTokens.swift` from being flagged:

```yaml
# .swiftlint.yml
custom_rules:
  no_ease_in:
    name: "No ease-in"
    regex: '\.easeIn(?!Out)\b'
    match_kinds: [identifier]
    message: "Never .easeIn for UI: it feels sluggish. Use .emilEaseOut() (DESIGN.md › Motion)."
    severity: error
  no_raw_color:
    name: "No raw colors"
    regex: 'Color\(\s*red:'
    excluded: '.*/DesignTokens\.swift'
    message: "Use a color token from DesignTokens.swift (DESIGN.md › Color)."
    severity: warning
```

If the project's SwiftLint config has an `only_rules` list, add `custom_rules` to it, or the custom rules don't run (checked on the same sample).

Without SwiftLint, a grep script in the project's check step does the same job, with less precision: it also matches comments.

```sh
# scripts/check-design.sh: exits non-zero on a violation
! grep -rnE '\.easeIn([^O]|$)' --include='*.swift' Sources
```

Some taste can't be matched by a regex but can be tested: a token table that must cover every case of an enum, or a minimum tap target size. Those become unit tests against the token types, not lint rules.

### Phase 5: Report and stop

Present the report below, then stop.

### Phase 6: Write on approval

Write only the approved items. Show the resulting diff of DESIGN.md (and any skill or config file). For a check, implement it and run it across the codebase (`swiftlint lint`, or the script). If it flags existing code, report the count and ask whether to make it a warning or fix the violations. Never fix them without asking, because that changes view code.

## Required Output Format

### Rules to add

| # | You said | Rule | Why | Where |
| --- | --- | --- | --- | --- |
| 1 | "no, a soft shadow, not a stroke border" | Raised surfaces use the `.raised` shadow token, never a `strokeBorder` | A solid stroke looks flat and heavy; shadows adapt to both appearances | DESIGN.md › Surfaces |
| 2 | Changed `.emilEaseOut(0.4)` → `.emilEaseOut(0.2)` in `FilterMenu.swift` | Custom menus open in 200 ms (`0.2`) | *inferred:* 400 ms felt sluggish on a surface opened many times a day | DESIGN.md › Motion |

### Needs your answer

Each *inferred* why, each ambiguous generalization level, and each global-or-project question. One line each, with your recommendation.

### Conflicts

The existing rule, the new correction, and which one you'd keep.

### Make it a check

Each check candidate with its exact implementation (the SwiftLint rule, the script line, or the test), and what it would flag in the current codebase.

### Skipped

One line per skipped correction and why, so the user can override.

Close with: "Say `write all` or `write 1, 3`, and answer the questions above."

If the session had no taste corrections, say so in one line. That's a good result, not a failure.

## Invocation Variants

| Invocation | Behavior |
| --- | --- |
| `/learn-taste` | Current session, full workflow, stop at the report |
| `/learn-taste <sessions>` | Also read the named or most recent N session transcripts |
| `write all` / `write 1, 3` | Write the approved items from the last report |
| `/learn-taste prune` | Read DESIGN.md and propose merges for duplicates, fixes for contradictions, and stricter wording for vague rules. Same propose-then-stop rule |

## No native equivalent

None: every rule in the web original transfers. (A lint check becomes a SwiftLint custom rule or a grep script; their regex-only limits are covered under "What a check looks like".)
