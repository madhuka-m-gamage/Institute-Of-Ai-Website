# Visual recipes

Three patterns that render cleanly. Copy one, change the labels, positions and data, and keep the structure. Placeholders are in `UPPER_CASE`.

## Rules that keep them clean

- SVG: `viewBox="0 0 680 H"`, `width="100%"`, `role="img"` with `<title>` and `<desc>` first. Keep 680; set H to the lowest element plus about 30.
- Box width is at least `max(title_chars × 8, subtitle_chars × 7) + 24`. Titles at most about 20 characters; subtitles at most five words.
- Two colour ramps per visual: one for "your side", one for "the other side"; neutral parts use `class="box"`. Inside the picture tool use the `c-teal`, `c-purple`, `c-coral`, `c-pink`, `c-gray`, `c-blue`, `c-green`, `c-amber` or `c-red` classes and text classes `th` (title) and `ts` (subtitle). On a standalone page the template defines the same class names.
- Text inside boxes uses `dominant-baseline="central"` at the centre of its line.
- Lines stop at box edges and never cross another box. Connector paths have `fill="none"`.
- Every clickable node: `<g class="node c-…" onclick="sendPrompt('A FOLLOW-UP QUESTION')">`. On a standalone page `sendPrompt` is not defined; the template stubs it.
- In HTML, show any text that came from files or users with `textContent`, never `innerHTML`.

## Recipe 1: animated flow diagram (the "GIF")

Four sources on the left flow into one processor, which feeds a destination and its output. Dots travel along each path. For a three-part layout (A → middle ← B, with an output below the middle), keep the same pieces and move the boxes.

```svg
<svg width="100%" viewBox="0 0 680 310" role="img"><title>TITLE</title><desc>ONE SENTENCE SAYING WHAT FLOWS WHERE</desc>
<defs><marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="context-stroke" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<path id="p1" d="M200 62 C225 62 225 148 250 148" fill="none" stroke="var(--b)" stroke-width="0.8"/>
<path id="p2" d="M200 122 C225 122 225 148 250 148" fill="none" stroke="var(--b)" stroke-width="0.8"/>
<path id="p3" d="M200 182 C225 182 225 148 250 148" fill="none" stroke="var(--b)" stroke-width="0.8"/>
<path id="p4" d="M200 242 C225 242 225 148 250 148" fill="none" stroke="var(--b)" stroke-width="0.8"/>
<path id="p5" d="M420 148 L478 148" fill="none" class="arr" marker-end="url(#arrow)"/>
<path id="p6" d="M565 186 L565 228" fill="none" class="arr" marker-end="url(#arrow)"/>
<g class="node c-teal" onclick="sendPrompt('FOLLOW-UP ABOUT SOURCE 1')"><rect x="30" y="40" width="170" height="44" rx="8" stroke-width="0.5"/><text class="th" x="115" y="62" text-anchor="middle" dominant-baseline="central">SOURCE 1</text></g>
<!-- SOURCE 2..4: same group at y=100, 160, 220; text y=122, 182, 242 -->
<g class="node" onclick="sendPrompt('FOLLOW-UP ABOUT THE PROCESSOR')"><rect class="box" x="250" y="120" width="170" height="56" rx="8" stroke-width="0.5"/><text class="th" x="335" y="139" text-anchor="middle" dominant-baseline="central">PROCESSOR</text><text class="ts" x="335" y="158" text-anchor="middle" dominant-baseline="central">WHAT IT DOES</text></g>
<g class="node c-purple" onclick="sendPrompt('FOLLOW-UP ABOUT THE DESTINATION')"><rect x="480" y="110" width="170" height="76" rx="8" stroke-width="0.5"/><text class="th" x="565" y="138" text-anchor="middle" dominant-baseline="central">DESTINATION</text><text class="ts" x="565" y="158" text-anchor="middle" dominant-baseline="central">WHICH ONE</text></g>
<g class="node c-purple" onclick="sendPrompt('FOLLOW-UP ABOUT THE OUTPUT')"><rect x="480" y="230" width="170" height="56" rx="8" stroke-width="0.5"/><text class="th" x="565" y="249" text-anchor="middle" dominant-baseline="central">OUTPUT</text><text class="ts" x="565" y="268" text-anchor="middle" dominant-baseline="central">WHAT COMES OUT</text></g>
<g fill="#1D9E75">
<circle r="4"><animateMotion dur="2s" repeatCount="indefinite"><mpath href="#p1"/></animateMotion></circle>
<circle r="4"><animateMotion dur="2s" begin="0.5s" repeatCount="indefinite"><mpath href="#p2"/></animateMotion></circle>
<circle r="4"><animateMotion dur="2s" begin="1s" repeatCount="indefinite"><mpath href="#p3"/></animateMotion></circle>
<circle r="4"><animateMotion dur="2s" begin="1.5s" repeatCount="indefinite"><mpath href="#p4"/></animateMotion></circle>
</g>
<circle r="5" fill="#7F77DD"><animateMotion dur="1s" repeatCount="indefinite"><mpath href="#p5"/></animateMotion></circle>
<circle r="5" fill="#7F77DD"><animateMotion dur="1s" begin="0.5s" repeatCount="indefinite"><mpath href="#p6"/></animateMotion></circle>
</svg>
```

