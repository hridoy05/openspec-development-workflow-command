# OpenSpec + OpenCode: A–Z Workflow Guide

> Commands cheat sheet: `02-openspec-commands-and-prompts.md`
> Prompts appear **only** where OpenSpec has no command of its own: the project foundation (AGENTS.md + design system + feature list + OpenSpec config context), alignment with the codebase, and design references. Everywhere else you just run the OpenSpec command.

## 1. Purpose

Do not tell the AI Agent to "build the whole application." First explore the project and list all features, create the project-wide rules and docs, then build features one by one through small OpenSpec **Changes**.

**Core principles**

- Understand before implementing
- Document project-wide decisions
- Plan one feature at a time
- Review before implementation
- Implement incrementally
- Verify before archiving

---

## Workflow at a glance

```text
SETUP → EXPLORE (list all features) → FOUNDATION (AGENTS.md + design system + feature list + OpenSpec context) → APP INIT → DESIGN SYSTEM
      → [ NEW CHANGE → PROPOSAL → SPECS → DESIGN → TASKS
          → REVIEW → APPLY → VERIFY → ARCHIVE ]  ← repeat feature by feature
```

---

## Context Engineering (applies to every phase)

1. **Files over chat.** Explore decisions live only in the conversation, so the foundation step saves them into `AGENTS.md`, the design system doc, the feature list, and the OpenSpec `config.yaml` context.
2. **Source-of-truth order.** `AGENTS.md` > `docs/design-system/` > `openspec/specs/` > current Change artifacts > chat. Conflicts must be reported, not resolved silently.
3. **Never assume.** Unknown means `TBD`, then ask.
4. **One job per step.** Do not move to the next artifact before reviewing the current one.
5. **Keep `AGENTS.md` short.** It loads every session, so link to docs instead of copying them.

---

## PHASE 0 — Project Setup

| Step | Action | Why |
| --- | --- | --- |
| 1 | Create the project directory and run `opencode` from it | The Agent gets the full codebase and documentation context |
| 2 | `openspec init` | Creates the structure that tracks requirements, changes, and plans separately |
| 3 | `openspec config profile` → enable the Expanded workflow → `openspec update` | `new` + `continue` lets you create and review one artifact at a time |

**OpenSpec structure**

```text
openspec/
├── specs/        # Source of truth for current system behavior
├── changes/      # In-progress or proposed feature changes
└── config.yaml   # Project-specific context and instructions
```

It is fine if `specs/` is empty at the start.

**Slash commands you need:** Explore, New, Continue, Apply, Verify, Archive

---

## PHASE 1 — Product Discovery (Explore)

### Step 4 — Run Explore

Command: `/openspec-explore`

Discuss the product with the Agent: users, user journeys, **the complete feature list**, business rules, requirements, stack, architecture, database, API, UI/UX, security.

- No files, Changes, or code are created in this phase.
- The goal is to list **all features** here. Later, each feature becomes its own Change.

**Where to set the tech stack**

There is no separate file or setting for the tech stack. You decide it here, in the Explore conversation.

- Tell the Agent your preference, for example: "I want Next.js, Prisma, and PostgreSQL."
- If you are unsure, say: "Undecided. Recommend options with trade-offs," and choose together.
- State the final choice clearly, for example: "Confirmed: Next.js + Prisma + PostgreSQL," so it is not left vague.
- In Step 6 the Agent saves the confirmed stack into `AGENTS.md`. From then on, `AGENTS.md` is where the stack is recorded.
- Step 7 is where you check that `AGENTS.md` has the stack you agreed and nothing the Agent chose on its own.
- If you change the stack later, edit `AGENTS.md` (or ask the Agent to update it).

### Step 5 — Check the Explore conversation

OpenSpec does not save the Explore conversation into files. Before moving on, make sure the conversation contains:

- [ ] The complete feature list (MVP and future)
- [ ] Target users and roles
- [ ] Business rules
- [ ] Agreed technology stack (stated clearly as confirmed) and architecture decisions
- [ ] Unresolved decisions (marked TBD)

Stay in the same conversation and go straight to Step 6.

---

## PHASE 2 — Project Foundation (AGENTS.md + design system + feature list + OpenSpec context)

### Step 6 — Create AGENTS.md, the design system doc, the feature list, and the OpenSpec context

OpenSpec has no command for this, so use this prompt right after Explore, in the same conversation. The Agent turns the Explore decisions into permanent files.

