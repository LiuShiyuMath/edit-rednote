# Editor pattern — per-line widget + copy-to-prompt

This file holds the exact mechanics so every `edit-rednote` run produces a consistent,
working editor. Copy these patterns; restyle freely, but keep the data attributes and the
copy routine intact — the paste-back loop depends on them.

## Data model on the DOM

Each editable beat is a block carrying a fixed **ABCD_ = 5-option** decision. Options A–D
are four phrasings stored as `data-opt-a..d`; option **E (`_`) is always 自己写**. The chosen
letter lives in `data-choice`, the working text in the shared `.edit` textarea.

```html
<div class="block" data-kind="beat" data-label="hook"
     data-opt-a="差点就直接 merge 了。"
     data-opt-b="手指都放到 merge 上了，才想起没人看过。"
     data-opt-c="说真的，我差点一路绿灯把它合了。"
     data-opt-d="代码看着没毛病，我就敢合——这才是最吓人的。">
  <div class="opts">
    <button class="opt active" data-opt="a">A</button>
    <button class="opt" data-opt="b">B</button>
    <button class="opt" data-opt="c">C</button>
    <button class="opt" data-opt="d">D</button>
    <button class="opt" data-opt="e">E ⌨ 自己写</button>
  </div>
  <ul class="opt-preview">
    <li data-for="a">A · 差点就直接 merge 了。</li>
    <li data-for="b">B · 手指都放到 merge 上了，才想起没人看过。</li>
    <li data-for="c">C · 说真的，我差点一路绿灯把它合了。</li>
    <li data-for="d">D · 代码看着没毛病，我就敢合——这才是最吓人的。</li>
  </ul>
  <textarea class="edit" placeholder="选 A–D 可微调，选 E 从头写…"></textarea>
</div>
```

- `data-opt-a` is the recommended phrasing (default selected). `b/c/d` are three genuinely
  different takes. All four are shown in `.opt-preview` so the founder reads before choosing.
- Picking A–D loads that option's text into `.edit` (editable — "pick then tweak"). Picking
  **E** clears `.edit` for a from-scratch line. The textarea is the single source of the
  block's final text in every case, so a tweak to a picked A–D option is preserved.

The **title** set uses this same ABCD_ block (`data-kind="title"`, single-choice). Hashtags
and pinned comments stay multi-select checkbox groups — they are trim lists, not pick-one
decisions, so the ABCD_ rule does not apply:

```html
<div class="checkset" data-set="hashtag" data-label="标签（多选，自行裁剪）">
  <label><input type="checkbox" value="#AI编程"> #AI编程</label>
  ...
</div>
```

## Option switching (vanilla JS)

```js
document.querySelectorAll('.block').forEach(block => {
  const ta = block.querySelector('.edit');
  const textFor = (letter) => letter === 'e' ? '' : (block.dataset['opt' + letter.toUpperCase()] || '');
  block.querySelectorAll('.opt').forEach(btn => {
    btn.addEventListener('click', () => {
      block.querySelectorAll('.opt').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      const c = btn.dataset.opt;
      block.dataset.choice = c;
      ta.value = textFor(c);
      ta.style.display = 'block';
      if (c === 'e') ta.focus();
      renderPreview();
    });
  });
  ta.addEventListener('input', renderPreview);
});
// default choice = A, prefill its text
document.querySelectorAll('.block').forEach(b => {
  b.dataset.choice = b.dataset.choice || 'a';
  const ta = b.querySelector('.edit');
  if (!ta.value) ta.value = b.dataset.optA || '';
});
```

## Resolve a block's final value

```js
function resolveBlock(block) {
  const choice = (block.dataset.choice || 'a').toUpperCase();
  const ta = block.querySelector('.edit');
  // The textarea always holds the working text (a picked A–D option, possibly tweaked, or an E line).
  return { choice, text: (ta.value || '').trim() };
}
```

## Live mobile preview

