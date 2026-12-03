# AGENTS.md: start here (Codex and other coding agents)

This repo is Iggy's portfolio site (https://iggyscreation.com). Claude and Codex both work on it.

## Read these first, every session

1. `CLAUDE.md`: all decisions so far (design, content rules, workflow). It applies to every agent, not only Claude.
2. `handoff.md`: latest status, open PRs, questions still waiting for the owner, cover links.
3. `HOW-TO.md`: the owner's own editing guide (Thai). Keep it in sync when something the owner edits changes.

If anything here disagrees with `CLAUDE.md`, follow `CLAUDE.md`.

## The rules that matter most

- **The owner is not a developer.** Reply in plain Thai, no jargon, tables for options, clear next steps at the end.
- **One agent at a time.** Before starting, list open PRs (`gh api repos/IggyKiminoto/Iggy-Portfolio/pulls`) and remote branches. If another agent's PR is open, don't redo its work: tell the owner which PR to merge or close first. (PRs #13 and #15 once edited the same lines and one had to be thrown away.)
- **One PR per round of feedback.** The owner checks the Cloudflare preview, then merges. Don't push to `main`.
- **Never invent facts.** No made-up numbers, clients, views or results. Unknowns stay `""` with `// TODO`. Notion items marked "รอยืนยัน" stay off the site.
- **Content lives in `public/content.js`.** No build step: plain HTML, CSS and JS in `public/`.
- **Test before you push:** serve `public/` locally, check desktop 1440×900 and mobile 390×844 for errors and look at screenshots; `node --check public/app.js` after JS edits; open `/2_chkz.html` to see content problems.
- **Update `CLAUDE.md`, `HOW-TO.md` and `handoff.md`** in the same PR when a decision or an editing step changes, so the next agent (Claude or Codex) starts from the same picture.
