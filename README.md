# edit-rednote

A **user-level Claude Code skill**: generate a 小红书 (rednote / RED) post draft grounded in
your product's locked branding, then render it as a self-contained interactive HTML editor
where you curate the copy line-by-line.

![edit-rednote — phone preview beside the line-by-line editor](assets/hero-a.png)

## Demo

A real run of the editor: pick A/B/C/D or write your own per line, watch the live phone
preview update, then hit Copy.

![edit-rednote editor demo](assets/demo.gif)

## The ABCD_ decision model

Every single-choice decision (each body beat **and** the title) is a fixed **5-option** control:

![A B C D E — five options per decision, A selected](assets/hero-b.png)

| Option | Meaning |
|--------|---------|
| **A** | recommended / primary phrasing (ships if you do nothing) |
| **B / C / D** | three *genuinely different* phrasings — different angle, not reworded twins |
| **E (`_`)** | ⌨ 自己写 — empty box for your own line |

Picking A–D loads that text into an editable box (pick-then-tweak); E starts blank. Hashtags
and pinned-comment hooks stay multi-select checkbox trim-lists — they are not pick-one
decisions, so the ABCD_ rule deliberately does not apply there.

## Install (user-level)

```bash
git clone https://github.com/LiuShiyuMath/edit-rednote.git ~/.claude/skills/edit-rednote
```

Or install the packaged bundle `edit-rednote.skill` via your Claude Code skill installer.

## Use

In a repo whose `CLAUDE.md` / `memory/` holds your locked branding, say `/edit-rednote`,
`写条小红书`, or `做一版小红书`. The skill loads your voice rules, drafts ABCD_ options per
line, and opens an interactive editor. Curate → hit **Copy** → paste the bundled prompt into
a fresh session to get the串接润色 final post.

## Contents

- `SKILL.md` — the skill (frontmatter + workflow).
- `references/editor-pattern.md` — the per-line widget + copy-to-prompt mechanics.
- `index.html` — a standalone landing page (open it in a browser, or serve via GitHub Pages).
- `examples/rednote-editor-merge-confidence-20260522.html` — a generated **snapshot**: a real
  ABCD_ editor for a merge-confidence post. Open it to see the 5-option control, the live
  phone preview, and the Copy button in action.
- `assets/` — `demo.gif`, `hero-a.png`, `hero-b.png`.
- `edit-rednote.skill` — packaged bundle.
