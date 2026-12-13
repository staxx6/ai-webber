---
name: new-webapp
description: Recipe for starting a new web application. Use when the user wants to create or set up a new web app, website, web tool or web project, or types /new-webapp.
---

# Start a new web application

Follow this recipe for every new web project.

- Talk to the user in their language. This file is English: when asking, translate questions, headers, options and "(Recommended)" into the user's language.
- Everything in the project is **English**: code, identifiers, comments, commit messages, README, `AGENTS.md`, `CLAUDE.md` and other AI instructions.
- Create the project as a subfolder of the current working directory, unless the user names another location.
- **Trade-offs:** whenever a choice costs performance, lowers security or lowers accessibility, tell the user before doing it: what it costs (e.g. bundle size, load time, server load, the risk) and the lighter or safer alternative. In a question this goes into the option's `description`. Security wins over convenience, over "few dependencies" and over performance, and an option that lowers security is never the recommended one.
- **Honest wording:** never call the app "secure", "accessible" or "WCAG compliant". Say what was done and what was not checked.
- **Look it up:** version numbers, links, framework recommendations and security guidance come from the current official source, never from memory.

## Fixed rules (always apply, never ask)

### Human-readable, documented code

Readable code takes priority over short or clever code.

- Descriptive names for variables, functions and files (`customerList`, not `cl`; `loadOrders()`, not `getData()`).
- Small functions that each do one thing. No clever one-liners, no unnecessary abstractions, no "magic".
- Every file starts with a short comment explaining what it is for.
- Every exported function, class, component and service has a doc comment (JSDoc/TSDoc): purpose, parameters, return value.
- Inline comments explain the **why**, not the what.
- Folder structure by feature (e.g. `orders/`, `customers/`), not only by technical layer.
- As few dependencies as possible; justify every additional library in one sentence.
- Formatter (e.g. Prettier) and linter (e.g. ESLint) are set up from the start.
- Error messages are understandable for humans.

### Internationalization (i18n)

- Every app supports several languages from day one. **English is the default and source language** and is implemented first; further languages are asked in round 4.
- No user-facing text is hard-coded in templates or code; all texts go through translation keys.

### Responsive

Every app is responsive. The "main device" answer only decides what is designed first, never whether the other sizes work.

- It works from a phone (320 px wide) to a wide desktop screen: no horizontal scrolling of the page, no cut-off content, text readable without zooming.
- Layout in CSS (flexbox, grid, relative units, media or container queries), not with fixed pixel widths and not with JavaScript that measures the window.
- The page has the viewport meta tag and never blocks zooming.
- Touch: targets are about 44 by 44 px, and nothing is reachable only by hovering.
- Wide content (tables, code, charts) gets its own solution on small screens, e.g. scrolling inside the element or a card layout. Images and media scale with their container.
- "Mobile first": styles for the small screen first, extended for larger ones. "Desktop first": the dense desktop layout first; the small screen still gets a complete, usable layout.
- Guide: <https://web.dev/learn/design>

Installable app (PWA), only when chosen in round 5:

- Use the framework's official solution and check that it works with the installed version and the other rules (Angular: <https://angular.dev/ecosystem/service-workers>, with zoneless change detection). Guides: <https://web.dev/learn/pwa>, <https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps>.
- "Installable" means a web app manifest, icons and a service worker, so the app can be put on the home screen.
- "Offline" means that the app and already loaded content can be read without internet. Changes made offline are **not** saved and synchronized later; if the user wants that, say that it is considerable extra work and plan it as its own feature.
- The service worker never stores answers with personal data or data behind a login, unless the user was told the risk and agreed.
- Decide how users get a new version (e.g. on the next visit) and describe it in the README.
- A service worker only runs in a production build, over HTTPS or on `localhost`: test installing and offline use against the production build.

### Accessible