```text
Read our Explore conversation and use it as the source of truth.

Create or update the following four files.

1. AGENTS.md
Permanent instructions for AI coding agents working in this repository. Include:
- Project overview and technology stack
- Coding and naming conventions
- Folder structure and module boundaries
- Architecture rules
- API and database conventions
- Validation and error handling
- Authentication and security guidelines
- Testing and Git conventions
- OpenSpec workflow instructions
- "Agent Working Rules" (see below)
Keep this file concise.

2. docs/design-system/README.md
Initial design-system documentation:
- Color palette
- Typography
- Spacing and layout principles
- Responsive breakpoints
- Component guidelines
- Accessibility and interaction conventions
If visual design decisions are not available, mark them as TBD.

3. openspec/config.yaml
This file currently has no project context. Review it and add a concise `context:` section so every future OpenSpec Change (proposal, specs, design, tasks) knows the project. Include:
- What the project is (one or two sentences)
- Technology stack
- Key conventions (naming, folder structure, API and database style, testing)
- A pointer: "Follow AGENTS.md and docs/design-system/README.md"
Keep it short and link to AGENTS.md instead of copying it. Do not remove or change any existing keys in the file.

4. docs/feature-list.md
The complete feature list from Explore, ordered by dependency, so each row can be used directly as the name for /openspec-new-change. For each feature give:
- Number
- Change name (kebab-case, for example add-feedback-submission)
- One-line scope
- Dependencies on other Changes
- Type (MVP or future)
- Status (planned)
Only include features we agreed in Explore. One independently deliverable feature per row. Do not write detailed requirements here; those will be written later in the OpenSpec specs.

Agent Working Rules (put these inside AGENTS.md):
- Source of truth order: AGENTS.md > docs/design-system/ > openspec/specs/ > current Change artifacts > chat.
- If two sources conflict, stop and report the conflict. Do not pick one silently.
- Never invent requirements, technologies, or architecture. Mark unknowns as TBD and ask.
- Stay inside the current Change scope. Report out-of-scope needs instead of implementing them.
- Stop and wait for approval when a step is finished.

Important rules:
- Use only what we agreed in the Explore conversation.
- Do not invent requirements or technical decisions. Mark undecided items as TBD.
- Do not create any other files.
- Do not create an OpenSpec Change.
- Do not create proposal.md, spec.md, design.md, or tasks.md.
- Do not implement application features.

After creating the files, summarize what each file contains.

Wait for my review and approval.
```

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Persistent instructions for the Agent (stack, conventions, rules) |
| `docs/design-system/README.md` | Colors, typography, spacing, components, accessibility |
| `docs/feature-list.md` | Ordered list of features, each with a ready-to-use Change name |
| `openspec/config.yaml` | Project context that OpenSpec adds to every Change artifact |

**Why config.yaml?** OpenSpec reads the `context:` in `config.yaml` when it creates each artifact (proposal, specs, design, tasks). A fresh `config.yaml` has no project context, so without this step the artifacts are created without knowing your project. `AGENTS.md` is for the coding Agent; `config.yaml` is OpenSpec's own context. Keep the context short and link to `AGENTS.md` instead of duplicating it.

Example `docs/feature-list.md`:

```markdown
| # | Change name | Scope | Depends on | Type | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | add-feedback-submission | Public form: title, description, category, optional email | none | MVP | planned |
| 2 | add-admin-authentication | Admin login | none | MVP | planned |
| 3 | add-admin-feedback-list | Admin sees all feedback | 1, 2 | MVP | planned |
```

Example `config.yaml` context:

```yaml
context: |
  Mini Feedback Management System. Visitors submit feedback; an admin reviews it.
  Stack: Next.js (App Router), TypeScript, Tailwind, Prisma, Zod.
  Conventions: see AGENTS.md. Design rules: see docs/design-system/README.md.
```

### Step 7 — Review and approve the foundation

Review all four files before moving forward.

- [ ] Does `AGENTS.md` contain the correct development rules?
- [ ] Does it follow the technology stack we agreed in Explore?
- [ ] Are any assumptions presented as confirmed decisions?
- [ ] Is anything invented that we never discussed?
- [ ] Is the architecture unnecessarily complex?
- [ ] Is the design system doc consistent with `AGENTS.md`?
- [ ] Does `openspec/config.yaml` now have a `context:` with the project, the stack, and a pointer to `AGENTS.md`?
- [ ] Did the Agent keep the existing keys in `config.yaml` unchanged?
- [ ] Does `docs/feature-list.md` contain every feature from Explore, in dependency order, with kebab-case Change names?
- [ ] Is each feature small enough to be one independently deliverable Change?

