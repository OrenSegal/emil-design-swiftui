# CLAUDE.md

Rules for an agent that works in this repository. CONTRIBUTING.md also applies.

## Gates

CI (`.github/workflows/check.yml`) runs these commands. CI has no install step.

```bash
tools/validate.sh
xcrun swift test
tools/check-snippets.sh $(ls skills/*/*.md | grep -v '/write-swift/') *.md
```

- `tools/validate.sh` needs bash and ruby. It runs on Linux and on macOS.
- `xcrun swift test` and `tools/check-snippets.sh` need macOS and Xcode. `tools/check-snippets.sh` also needs zsh and an Xcode whose SDK has the iOS 26 APIs. CI selects the newest installed Xcode.
- Run all gates before each commit and push. Do not merge while CI is red or running.
- `.claude/hooks/fast-gates.sh` runs the `fast` commands of `.brigade/config.yaml` (`tools/validate.sh` and `xcrun swift build`) before `git commit` and `git push`. It blocks the call when a command fails. It does not run the tests or the snippet check. Run them yourself.
- When `xcrun` is not installed (for example, on a Linux cloud box), the hook skips `xcrun swift build` with a note. It still runs `tools/validate.sh`.
- Change gate commands in `.brigade/config.yaml` only.

Reason: 10 of the last 45 CI runs failed. Five were `tools/validate.sh` failures: two `SKILL.md` files used Motion.swift tokens but did not link Motion.swift. `tools/validate.sh` finds this in 2 seconds.

## Merges

- Wait until each check of the pull request is complete and green. Then merge.
- If a check is cancelled, run it again. Do not merge on a cancelled check.

Reason: 4 of 9 merged PRs merged while checks still ran. PR #7 merged 1 second before its `structure` check failed. Then `main` failed (run 44955581842). PR #10 merged with a cancelled `package` check, and the `main` run after it (46527400984) is red.

## Skill rules

`tools/validate.sh` enforces these rules:

- Each `skills/<dir>/SKILL.md` has front matter. `name` is equal to `<dir>`, lowercase-hyphen, 64 characters or fewer. `description` is not empty and has 1024 characters or fewer. Quote a description that contains `: ` or ` #`.
- Each ported skill (all skills except `write-swift`) ends with a `## No native equivalent` section.
- Each upstream skill is ported, or it is in `NOT_PORTED` and explained in FLAGGED.md.
- Each relative link resolves. A link in `skills/` does not go out of `skills/`.
- A skill that uses Motion.swift tokens links the raw Motion.swift URL in its `SKILL.md`.
- The upstream commit is the same in `tools/upstream-diff.sh`, `tools/validate.sh`, the README and each "Adapted from" link.
- `tools/Motion.swift` is a symlink to `Sources/EmilMotion/Motion.swift`.

Do not change `skills/write-swift`. It is Emil's original. `check.yml` does not typecheck it.

## Numbers in documents

Each number in a doc, CHANGELOG or commit message must come from a file or a command run in the session. Put the file path or the command next to the number.

Reason: one commit had to hedge a claim ("hedge the chip-row claim").

## Documents

Write documents in ASD-STE100 Simplified Technical English. Use a mermaid diagram when a document shows a flow.
