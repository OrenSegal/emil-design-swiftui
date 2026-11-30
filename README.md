# Emil Kowalski's Skills, for SwiftUI

[Emil Kowalski](https://emilkowal.ski)'s skills for designers and engineers, adapted for native iOS apps. The design judgment is his. What's new is the implementation: SwiftUI in place of CSS, Motion and React.

This is an unofficial adaptation of [emilkowalski/skills](https://github.com/emilkowalski/skills). Emil did not write, review or endorse it.

## Credit

These skills are Emil's work. He wrote them from his years of building interfaces at companies like Vercel and Linear, and they hold the small decisions that make an interface feel right: which curve, how fast, where the motion starts, and when to leave it out. Agents tend to get those decisions wrong, which he explains in [Agents with Taste](https://emilkowal.ski/ui/agents-with-taste).

If these help you, go to the source:

- Read the originals, with examples and prompts to try, at [aiforui.dev/skills](https://aiforui.dev/skills).
- [Sign up to his newsletter](https://aiforui.dev/newsletter) for new skills.
- For anything that runs in a browser, use his web skills: `npx skills@latest add emilkowalski/skills`.

I'm [Oren Segal](https://github.com/OrenSegal), and I ported them to SwiftUI from upstream commit [`cdc447a`](https://github.com/emilkowalski/skills/tree/cdc447ac47ade70daa931b5134a56f9ba0b26e95). Where this port departs from his rules, [CONVERSION.md](CONVERSION.md) and [FLAGGED.md](FLAGGED.md) say how and why. The "Cut the slop" section in `emil-design-eng` adapts rules from [unslop-ui](https://github.com/felipebasurto/unslop-ui) by Felipe Basurto (MIT) to SwiftUI. Any mistake in the SwiftUI is mine, not his, so please report it [here](https://github.com/OrenSegal/emil-design-swiftui/issues) rather than on his repo.

## What it is

Emil's reasoning and his values carry over wherever the platform allows. A few rules needed a native reason or a native number, and those changes are listed below. The web implementation has been replaced with native SwiftUI. Rules that only exist because of the browser are not translated. They are listed in [FLAGGED.md](FLAGGED.md) and at the end of each skill, so you can see what was left out and why.

Target: iOS 18 and Swift 6. APIs newer than iOS 18, like Liquid Glass, only appear behind `#available` with a fallback.

## Install

```bash
npx skills@latest add OrenSegal/emil-design-swiftui
```

Or, in Claude Code, as a plugin:

```bash
claude plugin marketplace add OrenSegal/emil-design-swiftui
claude plugin install emil-design-swiftui@emil-design-swiftui
```

Or copy the folders in `skills/` into `~/.claude/skills/` (or a project's `.claude/skills/`).

The skills use the curves, springs and press style in [`Motion.swift`](Sources/EmilMotion/Motion.swift) by name. Add this repo as a Swift package (product `EmilMotion`, iOS 18 / macOS 15), or copy that file into your app target and drop its `public`s. `xcrun swift test` runs its tests.

The skill names match Emil's originals, so cross-references keep working. If you already have the web versions installed, install these into a project folder instead, or remove the web ones first.

## Workflows

Emil groups his skills into three workflows on [aiforui.dev](https://aiforui.dev/skills). This port runs the same three, with SwiftUI steps:

- **Build Something New:** `prototype`, `animate`, `break-ui`, `review-animations`, `learn-taste`. One view from idea to ship.
- **Fix an Existing App:** `remove-animations`, `improve-animations`, `find-animation-opportunities`, `animate`, `animation-performance`. For an app whose motion feels off.
- **Build for Mobile:** `pick-ui-library`, `gestures`, `mobile-native`, `animation-performance`. A system sheet with detents, chips that don't start a drag, safe areas and keyboard, and a long list that stays smooth.

Each skill in a workflow names the step after it, and `emil-design-eng` picks up a request like "run Build for Mobile on the filters screen". `ask-emil` holds the steps with example prompts. Four steps (`prototype`, `pick-ui-library`, `review-animations`, `learn-taste`) are user-invoked, as in Emil's originals, so type those slash commands yourself or let the agent read them. As a Claude Code plugin, skills are namespaced: `/emil-design-swiftui:gestures`.

## What changed from the web version

- **Kept as is:** every rule about frequency, purpose, easing, duration, origin, interruption, asymmetry and restraint, with Emil's original values.
- **One new rule:** leave system motion alone. Sheets, navigation pushes, menus and popovers already move the way iOS users expect, and they already respect Reduce Motion. Emil's curves are for the components you build.
- **Reframed:** some rules hold but for a different reason natively. For example, an interrupted spring hands its velocity to the new target, so springs play the role CSS transitions play on the web. A timing curve keeps running and stacks with the new one, which is why curves are the wrong choice for anything the user can reverse. Sonner's swipe-to-dismiss threshold of 0.11 px/ms is an average over the whole drag, while SwiftUI reports the release velocity, so the native threshold is 500 pt/s. A small [probe app](Examples/README.md) confirms this on a simulator. [CONVERSION.md](CONVERSION.md) lists every mapping.
- **Native additions:** a springs-first default for anything touchable or reversible, press feedback matched to the control (scale for custom cards and tiles, system highlight or dim for rows and text buttons), a system-look section (fills, grouped lists, large titles, materials and iOS 26 glass), Apple-app benchmarks, and the unslop-ui copy, decoration, chart and surface rules.
- **Not ported:** `animate-expo` (React Native) and `ask-sonner` (a React library). The ideas from them that apply natively live in `animate`, `gestures` and `emil-design-eng`.
- **Unchanged:** `write-swift` was already native.

## Checking the code

Two checks run on every push (`.github/workflows/check.yml`). The first checks structure: front matter the installer needs, every upstream skill accounted for, and links and cross-references that resolve:

```bash
tools/validate.sh
```

The second typechecks every Swift snippet in the ported skills with an iOS 18 deployment target in Swift 6 mode, debug code included:

```bash
tools/check-snippets.sh $(ls skills/*/*.md | grep -v /write-swift/) *.md
```

Run the snippet check outside any sandbox, since the Swift macro plugin server needs its own. Three blocks in `write-swift` fail on purpose. That skill is Emil's original, unchanged. Its examples are fragments that call made-up helpers.

A weekly job (`tools/upstream-diff.sh`) fails when Emil's repo moves past the pinned commit and lists the files he changed, so the port can follow him.

## Reference

- **[emil-design-eng](skills/emil-design-eng/SKILL.md)**: the core skill. Mostly animation, plus component polish.
- **[animate](skills/animate/SKILL.md)**: builds one animation, choosing curve, duration, properties and exit.
- **[review-animations](skills/review-animations/SKILL.md)**: a strict review of the motion in a diff.
- **[improve-animations](skills/improve-animations/SKILL.md)**: audits every animation in an app and writes plans another agent can run.
- **[find-animation-opportunities](skills/find-animation-opportunities/SKILL.md)**: finds where motion would help, and says where it wouldn't.
- **[remove-animations](skills/remove-animations/SKILL.md)**: removes the motion an app doesn't need.
- **[choreograph](skills/choreograph/SKILL.md)**: coordinates several views moving together.
- **[animation-performance](skills/animation-performance/SKILL.md)**: fixes dropped frames, written for the SwiftUI render pipeline.
- **[animation-vocabulary](skills/animation-vocabulary/SKILL.md)**: names a motion effect and the SwiftUI API that makes it.
- **[apple-design](skills/apple-design/SKILL.md)**: Apple's fluid-interface principles, back on their home platform.
- **[gestures](skills/gestures/SKILL.md)**: drags, swipes and sheets that track the finger and carry the release velocity.
- **[pick-ui-library](skills/pick-ui-library/SKILL.md)**: the first-party component for each task. It names no third-party packages.
- **[prototype](skills/prototype/SKILL.md)**: several versions of a view behind a switcher.
- **[mobile-native](skills/mobile-native/SKILL.md)**: mostly flagged, since a native app has none of the web-on-a-phone problems. The few rules that carry over are kept.
- **[break-ui](skills/break-ui/SKILL.md)**: worst-case data, plus Dynamic Type, right-to-left and accessibility settings.
- **[learn-taste](skills/learn-taste/SKILL.md)**: turns a session's design corrections into rules.
- **[ask-emil](skills/ask-emil/SKILL.md)**: points you to the right skill.
- **[write-swift](skills/write-swift/SKILL.md)**: modern Swift and Swift 6 concurrency.

## License

MIT, as in the original. See [LICENSE](LICENSE).
