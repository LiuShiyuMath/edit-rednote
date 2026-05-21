# edit-rednote

A **user-level Claude Code skill**: generate a 小红书 (rednote / RED) post draft grounded in
your product's locked branding, then render it as a self-contained interactive HTML editor
where you curate the copy line-by-line.

```
   branding memory ──► draft (ABCD_ /line) ──► interactive HTML editor
        │                                              │
   locked pitch                              [A][B][C][D][E ⌨ 自己写]
   wedge / voice                              multi-checkbox tags/pins
        │                                              │
        └──────────────► talk-html report  ◄──── [📋 Copy → prompt + local path]
                              │                        │
                         open both pages ──────────────┘
                                                   paste back → new draft
```

## The ABCD_ decision model

Every single-choice decision (each body beat **and** the title) is a fixed **5-option** control:

| Option | Meaning |
|--------|---------|
| **A** | recommended / primary phrasing (ships if you do nothing) |
| **B / C / D** | three *genuinely different* takes — different angle, not reworded twins |
| **E (`_`)** | ⌨ 自己写 — empty box for your own line |

Picking A–D loads that text into an editable box (pick-then-tweak); E starts blank. Hashtags
and pinned-comment hooks stay multi-select checkbox trim-lists — they are not pick-one
decisions, so ABCD_ deliberately does not apply there.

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
- `references/editor-pattern.md` — load-bearing per-line widget + copy-to-prompt mechanics.
- `examples/rednote-editor-merge-confidence-20260522.html` — a generated **snapshot**: a real
  ABCD_ editor for a merge-confidence-layer post. Open it in a browser to see the 5-option
  control, the live phone preview, and the Copy button in action.
- `edit-rednote.skill` — packaged bundle.