```js
function renderPreview() {
  const lines = [];
  document.querySelectorAll('.block[data-kind="beat"]').forEach(b => {
    const { text } = resolveBlock(b);
    if (text) lines.push(text);
  });
  const titleBlock = document.querySelector('.block[data-kind="title"]');
  const title = titleBlock ? resolveBlock(titleBlock).text : '';
  const tags = [...document.querySelectorAll('.checkset[data-set="hashtag"] input:checked')].map(i => i.value);
  document.getElementById('pv-title').textContent = title;
  document.getElementById('pv-body').textContent = lines.join('\n\n');
  document.getElementById('pv-tags').textContent = tags.join(' ');
}
```

## The copy-to-prompt button (load-bearing)

Bundles every decision + the page's own local path into a paste-ready prompt. Inject
`LOCAL_PATH` when writing the file (the absolute path of the HTML you save).

```js
const LOCAL_PATH = "__INJECT_ABSOLUTE_PATH__";

function buildPrompt() {
  const out = [];
  out.push('我在下面这个本地小红书编辑页里逐行做了取舍，请按我的决定生成可直接发布的最终文案：');
  out.push('编辑页路径: ' + LOCAL_PATH);
  out.push('');
  const titleBlock = document.querySelector('.block[data-kind="title"]');
  if (titleBlock) {
    const { choice, text } = resolveBlock(titleBlock);
    if (text) out.push(`【标题】选项 ${choice}: ${text}`);
  }
  out.push('');
  out.push('【正文逐行决定 · ABCD_ 五选一】');
  document.querySelectorAll('.block[data-kind="beat"]').forEach((b, i) => {
    const { choice, text } = resolveBlock(b);
    const tag = choice === 'E' ? 'E·我自己写' : ('选项 ' + choice);
    out.push(`${i + 1}. [${tag}] ${text}`);
  });
  out.push('');
  const tags = [...document.querySelectorAll('.checkset[data-set="hashtag"] input:checked')].map(i => i.value);
  if (tags.length) out.push('【标签】采用: ' + tags.join(' '));
  const pins = [...document.querySelectorAll('.checkset[data-set="pin"] input:checked')].map(i => i.value);
  if (pins.length) out.push('【置顶评论钩子】采用: ' + pins.join(' | '));
  out.push('');
  out.push('要求: 串接成自然的小红书口吻, 痛点在前品类词靠后, 零黑话, 结尾留互动钩子; 输出最终版并说明你做了哪些润色。');
  return out.join('\n');
}

function copyPrompt() {
  const text = buildPrompt();
  const done = () => { const b = document.getElementById('copyBtn'); const t = b.textContent; b.textContent = '✓ 已复制'; setTimeout(() => b.textContent = t, 1600); };
  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(text).then(done).catch(() => fallbackCopy(text, done));
  } else { fallbackCopy(text, done); }
}

function fallbackCopy(text, done) {
  const ta = document.createElement('textarea');
  ta.value = text; ta.style.position = 'fixed'; ta.style.top = '-1000px';
  document.body.appendChild(ta); ta.select();
  try { document.execCommand('copy'); done(); } catch (e) { alert(text); }
  document.body.removeChild(ta);
}
document.getElementById('copyBtn').addEventListener('click', copyPrompt);
renderPreview();
```

## Aesthetic guidance

- Two-column desktop layout: left = phone-frame live preview (max-width ~390px, rounded,
  soft shadow); right = scrollable editor blocks. Stack on mobile.
- Rednote palette: warm white background `#fff8f6`, coral accent `#ff2741`/`#ff6b6b`,
  ink `#1a1a1a`, muted `#8a8a8a`. Rounded 14px cards, 1px hairline borders.
- The 5 option buttons `A B C D E` sit in a row; active = filled coral, inactive = hairline
  outline. Keep them thumb-sized so the pick-one decision reads instantly on mobile. The
  `.opt-preview` list shows all four A–D texts (muted) so the founder compares before picking.
- Sticky footer bar holds the big Copy button so it's always reachable.
- One screen should make the curation obvious without instructions.
