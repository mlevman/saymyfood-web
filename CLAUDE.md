# saymyfood-web — permanent rules

The SayMyFood marketing site plus the Apple Fight game under `test/alpha/game/`.
These rules hold for every session.

## What this repository is

A plain static site, served by GitHub Pages exactly as on disk. No build step,
bundler, transpiler or framework.

- **Never** add dependencies, `package.json`, `node_modules`, build tooling or CDN
  imports. The one exception, `auth/callback/index.html` importing the Supabase
  client from a CDN, is not to be extended.

## Cache busting: one hand-bumped number

Every local stylesheet and script reference carries one site-wide marker, today
`?v=4`. **Bump it on every deploy that changes a `.css` or `.js` file**, on every
page at once (find-and-replace `?v=N"`). Pages: `index.html`, `privacy.html`,
`terms.html`, `delete-account.html`, `auth/callback/index.html`,
`test/alpha/index.html`, `test/alpha/game/index.html`. A new page or reference gets
the current number. No hashes, no tooling.

## Working rules

- **After every edit to a `.js` file, run `node --check <file>`** and quote the
  result. No test framework exists, and none should be created.
- **Commit per logical unit**, staging with `git add <file>`. Never `git add .`.
- **`git push`, every `eas` command, `expo publish` and any build or deploy
  command are the owner's, forbidden to the agent.**
- **Never write to Supabase**: no SQL, RLS or schema edits.

## Four languages, always

Every user-facing string exists in **en, ru, es, pt** (pt-BR); one string means four
entries, ru/es/pt marked `owner will proofread`. A missing key renders as the key
name, never empty. The language is shared site-wide via localStorage `smf_lang`.

## Legal pages

- `privacy.html` and `terms.html` are copied **word for word** from the app
  repository's `docs/legal/LEGAL_TEXT_2026-10-02.md`, in all four languages. Prove it
  mechanically (strip tags, normalise, compare), not by eye. Never a draft or
  "not reviewed" notice.
- `delete-account.html` must not contradict the policy's section on deleting the
  account.
- A legal text change goes live on the site at the same moment as the app update;
  the owner pushes both.

## Public pages are read by store reviewers

The store listings link here. No public page may say draft, beta, test period or
promo code, or name a price. The roadmap must not list as planned what the app
already has.

## Tester signup is closed

Since 2026-11-06 `test/alpha/index.html` links to Google Play; the site no longer
calls `request_tester_access`.

## The two Supabase projects

| Project ref | What lives there | Who on the site uses it |
| --- | --- | --- |
| `rdzpmomnzacmfortgqad` | `apple_scores` and the `submit_score` RPC — scores only | `test/alpha/game/board.js`, the leaderboard, read and write |
| `dwbytualmguxxtceywtg` (production app) | real user data | only `auth/callback/index.html`, for email confirmation and password recovery |

Both publishable keys are in the source on purpose; row-level security protects
the data. Treat the app project with care.

## Task file and journal

- The task file is **`prompt-web.md`** (gitignored, never committed). NutrientAI
  has its own `prompt.md`; the names differ on purpose, since a task was once run
  in the wrong project.
- The journal **`RUN_LOG.md`** (gitignored) is appended to, never overwritten. Each
  numbered block records what was done, files, proof, short commit hash; a skipped
  block says why.
- A finished run ends `RUN_LOG.md` with the exact line
  `RUN_STATUS: ALL_BLOCKS_COMPLETE`.

## Launching an unattended run

    powershell -ExecutionPolicy Bypass -File .\run_night_web.ps1

It archives the previous `RUN_LOG.md` into `night_logs/`, runs a preflight call,
then feeds `prompt-web.md` to `claude --dangerously-skip-permissions`, retrying
with `--continue` until the completion marker appears.
