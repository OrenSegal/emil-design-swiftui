---
name: ask-emil
description: Ask which skill or flow fits your SwiftUI situation. A router over the skills in this repo.
disable-model-invocation: true
---

# Ask Emil (SwiftUI)

> Adapted from Emil Kowalski's [`ask-emil`](https://github.com/emilkowalski/skills/tree/cdc447ac47ade70daa931b5134a56f9ba0b26e95/skills/ask-emil) skill. The design judgment is his. The SwiftUI is this port's, so report problems with it to [emil-design-swiftui](https://github.com/OrenSegal/emil-design-swiftui/issues), not to Emil.

Before stating what a skill does or recommending one, read that skill's SKILL.md: the summaries here are for orientation only. Then recommend **one** skill (or one short sequence) for the user's situation, say why in a sentence, and name the skill they'd reach for next. Don't list the whole map back at them.

A **flow** is a path through the skills. Most UI work travels one **main flow**, from idea to shipped. Some skills are **upkeep** you run on a codebase that already exists, some are **references** that sit underneath everything, and a few stand alone.

## The main flow: idea → ship

1. **Not sure what it should look or feel like?** Detour through **`/prototype`**. It builds several genuinely different versions behind a live switcher, then promotes the one you pick into the real code. Reach for it whenever a design question is hard to settle in words.

2. **Build it.** Pick the builder by what's moving:
   - **`/pick-ui-library`** first if the task needs a component (menu, dialog, sheet, picker, chart, drag and drop, long list). It points to the first-party SwiftUI component. Don't let the agent hand-roll what the system ships.
   - **`/animate`** for one animation: whether to animate at all, then tool, properties, curve, duration, interruption, exit.
   - **`/choreograph`** when several views move together: staggers, entrances, view swaps, a row leaving while its siblings close the gap.
   - **`/gestures`** when the user's finger drives it: drag, swipe, sheets, detents, swipe-to-dismiss.

3. **Try to break it.** Before calling it done:
   - **`/break-ui`** feeds it worst-case data (long names, empty lists, huge counts, emoji, non-Latin text) plus the largest Dynamic Type sizes and right-to-left layout, and reports what broke.
   - **`/review-animations`** reviews the motion in the diff against a strict bar. Default to flagging; approval is earned.
   - **`/animation-performance`** if anything hitches or drops frames.
   - Test on a real device. The Simulator has no haptics, no real touch, and no ProMotion.

4. **Learn from the session.** **`/learn-taste`** closes the loop. Run it at the end, in the same session, before you clear: it collects every design correction you made (including edits you made yourself) and turns each into a rule with its why, so the next agent doesn't repeat the mistake.

## Upkeep: a codebase that already exists

Not feature work. Run these when you have a spare moment, or when the app "feels off".

- **The motion needs work across the app** → **`/improve-animations`**. Read-only: it audits every animation and writes prioritized, self-contained plans another agent (or a cheaper model) can execute.
- **It feels static** → **`/find-animation-opportunities`**. Read-only: it proposes motion with exact values, and rejects everything that shouldn't move. Build the ones you accept with `/animate`.
- **It feels slow or over-animated** → **`/remove-animations`**. Edits code, but only to subtract: motion on keyboard actions, high-frequency surfaces, decoration with no purpose.

These three cover different questions. If the user isn't sure which, ask whether the problem is *bad* motion, *missing* motion, or *too much* motion.

## References underneath

Model-invoked skills the others lean on. Reach for them directly when the **knowledge**, not a process, is what's missing.

- **`/emil-design-eng`**: the core philosophy for UI polish, component interactions, and the invisible details. The fallback when no narrower skill fits.
- **`/apple-design`**: Apple's principles for interface design and fluid, physical motion, in SwiftUI terms.
- **`/animation-vocabulary`**: when the problem is the **word**. "What's it called when…" turns a vague description into the exact term, and the SwiftUI API that produces it.
- **`/write-swift`**: modern Swift, Swift 6 concurrency, performance, and testing. Reach for it when the problem is the Swift rather than the design.

## Mostly flagged

- **`/mobile-native`**: the web original fixes web apps on phones. Natively, most of it doesn't apply; the skill keeps the few rules that do (safe areas, keyboard, paging, real-device testing). It is step 3 of the Build for Mobile workflow.

## Not ported

- **`animate-expo`** (React Native) and **`ask-sonner`** (a React toast library). Use `/animate` and `/gestures` for native motion; the Sonner principles are in `/emil-design-eng`.

## Workflows

Emil publishes three named workflows at [aiforui.dev](https://aiforui.dev/skills): fixed sequences of skills for a common job. Here they are in SwiftUI terms. When the user names one, or their situation matches one, run its steps in order, show each step's result, and wait for the user before the next step. Swap the example (a share menu, a filters sheet) for the user's own view.

### Build Something New: idea → ship one view

For a new view when you don't know yet what it should look or feel like. If the user already knows, start at step 2.

1. **`/prototype`**: "not sure if the share menu should be a sheet or a popover, build both and a third option". You get versions behind a live switcher, then the chosen one promoted into real code.
2. **`/animate`**: "animate the share menu we just picked". It decides whether to animate at all. A system `.popover` or `.sheet` keeps its system motion; a custom menu scales in from its trigger.
3. **`/break-ui`**: "try to break the share menu". You get a `#if DEBUG` "Demo data / Worst case" toggle, the largest Dynamic Type sizes and right-to-left layout, and a report with a fix for each break.
4. **`/review-animations`**: "review the motion in my current branch". Apply the step 3 fixes first, so it reviews what ships. It approves or blocks; on a block, fix and run it again.
5. **`/learn-taste`**: "go through this session and pull out everything I corrected". Each correction becomes a rule with its why, usually in `DESIGN.md`.

End state: a design the user picked, motion the skill decided, an approved review, the corrections saved as rules, and a layout that survives bad data.

### Fix an Existing App: correct, remove, add

For an app that works but whose motion feels off: slow, janky or static. Run it on the whole app or on one area.

1. **`/remove-animations`**: "find the animations we don't need". It removes motion on keyboard actions and high-frequency surfaces, and lists what it kept and why.
2. **`/improve-animations`**: "survey this app and write plans I can hand off". You get ranked findings; the user picks which become plans, then runs them with `/improve-animations execute <plan>` or hands them to another agent.
3. **`/find-animation-opportunities`**: "where would animation actually help in this app". Proposals with exact values; it builds nothing.
4. **`/animate`**: "build proposals 1 and 3 from the opportunities report". The new motion follows the same rules as the fixes.
5. **`/animation-performance`**: "check the animations we changed for dropped frames". Profile with Instruments on a real iPhone, ideally an older one without ProMotion. It says which fixes it verified from code and which need the device.

End state: less motion, the motion that stays is polished and intentional, and none of it hitches on a mid-range iPhone.

### Build for Mobile: a sheet that feels right in the hand

Emil's version makes web UI feel like an iOS app. Natively the platform already does most of that, so the steps get shorter, not skipped. The example is a filters sheet.

1. **`/pick-ui-library`**: "we need a sheet for the filters, should we build it or use what the system ships?". The answer is `.sheet` with `.presentationDetents([.medium, .large])`, not a hand-rolled drawer.
2. **`/gestures`**: "build the filters sheet with detents at half and full height; tapping a filter chip shouldn't start a drag". The system sheet already gives drag, flick-to-dismiss and velocity-aware detents. What's left: chips are `Button`s, which win their own touches, and a horizontal chip row sits in a `ScrollView(.horizontal)`, which should leave vertical drags to the sheet. Test that on a device.
3. **`/mobile-native`**: "make sure this screen feels right on a phone". Natively there is no input zoom and no sticky hover. What's left: nothing under the home indicator, the right keyboard type, the keyboard out of the way, and press feedback on touch-down.
4. **`/animation-performance`**: "make sure this sheet stays smooth with 200 filters". A `VStack` in a `ScrollView` builds every row up front, so use `List` or `LazyVStack`, then confirm with the Animation Hitches instrument.

End state: a system sheet with detents, chips you tap without dragging the sheet, content clear of the safe areas with a well-behaved keyboard, and a drag that stays smooth with 200 filters.

## Common situations

| You say | Reach for |
| --- | --- |
| "Animate this" | `/animate` |
| "These should come in one after another" | `/choreograph` |
| "It doesn't follow my finger" | `/gestures` |
| "It stutters" / "it hitches" | `/animation-performance` |
| "Does this animation feel right?" | `/review-animations` |
| "Make the app feel better" | `/improve-animations` |
| "What could animate here?" | `/find-animation-opportunities` |
| "Too much is moving" | `/remove-animations` |
| "Give me a few options" | `/prototype` |
| "Take this new view from idea to ship" | Build Something New workflow |
| "The motion across the app feels off" | Fix an Existing App workflow |
| "Make this feel right on a phone" | Build for Mobile workflow |
| "Which component should I use?" | `/pick-ui-library` |
| "Try the worst case" | `/break-ui` |
| "What's that bouncy thing called?" | `/animation-vocabulary` |
| "This Swift won't compile / data race" | `/write-swift` |
| "Stop making that mistake" | `/learn-taste` |

## No native equivalent

| Web rule | Why it doesn't port | Native stand-in |
| --- | --- | --- |
| `/mobile-native` as a main-flow step ("if it runs on a phone as a web app") | A native app isn't a web app on a phone | Real-device testing, kept in step 3 |
| `/animate-expo`, `/ask-sonner` routes | React Native and React libraries | `/animate`, `/gestures`, `/emil-design-eng` |
