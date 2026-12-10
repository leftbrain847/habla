# habla

Public A2→B1 Spanish practice app plus Valeria, a conversation partner.
- `app/index.html`: the public app, one self-contained file. It is published by the index repo's homepage build (`showcase:` entry `habla`, copied to leftbrain847.github.io/habla/ once merged to main). Don't turn on GitHub Pages for this repo: it would take over that same path. Config in `HABLA_CFG`. Storage keys start with `es_` (kept from the app's earlier life, so old backups restore).
- `valeria/valeria.html`: runs only as a claude.ai artifact (it calls Claude on the visitor's plan). Published at the URL in `HABLA_CFG.valeriaUrl`; republish that same artifact after changing the file. Config in `VCFG` and `MODES`.
- `desktop/`: the earlier Windows/Edge version. **Frozen**: security fixes only, no features.
- Test: `npm test` (offline).

Decisions already made:
- The app never makes network requests; its CSP sets `connect-src 'none'`. Only the Valeria handoff link leaves the page.
- Valeria → app data travels only in the `#import=` fragment of a link the learner taps. The app validates and caps it, shows it, and adds it only on the learner's tap. Treat it as untrusted input; everything rendered from it goes through `esc()`.
- Grammar rows (`A2` in the app, `ROWS` in Valeria) share ids; the tests fail if they drift.
- Security invariants for `desktop/`: the server binds 127.0.0.1 only and checks Host and Origin; Claude Code runs with no tools and `--safe-mode`; model and level are allowlisted before they reach the command line. Keep all three.

## Working rules for agents (shared across J's repos)

- **Public-safe by default.** Write everything as if this repo will be public tomorrow. No secrets or real personal data in code, config or history (keys go in env vars and GitHub secrets). No security through hidden code: anything that would be unsafe if the repo went public is a bug, so flag it.
- **PRs, never pushes to `main`.** Every change goes through a pull request. Claude merges it once CI is green and, for high-risk PRs, an independent review has passed; J gets a short summary instead of a review queue. Hold a PR for J only when it needs a decision or a look CI can't give (visuals, money, anything irreversible).
- **Every PR opens with a risk tier and a 60-second check.** First line: `Risk: low | medium | high`. Then what could break, the exact lines worth reading, and `Checks touched:` none, or which checks, tests or workflows changed and why. If the session hit dead ends, CI retries or a long detour, add one line: `Rough edges: <what failed, what took longest>`.
- **High risk = these paths, or anything that publishes or touches auth:** `.github/`, any change that weakens, removes or reconfigures an existing check, test or scanner (thresholds, allowlists, skip lists), secrets and tokens, auth and host code, `wrangler.toml` or other deploy config, anything that makes something public. High-risk PRs get an independent review (a fresh agent that hasn't seen the work) before they merge.
- **Checks are never gamed.** When a check, test, scanner or safety guard fails or blocks you, fix the real cause, or stop and tell J in plain English what failed, what you tried and what you would do next. Conceal nothing: leaving something out is lying by omission, and lying is never an option. Never make it pass any other way: no editing output, code or data so it stops matching what the check looks for (splitting or encoding strings included); no changing its thresholds, allowlists, skip lists or config; no skip, ignore or disable markers (`.skip`, `ts-ignore`, `eslint-disable`, `|| true`, `continue-on-error`); no deleting or weakening tests; no re-running until a flaky check passes; and no other route after a safety denial. A check changes only in its own PR, marked high risk, with J's OK. If a check looks wrong, say so and leave it alone.
- **No generated files in PRs.** Outputs that a workflow rebuilds stay out of PRs, so they can't collide with that workflow.
- **Small PRs.** One purpose each. Split anything J can't check from a phone in about a minute.
- **Check before explaining.** Read the log, run the test, open the file. A guess is labeled as a guess.
- **Include a ready-to-paste Claude Code prompt** in each PR, as the alternative to merging.
- **Use the skills, and say so.** Open, review and merge every PR with the ship-pr skill; homepage and tile changes use the homepage skill; one change across many repos uses fleet-sweep. Whenever a skill runs, tell J in one line ("Using skill: ship-pr") and add `Skill: <name>` to the PR body, so J sees which skills run.
