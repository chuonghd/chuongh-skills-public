---
name: htmlgen
description: "Build one standalone HTML page in a clean editorial style that captures the topic being discussed (explainer, comparison/decision, investigation, design proposal, plan, review, status, results readout or cheat sheet), structured summary-first with inline SVG diagrams, and open it. Use when the user asks to put something in an HTML page, write it up as a page, make a one-pager, visualize or summarize a discussion as HTML, or invokes /htmlgen. No server, no upload; the only outside resource is Google Fonts, with a system-font fallback so it works offline."
user-invocable: true
argument-hint: "[topic or question the page should answer]"
---

# /htmlgen

Build **one standalone HTML file** that captures the topic we are discussing, written and structured the way the user likes, and open it. No server, no upload. The only outside resource is Google Fonts, and the page must still look right offline with system fonts.

## 1. Decide what the page is for

Before writing, answer in one line each (don't show this to the user):

- **Question:** what question does this page answer for the user?
- **Type:** pick the closest shape; it drives the structure (section 3): `explainer` · `comparison / decision` · `investigation / root cause` · `design / proposal` · `plan` · `review / audit` · `status / summary` · `results / benchmark readout` · `cheat sheet / reference`.
- **Takeaway:** the one thing the user should remember after 30 seconds.

If the topic is ambiguous or too broad for one page, ask at most 3 short questions (who it's for, the one takeaway, what decision it should drive) instead of guessing.

## 2. Style rules (the user's preferences; these win)

### Writing

- **Plain words.** Write for a reader with little time: everyday words, one idea per sentence, and describe what happens: who does what, and when. Drop code names, abbreviations and terms coined in the conversation, or define each in a few words the first time. Keep an exact name when the reader needs it to act (a command, file or setting), and explain it in a few words. Example:
  - Before: "Server (checkout-events route) and Pixel, with one shared event ID so Meta keeps one."
  - After: "Both our server and the visitor's browser send the event, tagged with the same ID, so Meta counts it once."
- **Focused and critical.** Every block must serve the question in section 1. Cut relevant-but-not-insightful content: generic background, restating the obvious, boilerplate caveats, exhaustive lists. If a section would be filler, drop it: sections are optional, insight is not.
- Take a clear position: the recommendation, why, and what would change it. Flag weak spots in the proposal and in the reasoning. Mark uncertainty honestly ("not verified", "assumption").
- Ground claims in evidence from the conversation (real names and numbers). **Never invent facts**: no made-up owners, dates or numbers; write `TBD` and tell the user. If sources disagree, use the primary one and flag the conflict on the page.
- **Outcomes, not the conversation.** The page shows where things landed, as if written fresh by someone who knows the final answer. Leave out the back-and-forth that got there: options tried and dropped, corrections, "we first thought…", and small tweaks along the way. Include a decision only if it changes what the reader does or believes; one big decision with its main reason beats ten small ones with theirs. A rejected option earns at most one line in a toggle, and only if someone is likely to propose it again.
- **No trace of the chat.** The page is not a diary of the discussion. Never write who said what or when: no "(your yes)", "as you asked", "you asked if…", "as discussed", "we agreed", "now" vs "before this update", "the docs confirm…". State the user's decisions as plain facts ("Test visits are kept out of reports"). Answer the user's questions in the body as plain statements, not as replies. For who does what, use neutral role labels ("Code:", "Settings:", "Check:"), never "me" / "you" / "I'd". Cite sources as links, not as narration.
- Lists and short paragraphs over walls of text.
- **Visual rhythm:** never more than 3 paragraphs in a row without an anchor (table, diagram, callout, short snippet).
- **Tables over prose** for anything compared across 2+ options or metrics: bold row leads, ✅ ⚠️ ❌ for status.
- **Headings say something.** Prefer short "action" headings (≤ 12 words, stating what the section shows: "Retries cause the 2 s stall") over vague topic labels; use topic labels only for reference pages and long plans/specs. Avoid AI-sounding headings: fake tension ("It's not X. It's Y."), drama ("A game changer"), faux insight ("The hidden cost"), questions, colon punchlines, exclamation marks, emoji.
- **Lead line under every section heading.** One plain sentence in `.lead` that states the section's takeaway ("Meta reaches only the Edge Function. Only the worker sends replies."). Reading just the headings and lead lines must give the whole story.
- Show links as short labels (`PR #123`, `ISSUE-456`, a doc title), never raw `https://…` text.

### Structure

- **Summary first.** The first screen must stand alone: small label line (type · date), title, a one-line intro (the question or context), the meta row, then a **TL;DR callout** with 2–4 bold-labeled bullets (e.g. **Problem / Approach / Impact**, or **What / Why / Trade-off / Ask**): one idea per bullet, one sentence (~25 words), plain language, no file paths, links or flag names in the TL;DR. If the user needs to decide or answer something before reading on, a **"Decisions needed"** callout comes right after it.
- Metadata (status, scope, related issues/docs) lives in the meta row under the intro; don't repeat it in prose.
- Pages with 4+ sections get a contents row under the TL;DR. Number the links (`01 Decisions`, `02 Architecture`) on long pages.
- **Long pages (6+ sections):** use `<main class="wide">`. Sections get a numbered label in the left margin (`01 · Decisions`) and the page widens so 3–4 column tables fit. Short pages stay narrow and skip the margin labels.
- **Open questions at the end.** Plans, designs and investigations end with an "Open questions" section: unresolved points that don't block reading. Anything that blocks the reader goes in "Decisions needed" at the top instead.
- **Footer with sources:** one line naming what the page is based on (e.g. "Based on the n8n export, the repo audit and the draft plan").
- Code snippets ≤ 25 lines and only the lines that matter; longer code, logs, raw data and stack traces go into toggles.
- Secondary detail (long code, raw data, full lists, alternatives) goes into collapsible toggles at the end, not the main flow.

### Table patterns

Reach for these instead of prose when the content fits:

| Content | Columns |
|---|---|
| Comparison / options | Option · criteria… (✅ ⚠️ ❌) |
| States or lifecycle | State · Meaning · Next |
| Phases | Phase · Scope · Done when |
| Acceptance tests | Case · Expected · Type |
| Risks | Risk · Mitigation |
| Components | Component · Runs on · Responsibility |
| Findings | Severity · Finding · Fix |

Blockers (things that must happen before work starts) go in a `.checklist`, not a table.

### Illustrations

- Use one when it explains faster than text: block diagram (components/flow), sequence diagram (who talks to whom, in order), mind map (options/factors), bar chart (a few numbers), before/after, timeline. Typically 1–2 per page, never decorative; a list beats a diagram that says the same thing.
- **Pick the visual by the question the section answers** (section 5 has the patterns):

  | Question | Visual |
  |---|---|
  | How is it built / what talks to what? | block diagram, layered stack |
  | What happens, in what order? | sequence diagram, timeline, flow with branches |
  | What are the options / factors? | mind map, comparison table |
  | How do a few numbers compare? | bar chart (paired bars for before/after) |
  | What share / how far along? | donut / progress ring, waffle ("7 in 100") |
  | Is it good or bad (one value vs a threshold)? | gauge, big number + status color |
  | Which way is it trending? | sparkline next to the number |
  | Where do things get filtered or diverted? | funnel, fork / router |
  | What changed? | before / after |

- **Title inside the diagram:** a short sentence at the top of the SVG stating what to notice ("The public reply is sent only after the private reply succeeds").
- **Legend line** at the bottom of the SVG whenever color or dashes carry meaning ("Blue = the only path that sends. Dashed = legacy, removed after cutover.").
- One focal element per visual; the accent blue marks the single thing to look at. Color carries meaning only: green good, red bad, amber caution, blue = look here.
- No "data slop": no decorative stats, icons that carry no information, or filler cards. If something feels empty, fix the layout; don't invent content.
- Draw them as **inline SVG / HTML+CSS** (patterns in section 5). No Mermaid, no chart libraries.

### Look

Clean editorial style: typography and thin lines do the work, not boxes and colors. Use the CSS in section 4 as is.

- **Type:** Inter for text, JetBrains Mono for small labels (label line, section numbers, callout labels, captions). Large tight title, calm body.
- **Lines, not boxes:** tables have no grid borders and no header fill: tiny uppercase headers over one dark rule, faint lines between rows, first column dark and the rest grey.
- **One accent color** (blue) for links and the one highlighted thing. Everything else is black and greys. Status is colored text (`.tag`), not colored pills.
- **Soft fills only for callouts:** TL;DR (blue), Decisions needed (amber), good (green), warn (red), note (grey). Callouts have a small mono label, no emoji icon.
- No dark mode, no new colors, no heavy borders. No generic AI decoration: gradients, glassmorphism / blur, glows, thick colored side-stripes, pills used as decoration, a page icon or emoji above the title, emoji in headings.
- Keep inline code chips to what the reader must type or look up; a table where every cell is a code chip reads as noise.

### Links

- All links open in a new tab: `target="_blank" rel="noopener noreferrer"` (not for in-page `#anchors`).

### Self-contained

- All CSS/JS inline; images as inline SVG or `data:` URIs. No external scripts, stylesheets or `fetch()`.
- **One exception: Google Fonts** (`fonts.googleapis.com` stylesheet, `fonts.gstatic.com` files) with `display=swap` and the system-font fallback stack from the template, so the page looks right offline.
- Wide tables and diagrams scroll inside their own box on phones; the page itself never scrolls sideways.
- No secrets, tokens or credentials.

## 3. Structure by type

Always: **label line → title → intro → meta → TL;DR → Decisions needed (if any) → contents (4+ sections) → body → Open questions (if any) → toggles → footer**. Body by type:

| Type | Body (keep only what adds insight) |
|---|---|
| explainer | The idea in plain words → how it works (diagram) → what matters / gotchas |
| comparison / decision | Recommendation + why → comparison table (✅ ⚠️ ❌) → what would flip the decision |
| investigation / root cause | What happened → evidence (timeline or sequence) → root cause → fix / next steps → open questions |
| design / proposal | Problem → proposed design (block diagram + components table) → flow or lifecycle (diagram + states table) → key trade-offs → risks (risk · mitigation) → alternatives (toggle) → open questions |
| plan | Approach → phases (phase · scope · done when) or numbered steps with "done when" → acceptance tests (case · expected) → risks (risk · mitigation) → blockers (checklist) → open questions |
| review / audit | Verdict → findings by severity (table) → suggested changes |
| status / summary | Where we are → what changed → blockers → next |
| results / benchmark readout | Headline numbers (table or big number) → why it matters → distribution / trend chart → caveats → next |
| cheat sheet / reference | Compact tables/snippets grouped by task; minimal prose |

## 4. Page template (copy, then fill)

```html
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light">
<title>TITLE</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap">
<style>
:root{--ink:#1a1a1a;--text:#3d3d3d;--muted:#5f5f5f;--faint:#6b6b6b;--line:#ebebea;--rule:#1a1a1a;--soft:#fafaf9;--code:#f3f3f2;
--accent:#2f55d4;--accent-bg:#eef2fd;--good:#0f7a5c;--good-bg:#ebf5f0;--warn:#8a5a00;--warn-bg:#fbf4e4;--bad:#b3261e;--bad-bg:#fbeeed;
--sans:Inter,ui-sans-serif,-apple-system,BlinkMacSystemFont,"Segoe UI",Helvetica,Arial,sans-serif;--mono:"JetBrains Mono",ui-monospace,SFMono-Regular,Menlo,monospace}
*{box-sizing:border-box}html{scroll-behavior:smooth}
body{margin:0;background:#fff;color:var(--ink);font:16px/1.7 var(--sans);-webkit-font-smoothing:antialiased}
main{max-width:820px;margin:0 auto;padding:80px 24px 112px}main.wide{max-width:1040px}
a{color:var(--accent);text-decoration:none}a:hover{text-decoration:underline}b,strong{font-weight:600}
header.top{display:flex;flex-direction:column;gap:20px;margin-bottom:32px}
.eyebrow{font:12px/1.4 var(--mono);letter-spacing:.06em;text-transform:uppercase;color:var(--faint)}
h1{margin:0;font-size:48px;line-height:1.08;font-weight:600;letter-spacing:-.03em}
.intro{margin:0;max-width:680px;font-size:19px;line-height:1.55;color:var(--text)}
.meta{display:flex;flex-wrap:wrap;gap:6px 28px;padding-top:20px;border-top:1px solid var(--line);font-size:14px;color:var(--muted)}
.meta b{font-weight:500;color:var(--ink);margin-right:6px}
nav.toc{display:flex;flex-wrap:wrap;gap:6px 20px;margin:20px 0 0;font-size:13px}
.sec{margin-top:64px;scroll-margin-top:24px}.sec>.num{display:none}
.wide .sec{display:grid;grid-template-columns:140px minmax(0,1fr);column-gap:40px;margin-top:88px}
.wide .sec>*{grid-column:2}
.wide .sec>.num{display:block;grid-column:1;grid-row:1 / span 2;padding-top:8px;font:12px/1.4 var(--mono);letter-spacing:.04em;color:var(--faint)}
h2{margin:0 0 6px;font-size:26px;line-height:1.25;font-weight:600;letter-spacing:-.02em}
.lead{margin:0 0 12px;color:var(--muted)}
h3{margin:36px 0 6px;font-size:17px;font-weight:600}
p{margin:8px 0 12px}ul,ol{padding-left:20px;margin:10px 0}li{margin:5px 0;padding-left:2px}
.callout{margin:16px 0;padding:16px 20px;border-radius:8px;background:var(--soft)}
.callout>.t{display:block;margin-bottom:6px;font:500 12px/1.4 var(--mono);letter-spacing:.06em;text-transform:uppercase;color:var(--faint)}
.callout ul,.callout ol{margin:4px 0}.callout p{margin:4px 0}
.callout.tldr{background:var(--accent-bg)}.callout.tldr>.t{color:var(--accent)}
.callout.decide{background:var(--warn-bg)}.callout.decide>.t{color:var(--warn)}
.callout.good{background:var(--good-bg)}.callout.good>.t{color:var(--good)}
.callout.warn{background:var(--bad-bg)}.callout.warn>.t{color:var(--bad)}
code{font:.85em/1.4 var(--mono);background:var(--code);padding:1px 5px;border-radius:4px;overflow-wrap:anywhere}
pre{margin:16px 0;padding:18px 22px;background:var(--soft);border-radius:8px;overflow:auto;font:13px/1.7 var(--mono)}
pre code{background:none;padding:0;font-size:inherit;overflow-wrap:normal}
.table-wrap{overflow-x:auto;margin:16px 0 8px}
table{width:100%;border-collapse:collapse;font-size:14px;line-height:1.55}
th{text-align:left;font-weight:500;font-size:11px;letter-spacing:.08em;text-transform:uppercase;color:var(--faint);padding:0 16px 10px 0;border-bottom:1px solid var(--rule)}
td{padding:11px 16px 11px 0;border-bottom:1px solid var(--line);vertical-align:top}td+td{color:var(--muted)}
.tag{font-size:12.5px;font-weight:500;color:var(--faint)}.tag.good{color:var(--good)}.tag.warn{color:var(--warn)}.tag.bad{color:var(--bad)}
.steps{list-style:none;padding:0;margin:16px 0;counter-reset:s}
.steps>li{counter-increment:s;position:relative;margin:0;padding:0 0 14px 40px}
.steps>li::before{content:counter(s,decimal-leading-zero);position:absolute;left:0;top:3px;font:500 12px/1.6 var(--mono);color:var(--faint)}
.done{display:block;color:var(--muted);font-size:14px}
.checklist{list-style:none;padding:0;margin:16px 0;border-top:1px solid var(--rule)}
.checklist li{display:flex;gap:14px;margin:0;padding:12px 0;border-bottom:1px solid var(--line)}
.checklist li::before{content:"";flex:0 0 15px;height:15px;margin-top:5px;border:1.5px solid var(--faint);border-radius:4px}
.big{display:flex;align-items:baseline;flex-wrap:wrap;gap:4px 12px;margin:16px 0}
.big b{font-size:56px;line-height:1;font-weight:600;letter-spacing:-.03em}.big span{color:var(--muted);font-size:15px}
details{border-top:1px solid var(--line)}details:last-of-type{border-bottom:1px solid var(--line)}
summary{cursor:pointer;padding:10px 0;font-weight:500}summary:hover{color:var(--accent)}details>div{padding:0 0 12px 18px}
figure{margin:24px 0;overflow-x:auto}figure svg{display:block;max-width:100%;height:auto}
figure.diagram svg{min-width:600px;width:100%;max-width:none}
figcaption{margin-top:8px;font:12px/1.5 var(--mono);color:var(--faint)}
.cols{display:grid;grid-template-columns:1fr 1fr;gap:24px}
footer{margin-top:80px;padding-top:24px;border-top:1px solid var(--line);font-size:12px;color:var(--faint)}
@media(max-width:800px){main{padding:48px 16px 88px}h1{font-size:36px}.intro{font-size:17px}.cols{grid-template-columns:1fr}
.wide .sec{display:block;margin-top:64px}.wide .sec>.num{margin-bottom:6px;padding:0}}
@media print{main{padding:0;max-width:none}nav.toc{display:none}a{color:inherit}figure,.callout,tr{break-inside:avoid}}
</style></head>
<body><main><!-- <main class="wide"> for 6+ sections -->
  <header class="top">
    <div class="eyebrow">TYPE · YYYY-MM-DD</div>
    <h1>TITLE</h1>
    <p class="intro">ONE OR TWO SENTENCES: WHAT THIS PAGE ANSWERS</p>
    <div class="meta"><span><b>Status</b>…</span><span><b>Related</b><a href="…" target="_blank" rel="noopener noreferrer">PR #123</a></span></div>
  </header>
  <div class="callout tldr"><span class="t">TL;DR</span>
    <ul><li><b>Label:</b> …</li></ul></div>
  <!-- only if needed -->
  <div class="callout decide"><span class="t">Decisions needed</span>
    <ol><li><b>…?</b> Recommended: … because …</li></ol></div>
  <!-- 4+ sections -->
  <nav class="toc" aria-label="Sections"><a href="#s1">01 …</a><a href="#s2">02 …</a></nav>

  <section class="sec" id="s1">
    <div class="num">01 · LABEL</div><!-- shown only in main.wide -->
    <h2>…</h2>
    <p class="lead">One-sentence takeaway of this section.</p>
    <p>…</p>
    <div class="table-wrap"><table>
      <thead><tr><th>…</th><th>…</th></tr></thead>
      <tbody><tr><td><b>…</b></td><td>…</td></tr></tbody>
    </table></div>
    <figure class="diagram"><!-- inline SVG --><figcaption>…</figcaption></figure>
  </section>

  <section class="sec" id="open">
    <h2>Open questions</h2>
    <ol><li>…?</li></ol>
  </section>

  <section class="sec" id="details">
    <h2>Details</h2>
    <details><summary>…</summary><div>…</div></details>
  </section>

  <footer>Based on …</footer>
</main></body></html>
```

Components available: `.callout` (+ `tldr` / `decide` / `good` / `warn`; plain `.callout` = neutral note) with a `<span class="t">` label, `.lead`, `.table-wrap` + `table`, `.tag` (`good` / `warn` / `bad`), `.steps` with `.done`, `.checklist`, `.big`, `details`, `.cols` (two columns, e.g. before/after), `figure` (`.diagram` for wide SVGs that should scroll on phones instead of shrinking), `footer`.

## 5. Inline-SVG diagram patterns

Palette only:

| Use | Color |
|---|---|
| Title, box names | `#1a1a1a` |
| Box details, arrow labels, legend | `#5f5f5f` |
| Box | fill `#ffffff`, stroke `#e2e2e0` |
| Container / group | fill `#fafaf9`, stroke `#e2e2e0` |
| Arrows | `#8a8a8a`, 1.25px |
| Highlight (the one thing to look at) | stroke `#2f55d4` 2px, fill `#ffffff` or `#eef2fd`; blue arrow and label for the key path |
| Bad / failing | stroke `#b3261e`, fill `#fbeeed` |
| Legacy / optional | dashed `#c9c9c6` (`stroke-dasharray="5 4"`) |

Font: `font-family="Inter,ui-sans-serif,-apple-system,Segoe UI,Arial,sans-serif"`, 13px minimum (title 15px, weight 600; box names weight 600). Always a `viewBox`, ≤ 760 units wide. Labels 1–3 words; widen boxes rather than shrink text. Put the title sentence at top-left (`x="24" y="28"`) and the legend line at the bottom.

Arrow markers (inside each `<svg>`, unique ids per SVG on the page):

```html
<defs>
  <marker id="a1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#8a8a8a"/></marker>
  <marker id="a1b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="#2f55d4"/></marker>
</defs>
```

- **Block diagram:** `<rect rx="8">` boxes (name centered on top, 2–4 detail lines below) + `<line marker-end="url(#a1)">` arrows with small labels above them. Optional components / legacy parts dashed.
- **Flow with branches:** boxes left to right, elbow paths (`M… H… V…`) for forks, success path solid, error path dashed, end states below.
- **Sequence diagram:** participant boxes on top, dashed lifelines (`stroke-dasharray="4 4"`), solid arrows for calls, dashed for replies, labels above arrows, optional amber note box (`#fbf4e4`).
- **Mind map:** center box with the highlight stroke, curved `<path d="M… C…">` branches to boxes around it.
- **Bar chart:** horizontal bars, max value = 460 units, labels left, values right of each bar; bars `#d9d9d6`, the bar that matters `#2f55d4`.
- **Before / after:** two small block diagrams in `.cols`.
- **Layered stack / funnel / fork:** 3–6 simple shapes, real text labels (≥ 13px) outside or on the shapes.
- **Donut / progress ring** (one percentage), r=54, circumference 339.3:

  ```html
  <svg viewBox="0 0 120 120" width="140" style="transform:rotate(-90deg)">
    <circle cx="60" cy="60" r="54" fill="none" stroke="#f1f1ef" stroke-width="12"/>
    <circle cx="60" cy="60" r="54" fill="none" stroke="#2f55d4" stroke-width="12"
            stroke-linecap="round" stroke-dasharray="{3.393*v} 339.3"/></svg>
  ```

- **Gauge** (value vs threshold): half circle `M10 70 A60 60 0 0 1 130 70`, `stroke-dasharray="{1.885*v} 188.5"`; green / amber / red by meaning.
- **Waffle:** 10×10 CSS grid of 22px rounded cells, highlighted cells first.
- **Sparkline:** a 120×36 `<path>` polyline with a dot on the last point, placed next to the number it explains.
- **Big number:** `.big`: one large figure with a short label, colored only when it carries status.

## 6. Write, check, open

1. **Write** to `/tmp/htmlgen/<yyyy-mm-dd>-<slug>.html` (`mkdir -p`). Reusing the same slug in this conversation = an updated version:
   - **Rewrite affected sections in place** so the page reads as one current, final version. Don't append new sections or a running history of the discussion.
   - Never add a "What changed" callout, change log or update notes about this page's edits. Updates are told in the chat reply, not on the page. (A "what changed" section about the project itself, as on status pages, is fine.)
   - Before saving, cut anything a reader who missed the conversation wouldn't need.
2. **Check** before opening:
   - no `src=`/`href=` to `http(s)://` except plain `<a>` links and the Google Fonts `<link>` tags; no `fetch(`;
   - every `<a href="http…">` has `target="_blank" rel="noopener noreferrer"`;
   - first screen = label line + title + intro + meta + TL;DR (+ decisions);
   - every `h2` has a `.lead` line under it, and headings + lead lines alone tell the story;
   - every diagram has a title sentence, and a legend line when color or dashes carry meaning;
   - no run of 4+ paragraphs without a table/diagram/callout; no invented numbers (`TBD` instead); headings aren't AI-sounding;
   - **look at it:** if Chrome is available, take a desktop and a phone screenshot and check them (layout, text fitting in diagram boxes, nothing overflowing, no sideways page scroll on the phone), e.g. `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --window-size=1100,1800 --screenshot=/tmp/htmlgen/shot.png file:///tmp/htmlgen/<file>.html`, then again with `--window-size=500,2400` for the phone layout (headless Chrome won't go narrower than 500px; a narrower size crops the shot and looks like overflow) (on Linux: `google-chrome --headless=new …`); fix and re-check;
   - reads as the final state: no back-and-forth, dropped options or small decisions with their rationale;
   - **no chat traces:** search the file (e.g. `grep -n -i -E "your yes|you asked|as discussed|we agreed|\(me\)|\(you\)|I'd |my recommendation" <file>`) and rewrite every hit; recommendations read "Recommended: …";
   - re-read once as the user: delete anything that doesn't serve the question, and check every table cell and detail panel: could they repeat it back without asking? If not, rewrite it in plain words.
3. **Open:**
   - Mac (local session): `open /tmp/htmlgen/<file>.html`
   - Linux desktop: `xdg-open /tmp/htmlgen/<file>.html`
   - Remote or headless machine: copy it somewhere the user's computer can open (a synced folder, if they have one), or just give the user the path.
4. **Reply** in 1–3 lines: what the page covers, where it is, and the decisions needed (if any). For an updated page, say in the reply what changed. Don't repeat the page in chat.