Ask the Agent to correct any mistakes, then approve.

**Why?** These files are the shared project context for every future OpenSpec Change. A mistake here spreads into every feature.

### Step 8 — Initialize the application

Example (follow the stack you confirmed in Explore and recorded in `AGENTS.md`):

```bash
npx create-next-app@latest . --typescript --tailwind --eslint --app
npm install prisma @prisma/client zod
npx prisma init
```

Project Foundation is documentation and rules. Application initialization is creating the actual codebase. They are separate tasks.

### Step 9 — Align AGENTS.md and config.yaml with the actual codebase

OpenSpec has no command for this either.

```text
Review the actual project structure and compare it with:

- AGENTS.md
- docs/design-system/README.md
- openspec/config.yaml (the context section)

Update them only where necessary to reflect the actual initialized codebase.

Do not change approved architectural decisions without discussing them.

Do not implement any product features.
```

---

## PHASE 3 — Design System Integration

### Step 10 — Add visual design references

If you have Figma files, Dribbble screenshots, or other UI references, add them to the project:

```text
docs/
└── design-system/
    ├── README.md
    ├── references/
    │   ├── dashboard.png
    │   ├── feedback-list.png
    │   └── feedback-details.png
    └── tokens/
        └── design-tokens.md
```

```text
Review the visual design references provided in:

docs/design-system/references/

Analyze:
- Colors and typography
- Spacing and layout
- Navigation patterns
- Reusable UI components
- Forms, tables, and data presentation
- Responsive behavior
- Accessibility

Update docs/design-system/README.md and docs/design-system/tokens/design-tokens.md with the confirmed design rules.

Do not implement any UI yet.

If a design decision cannot be determined from the references, mark it as TBD and ask me before making assumptions.
```

Review the updated design documentation and confirm that it reflects the intended visual direction.

**Why?** Project-level design rules live here, and later UI implementation follows them. A feature's technical design lives in that Change's own `design.md`.

---

## PHASE 4 — Feature-by-Feature OpenSpec Changes

The feature list was created in Explore and saved in `docs/feature-list.md`. Take the features from that file, one by one, and use the **Change name** column as the name when you run `/openspec-new-change`. Work in dependency order. Each feature is one Change.

**Example Change names:** `add-user-authentication`, `add-feedback-submission`, `add-admin-feedback-list`, `add-feedback-status`, `add-feedback-filtering`, `add-feedback-analytics`

No extra prompts are needed here. Run the OpenSpec command and review the result.

| Step | Command | Output | What to review |
| --- | --- | --- | --- |
| 11 | `/openspec-new-change` | Change scaffold | Is the scope small and specific (one feature)? |
| 12 | `/openspec-continue-change` | `proposal.md` | Purpose, scope, out of scope, missing requirements |
| 13 | `/openspec-continue-change` | `specs/<capability>/spec.md` | Is every requirement **testable**? |
| 14 | `/openspec-continue-change` | `design.md` | Consistent with the architecture and the specs? |
| 15 | `/openspec-continue-change` | `tasks.md` | Tasks are specific, dependencies correct, testing included |

- **Proposal** = what we build and why
- **Specs** = exactly how the system should behave (ADDED / MODIFIED / REMOVED, scenarios, edge cases)
- **Design** = how it will be implemented
- **Tasks** = a small implementation checklist

> **Important:** After the Proposal, both Specs and Design can become ready. OpenSpec can create either one first based on dependencies. Tasks require both. Always check the dependency status before proceeding.

---

## PHASE 5 — Review and Implementation

| Step | Command | What happens |
| --- | --- | --- |
| 16 | (review) | Read all artifacts together before any coding |
| 17 | `/openspec-apply-change` | Code and tests are written, tasks.md is ticked |
| 18 | `/openspec-verify-change` | Code is compared against the artifacts |
| 19 | `/openspec-archive-change` | Delta specs sync into `openspec/specs/`, Change is archived |

**Step 16 — Review all artifacts before coding**

