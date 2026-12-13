# ai-webber

A small recipe book for starting web applications with [Claude Code](https://claude.com/claude-code). The recipes use the open [Agent Skills](https://agentskills.io) format, so they should also work with GitHub Copilot (see [below](#github-copilot)).

Each recipe is a Claude Code **skill**: a text file with instructions that Claude follows whenever you start that kind of task. Instead of repeating your preferences in every new project, you write them down once and Claude asks only what is still open.

At the moment there is one recipe:

| Recipe | What it does |
| --- | --- |
| [`new-webapp`](.claude/skills/new-webapp/SKILL.md) | Starts a new web application: asks which technologies to use, proposes a plan and builds a working skeleton that follows a fixed set of rules. |

## Status

This is work in progress.

- An earlier version of the question rounds was tried once and corrected where it fell short. The current text, with all rules added since, has never been run.
- Building a complete project from the recipe has **not** been run end to end yet. Expect rough edges and please report what you find.
- The recipe has only been used with Claude Code. Use with GitHub Copilot follows the Copilot documentation and has **not** been tried.

## Install: copy one file

You do not need to clone this repository. The recipe is a single file, [`SKILL.md`](.claude/skills/new-webapp/SKILL.md), and it does not depend on anything else here.

Put it in one of these two places:

| Where | Path | Effect |
| --- | --- | --- |
| One project or workspace | `<your-folder>/.claude/skills/new-webapp/SKILL.md` | The recipe is available when Claude Code runs in that folder. |
| Your user profile | `~/.claude/skills/new-webapp/SKILL.md` | The recipe is available in every folder on your machine. |

Steps:

1. Open [`SKILL.md`](.claude/skills/new-webapp/SKILL.md) and download it, or copy its whole content.
2. Create the folder `.claude/skills/new-webapp/` in the place you chose.
3. Save the file there as `SKILL.md`. Keep the folder name `new-webapp`: it is the name of the command.
4. Restart Claude Code if the command does not show up.

### GitHub Copilot

GitHub Copilot reads the same file, but from other folders. This has not been tried yet; the paths come from the Copilot documentation ([GitHub](https://docs.github.com/en/copilot/concepts/customizations/agent-skills), [VS Code](https://code.visualstudio.com/docs/agent-customization/agent-skills)).

| Where | Path |
| --- | --- |
| One project or workspace | `<your-folder>/.github/skills/new-webapp/SKILL.md` |
| Your user profile | `~/.copilot/skills/new-webapp/SKILL.md` |

- The folder must be called `new-webapp`, exactly like `name` in the file. Otherwise Copilot does not load the skill and shows no error.
- Start it with `/new-webapp` in the chat, or just say that you want to build a new web app.
- The recipe asks its questions with the assistant's tool for clickable questions. Where there is none, it asks them as numbered lists in the chat.
- The file is long: about 365 lines and roughly 9,300 tokens, almost twice the 5,000 tokens that the [Agent Skills specification](https://agentskills.io/specification) recommends. It may be followed less reliably than a short skill.

## Use

Open Claude Code (or GitHub Copilot in agent mode) in the folder where the new project should be created. Then either:

- type `/new-webapp`, or
- just say that you want to build a new web app. Claude picks up the recipe on its own.

The project is created as a new subfolder of the current folder.

### What happens

1. **Goal.** Claude asks what the app should do and who it is for.
2. **Questions.** Up to five short rounds of clickable questions. Every question comes with a recommended answer and a one-line reason for each option. Free text is always possible.
3. **Plan.** Claude sums up the chosen stack, the versions, the folder structure and anything that costs performance. Nothing is created before you confirm.
4. **Skeleton.** Claude creates the project, a small working example page, the tests, a `README.md` and the AI instructions (`AGENTS.md`, `CLAUDE.md` and a `/new-feature` skill) that carry the rules into later sessions and to everyone who clones the project.
5. **Check.** Claude runs `lint`, `test`, `build` and `e2e` once and tells you what could not be verified on your machine.

### What it asks

| Round | Questions | Recommended by default |
| --- | --- | --- |
| 1 | Type of app, extra features, where it should run, main device (desktop or mobile first) | depends on the app |
| 2 | Web framework, backend, E2E tests, unit tests | [Angular](https://angular.dev), [Node.js](https://nodejs.org), [Playwright](https://playwright.dev), [Vitest](https://vitest.dev) |
| 3 | Component library, package manager, repository structure, CI | [Angular Material](https://material.angular.dev), [pnpm](https://pnpm.io), monorepo with [Nx](https://nx.dev), CI matching your code host |
| 4 | Additional languages, i18n library, database, login | [Transloco](https://jsverse.gitbook.io/transloco), [SQLite](https://sqlite.org) |
| 5 | Database access, who may use the API, installable app (PWA), cloud provider (only if they apply) | depends on the earlier answers |

Every answer that names a third-party tool shows the tool's official link, so you can read up on it before choosing. The links are not stored in the recipe: Claude determines and checks them at the moment it asks, which needs an internet connection and a few seconds per round. The plan and the README of the new project list the links of the chosen tools again.

For the backend, plain Node.js without a framework is recommended for prototypes and small apps, and NestJS for larger ones.

Claude talks to you in your language. Everything inside the generated project is written in English.

## Rules the recipe always applies

These are never asked. They hold for every project the recipe creates.

- **English only** in code, comments, commit messages and documentation.
- **Human-readable, documented code**: descriptive names, small functions, a doc comment on everything exported, as few dependencies as possible.
- **Internationalization from day one**: English first, no hard-coded user-facing text.
- **Responsive by default**: every app works from a phone to a wide desktop screen and is tested at both sizes. The main-device question only decides what is designed first.
- **Accessible by default**: semantic HTML, keyboard use, labels, contrast, with an automated accessibility check in the tests. The recipe never claims the result is "accessible": it reports what was checked.
- **End-to-end tests and unit tests** from the start.
- **A git branch for all work**, with the bare framework skeleton as the first commit on `main`.
- **A maintained `.gitignore`**, checked before every commit.
- **No secrets in the code**: configuration lives in `.env`, with a committed `.env.example`.
- **Security by default**: input validation, parameterized queries, security headers, strict CORS, request limits and a dependency audit are built in from the first commit. Security wins over convenience and performance, and Claude tells you before doing anything that lowers it. The recipe never claims the result is "secure": it reports what was done and what was not checked.
- **The server offers an API**: REST with JSON under `/api/v1`, one error format, shared types and a committed [OpenAPI](https://openapis.org) description. The frontend talks to the server only through it. You are asked whether other programs may use it too.
- **Database changes only through migrations.**
- **Latest stable versions**, looked up at creation time instead of taken from memory.
- **Framework best practices** of the installed version, for example zoneless Angular with signals.
- **Simple scripts**: `dev`, `build`, `test`, `e2e`, `lint` and `format` are all you need to remember. `pnpm audit`, which is built into the package manager, checks the dependencies for known security problems.
- **Performance**: built in from the start, and Claude tells you before doing anything that costs performance.
- **AI instructions inside the project**: an `AGENTS.md` with every decision, its reason and the rules written out, a `CLAUDE.md` that imports it, and a project skill `/new-feature`. Whoever clones the project gets them, without this recipe.

## Requirements

- Claude Code, or GitHub Copilot with agent skills (not tried yet)
- Node.js (current LTS) and git
- The package manager you want to use (pnpm is the default)
- An internet connection to the package registry

The recipe checks for these before it creates anything and tells you what is missing.

## Make it your own

The recipe is plain Markdown, so you can change it in any editor:

- **Change a default**: move another option to the top of a question and mark it as recommended.
- **Change a question**: edit, add or remove options. A question can have two to four options.
- **Add a rule**: add a section under "Fixed rules". The recipe writes every fixed rule that applies into the `AGENTS.md` of each new project.

A changed rule applies to projects created afterwards. Existing projects keep the rules that were written into their own `AGENTS.md` when they were created.

## What is in this repository

```text
.claude/skills/new-webapp/SKILL.md   the recipe
.gitignore
README.md                             this file
```

Projects created with the recipe inside this folder keep their own git repository and are listed in `.gitignore`, so they do not become part of this one.
