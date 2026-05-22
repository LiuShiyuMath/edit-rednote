# edit-rednote

```
  brand            draft               curate                 copy            paste
 (assets)   →   ABCD_ 5-option   →   click A–D / 自己写   →   📋 → prompt   →   串接润色
  voice          per line             live phone preview      + local path     final post
   │                                                                              │
   └──────────────────────────  the loop is the point  ────────────────────────┘
```

A tool for **anyone using Claude Code to do 小红书 marketing**. Generate a 小红书 (rednote /
RED) post draft grounded in your repo's **own brand assets** (or, if there are none, the
official marketing plugin), then render it as a self-contained interactive HTML page where you
curate the copy **line by line**. Every beat offers a 5-option decision
(`A · B · C · D · E=自己写`); titles, hashtags, and pinned-comment hooks are multi-select. A
live phone preview tracks every choice, and one **Copy** button bundles all the edits *plus the
page's own local path* into a paste-ready prompt for a fresh Claude session.

The HTML is the deliverable; **the loop is the point**. A single take-it-or-leave-it draft is
the wrong unit for rednote copy — you have taste but can't author from scratch fast. So this
skill never ships one fixed post. It ships a **curation surface**.

## What it looks like

The interactive editor — phone preview on the left, per-line `[A][B][C][D][E ⌨]` controls on
the right, sticky **复制改动 → prompt** button at the bottom:

![The edit-rednote interactive editor — live 小红书 phone preview beside per-line ABCD_ option controls](assets/editor-screenshot.png)

Hit **复制改动 → prompt** and the page walks the DOM, reads every line's chosen option (or your
own text) and all checked hashtags, and writes a structured prompt — *including the page's
absolute local path* — to your clipboard. Paste it into a fresh session for the 串接润色 final:

![The bundled prompt pasted into a fresh Claude session — line-by-line decisions plus the editor's local path](assets/copy-to-prompt.png)

## Usage

```
/edit-rednote            # draft + render the editor for a new rednote post
写条小红书 / 做一版小红书   # natural-language triggers
改改这版文案               # iterate when you're not happy with a single draft
```

Prefer this over plain `/draft-content` when the output is a rednote post **and** you want to
curate per-line rather than receive one fixed block of text.

## How it works

1. **Load brand assets** — reads whatever branding the repo already has (a brand/voice/style
   guide, `CLAUDE.md` / `AGENTS.md`, or a marketing-memory folder) for positioning, terms, and
   voice. **No branding in the repo?** Falls back to the official knowledge-work **marketing
   plugin** — `/marketing:brand-review` to define the voice and `/marketing:draft-content`
   (channel = social / 小红书) for structure. Positioning is never invented.
2. **Draft with options per line** — each body beat and each title carries a fixed
   **ABCD_ = 5-option** decision: **A** = recommended, **B/C/D** = genuinely different angles
   (not reworded twins), **E = ⌨ 自己写** = blank box. Hashtags and pinned-comment hooks are
   multi-checkbox sets.
3. **Render the interactive HTML editor** — one self-contained file (vanilla JS, inline CSS),
   rednote-flavored coral aesthetic, mobile preview + editor columns, sticky Copy button.
   Saved to `$CLAUDE_JOB_DIR` or `memory/marketing/` as
   `rednote-editor-<topic>-<YYYYMMDD>.html`.
4. **Report and open** — a short `/talk-html` one-pager opens alongside the editor.

## Brand-voice rules honored in every line

1. **痛点在前，品类词靠后** — lead with the felt pain, not the brand or category name. The
   category term only appears late, or in a pinned comment.
2. **零黑话 in the body** — keep your own internal jargon out of the visible post; plain
   language only.
3. **零灌水, force decision** — short, concrete lines; a sharp hook.
4. **结尾落在结果 + 互动** — end on the outcome and a comment invitation; the funnel's leads
   come from the comment section.
5. **Never overclaim** beyond what your brand assets state as true (no fake metrics, no
   invented hero numbers).

## Files

| Path | What |
|------|------|
| `SKILL.md` | The skill definition (frontmatter trigger + the 4-step procedure). |
| `references/editor-pattern.md` | Load-bearing JS for state-walking + clipboard copy. |
| `assets/editor-screenshot.png` | Showcase: the rendered editor. |
| `assets/copy-to-prompt.png` | Showcase: the bundled prompt in a fresh session. |
| `index.html` | Self-contained landing page for the skill (served via GitHub Pages). |

## Notes

- Content + UI; subjective by design — no quantitative eval harness.
- Re-runnable: each run is a fresh dated file; never overwrites an editor you may still be
  curating.
- Clipboard has a `document.execCommand('copy')` fallback for `file://` contexts.
