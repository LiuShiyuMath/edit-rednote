---
name: edit-rednote
description: >-
  Generate a 小红书 (rednote / RED) post draft grounded in the repo's own brand
  assets (or, if none, the official marketing plugin), then render it as a
  self-contained interactive HTML editing page where the user curates the copy
  line-by-line — every line has Accept / Edit / 自己写
  (type-your-own) controls, multi-checkbox option sets for titles and hashtags, and
  a Copy button that bundles all the edits PLUS the page's local file path into a
  paste-ready prompt for a fresh Claude session. Use this skill whenever the user
  wants a rednote / 小红书 / RED / 种草 / 笔记 draft, says "写条小红书", "edit-rednote",
  "/edit-rednote", "做一版小红书", "改改这版文案", "give me rednote options", or is
  iterating on marketing copy for the 小红书 funnel and is NOT satisfied with a
  single take-it-or-leave-it draft. Prefer this over plain /draft-content when the
  output is a rednote post AND the user wants to curate per-line rather than
  receive one fixed block of text.
---

# edit-rednote

A tool for anyone using Claude Code to do 小红书 marketing. What it produces, end to end: it
reads the repo's own brand assets (voice, positioning, terms — or the official marketing
plugin if there are none), drafts the post with an **ABCD_ = 5-option** decision per line
(A recommended; B/C/D alternative phrasings; E = 自己写), and renders a self-contained
interactive HTML editor. In the editor the user picks A–D (and tweaks) or writes their own
per line, multi-selects
titles/hashtags/pinned comments, watches a live phone preview, then hits **Copy** to bundle
every decision plus the page's local path into a paste-ready prompt. A short `/talk-html`
report opens alongside it. Pasting the prompt into a fresh session yields the串接润色 final.

## Why this exists

A single take-it-or-leave-it draft is the wrong unit for rednote copy — the founder
has taste but can't author from scratch fast. The dissatisfaction with "current drafts"
is almost always **lack of choice per line**, not bad writing. So this skill never ships
one fixed post. It ships a **curation surface**: every line carries 1–2 alternative
phrasings, an accept toggle, an inline edit box, and a "write my own" box. The founder
clicks through in a minute, hits Copy, and pastes a structured prompt back into a fresh
session to get the串接润色 final. The HTML is the deliverable; the loop is the point.

## Step 1 — Load the brand assets (do NOT invent positioning)

Before drafting, read whatever branding the current repo already has — it is the source of
voice and claims. Look for, in priority order:

- A brand / voice / style guide (`brand*.md`, `voice*.md`, `messaging*.md`, `STYLE*.md`).
- `CLAUDE.md` / `AGENTS.md` in the repo — positioning lines, product terms, tone preferences.
- Any marketing memory the project keeps (e.g. `memory/marketing/`, `docs/marketing/`).

**If the repo has no usable branding asset**, do NOT invent positioning. Fall back to the
official Claude Code knowledge-work **marketing plugin** to establish voice first:

- Run `/marketing:brand-review` to capture/define the brand voice, style, and messaging
  pillars (and to screen later drafts for off-voice lines and unsubstantiated claims).
- Follow `/marketing:draft-content` with channel = social / 小红书 for the post structure.

Tell the user which source you used (existing asset vs. plugin fallback) so they know where
the voice came from.

Hard brand-voice rules to honor in every line you draft (these are channel rules for 小红书,
independent of any one product):

1. **痛点在前，品类词靠后.** Lead with the felt pain, not with the brand or category name.
   The brand / category term only appears late, or in a pinned comment — never in the hook.
2. **零黑话 in the body.** Keep the project's own internal jargon out of the visible post.
   Plain language only.
3. **零灌水, force decision.** Short lines, concrete, no filler. Rednote rewards a sharp hook.
4. **结尾落在结果 + 互动.** End on the outcome and an invitation to comment — the funnel's
   leads come from the comment section.
5. Never overclaim beyond what the brand assets state as true (no fake metrics, no invented
   hero numbers).

If the user gave you a draft in-conversation (e.g. a rough rednote they wrote), treat it as
the seed and generate alternatives around their phrasing — don't discard their金句.

## Step 2 — Draft with options per line