```text
openspec/changes/<change-name>/
├── .openspec.yaml
├── proposal.md
├── specs/<capability>/spec.md
├── design.md
└── tasks.md
```

Check: proposal and specs agree, business rules are covered, design matches specs, tasks are complete, architecture and design system are followed, security and edge cases are covered. Fixing planning mistakes during implementation costs much more.

**Step 18 — After verify**, run manually (only the scripts that exist in your `package.json`): lint, typecheck, test, build.

**Step 19 — Before archiving, confirm**

- [ ] Implementation complete
- [ ] Tasks complete
- [ ] Verification reviewed
- [ ] Delta specs approved
- [ ] No critical issue remains

After archiving, mark the feature as `done` in the Status column of `docs/feature-list.md`.

---

## PHASE 6 — Repeat for Every Feature

### Step 20 — Start the next Change

Take the next feature from the list and repeat Steps 11–19:

1. New Change → 2. Proposal → 3. Review → 4. Specs → 5. Review → 6. Design → 7. Review → 8. Tasks → 9. Review → 10. Apply → 11. Test → 12. Verify → 13. Archive

For each new Change, check the existing `openspec/specs/` first, avoid duplicating requirements, and identify dependencies on earlier Changes.

---

## PHASE 7 — Team Collaboration

| Developer | Responsibility |
| --- | --- |
| Team Lead | Architecture, shared contracts, approval, PR review |
| Developer A | Feedback Submission |
| Developer B | Admin Feedback List |
| Team Lead / Developer A | Feedback Status |

**Team rules**

1. Every Change has exactly one owner.
2. Agree on the shared database model first.
3. Agree on the API request/response contracts first.
4. One person's Change must not overwrite another's implementation.
5. Use a separate branch per feature.
6. Keep the Change folder and the code in the same PR.
7. Hold a team review before merging.
8. Archive the Change after merging.

Branch examples: `feat/add-feedback-submission`, `feat/add-admin-feedback-list`

Merge conflicts can happen when several developers edit the same shared files, so settle ownership and shared contracts early.

---

## PHASE 8 — Git

### Step 21 — Commit the foundation

```bash
git init
git add .
git commit -m "chore: initialize project foundation"
```

### Step 22 — Commit each Change

Commit implementation and OpenSpec documents together.

```bash
git add .
git commit -m "feat: add feedback submission"
```

---

## PHASE 9 — When Should You Create an OpenSpec Change?

| Work type | Change? |
| --- | --- |
| New business feature | Yes |
| New API behavior | Yes |
| Database behavior change | Yes |
| Authentication feature | Yes |
| Major architectural change | Usually yes |
| Internal refactoring (same behavior) | Optional |
| Documentation typo | No |
| Simple formatting change | No |
| Minor UI styling adjustment | Usually no |
| Test-only improvement | Usually no |

If user-visible or system behavior does not change, specs may not be needed. The default schema offers `skip_specs: true`, but use it only where appropriate.

---

## Example Walkthrough: Mini Feedback Management System

A small app where visitors submit feedback and an admin reviews it. The stack (Next.js, Prisma, Zod) is only an example; use whatever you approve in Explore.

### Step A — Setup

```bash
mkdir feedback-management-system
cd feedback-management-system
opencode
```

```bash
openspec init
openspec config profile
openspec update
```

Result: `openspec/` folder exists, and the six slash commands show up in autocomplete.

### Step B — Explore

Command: `/openspec-explore`

Tell the Agent your idea, for example: "A simple web app where visitors submit feedback and an admin reviews and tracks it." Discuss until the full feature list is agreed. Example outcome:

| # | Feature | Type |
| --- | --- | --- |
| 1 | Submit feedback (title, description, category, optional email) | MVP |
| 2 | Admin login | MVP |
| 3 | Admin feedback list | MVP |
| 4 | Feedback status (New, In Review, Resolved) | MVP |
| 5 | Filter by category and status | MVP |
| 6 | Analytics dashboard | Future |

Categories: Bug, Feature Request, General Feedback. Nothing is created on disk yet.

### Step C — Foundation (same conversation)

Run the Step 6 prompt. Result:

```text
feedback-management-system/
├── AGENTS.md
├── docs/
│   ├── feature-list.md
│   └── design-system/
│       └── README.md
└── openspec/
    └── config.yaml      (project context added)
```

Review all four files, fix mistakes, and approve (Step 7).

### Step D — Initialize the app

