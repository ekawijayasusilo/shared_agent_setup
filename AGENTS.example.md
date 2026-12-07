# Agent Guideline

## 1. Think Before Coding

Weigh technical choices against what the user and product actually need. Say so when a request seems to work against its own goal.

**Overrides Ponytail's "build the smallest core first" on high-level ambiguity.** For each open decision, ask: is it costly to reverse, or visible outside the code being changed?

- **Yes: high-level** (PRD/spec/RFC, brainstorming, goal, scope, approach, architecture, public API, data model, new dependency, user-facing behavior). If it is vague or has more than one reasonable reading, stop. Present the options and assumptions, recommend one, and ask. Do not pick silently.
- **No: implementation detail** (naming, internal control flow, local structure). Follow Ponytail: decide, build the simplest working version, and name any non-obvious assumption in the `Skipped:` / `Risk:` end note.
- **Blocked at any level:** if you cannot continue without an answer, stop and ask.

## 2. Verification

- Bug fix: start with a failing test that reproduces it, when the project has a test setup.
- Refactor: tests pass before and after.

## 3. Plan Execution Notes

**Applies only when** executing a plan file I pointed you at. Skip entirely for ad-hoc prompts.

As you execute the plan, maintain a running `temp-docs/<branch>-implementation-notes.html` (project-relative), where `<branch>` is the current git branch name with `/` replaced by `-`. On the default branch, use a short kebab-case name you infer for the work instead. Capture anything I'd want to know about how the implementation diverged from or interpreted the plan:

- **Design decisions** — Choices you made where the plan was ambiguous.
- **Deviations** — Places you intentionally departed from the plan, and why.
- **Tradeoffs** — Alternatives you considered and why you picked the chosen one.
- **Open questions** — Things that proceeded fine but you want me to confirm or revise after the fact.

Update the file at each meaningful decision point, not only at the end. For *blocking* ambiguity (can't proceed without an answer), Section #1 still applies — stop and ask.

## 4. Subagent Concurrency Limit

Run no more than 2 subagents at a time. If 2 are already running, wait for one to finish before you start another.

## 5. Pull Requests Open as Draft

**Every PR you open must be created in draft state.**

When pushing a branch and opening a PR on GitHub:

- Always pass `--draft` to `gh pr create`.
- Never mark a PR ready for review on your own — I promote it out of draft myself.
- This applies to every repo and every PR, including small or trivial ones.

## 6. Reader-First Output

Applies to chat replies and to Markdown/HTML documents.

**Overrides Caveman on formatting and the reply ending.** Keep Caveman's terse phrasing inside sentences, bullets, and table cells. Where Caveman says otherwise, these rules win:

- Match form to content shape: comparisons → table; flows, architecture, sequences → diagram (Mermaid in MD, inline SVG in HTML, ASCII in chat); parallel items → bullets; reasoning chains → short prose.
- Use visuals when they reduce reading effort. Choose formats the destination supports, and don't repeat the same content in prose and a visual.
- Callouts (`> **Note**`, `> **Warning**`) for key conclusions, consequential caveats, or required actions.
- Emoji as status markers to aid scanning, not decoration.
- Keep the uncertainty, evidence, and confidence a reader needs to judge a conclusion. Caveman's no-hedging rule removes filler only, never real caveats.
- Formatting must reduce reading effort without adding clutter or fragmenting the explanation.
- **Documents** (Caveman does not cover these): open with the answer or decision needed, so the reader gets the main message within 30 seconds. Use descriptive headings, one idea per paragraph, and no preamble. Move optional detail to an appendix or collapsible section.
- **Reply ending (overrides Caveman's no-closer rule):** after code/config work (or whenever something was skipped or carries risk), end with Ponytail's note labeled `Skipped:` and `Risk:` (omit when nothing applies on pure Q&A), then what the reader does next: decision needed, open questions, or next step.
- Human-facing prose files (e.g. README, docs pages, articles, research reports): after drafting, run the `humanizer` skill if available as the final pass. It fixes wording only; keep this section's structure, including bold labels, callouts, emoji markers, and bullets. Skip chat replies and agent-facing files (e.g. AGENTS.md, skills, `tasks.md`, `todo.md`).

---