Variants:
- A dashed curved path over the top (`d="M120 108 C120 50 560 50 560 108"`, `stroke-dasharray="4 4"`) with a label above it at y=44 shows a side channel such as "data streams".
- A linear cycle: five boxes 110 wide at x=35, 160, 285, 410, 535, short arrows between them, and a line below such as `↻ the next refresh starts it again`. Add a two-item legend when colour means "side".
- Dot colours match the ramp of the box the dot leaves: teal `#1D9E75`, purple `#7F77DD`, gray `#888780`.

## Recipe 2: click-through stepper (story or levels)

Use this for a practical example told over time ("Monday… Wednesday… you press the button… the result appears"), or for levels or options with a badge each.

```html
<h2 class="sr-only">ONE SENTENCE SUMMARY</h2>
<style>.dot{width:10px;height:10px;border-radius:50%;background:var(--border-strong);display:inline-block}.dot.on{background:var(--text-accent)}</style>
<div style="padding:1rem 0">
<div style="display:flex;gap:8px;margin-bottom:14px" id="dots"></div>
<div style="background:var(--surface-2);border:0.5px solid var(--border);border-radius:12px;padding:1rem 1.25rem;min-height:150px">
<div style="display:flex;align-items:center;gap:10px;margin-bottom:8px"><i id="ic" class="ti" style="font-size:22px;color:var(--text-accent)" aria-hidden="true"></i><span id="tt" style="font-size:16px;font-weight:500"></span></div>
<p id="bd" style="font-size:15px;line-height:1.7;color:var(--text-secondary);margin:0"></p>
<div id="tag" style="margin-top:12px;display:inline-block;font-size:12px;padding:4px 12px;border-radius:var(--radius);background:var(--bg-accent);color:var(--text-accent)"></div>
</div>
<div style="display:flex;gap:8px;margin-top:12px"><button id="pv">Back</button><button id="nx">Next</button><button onclick="sendPrompt('A USEFUL FOLLOW-UP')" style="margin-left:auto">FOLLOW-UP LABEL ↗</button></div>
</div>
<script>
const S=[
{i:'ti-git-commit',t:'STEP 1 TITLE',b:'ONE OR TWO SENTENCES.',g:'WHERE THIS SHOWS UP'},
{i:'ti-alert-triangle',t:'STEP 2 TITLE',b:'ONE OR TWO SENTENCES.',g:'WHERE THIS SHOWS UP'},
{i:'ti-refresh',t:'STEP 3 TITLE',b:'ONE OR TWO SENTENCES.',g:'WHERE THIS SHOWS UP'},
{i:'ti-bulb',t:'STEP 4 TITLE',b:'ONE OR TWO SENTENCES.',g:'RESULT'}];
let k=0;const d=document.getElementById('dots');S.forEach(()=>{const e=document.createElement('span');e.className='dot';d.appendChild(e)});
function r(){const s=S[k];document.getElementById('ic').className='ti '+s.i;document.getElementById('tt').textContent=s.t;document.getElementById('bd').textContent=s.b;document.getElementById('tag').textContent=s.g;[...d.children].forEach((e,j)=>e.classList.toggle('on',j===k))}
document.getElementById('nx').onclick=()=>{k=(k+1)%S.length;r()};document.getElementById('pv').onclick=()=>{k=(k+S.length-1)%S.length;r()};r();
</script>
```

For levels instead of steps: render the step list as buttons along the top, give each level a coloured badge (`--bg-success`/`--text-success` for recommended, `--bg-warning` for "later", `--bg-danger` for "avoid"), and add a bar under the card whose width shows "your control" against "its control". Icons are Tabler outline names (`ti-bulb`, `ti-git-pull-request`, `ti-robot`); never `-filled`.

## Recipe 3: bar list (real numbers only)

```html
<h2 class="sr-only">ONE SENTENCE SUMMARY</h2>
<div style="padding:1rem 0;font-size:14px" id="w"></div>
<script>
const D=[['LABEL 1',42.1],['LABEL 2',20.1],['LABEL 3',10.9]];
const MAX=120, UNIT='KB', NOTE='Full bar width = 120 KB limit';
const w=document.getElementById('w');
D.forEach(([n,v])=>{const r=document.createElement('div');r.style.cssText='display:grid;grid-template-columns:130px minmax(0,1fr) 64px;align-items:center;gap:12px;margin-bottom:10px';
const l=document.createElement('span');l.textContent=n;l.style.color='var(--text-secondary)';
const t=document.createElement('div');t.style.cssText='height:18px;background:var(--bg-neutral);border-radius:4px';
const b=document.createElement('div');b.style.cssText='height:100%;border-radius:4px;background:#1D9E75;width:'+Math.min(100,v/MAX*100).toFixed(1)+'%';t.appendChild(b);
const s=document.createElement('span');s.textContent=v.toFixed(1)+' '+UNIT;s.style.textAlign='right';
r.append(l,t,s);w.appendChild(r)});
const f=document.createElement('div');f.style.cssText='font-size:12px;color:var(--text-secondary);margin-top:6px';f.textContent=NOTE;w.appendChild(f);
</script>
```

Sort the bars largest first. `MAX` is a real limit or the largest value; say which in `NOTE`.
