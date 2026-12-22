# nxt-minigames

Hacking minigame suite: NUI minigames started by other scripts, with server-checked results and a staff viewer.

<!-- nxt:shared -->
Read `WORKING.md` in the private repo `Jakobe93/nxt-md` before any work (attach it read-only).
Read `THEME.md` and `ui/` there before any UI, and `CONTRACTS.md` before you add, change, remove
or call an export, event or callback.

If it cannot be attached, say so and hold to these: no production UI code before an approved
mockup; build only what was asked; change only this repo; push only when Jakobe says so ("build it"
counts), or for a bug fix.

Before a merge, run `python3 .github/nxt/nxt_check.py all`.

This block and `.github/nxt/` come from `nxt-md`. Change them there, not here.
<!-- /nxt:shared -->

## This repo

- Resource name in game: `nxt-minigames`
- Version lives in `fxmanifest.lua`.
- UI: `web/index.html`, plain HTML/CSS/JS with no build step.
- Developer reference to keep current: `docs/reference.html`.