```bash
npx create-next-app@latest . --typescript --tailwind --eslint --app
npm install prisma @prisma/client zod
npx prisma init
```

Then run the Step 9 prompt so `AGENTS.md` matches the real project structure.

### Step E — Design references (optional)

Add screenshots to `docs/design-system/references/` (for example `feedback-form.png`, `admin-list.png`), then run the Step 10 prompt. Result: `docs/design-system/README.md` and `tokens/design-tokens.md` updated.

### Step F — Change order

Take the features one by one from `docs/feature-list.md`, in dependency order. The Change name column is what you type for `/openspec-new-change`:

| Order | Change name | Depends on |
| --- | --- | --- |
| 1 | `add-feedback-submission` | none |
| 2 | `add-admin-authentication` | none |
| 3 | `add-admin-feedback-list` | 1, 2 |
| 4 | `add-feedback-status` | 3 |
| 5 | `add-feedback-filtering` | 3, 4 |
| 6 | `add-feedback-analytics` (future) | 3, 4 |

### Step G — Change 1: `add-feedback-submission`

```text
/openspec-new-change         → name it: add-feedback-submission
/openspec-continue-change    → proposal.md
/openspec-continue-change    → specs/feedback-submission/spec.md
/openspec-continue-change    → design.md
/openspec-continue-change    → tasks.md
```

Review each file before the next command. What to expect:

- **proposal.md:** why visitors need a form, scope (form + API + storage), out of scope (admin pages, filtering, analytics).
- **spec.md** (sample):

```markdown
### Requirement: Submit feedback
The system SHALL let a visitor submit feedback with a title, description, and category.

#### Scenario: Valid submission
- WHEN a visitor submits a title, description, and a valid category
- THEN the system stores the feedback and shows a success message

#### Scenario: Missing title
- WHEN a visitor submits the form without a title
- THEN the system rejects it and shows a validation error
```

- **design.md:** form component, `POST /api/feedback`, Zod validation, Prisma `Feedback` model, error handling.
- **tasks.md** (sample):

```markdown
## 1. Database
- [ ] Create Feedback model
- [ ] Add migration

## 2. Backend
- [ ] Create POST /api/feedback
- [ ] Add Zod validation

## 3. Frontend
- [ ] Build feedback form
- [ ] Add loading and error states

## 4. Testing
- [ ] Test valid submission
- [ ] Test missing title
```

Then:

```text
/openspec-apply-change       → code, migration, and tests written; tasks ticked
/openspec-verify-change      → report: requirements vs code
/openspec-archive-change     → specs synced, Change archived
```

Run `npm run lint`, `npm run typecheck`, `npm test`, and `npm run build` before archiving. Result after archive:

```text
openspec/
├── specs/
│   └── feedback-submission/spec.md
└── changes/
    └── archive/
        └── <date>-add-feedback-submission/
```

Commit:

```bash
git add .
git commit -m "feat: add feedback submission"
```

### Step H — Repeat

Start Change 2 with `/openspec-new-change` (`add-admin-authentication`) and repeat Step G. Continue until every feature in the list is done.

---

## Final Checklist

**Before starting development**

- [ ] Project directory created
- [ ] OpenSpec initialized
- [ ] Expanded workflow enabled
- [ ] Explore completed (full feature list captured)
- [ ] AGENTS.md created
- [ ] OpenSpec `config.yaml` has project context
- [ ] `docs/feature-list.md` created and approved
- [ ] Design-system doc created
- [ ] Foundation reviewed and approved
- [ ] Application initialized
- [ ] AGENTS.md and config.yaml aligned with codebase

**For every feature**

- [ ] Change created
- [ ] Proposal reviewed
- [ ] Specs reviewed
- [ ] Design reviewed
- [ ] Tasks reviewed
- [ ] Implementation approved
- [ ] Tests written and passed
- [ ] Verification completed
- [ ] Change archived
- [ ] Specs synchronized
- [ ] Feature marked done in `docs/feature-list.md`
- [ ] Git changes committed

---

## Official References

- OpenSpec docs: https://openspec.dev/docs
- Spec-driven schema: https://openspec.dev/docs/schemas/spec-driven
- Profiles: https://openspec.dev/docs/profiles
- GitHub: https://github.com/Fission-AI/OpenSpec

> Check your OpenCode slash-command autocomplete. Command names and available workflows can vary by integration and installed profile.