Every app can be used by everyone, also with a keyboard only and with a screen reader. Target: the current WCAG at level AA (<https://www.w3.org/WAI/standards-guidelines/wcag/>).

- Semantic HTML first: real buttons, links, headings in order, lists, `main` and `nav`. ARIA only where HTML has no fitting element.
- Everything works with the keyboard alone, in a logical order, with a clearly visible focus. Dialogs keep the focus inside and give it back when they close.
- Every form field has a visible label. Error messages are text connected to the field.
- Images that carry meaning have an alternative text (through a translation key); decorative images have an empty one.
- Text has enough contrast (at least 4.5 to 1 for normal text); information is never shown by colour alone.
- The `lang` attribute of the page always matches the language currently shown.
- Animations respect the "reduced motion" setting of the device.
- Use the accessibility features of the chosen framework and component library instead of rebuilding them (Angular: <https://angular.dev/best-practices/a11y>).
- Automated checks find only a part of the problems.

### Tests

- E2E tests and unit tests exist from the start (frameworks are asked in round 2), each with one documented command: `pnpm e2e`, `pnpm test`.
- Unit tests cover every piece of logic: services, utility functions, API endpoints and components that do more than display data. Logic and its tests are written and committed together. A test file sits next to the file it tests (`orders.service.ts`, `orders.service.spec.ts`). Test names describe the behaviour in plain English (`returns an empty list when no orders exist`).
- The E2E test of the example page switches the language, runs at a phone-sized and at a desktop-sized viewport (e.g. Playwright projects, <https://playwright.dev/docs/emulation>) and checks that the page does not scroll horizontally.
- Accessibility: the E2E test includes an automated check (Playwright: <https://playwright.dev/docs/accessibility-testing>, one development dependency), and one test does the main action with the keyboard only.
- Security and API: one test shows that invalid input is rejected with status 400 and the common error shape, one that the security headers are set, and one that every route of the server appears in `openapi.yaml` (a text match of the paths is enough, no YAML library). With a login, one shows that a protected endpoint refuses a request without login.

### Git branch

- The project has its own git repository. The first commit on `main` contains only the generated framework skeleton.
- All further work happens on a working branch (e.g. `feature/initial-setup`).
- Commit messages are in English and say what changed and why.

### Maintained .gitignore

- Every repository has a `.gitignore` from the first commit, grouped by topic with a short comment per group.
- Never committed: dependencies (`node_modules`), build output (`dist`), tool caches (e.g. `.nx`, `.angular`), test output (e.g. `playwright-report`, `test-results`, `coverage`), `.env` files, local database files (e.g. the SQLite file), logs, editor and operating system files, personal AI tool settings (e.g. `.claude/settings.local.json`).
- Always committed: the lock file (e.g. `pnpm-lock.yaml`), `.env.example` and the AI instructions (`AGENTS.md`, `CLAUDE.md`, `.claude/skills/`, `.github/skills/`).
- A new tool or feature that produces generated files adds them to `.gitignore` in the same commit.
- Before every commit, run `git status` and check that nothing generated or private is included. A file committed by mistake is removed from git (`git rm --cached`) and added to `.gitignore`.
- If the project folder lies inside another git repository, add the folder to that outer repository's `.gitignore`, so the two histories stay separate.

### Secrets and configuration

- Passwords, API keys, tokens and connection strings never appear in source code, tests, the README, commit messages or logs.
- If the app has configuration values (usually: as soon as there is a backend), they live in a `.env` file that is never committed. A committed `.env.example` lists every variable with a placeholder value and a one-line comment.
- Configuration is read in one place (a config module) and checked at startup: a missing value stops the app with a clear message that names the variable. An app without configuration (e.g. a static site) gets no `.env` and no config module.
- Everything shipped to the browser is public: no secrets in frontend code or frontend environment files.
- Use built-in env loading (e.g. Node's `--env-file`, the framework's config module) before adding a library for it.

### Security

Every app is built as secure as possible from the first commit.

- Follow the security guide of each framework in the installed version and OWASP: <https://owasp.org/www-project-top-ten/>, <https://cheatsheetseries.owasp.org>, <https://angular.dev/best-practices/security>, <https://nodejs.org/learn/getting-started/security-best-practices>.
- Never write your own cryptography, password hashing, session or token handling. Use the platform's built-in functions (e.g. `node:crypto`) or an established, maintained library.

Always, for every app:

- Never switch off the framework's protection against script injection. Angular: no `bypassSecurityTrust...`, no `innerHTML` with content from users or from outside. No `eval`, no code built from strings.
- Dependency audit: run the package manager's built-in command (`pnpm audit`, <https://pnpm.io/cli/audit>) after installing, in CI and in the final check. Do not add a root script named `audit`: the built-in command would hide it. Fix what can be fixed and tell the user the rest. If the audit cannot run (e.g. the registry is not reachable), say so; never skip it silently.
- Only allow install scripts for the packages that need them.
- A static site without a backend still gets security headers through its hosting configuration when hosting is prepared.

With a backend. A framework such as NestJS brings parts of this; with plain Node.js and without an ORM **nothing is protected by default**, so every point is written by hand, in one small, documented module each:

- Validate every input on the server (type, length, format, allowed values) before it is used and reject everything else with a clear error. Checks in the browser are for comfort only.
- Database access only with parameterized queries. Never build SQL from strings that contain input.
- Limits: a maximum request body size, request timeouts, and rate limiting for login and for endpoints that write.
- Security headers on every response: `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, a rule against framing (`frame-ancestors`), and `Strict-Transport-Security` in production.
- CORS: only the app's own origins, plus origins the user named for other programs (see the API rule); never `*`.
- Errors: the client gets a short message without stack trace, SQL or file paths. Details go to the server log, without secrets and without personal data.
- Deny by default: every endpoint decides on the server who may call it.
- Least privilege: the database user only has the rights the app needs. An app that only runs locally listens on `localhost`, not on all network interfaces.

Only when chosen:

- **Login**: prefer an established provider or library over an own implementation. Passwords are only stored hashed with a current password hashing algorithm (see the OWASP cheat sheet). Sessions live in `HttpOnly`, `Secure`, `SameSite` cookies, not in `localStorage`. Protect against CSRF. Limit login attempts.
- **File upload**: check type and size on the server, generate the file name on the server, store files outside the folder that is served to the browser.
- **Hosting**: HTTPS only. A Docker image runs as a non-root user and contains no secrets and no development dependencies.

### The server offers an API

Applies when there is a backend.

- The server offers a REST API with JSON in and out under a versioned prefix (`/api/v1`). Code that runs in the browser talks to the server only through this API.
- Resources are plural nouns (`/api/v1/orders`); HTTP methods and status codes are used correctly (e.g. 201 after creating, 400 for invalid input, 401, 403, 404).
- Every error has the same JSON shape (e.g. `{ "error": { "code": "...", "message": "..." } }`). `code` is stable: the frontend shows its own translated text chosen by `code`; `message` is English and meant for developers.
- Request, response and error types live in shared code (e.g. `libs/shared/types`) and are used by frontend and backend.
- The API is described in a committed OpenAPI file (`openapi.yaml`, <https://openapis.org>): generated where the framework can do it (e.g. NestJS), written by hand otherwise, and updated in the same commit as the endpoint. No documentation page in the app unless the user asks (extra dependency).
- In development the frontend reaches the API through the dev server's proxy, so CORS stays closed.
- Frameworks with their own server (Next.js, Nuxt, SvelteKit): the API lives in their server routes, under the same prefix and rules.
- "API use" answer of round 5. Only the own frontend: the API is closed to every other origin. Also other programs: every client gets its own key or token (sent in a header, never in the URL, stored hashed), a rate limit per client and explicitly listed origins; a breaking change gets a new prefix (`/api/v2`) while `v1` keeps working; the README explains how to get access.
- Input validation, limits, error details, pagination and endpoint tests follow the security, performance and test rules.

### Database migrations

Applies when a database is chosen.

- The table structure is defined in code: in the schema of the chosen database tool (round 5) or, without an ORM, in the SQL migration files themselves.
- Every change to the structure is a migration file that is committed. Never change a database by hand, and never use auto-sync options (e.g. `synchronize: true`).
- One script, `db:migrate`, applies all open migrations; the README explains it.

### Latest versions

- Use the **latest stable version** of every framework, library and tool (no beta/RC/next unless the user asks). Check it before installing (e.g. `npm view @angular/core version`).
- Scaffold with the latest CLI, run through the chosen package manager, e.g. `pnpm dlx create-nx-workspace@latest`, `pnpm dlx @angular/cli@latest new`, `pnpm create playwright@latest` (with npm: `npx ...@latest`).
- Pin the latest stable package manager in the `packageManager` field of `package.json`. Do not assume Corepack is available: check first, and do not depend on it.
- Use the current **Node.js LTS**; record it in `package.json` (`engines`) and an `.nvmrc` file.
- If the latest version of one library is not compatible with another, choose the newest compatible combination and tell the user why.

### Framework best practices

- Write every part of the app the way its framework currently recommends: the official documentation and style guide of the installed version, not older tutorials.
- Use the modern approach consistently; do not mix it with the older one. No deprecated APIs.
- Only stable APIs: nothing marked experimental or developer preview, unless the user asks.
- If a chosen library does not support the modern approach yet, tell the user before working around it.
- Angular (check each point against the installed version):
  - zoneless change detection, no `zone.js`;
  - signals for all state: `signal`, `computed`, `input()`, `output()`, `model()`, signal queries, and the signal-based APIs for loading data and for forms where they are stable;
  - RxJS only where an API requires it or for real event streams, converted to signals at the edge (`toSignal`); no state held in subjects;
  - standalone components, `inject()` instead of constructor injection, built-in control flow (`@if`, `@for`, `@switch`), `@defer` for heavy parts, lazy-loaded routes.
- Node.js: ES modules, `async`/`await`, built-in modules (`node:` imports) before third-party packages.
- Other frameworks: the same idea, e.g. the current recommended component and state style from their official docs.

### Simple scripts

- Every common task has exactly one short script in the root `package.json`, with a plain English name: `dev` (start frontend and backend in development mode), `build` (build everything for production), `test` (unit tests), `e2e` (end-to-end tests), `lint` (check the code style), `format` (format all files), and `db:migrate` if there is a database.
- The user only needs `pnpm <script>` (e.g. `pnpm dev`). Tool-specific commands such as `nx run-many ...` are wrapped by the scripts.
- No long, cryptic command chains. A task with several steps goes into a small, commented script file (e.g. `scripts/setup-database.mjs`).
- The README has a table of all scripts with a one-line explanation each, plus `pnpm audit`.
- Scripts work the same on Windows, macOS and Linux: no inline environment variables (`NODE_ENV=production ...`), no Unix-only commands (`rm -rf`, `cp`); use cross-platform tools or a small Node script.

### Performance

- Build for good performance from the start: lazy-loaded routes and feature areas, `track` in Angular's `@for`, bundle size budgets in the build config, optimized images (`NgOptimizedImage` or equivalent); in the backend no N+1 queries, database indexes for frequent queries, pagination for large lists.
- Prefer small, focused libraries over large ones that are only partly used.

### AI instructions inside the project

Everything an AI assistant needs to know is committed in the project. Whoever clones it gets it, without this recipe.

- `AGENTS.md` in the project root is the shared file that many AI tools read (<https://agents.md>). It contains:
  - what the app is, in two or three sentences;
  - the language rule: everything written into the project is English, while the assistant talks to the user in the user's language;
  - every decision (stack, package manager, repository structure, test frameworks, database tool, API use, CI, hosting, main device, installable app or not) **with its reason in one sentence**, so that a later assistant does not "improve" a deliberate choice such as plain Node.js or "no ORM";
  - the folder structure, the table of commands, and the API (prefix, error shape, where `openapi.yaml` lives);
  - the rules, and a section "How to add a feature".
- The rules are written out as short bullet points that can be followed, not only named: "security" alone is useless, the checklist is what counts.
- Only what applies to this project: no Angular points in a Vue project, no database rules without a database, no login rules without a login.
- The file makes sense on its own: no mention of this recipe, its rounds or its steps.
- `CLAUDE.md` in the project root starts with the line `@AGENTS.md` (this imports the shared file) and then only contains what is specific to Claude Code. GitHub Copilot reads `AGENTS.md` directly: do not add a `.github/copilot-instructions.md`. Never keep the same rule in two files.
- Length: aim for less than 200 lines in `AGENTS.md`; longer files are followed less reliably. If it does not fit, move the detailed checklist of one area into its own file (e.g. `docs/ai/security.md`). Such a file is not loaded automatically, so the points that always apply stay in `AGENTS.md` in short form, with a line saying when the detailed file must be read.
- Keep it current: when a decision changes, a library is added or replaced, a command is added or the folder structure changes, update `AGENTS.md` in the same commit.
- The files are public: no secrets, no names of persons, no email addresses, no paths of this machine.
- If a generator created AI instruction files of its own, merge them: keep what is useful, never leave two files that contradict each other, and check that `.gitignore` does not exclude them.

"How to add a feature" in `AGENTS.md` is a short checklist:

1. Create a branch `feature/<short-name>`.
2. Plan first: which files, which new dependencies (with reason, link, and what they cost in performance or security), which database and API changes.
3. Build it by the rules: texts through translation keys in every language (English first), responsive, accessible, input checked on the server, a migration for every database change, every new endpoint in `openapi.yaml`.
4. Tests: unit tests for the logic, an E2E test for the main path at phone and desktop size.
5. Update `README.md`, `AGENTS.md` and `.gitignore` if commands, decisions, structure or generated files changed.
6. Run `lint`, `test`, `build`, `e2e` and the dependency audit, and fix what fails.
7. Commit on the feature branch. Do not merge or push unless asked.

Project skill `new-feature`, committed in two identical copies because the tools read different folders: `.claude/skills/new-feature/SKILL.md` for Claude Code and `.github/skills/new-feature/SKILL.md` for GitHub Copilot. A change is always made in both copies.

- Frontmatter with `name: new-feature` (it must equal the folder name, or some tools do not load the skill) and a `description` that says when to use it.
- It is short (about 30 lines): ask what the feature should do and for whom if that is not clear, ask choices as clickable questions with a recommended option first, show the plan and wait for the user's OK, then follow "How to add a feature" in `AGENTS.md`.
- It does not repeat the rules; it points to `AGENTS.md`. It says that the assistant talks to the user in the user's language and writes everything in the project in English.

## Asking questions

Ask all questions in fixed rounds, with the assistant's own tool for clickable questions (in Claude Code: AskUserQuestion). Without such a tool, or if it has no multi-select, ask each round as a numbered list in a text message and wait for the answer. If the user cannot be asked at all (e.g. an agent that runs unattended), stop after writing the plan of step 5 and build nothing: never build on assumed answers.

- Do not ask again what the user has already said.
- **Always make suggestions**: the recommended option comes first and its label ends with "(Recommended)". The defaults below are recommended unless the project clearly needs something else; if you deviate, say why.
- Every option has a one-sentence `description`: why it fits (or does not fit) this project, and its trade-offs.
- Every multi-select question has an explicit "none" option, so the user never has to type that.
- The field names used here (`header`, `label`, `description`, `multiSelect`) and these limits are those of Claude Code's tool: max 4 questions per call, 2–4 options per question, `header` max 12 characters; "Other" with free text is added automatically. With another assistant, use the matching fields and limits of its tool.
- **Links:** every option that names a third-party tool ends its `description` with the tool's official link as a plain URL (e.g. `... https://playwright.dev`), never in the `label` and not in a text message before the question: the user may only see the question dialog while choosing.
- Take the link from the list below. For any other tool (e.g. UI libraries for React, Vue or Svelte, cloud and login providers), look up its official website when asking; for an npm package, `npm view <package> homepage` shows it. If no official site can be confirmed, use `https://www.npmjs.com/package/<name>`.

Checked links:

- Frameworks: Angular <https://angular.dev>, Next.js (React) <https://nextjs.org>, Nuxt (Vue) <https://nuxt.com>, SvelteKit (Svelte) <https://svelte.dev/docs/kit>
- Backend: Node.js <https://nodejs.org>, NestJS <https://nestjs.com>, Express <https://expressjs.com>, OpenAPI <https://openapis.org>
- Tests: Playwright <https://playwright.dev>, Cypress <https://www.cypress.io>, WebdriverIO <https://webdriver.io>, Vitest <https://vitest.dev>, Jest <https://jestjs.io>
- UI: Angular Material <https://material.angular.dev>, PrimeNG <https://primeng.dev>, Tailwind CSS <https://tailwindcss.com>
- Packages and repository: pnpm <https://pnpm.io>, pnpm workspaces <https://pnpm.io/workspaces>, npm <https://docs.npmjs.com>, Yarn <https://yarnpkg.com>, Nx <https://nx.dev>
- CI: GitHub Actions <https://docs.github.com/en/actions>, GitLab CI <https://docs.gitlab.com/ci/>, Azure Pipelines <https://learn.microsoft.com/en-us/azure/devops/pipelines/>
- i18n: Transloco <https://jsverse.gitbook.io/transloco>, @angular/localize <https://angular.dev/guide/i18n>
- Database: SQLite <https://sqlite.org>, Node.js built-in SQLite module <https://nodejs.org/api/sqlite.html>, PostgreSQL <https://www.postgresql.org>, Supabase <https://supabase.com>, Drizzle <https://orm.drizzle.team>, Prisma <https://www.prisma.io>, TypeORM <https://typeorm.io>
- Login: Auth0 <https://auth0.com>, Microsoft Entra ID <https://learn.microsoft.com/en-us/entra/>
- Other: Docker <https://www.docker.com>, Prettier <https://prettier.io>, ESLint <https://eslint.org>

## Steps

### Step 1: Understand the goal

First ask in one sentence (plain text, no tool): **What should the application do, and who is it for?**

Then **round 1**, one call with four questions:

1. **Type of application** (header "Type"): Static website (info, portfolio, landing page) / Internal tool (for me or a team) / Public app with users / Quick prototype
2. **Required features** (multi-select, header "Features"): No additional feature needed / Login or user accounts (an admin area counts as this) / Email notifications / File upload
3. **Where should it run?** (header "Hosting"): Locally on my machine only / Own server or company server / Cloud hosting (e.g. Vercel, Netlify, Azure) / Not sure yet
4. **Which device is it mainly used on?** (header "Main device"): Desktop first (e.g. internal tools with large tables and forms) / Mobile first (e.g. public pages and apps used on the go) / Both equally. Every `description` says that the app is responsive in any case. Recommended: desktop first for internal tools, mobile first for public websites and apps, both equally if the goal does not say.

### Step 2: Choose technologies (round 2)

One call with up to four questions:

1. **Web framework** (header "Framework"): Angular (Recommended) / React (Next.js) / Vue (Nuxt) / Svelte (SvelteKit)
2. **Backend** (header "Backend"), skipped only for a static website without data:
   - Plain Node.js without a framework — no dependency, fastest; routing and input checks are written by hand
   - Node.js with NestJS — structure similar to Angular, more packages
   - Node.js with Express — small routing framework, one dependency
   - No backend

   Recommended: plain Node.js for prototypes and small apps, NestJS for larger apps (login, many endpoints, several developers).
3. **E2E test framework** (header "E2E tests"): Playwright (Recommended) / Cypress / WebdriverIO
4. **Unit test framework** (header "Unit tests"), one answer for frontend and backend: Vitest (Recommended) — fast, little configuration / Jest — widely used, slower / The one the framework's generator sets up — no extra setup. If the chosen one does not work well in frontend or backend (check its current docs), say so in the plan and use the generator's default there.

### Step 3: Project setup (round 3)

One call with four questions:

1. **Component library** (header "UI library"), matching the framework of round 2. For Angular: Angular Material (Recommended) / PrimeNG / Tailwind CSS only (no component library) / Plain CSS
2. **Package manager** (header "Package mgr"): pnpm (Recommended) — fast, saves disk space, strict about dependencies / npm — comes with Node.js / Yarn
3. **Repository structure** (header "Monorepo"):
   - Monorepo with Nx (Recommended) — frontend, backend and shared code in one repo, with caching and generators
   - Monorepo with pnpm workspaces only — simpler, no extra tool
   - Single project (no monorepo) — only for very small apps without a backend
4. **Automatic checks on every push (CI)** (header "CI"): GitHub Actions / GitLab CI / Azure Pipelines / None for now (fine for local prototypes). Recommended: the one that matches where the code will be hosted; if that is unknown, GitHub Actions.

### Step 4: Details (rounds 4 and 5)

**Round 4.** Only ask what is relevant after rounds 1 to 3:

- **Additional languages** besides English (multi-select, header "Languages"): None for now (English only) / German / French / Spanish
- **i18n library** (header "i18n"), matching the framework. For Angular: Transloco (Recommended) — switching language at runtime / @angular/localize
- **Database** (header "Database"), always asked when there is a backend: SQLite (Recommended) — a single file, no server needed / PostgreSQL — for larger public apps with many users / Hosted service (e.g. Supabase, Azure SQL) / No database
- **Login** (header "Login"), only if "Login" was selected: External provider (e.g. Auth0, Entra ID; passwords are never stored in the app) / Established login library for the chosen backend (look up the current one) / Simple own login (least secure: passwords, sessions and resets are our own responsibility). Recommend the first one that fits; never the own login.

**Round 5.** Follow-up questions that depend on earlier answers. Skip the round if none applies:

- **Database access** (header "DB access"), only if a database was chosen. Offer tools that fit the backend and database. For Node.js:
  - Drizzle — lightweight, queries read like SQL, migrations included
  - Prisma — very readable schema file, more tooling, heavier
  - TypeORM — classic NestJS integration, works with decorators
  - No ORM — plain SQL through the database driver, plus a small migration script

  Recommended: "No ORM" for plain Node.js with SQLite (Node's built-in `node:sqlite` module needs no package; check that it works on this machine first), Drizzle otherwise.
- **API use** (header "API use"), only if there is a backend: Only the app's own frontend (Recommended) — closed to everything else, safest / Also other programs — needs a key or token per client and more code; opens the API to the outside, which lowers security
- **Installable app (PWA)** (header "PWA"), only if "Mobile first" was chosen:
  - No, a normal website — nothing extra; recommended unless the goal mentions installing or offline use
  - Installable — icon on the home screen; needs a manifest, icons and a service worker (some extra code, longer first load)
  - Installable and readable offline — also keeps loaded content available without internet; more code and more testing. With a login it stores data on the device: name that risk, and it is never the recommended option.
- **Cloud provider** (header "Cloud"), only if "Cloud hosting" was chosen. Offer only providers that fit the stack: pure static hosts do not fit an app with its own backend server.

### Step 5: Confirm the plan

First check the tools on this machine (`node --version`, `git --version` and the chosen package manager). If one is missing or too old for the chosen frameworks, tell the user what to install and how. Do not install or upgrade system-wide tools without asking.

Before creating any files, summarize in the user's language:

- the project name, which is also the folder name (lowercase with hyphens); suggest one if the user has not given one
- the chosen stack, package manager and repository structure, one sentence of reasoning each, with the versions and the official link of every third-party tool
- the test frameworks, the database tool, the API (prefix and who may use it), the CI system and what will be prepared for hosting
- the main framework best practices that will be applied
- the main security measures, the accessibility target and what will be tested for both
- every trade-off: what costs performance or lowers security or accessibility, with the alternative
- the main device, and whether the app becomes installable (PWA)
- the AI files that will be created (`AGENTS.md`, `CLAUDE.md`, the project skill `new-feature`)
- the planned folder structure, the branch name and the first steps

Continue only after the user confirms.

### Step 6: Create the skeleton

Use the chosen package manager for every command (`pnpm add`, `pnpm dlx`, `pnpm run ...`); never mix package managers in one project.

The shell is not interactive, so no command may wait for input:

- Run every generator with all choices passed as flags and with prompts switched off (e.g. `--interactive=false`, `--defaults`, `--nxCloud=skip`). Flag names change between versions, so check `<command> --help` first.
- Decline optional extras that were not chosen in the questions (e.g. analytics, cloud services).
- Never leave a dev server running. Let the E2E runner start and stop the app itself (e.g. Playwright's `webServer` setting) and stop every process you started before finishing.
- Install what the E2E framework needs to run (e.g. the test browsers with `pnpm exec playwright install`).

1. Create the project:
   - **Nx monorepo**: `create-nx-workspace@latest` with the preset for the chosen framework, then add the backend and E2E with the official Nx plugins (e.g. `@nx/angular`, `@nx/nest`, `@nx/playwright`). Layout: `apps/web`, `apps/api`, `apps/web-e2e`, shared code in `libs/` (e.g. `libs/shared/types` for types used by frontend and backend).
   - **pnpm workspaces**: root `pnpm-workspace.yaml` with `apps/*` and `libs/*`, each app created with its framework's official CLI.
   - **Single project**: the framework's official CLI (e.g. `ng new`).
2. Set up git. Run `git rev-parse --show-toplevel` inside the new folder: if the result is not the project folder itself (a generator skips `git init` when it runs inside another repository), run `git init -b main` there. If the project folder lies inside another git repository, add the folder to that outer repository's `.gitignore`. Make sure the first branch is called `main`, commit the generated skeleton there, then create the working branch.
3. Set up formatter, linter, `.gitignore` and the root scripts.
4. If the app has configuration values: `.env`, `.env.example` and the config module.
5. With a backend, before the first endpoint is written: input validation, security headers, CORS, request limits, error handling and the API basics (prefix, error shape, shared types, `openapi.yaml`, dev proxy).
6. Set up i18n with English as default language, plus translation files for the other chosen languages.
7. If a database was chosen: the database tool, the schema, the first migration and the `db:migrate` script.
8. Build a small working example page (responsive, accessible, designed for the main device first, with a language switcher) and, with a backend, one example endpoint that the page uses. If an installable app (PWA) was chosen, set it up now.
9. Set up the unit test framework and the E2E test framework and write the tests the test rule asks for.
10. If a CI system was chosen: add its workflow file. On every push and pull request it installs with the pinned Node.js and package manager versions, then runs `lint`, `test`, `build`, `e2e` and the audit. A fresh checkout has no `.env`, no database and no test browsers, so the workflow first provides the config values (test values from `.env.example` or CI variables, never real secrets in the file), runs `db:migrate` and installs the E2E browsers.
11. Prepare hosting according to the round 1 answer. Only create files, never deploy:
    - **Local only** or **not sure yet**: nothing extra; the README says that deployment is not set up yet.
    - **Own server**: a `Dockerfile` (multi-stage build, small final image) and `.dockerignore`, plus a compose file if there is more than one service. Check `docker --version`; build the image once if Docker is installed.
    - **Cloud hosting**: the configuration file of the provider chosen in round 5.
12. Write `README.md` (English): what it is, how to start it, the table of scripts, how to run the tests, how configuration and `.env` work, the API and where its description lives, how to deploy, how it is structured, and a table of the third-party tools used (name, what it is used for, official link).
13. Write the AI instructions: `AGENTS.md`, a `CLAUDE.md` that imports it, and the project skill `new-feature` in both folders. Check `AGENTS.md` against the fixed rules and the bullet points at the top of this recipe: every rule that applies to the project must be in it as text.
14. Verify: run `lint`, `test`, `build`, `e2e` (the E2E runner starts the app itself) and the audit once. Fix problems before finishing.
15. Check `git status` against the `.gitignore` rule, then commit on the working branch.

### Step 7: Wrap up

Tell the user in their language: how to start the project, how to run the tests, what was created, which branch is active, and a sensible next step. Mention the AI files: `AGENTS.md` holds the rules for every AI tool, and `/new-feature` starts the next feature in Claude Code and GitHub Copilot.

Say plainly what was not verified on this machine, e.g. the CI workflow (it only runs after a push), a Docker image that could not be built, cloud configuration that was never deployed, or installing and offline use of a PWA.

- Security: list what was built in and the result of the audit. Say that no security review or penetration test was done, and name what is still open (e.g. HTTPS depends on the hosting).
- Accessibility: say which automated checks ran, and that no test with a screen reader and no test with real users was done.
