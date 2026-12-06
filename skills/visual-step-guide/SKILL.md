---
name: visual-step-guide
description: >
  Create a self-contained, plain-language visual step-by-step HTML guide (story box, one-sentence short answer,
  one simple SVG drawing and one idea per step card, words-to-know glossary, troubleshooting box, and done
  checklist). Use ONLY when the user explicitly asks for a visual guide, plain-language guide, or step-by-step
  illustrated guide (for example: "make a visual guide for...", "create a plain-language guide",
  "/visual-step-guide <topic>"). Do NOT trigger for ordinary questions, code edits, slash commands, or clarifying
  questions. Requires no database, external build step, or secrets.
license: MIT
---

# visual-step-guide

Turn an accurate answer into a **self-contained, calm, plain-language visual HTML guide**: one idea and one simple
drawing per step card, written so anyone can follow along one step at a time without guesswork.

- Style, writing, and drawing rules: `references/guide-style.md`
- Base HTML template: `templates/guide.html`

## When to use this skill

- **Use:** only when the user explicitly asks for a visual, illustrated, or plain-language step guide (for example,
  "make a visual guide for...", "write a step-by-step guide for a non-technical user", or `/visual-step-guide <topic>`).
- **Do not use:** for ordinary questions that do not ask for a visual guide, requests to edit code or files, other
  commands/skills, or clarifying questions you ask the user mid-task.

## Design principles (who the guide is for)

Write for clarity and cognitive ease, never talking down to the reader:

- **Plain, literal words.** Say exactly what is meant. Avoid idioms, sarcasm, or vague hints ("heads up", "under the hood").
- **One step at a time.** One action or one idea per card. Never combine two unrelated actions or buttons in one step.
- **Pictures with words.** Every step has a simple inline SVG drawing that depicts the exact element the text names.
- **Predictable layout.** Keep the same section names, order, and color roles every time so the reader always knows where
  to look.
- **Calm interface.** No animations, flashing, autoplay media, timers, pop-ups, or hover-only text. Nothing moves on its own.
- **No assumed knowledge.** Explain every technical term once in **Words to know** (or replace it with a plain word) and
  use the same term consistently throughout.
- **Respectful tone.** Plain language is for clarity, not simplification of facts. Keep every detail that affects what the
  reader needs to do.

## Procedure

1. **Verify the answer from a real source first.** Check the actual repository, documentation, tool output, or system
   state before writing. Do not guess from memory. A clear guide with wrong steps is worse than no guide.
2. **Scope to one goal and 3 to 6 steps.** Decide the single outcome the guide achieves. If a task needs more than 6
   steps, split it into two guides and link them in **The short answer**.
3. **Write the text** following `references/guide-style.md`. Open with **The short answer**: one sentence that directly
   answers the question or states the outcome.
4. **Draw one simple inline SVG per step** using basic shapes and short plain-word labels (max 3 words per label), plus a
   **The big picture** flow diagram (3 to 5 boxes with arrows) when explaining a multi-step process. Give every SVG
   `role="img"` and a clear `aria-label`.
5. **Build the HTML from the template.** Copy `templates/guide.html` to `visual-guides/<YYYY-MM-DD>-<short-slug>.html`
   (or a path the user requested; create the directory if needed).
   - Replace every `{{...}}` placeholder and the example step cards.
   - Keep the CSS, dark-mode support, print rules, section order, and `aria-label`s.
   - Remove optional sections only if they truly do not apply (**Before you start**, **The big picture**, or **Words to
     know**).
   - Never remove **If something goes wrong** or **You are done when...**.
6. **Run the quality checklist below.** Fix any failing item before delivering the guide.
7. **Deliver the guide (tool-agnostic).**
   - Always save the self-contained `.html` file to disk so it can be opened in any browser or shared directly.
   - If your host AI environment supports rendering, previewing, or attaching HTML artifacts (for example, an Artifacts
     panel, inline HTML renderer, Canvas, or file attachment tool), also present or attach it there.
   - If the host publishes to a private link by default, tell the user that sharing settings are up to them.
8. **Keep the chat reply brief.** Reply with:
   - The one-sentence short answer.
   - The local file path (and shareable link, if your environment created one).
   - Any language review note (for example, if a non-English or RTL guide was drafted and should be proofread by a native
     speaker).

## Quality checklist (verify all before finishing)

- [ ] Opens with a one-sentence **The short answer** that directly answers the question.
- [ ] Contains 3 to 6 step cards; each card has one action/idea and an inline SVG with `role="img"` and a descriptive
      `aria-label`.
- [ ] Every technical word is either replaced with a plain word or defined once in **Words to know**.
- [ ] Sentences are short (target ~12 words, max ~15 words). No idioms, sarcasm, or dismissive words ("just", "simply",
      "obviously", "easy").
- [ ] UI button and label names match what appears on screen and are written in **bold** (for example, **Save**).
- [ ] Every factual claim and step was verified against the real source.
- [ ] **No secrets or sensitive data:** no passwords, API keys, tokens, financial numbers, government IDs, private
      addresses, phone numbers, or real account credentials. If a step requires one, explain where the reader can find it
      instead of embedding it.
- [ ] Includes both **If something goes wrong** and **You are done when...**.
- [ ] Language and direction are set properly on `<html>` (for example `lang="en" dir="ltr"`, or `lang="he" dir="rtl"` /
      `lang="ar" dir="rtl"` for RTL languages, with a proofreading note when drafted in a language that needs native
      review).

## Output location

- Default path: `visual-guides/<YYYY-MM-DD>-<short-slug>.html` in the current project root (recommended to add
  `visual-guides/` to `.gitignore` if guides may contain internal workflows).
- Because the HTML file is completely self-contained (inline CSS and inline SVGs, with system font fallbacks if offline),
  it works in any browser with zero dependencies.

## Skill files

- `SKILL.md` — workflow, triggers, and quality checklist (this file).
- `references/guide-style.md` — visual system, section order, drawing rules, and plain-language writing rules.
- `templates/guide.html` — starter HTML template with light/dark mode, RTL support, and print styles.
