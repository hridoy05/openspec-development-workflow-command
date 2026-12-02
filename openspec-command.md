# OpenSpec + OpenCode: Command Cheat Sheet

Commands only, each with **what changes after you run it**. For the full explanation, see `01-openspec-workflow-guide.md`.

> Exact output can vary slightly by OpenSpec/OpenCode version and profile. Always check your autocomplete.

---

## 1. Setup (terminal)

| Command | What changes after running it |
| --- | --- |
| `mkdir feedback-management-system` | A new empty project folder is created. |
| `cd feedback-management-system` | Your terminal moves into that folder. Nothing on disk changes. |
| `opencode` | OpenCode starts in the project root, so the Agent can see the whole project. No files change. |
| `openspec init --scope project --tools opencode` | Creates the `openspec/` folder with `specs/`, `changes/`, and `config.yaml`in local. It also adds the slash commands/skills for your AI tool (OpenCode). |
| `openspec config profile` | Opens an interactive selection. Your workflow profile setting changes (enable the Expanded workflow). No project files are created yet. |
| `openspec update` | Refreshes the slash commands/skills in your project to match the selected profile. After this, `new`, `continue`, `verify` etc. show up in autocomplete. |

---

## 2. Slash commands (OpenCode chat)

| Command | What changes after running it |
| --- | --- |
| `/openspec-explore` | Starts discovery mode. **No files are created**, no Change, no code. It is discussion only. |
| `/openspec-new-change` | Creates `openspec/changes/<change-name>/` with a `.openspec.yaml` file. **No proposal, specs, design, or tasks yet.** |
| `/openspec-continue-change` (1st run) | Creates `proposal.md` inside the Change folder. |
| `/openspec-continue-change` (2nd run) | Creates `specs/<capability>/spec.md` (delta specs: ADDED / MODIFIED / REMOVED). |
| `/openspec-continue-change` (3rd run) | Creates `design.md`. |
| `/openspec-continue-change` (4th run) | Creates `tasks.md` (the implementation checklist). Needs both specs and design first. |
| `/openspec-apply-change` | **Your application code changes**: source files, migrations, and tests are written. `tasks.md` checkboxes go from `[ ]` to `[x]` as tasks finish. |
| `/openspec-verify-change` | Produces a verification report (mismatches, incomplete tasks, issues). It does not archive anything. Code changes only if you ask for fixes afterward. |
| `/openspec-archive-change` | Moves the Change to `openspec/changes/archive/`. Approved delta specs are merged into `openspec/specs/`, which becomes the new source of truth. |

Each `continue` run creates one artifact. Check the dependency status, since specs and design can come in either order after the proposal.

---

## 3. Per-feature cycle

```text
/openspec-new-change         # change folder created
/openspec-continue-change    # proposal.md created
/openspec-continue-change    # spec.md created
/openspec-continue-change    # design.md created
/openspec-continue-change    # tasks.md created
/openspec-apply-change       # code + tests written, tasks ticked
/openspec-verify-change      # report generated
/openspec-archive-change     # change archived, specs synced
```

---

## 4. App initialization (example, adapt to your stack)

| Command | What changes after running it |
| --- | --- |
| `npx create-next-app@latest . --typescript --tailwind --eslint --app` | Creates the Next.js project files in the current folder: `package.json`, `app/`, TypeScript, Tailwind, and ESLint config. |
| `npm install prisma @prisma/client zod` | Adds the packages to `package.json` and `node_modules/`, and updates the lock file. |
| `npx prisma init` | Creates the `prisma/` folder with `schema.prisma` and a `.env` file containing a `DATABASE_URL` placeholder. |

---

## 5. Manual checks (only scripts that exist in your package.json)

| Command | What changes after running it |
| --- | --- |
| `npm run lint` | Reports code style problems. Files change only if the script uses auto-fix. |
| `npm run typecheck` | Reports TypeScript errors. No files change. |
| `npm test` | Runs the tests and reports pass/fail. No files change. |
| `npm run build` | Creates the production build output (for example the `.next/` folder). Reports build errors. |

---

## 6. Git

| Command | What changes after running it |
| --- | --- |
| `git init` | Creates a `.git/` folder, so the project becomes a Git repository. |
| `git add .` | Stages all changed and new files for the next commit. |
| `git commit -m "chore: initialize project foundation"` | Saves the staged files as a commit (the foundation snapshot). |
| `git checkout -b feat/add-feedback-submission` | Creates and switches to a new branch for this feature. |
| `git commit -m "feat: add feedback submission"` | Saves the feature code and its OpenSpec files together as one commit. |