Follow the spirit of `marketing:draft-content` (channel = 小红书): hook-first, scannable,
emoji used sparingly as structure not decoration, hashtags at the end. But produce it as a
**block list**, where each block is one line/beat of the post and offers a fixed
**ABCD_ = 5-option decision** — this is the core unit of the whole skill:

- **The ABCD_ rule.** Every single-choice decision (each body beat, and each title) carries
  exactly **5 options labeled A · B · C · D · E**, where:
  - **A** = the recommended/primary phrasing (the one you'd ship if the founder did nothing).
  - **B, C, D** = three genuinely *different* phrasings — not trivial reworded twins. Vary the
    angle: e.g. A leads with the pain, B with the moment, C with a confession, D with a
    number-free outcome. If you can't make four meaningfully distinct takes, the beat is too
    thin — cut or merge it rather than padding with near-duplicates.
  - **E = `_` = ⌨ 自己写** — always the 5th option, an empty box for the founder's own line.
    Selecting any of A–D also drops that text into an editable box, so "pick then tweak" and
    "write from scratch" are the same affordance; E just starts blank.
- 5 **title candidates** (A–D ready titles + E 自己写), single-choice — founder picks 1.
- Body as ordered **beats** (hook → tension → reframe → the method → CTA). Each beat is one
  ABCD_ decision per the rule above.
- A **hashtag set** as multi-checkbox (8–12 candidates; founder trims). Hashtags are a
  multi-select trim list, not a pick-one decision, so the ABCD_ rule does NOT apply here.
- Optional **pinned-comment hooks** (2–3) as multi-checkbox — this is where the category
  word / soft product mention lives, kept out of the body. Also a multi-select set, not ABCD_.

Keep the content in a structured object you can feed to the template (see Step 3). For each
beat, store all four A–D phrasings so the template can render them as the 5-option control.

## Step 3 — Render the interactive HTML editor

Build ONE self-contained `.html` file (no build step, vanilla JS, inline CSS). Follow the
exact widget + copy-button mechanics in `references/editor-pattern.md` — that file holds the
load-bearing JS for state-walking and clipboard. Use a `frontend-design`-grade aesthetic
(see that skill for taste): rednote-flavored warm/coral accent, generous whitespace, mobile
preview column on one side, editor controls on the other. The page MUST:

- Render each beat as a `.block` with a **5-option segmented control labeled `[A][B][C][D][E ⌨]`**
  (E = 自己写). Selecting A–D loads that option's phrasing into a shared editable `<textarea>`
  (so the founder can tweak the picked option); selecting E clears it for a from-scratch line.
  Show the four candidate texts inline so the founder can read all options before choosing.
- Render the **title** set as the same 5-option ABCD_ control (single-choice). Render
  hashtag / pinned-comment sets as `<input type=checkbox>` groups (multi-select, not ABCD_).
- Show a live **mobile preview** that reflects current accept/edit choices.
- Have a sticky **📋 复制改动 → prompt** button that calls the copy routine from the
  reference file: it walks the DOM, reads every block's chosen mode + value and all checked
  boxes, and writes a paste-ready prompt to the clipboard that includes **the page's own
  absolute local path** (inject it as `const LOCAL_PATH = "..."` when you write the file).

Save the file to `$CLAUDE_JOB_DIR` if set, else the repo's `memory/marketing/` (create it),
named `rednote-editor-<topic>-<YYYYMMDD>.html`.

## Step 4 — Report and open

1. Hand off to `/talk-html` for a short report one-pager: what the draft is about, the brand
   rules applied, and a 3-step "how to use this editor" loop (click through → Copy → paste
   back). Per repo rule, after talk-html renders, run `open "<rendered_url>"`.
2. Then `open "<editor html path>"` so both pages pop. Open the report first, the editor second.

State the editor's local path and the talk-html URL in your final message so the founder can
re-open either later.

## Notes

- This skill is content + UI; it's subjective, so don't force a quantitative eval harness.
- Re-runnable: each run is a fresh dated file; never overwrite a prior editor the founder may
  still be curating.
- If `navigator.clipboard` is blocked under `file://`, the reference file includes a
  `document.execCommand('copy')` fallback — keep it.
