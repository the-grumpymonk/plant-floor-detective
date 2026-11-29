# Plant Floor Detective

Retro DOS-style detective game that teaches industrial (OT) cybersecurity to entry and mid-level learners, including the sales skill of pitching a fix in business terms.

## What it is
- One self-contained file: `index.html` (HTML + CSS + JS, no build step, no dependencies).
- Only external resource: the VT323 Google Font (falls back to a monospace font offline).
- Hosted on GitHub Pages from `main`, root folder: https://the-grumpymonk.github.io/plant-floor-detective/
- `.nojekyll` is intentional; keep it.

## Game structure
- `CASES` array near the top of the script holds all content. Each case has: `id`, `ch` (chapter, default 1), `title`, `site`, `topic`, `lvl`, `brief`, `clues[]` (`name`, `txt`), `steps[]`, `lesson`. Optional: `budget` (max clues that can be opened), `timer` (seconds; overtime costs 30 once).
- Step types (`type` field):
  - default (multiple choice): `q`, `opts[]`, `ans` (index), `why`
  - `pick` (tap the one line that matters): `lines[]`, `ans` (index)
  - `multi` (choose N, then submit): `opts[]`, `ans` (array of indexes)
  - `order` (tap steps first to last): `items[]` in the CORRECT order, `mix[]` = display order (a permutation of item indexes)
  - Optional `pen` overrides the wrong-answer penalty. Defaults: 20 / 15 / 10 / 10 by step position; wrong tap in `order` costs 5.
- Scoring: each case starts at 100. First 2 clues free, then -5 each.
- Chapters: Chapter 2 unlocks when the Chapter 1 boss (`voice`) has a saved score. A boss (`lvl:'Boss'`) unlocks after 3 solves in its own chapter.
- Best scores are saved in localStorage under `pfd-best` (wrapped in try/catch).
- Screens: boot, menu, help, case, stage, done. `render()` dispatches on `S.screen`.

## Content rules
- Scenarios, companies and people are fictional. Do not use any real company's branding or imply a real company made the game.
- Keep facts accurate (Modbus, Purdue model, IEC 62443, NIST CSF / SP 800-82, IT vs OT priorities).
- In multiple-choice steps, the correct answer must NOT be the longest option, and its position (A–D) should vary between steps. Check after any content edit:
  ```
  node -e "const s=require('fs').readFileSync('index.html','utf8');const C=eval(s.match(/const CASES=(\[[\s\S]*?\n\]);/)[1]);C.forEach((c,i)=>c.steps.forEach(t=>{if(t.type)return;const l=t.opts.map(o=>o.length);if(l[t.ans]===Math.max(...l))console.log('LONGEST:',i+1,t.k)}))"
  ```
- Every Pitch step should include one jargon-heavy distractor; the correct pitch talks business outcomes (uptime, safety, compliance).
- Objection steps: the correct answer agrees with what's true, then points to the evidence. Distractors overclaim, scare, use fake statistics, or attack the customer's team.

## Design rules
- 16-color VGA palette (DOS blue #0000aa, cyan #00aaaa, gray #aaaaaa, yellow #ffff55), VT323 font, double-line windows, F-key status bar.
- Must work on phones (people play it on their phones): tap-first, keyboard hints hidden on touch (`.kb` class), viewer shows above the evidence list under 760px, no horizontal scrolling at 360px wide.

## Privacy (public repo)
- Never commit personal information or personal context about the owner or anyone they know: no real names, locations, employers, job plans, family members, or why the project exists for them. Keep commit messages, code comments and docs strictly about the project.
- Before every push, scan the diff for anything personal and remove it.

## Before pushing
0. Privacy scan of the diff (see above).
1. Syntax check: extract the last `<script>` and run `node --check` on it.
2. Run the "longest answer" check above.
3. Open `index.html` in a browser at phone width (390px) and click through one full case.
4. Commit and push to `main`; GitHub Pages redeploys in 1–2 minutes.

## Ideas backlog
- Chapter 3: senior-level cases (e.g., supply-chain compromise, safety instrumented systems, compliance audits).
- More cases per topic.
