---
name: new-webapp
description: Recipe for starting a new web application. Use when the user wants to create or set up a new web app, website, web tool or web project, or types /new-webapp.
---

# Start a new web application

Follow this recipe for every new web project.

- Talk to the user in their language. This file is written in English: when asking, translate questions, headers, answer options and "(Recommended)" into the user's language (headers still at most 12 characters).
- Everything that ends up in the project is in **English**: source code, identifiers, comments, commit messages, README, `AGENTS.md`, `CLAUDE.md` and any other AI instructions.
- Create the new project as a subfolder of the current working directory, unless the user names another location.

## Fixed rules (always apply, never ask)

### Human-readable, documented code

Readable code takes priority over short or clever code.

- Descriptive names for variables, functions and files (`customerList`, not `cl`; `loadOrders()`, not `getData()`).
- Small functions that each do one thing.
- Every file starts with a short comment explaining what it is for.
- Every exported function, class, component and service has a doc comment (JSDoc/TSDoc) describing purpose, parameters and return value.
- Inline comments explain the **why**, not the what.
- No clever one-liners, no unnecessary abstractions, no "magic".
- Folder structure by feature (e.g. `orders/`, `customers/`), not only by technical layer.
- As few dependencies as possible; justify every additional library in one sentence.
- Formatter (e.g. Prettier) and linter (e.g. ESLint) are set up from the start.
- Error messages are understandable for humans.

### Internationalization (i18n) is always included

- Every application supports multiple languages from day one.
- **English is always the default and source language** and is implemented first.
- No user-facing text is hard-coded in templates or code; all texts go through translation keys.
- Further languages are added after English (ask which ones, see round 4).

### Responsive by default

Every app is responsive. This is never asked; the "main device" question in round 1 only decides what is designed first, never whether the other screen sizes work.

- The app works on every screen size, from a phone (320 px wide) to a wide desktop screen: no horizontal scrolling of the page, no cut-off content, text readable without zooming.
- The layout is done in CSS (flexbox, grid, relative units, media or container queries), not with fixed pixel widths and not with JavaScript that measures the window.
- The page has the viewport meta tag and never blocks zooming.
- Everything can be used by touch: targets are large enough (about 44 by 44 px) and nothing is reachable only by hovering.
- Wide content (tables, code, charts) gets its own solution on small screens, e.g. scrolling inside the element or a card layout.
- Images and media scale with their container.
- Main device "mobile first": write the styles for the small screen first and extend them for larger ones. "Desktop first": the dense desktop layout comes first, and the small screen still gets a complete, usable layout.
- Guide: <https://web.dev/learn/design>
- Tests: the E2E test of the example page runs at a phone-sized and at a desktop-sized viewport (e.g. Playwright projects, <https://playwright.dev/docs/emulation>) and checks that the page does not scroll horizontally.

Installable app (PWA), only when chosen in round 5:

- Use the framework's official solution and check that it works with the installed version and with the other rules (Angular: the Angular service worker, <https://angular.dev/ecosystem/service-workers>, with zoneless change detection). General guides: <https://web.dev/learn/pwa> and <https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps>.
- "Installable" means a web app manifest, icons and a service worker, so the app can be put on the home screen.
- "Offline" means that the app itself and content that was already loaded can be read without internet. Changes made offline are **not** saved and synchronized later. If the user wants that, say that it is considerable extra work and plan it as its own feature.
- The service worker never stores answers that contain personal data or data behind a login, unless the user was told the risk and agreed (security rule).
- Updates: decide how users get a new version (e.g. on the next visit) and describe it in the README.
- A service worker only runs in a production build, over HTTPS or on `localhost`. Test installing and offline use against the production build. If that cannot be tested on this machine, say so in step 7.

### Accessible by default

Every app can be used by everyone, also with a keyboard only and with a screen reader. This is never asked. The target is the current WCAG at level AA (<https://www.w3.org/WAI/standards-guidelines/wcag/>).

- Semantic HTML first: real buttons, links, headings in order, lists, `main` and `nav`. ARIA attributes only where HTML has no fitting element.
- Everything works with the keyboard alone, in a logical order, with a clearly visible focus. Dialogs keep the focus inside and give it back when they close.
- Every form field has a visible label. Error messages are text that is connected to the field, never colour alone.
- Images that carry meaning have an alternative text (through a translation key); decorative images have an empty one.
- Text has enough contrast (at least 4.5 to 1 for normal text), and information is never shown by colour alone.
- The `lang` attribute of the page always matches the language that is currently shown.
- Animations respect the "reduced motion" setting of the device.
- Use the accessibility features of the chosen framework and component library instead of rebuilding them (Angular: <https://angular.dev/best-practices/a11y>).
- Whenever a choice lowers accessibility, tell the user before doing it and name the alternative.
- Tests: the E2E test of the example page includes an automated accessibility check (with Playwright: <https://playwright.dev/docs/accessibility-testing>; this adds one development dependency), and one test does the main action with the keyboard only.
- Automated checks only find a part of the problems. Never call the app "accessible" or "WCAG compliant": say what was checked (see step 7).

### End-to-end tests are always included

- Every application gets E2E tests from the start; the framework is asked in round 2.
- At least one E2E test covers the example page, including switching the language, at a phone-sized and at a desktop-sized viewport (see "Responsive by default").
- E2E tests run with one documented command (e.g. `pnpm e2e`, in Nx `pnpm nx e2e web-e2e`).

### Unit tests are always included

- Every piece of logic gets unit tests: services, utility functions, API endpoints and components that do more than display data. The framework is asked in round 2.
- Logic and its tests are written together and committed together.
- Test names describe the expected behaviour in plain English (`returns an empty list when no orders exist`).
- A test file sits next to the file it tests (`orders.service.ts` and `orders.service.spec.ts`).
- Unit tests run with one documented command (`pnpm test`).

### Always work on a git branch

- Initialize a git repository in the new project if there is none.
- Create an initial commit on `main` containing only the generated framework skeleton.
- Then create a working branch (e.g. `feature/initial-setup`) and do all further work there.
- Commit messages are in English and describe what changed and why.

### The .gitignore is always maintained

- Every repository has a `.gitignore` from the first commit, grouped by topic with a short comment per group.
- Never committed: dependencies (`node_modules`), build output (`dist`), tool caches (e.g. `.nx`, `.angular`), test output (e.g. `playwright-report`, `test-results`, `coverage`), `.env` files, local database files, logs, editor and operating system files, personal AI tool settings (e.g. `.claude/settings.local.json`).
- Always committed: the lock file (e.g. `pnpm-lock.yaml`), `.env.example` and the AI instructions (`AGENTS.md`, `CLAUDE.md`, `.claude/skills/`, `.github/skills/`).
- When a new tool or feature produces new generated files, add them to `.gitignore` in the same commit.
- Before every commit, run `git status` and check that nothing generated or private is about to be committed.
- If such a file was committed by mistake, remove it from git (`git rm --cached`) and add it to `.gitignore`.
- If the new project folder lies inside another git repository, add the folder to that outer repository's `.gitignore`, so the two histories stay separate.

### Secrets never go into the code

- Passwords, API keys, tokens and connection strings are never written into source code, tests, the README or commit messages.
- If the app has configuration values (usually: as soon as there is a backend), they live in a `.env` file that is listed in `.gitignore`. A committed `.env.example` lists every variable with a placeholder value and a one-line comment.
- Configuration is then read in one place (a config module) and checked at startup: a missing value stops the app with a clear message that names the variable. An app without configuration (e.g. a static site) gets no `.env` and no config module.
- Everything shipped to the browser is public, so no secrets in frontend code or frontend environment files.
- Secrets are never printed to logs.
- Use built-in env loading where it exists (e.g. Node's `--env-file`, the framework's config module) before adding a library for it.

### Security by default

Every app is built as secure as possible from the first commit. Security is never asked and never optional.

- **Security wins.** If security conflicts with convenience, with "as few dependencies as possible" or with performance, choose the secure way and tell the user what it costs.
- Follow the security guide of each framework in the installed version and the OWASP guidance. Look them up instead of relying on memory:
  - OWASP Top 10: <https://owasp.org/www-project-top-ten/>
  - OWASP Cheat Sheets: <https://cheatsheetseries.owasp.org>
  - Angular security guide: <https://angular.dev/best-practices/security>
  - Node.js security best practices: <https://nodejs.org/learn/getting-started/security-best-practices>
- **Whenever a choice lowers security, tell the user before doing it**: what the risk is and the safer alternative. This applies to answer options in the questions too: mention it in the option's `description`. The recommended option is never the less secure one.
- Never write your own cryptography, password hashing, session or token handling. Use the platform's built-in functions (e.g. `node:crypto`) or an established, maintained library.
- Never call the app "secure". Say what was done and what was not checked (see step 7).

Always, for every app:

- Never switch off the framework's protection against script injection. Angular: no `bypassSecurityTrust...`, no `innerHTML` with content that comes from users or from outside.
- No `eval`, no code built from strings.
- Dependencies: check them for known vulnerabilities after installing and in CI, with the package manager's audit command (e.g. `pnpm audit`, <https://pnpm.io/cli/audit>). The command is built into the package manager: do not add a root script named `audit`, the built-in command would hide it. Fix what can be fixed and tell the user about the rest. If the audit cannot run (e.g. the registry is not reachable), say so; never skip it silently.
- Only allow install scripts for the packages that need them.
- A static site without a backend still gets security headers through its hosting configuration when hosting is prepared.

When there is a backend. A framework such as NestJS brings parts of this; with plain Node.js and without an ORM **nothing is protected by default**, so every point is written by hand, in one small, documented module each:

- Validate every input on the server (type, length, format, allowed values) before it is used, and reject everything else with a clear error. Checks in the browser are for comfort only.
- Database access only with parameterized queries. Never build SQL from strings that contain input.
- Limits: a maximum request body size, request timeouts, and rate limiting for login and for endpoints that write.
- Security headers on every response: `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, a rule against framing (`frame-ancestors`), and `Strict-Transport-Security` in production.
- CORS: only the app's own origins are allowed, never `*`.
- Errors: the client gets a short message without stack trace, SQL or file paths. Details go to the server log, without secrets and without personal data.
- Deny by default: every endpoint decides on the server who may call it.
- Least privilege: the database user only has the rights the app needs. An app that only runs locally listens on `localhost`, not on all network interfaces.

Only when chosen:

- **Login**: prefer an established provider or library over an own implementation. Passwords are only stored hashed with a current password hashing algorithm (check the OWASP cheat sheet for the current recommendation). Sessions live in `HttpOnly`, `Secure`, `SameSite` cookies, not in `localStorage`. Protect against CSRF. Limit login attempts.
- **File upload**: check type and size on the server, generate the file name on the server, store files outside the folder that is served to the browser.
- **Hosting**: HTTPS only. A Docker image runs as a non-root user and contains no secrets and no development dependencies.

Tests: at least one test shows that invalid input is rejected and one that the security headers are set. If there is a login, one test shows that a protected endpoint refuses a request without login.

### Database changes only through migrations

Applies when a database is chosen.

- The table structure is defined in code: in the schema of the chosen database tool (asked in round 5), or, without an ORM, in the SQL migration files themselves.
- Every change to the structure is a migration file that is committed to git. Never change a database by hand, and never use auto-sync options (e.g. `synchronize: true`).
- One script, `db:migrate`, applies all open migrations; the README explains it.
- Local database files (e.g. the SQLite file) are listed in `.gitignore`.

### Always use the latest versions

- Use the **latest stable version** of every framework, library and tool (no beta/RC/next unless the user asks).
- Do not rely on memory for version numbers: check the current version before installing (e.g. `npm view @angular/core version`) and look up the official docs/release notes if unsure.
- Scaffold with the latest CLI, run through the chosen package manager, e.g. `pnpm dlx create-nx-workspace@latest`, `pnpm dlx @angular/cli@latest new`, `pnpm create playwright@latest` (with npm: `npx ...@latest`).
- Use the latest stable version of the package manager itself and pin it in the `packageManager` field of `package.json`. Do not assume Corepack is available: check first, and do not depend on it.
- Use the current **Node.js LTS** version; record it in `package.json` (`engines`) and an `.nvmrc` file.
- Avoid deprecated APIs (see also "Framework best practices").
- If the latest version of one library is not compatible with another, choose the newest compatible combination and tell the user why.
- In the plan (step 5), list the versions that will be used.

### Framework best practices

- Write every part of the app the way its framework currently recommends: follow the official documentation and style guide of the installed version, not older tutorials and not memory. Look it up when unsure.
- Use the modern approach consistently. Do not mix it with the older one in the same project.
- Only stable APIs: nothing marked experimental or developer preview, unless the user asks.
- If a chosen library does not support the modern approach yet, tell the user before working around it.
- In the plan (step 5), name the main best practices that will be applied.
- Angular (check each point against the installed version):
  - zoneless change detection, no `zone.js`;
  - signals for all state: `signal`, `computed`, `input()`, `output()`, `model()`, signal queries, and the signal-based APIs for loading data and for forms where they are stable;
  - RxJS only where an API requires it or for real event streams, converted to signals at the edge (`toSignal`); no state held in subjects;
  - standalone components, `inject()` instead of constructor injection, built-in control flow (`@if`, `@for`, `@switch`), `@defer` for heavy parts;
  - lazy-loaded routes.
- Node.js: ES modules, `async`/`await`, built-in modules (`node:` imports) before third-party packages.
- Other frameworks: apply the same idea, e.g. the current recommended component and state style from their official docs.

### Simple, self-explaining scripts

- Every common task has exactly one short script in the root `package.json`, with a plain English name:

  | Script | What it does |
  | --- | --- |
  | `dev` | start the app (frontend and backend) in development mode |
  | `build` | build everything for production |
  | `test` | run the unit tests |
  | `e2e` | run the end-to-end tests |
  | `lint` | check the code style |
  | `format` | format all files |

- If there is a database, add `db:migrate` (apply all open database migrations) in the same style.
- Checking the dependencies for known security problems needs no script: the package manager has it built in (`pnpm audit`). List it in the README table next to the scripts.
- The user only needs to know `pnpm <script>` (e.g. `pnpm dev`); no tool-specific commands like `nx run-many ...` have to be remembered. The scripts wrap them.
- No long, cryptic command chains in a script. If a task needs several steps, put them in a small, commented script file (e.g. `scripts/setup-database.mjs`) and call that.
- The README has a table of all scripts with a one-line explanation each.
- Scripts work the same on Windows, macOS and Linux: no inline environment variables (`NODE_ENV=production ...`) and no Unix-only commands (`rm -rf`, `cp`); use cross-platform tools or a small Node script instead.

### Always pay attention to performance

- Build for good performance from the start, e.g.:
  - lazy-load routes/feature areas,
  - Angular: zoneless change detection with signals, `@defer` for heavy parts, `track` in `@for`,
  - set bundle size budgets in the build config,
  - optimized images (`NgOptimizedImage` or equivalent),
  - backend: avoid N+1 queries, add database indexes for frequent queries, paginate large lists.
- Prefer small, focused libraries over large ones that are only partly used.
- **Whenever a choice costs performance, tell the user before doing it**: what costs performance, roughly how much (e.g. bundle size, load time, server load), and a lighter alternative. This applies to answer options in the questions too: mention it in the option's `description`.
- Mention performance-relevant trade-offs in the plan (step 5).

### The project carries its own AI instructions

Everything an AI assistant needs to know is committed in the project itself. Whoever clones the project gets it, without this recipe.

- `AGENTS.md` in the project root is the shared file that many AI coding tools read (<https://agents.md>). It contains:
  - what the app is, in two or three sentences;
  - the language rule: everything written into the project is English (code, identifiers, comments, commit messages, documentation and the AI files themselves), while the assistant talks to the user in the user's language;
  - every decision (stack, package manager, repository structure, test frameworks, database tool, CI, hosting, main device, installable app or not) **with its reason in one sentence**, so that a later assistant does not "improve" a deliberate choice such as plain Node.js or "no ORM";
  - the folder structure;
  - the table of commands;
  - the rules;
  - a section "How to add a feature".
- The rules are written out so that they can be followed, not only named: "security" alone is useless, the checklist is what counts. Write them as short bullet points.
- Only what applies to this project: no Angular points in a Vue project, no database rules without a database, no login rules without a login.
- The file must make sense on its own: no mention of this recipe, its rounds or its steps.
- `CLAUDE.md` in the project root starts with the line `@AGENTS.md` (this imports the shared file) and then only contains what is specific to Claude Code, e.g. a pointer to the project skill. GitHub Copilot reads `AGENTS.md` directly, so it needs no file of its own: do not add a `.github/copilot-instructions.md`. Never keep the same rule in both files.
- Length: aim for less than 200 lines in `AGENTS.md`; longer files are followed less reliably. If it does not fit, move the detailed checklist of one area into its own file (e.g. `docs/ai/security.md`). Such a file is not loaded automatically, so the points that always apply stay in `AGENTS.md` in short form, with a line saying when the detailed file must be read.
- Keep it current, like the `.gitignore`: when a decision changes, a library is added or replaced, a command is added or the folder structure changes, update `AGENTS.md` in the same commit.
- The files are public: no secrets, no names of persons, no email addresses, no paths of this machine.
- If a generator created AI instruction files of its own (e.g. `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`), merge them: keep what is useful, never leave two files that contradict each other, and check that `.gitignore` does not exclude them.

"How to add a feature" in `AGENTS.md` is a short checklist:

1. Create a branch `feature/<short-name>`.
2. Plan first: which files, which new dependencies (with reason, link, and what they cost in performance or security), which database changes.
3. Build it by the rules: texts through translation keys in every language (English first), responsive, accessible, input checked on the server, a migration for every database change.
4. Tests: unit tests for the logic, an E2E test for the main path at phone and desktop size.
5. Update `README.md`, `AGENTS.md` and `.gitignore` if commands, decisions, structure or generated files changed.
6. Run `lint`, `test`, `build`, `e2e` and the dependency audit, and fix what fails.
7. Commit on the feature branch. Do not merge or push unless asked.

Project skill `new-feature`, committed in two identical copies because the tools read different folders: `.claude/skills/new-feature/SKILL.md` for Claude Code and `.github/skills/new-feature/SKILL.md` for GitHub Copilot. Everyone who opens the project with one of them can type `/new-feature`. A change is always made in both copies.

- Frontmatter with `name: new-feature` (it must equal the folder name, or some tools do not load the skill) and a `description` that says when to use it.
- It is short (about 30 lines): ask what the feature should do and for whom if that is not clear, ask choices as clickable questions with a recommended option first, show the plan and wait for the user's OK, then follow "How to add a feature" in `AGENTS.md`.
- It does not repeat the rules; it points to `AGENTS.md`. It says that the assistant talks to the user in the user's language and writes everything in the project in English.

## Asking questions

Ask all questions in fixed rounds, with the assistant's own tool for clickable questions (in Claude Code: AskUserQuestion). Without such a tool, or if it has no multi-select, ask each round as a numbered list in a text message and wait for the answer. If the user cannot be asked at all (e.g. an agent that runs unattended), stop after writing the plan of step 5 and build nothing: never build on assumed answers.

- Do not ask again what the user has already said.
- **Always make suggestions**: in every question, the recommended option comes first and its label ends with "(Recommended)".
- Every option has a one-sentence `description` explaining why it fits (or does not fit) this project.
- Every multi-select question has an explicit "none" option (e.g. "No additional feature needed"), so the user never has to type that.
- The field names used here (`header`, `label`, `description`, `multiSelect`) and these limits are those of Claude Code's tool: max 4 questions per call, 2–4 options per question, `header` max 12 characters; "Other" with free text is added automatically. With another assistant, use the matching fields and limits of its tool.

### Links to third-party tools

The user should be able to read up on every tool that is offered.

- Every option that names a third-party tool ends its `description` with the tool's official link as a plain URL (e.g. `... https://playwright.dev`). The link goes into the `description`, never into the `label`. Do not put the links into a text message before the question instead: the user may only see the question dialog while choosing.
- Take the link from the table below. For a tool that is not in the table (e.g. UI libraries for React, Vue or Svelte, cloud providers, login providers), look up its official website when asking; for an npm package, `npm view <package> homepage` shows it. Never write a URL from memory. If no official site can be confirmed, use `https://www.npmjs.com/package/<name>`.
- The plan (step 5) lists every chosen tool with its link, and the project README gets a table of the tools used with their links (step 6).

| Tool | Official link |
| --- | --- |
| Angular | <https://angular.dev> |
| Next.js (React) | <https://nextjs.org> |
| Nuxt (Vue) | <https://nuxt.com> |
| SvelteKit (Svelte) | <https://svelte.dev/docs/kit> |
| Node.js | <https://nodejs.org> |
| NestJS | <https://nestjs.com> |
| Express | <https://expressjs.com> |
| Playwright | <https://playwright.dev> |
| Cypress | <https://www.cypress.io> |
| WebdriverIO | <https://webdriver.io> |
| Vitest | <https://vitest.dev> |
| Jest | <https://jestjs.io> |
| Angular Material | <https://material.angular.dev> |
| PrimeNG | <https://primeng.dev> |
| Tailwind CSS | <https://tailwindcss.com> |
| pnpm | <https://pnpm.io> |
| pnpm workspaces | <https://pnpm.io/workspaces> |
| npm | <https://docs.npmjs.com> |
| Yarn | <https://yarnpkg.com> |
| Nx | <https://nx.dev> |
| GitHub Actions | <https://docs.github.com/en/actions> |
| GitLab CI | <https://docs.gitlab.com/ci/> |
| Azure Pipelines | <https://learn.microsoft.com/en-us/azure/devops/pipelines/> |
| Transloco | <https://jsverse.gitbook.io/transloco> |
| @angular/localize | <https://angular.dev/guide/i18n> |
| SQLite | <https://sqlite.org> |
| Node.js built-in SQLite module | <https://nodejs.org/api/sqlite.html> |
| PostgreSQL | <https://www.postgresql.org> |
| Supabase | <https://supabase.com> |
| Drizzle | <https://orm.drizzle.team> |
| Prisma | <https://www.prisma.io> |
| TypeORM | <https://typeorm.io> |
| Auth0 | <https://auth0.com> |
| Microsoft Entra ID | <https://learn.microsoft.com/en-us/entra/> |
| Docker | <https://www.docker.com> |
| Prettier | <https://prettier.io> |
| ESLint | <https://eslint.org> |

## Steps

### Step 1: Understand the goal

First ask in one sentence (plain text, no tool): **What should the application do, and who is it for?**

Then **round 1**, one call with four questions:

1. **Type of application** (single select, header "Type")
   - Static website (info, portfolio, landing page)
   - Internal tool (for me or a team)
   - Public app with users
   - Quick prototype
2. **Required features** (multi select, `multiSelect: true`, header "Features")
   - No additional feature needed
   - Login / user accounts (an admin area counts as this)
   - Email notifications
   - File upload
3. **Where should it run?** (single select, header "Hosting")
   - Locally on my machine only
   - Own server / company server
   - Cloud hosting (e.g. Vercel, Netlify, Azure)
   - Not sure yet
4. **Which device is it mainly used on?** (single select, header "Main device")
   - Desktop first — e.g. internal tools with large tables and forms
   - Mobile first — e.g. public pages and apps that are used on the go
   - Both equally

   The app is responsive in every case (fixed rule); the `description` of each option says so. Which one is "(Recommended)" depends on the goal the user described: desktop first for internal tools, mobile first for public websites and apps, both equally if the goal does not say.

### Step 2: Choose technologies (round 2)

One call with up to four questions. Defaults are recommended first unless the project clearly needs something else; if you deviate from a default, say why.

1. **Web framework** (header "Framework") — default: **Angular**
   - Angular (Recommended)
   - React (Next.js)
   - Vue (Nuxt)
   - Svelte (SvelteKit)
2. **Backend** (header "Backend") — default: **Node.js**. Skip only for a static website without data.
   - Plain Node.js without a framework — no dependency, fastest; routing and input checks are written by hand
   - Node.js with NestJS — structure similar to Angular, more packages
   - Node.js with Express — small routing framework, one dependency
   - No backend

   Which one is "(Recommended)" depends on the size: plain Node.js for prototypes and small apps, NestJS for larger apps (login, many endpoints, several developers).
3. **E2E test framework** (header "E2E tests")
   - Playwright (Recommended)
   - Cypress
   - WebdriverIO
4. **Unit test framework** (header "Unit tests") — one answer for frontend and backend. If the chosen framework does not work well in one of the two (check its current docs), say so in the plan and use the generator's default there.
   - Vitest (Recommended) — fast, little configuration
   - Jest — widely used, slower
   - The one the framework's generator sets up by default — no extra setup

### Step 3: Project setup (round 3)

One call with four questions:

1. **Component library** (header "UI library") — offer options that match the framework chosen in round 2. For Angular:
   - Angular Material (Recommended)
   - PrimeNG
   - Tailwind CSS only (no component library)
   - Plain CSS
2. **Package manager** (header "Package mgr") — default: **pnpm**
   - pnpm (Recommended) — fast, saves disk space, strict about dependencies
   - npm — comes with Node.js, nothing extra to install
   - Yarn
3. **Repository structure** (header "Monorepo") — default: **monorepo with Nx**
   - Monorepo with Nx (Recommended) — frontend, backend and shared code in one repo, with caching and generators
   - Monorepo with pnpm workspaces only — simpler, no extra tool
   - Single project (no monorepo) — only for very small apps without a backend
4. **Automatic checks on every push (CI)** (header "CI") — recommend the option that matches where the code will be hosted; if that is unknown, GitHub Actions.
   - GitHub Actions (Recommended)
   - GitLab CI
   - Azure Pipelines
   - None for now — fine for local prototypes

### Step 4: Details (rounds 4 and 5)

**Round 4.** Only ask what is relevant after rounds 1 to 3:

- **Additional languages** besides English (multi select, header "Languages"): None for now (English only), German, French, Spanish.
- **i18n library**, suggestions matching the framework (for Angular: Transloco (Recommended) for switching language at runtime, or @angular/localize).
- **Database** (header "Database") — default: **SQLite**. Always ask when there is a backend; "no database" is a valid answer.
  - SQLite (Recommended) — a single file, no server needed
  - PostgreSQL — for larger public apps with many users
  - Hosted service (e.g. Supabase, Azure SQL)
  - No database
- **Login** (header "Login"), only if "Login" was selected. Recommend the first option that fits the project; the own login is never the recommended one (security rule), and its `description` names the risk.
  - External provider (e.g. Auth0, Entra ID) — passwords are never stored in the app
  - Established login library for the chosen backend — look up the current one
  - Simple own login — least secure: passwords, sessions and resets are our own responsibility

**Round 5.** Follow-up questions that depend on earlier answers. Skip the round if none applies:

- **Database access** (header "DB access"), only if a database was chosen in round 4. Offer tools that fit the chosen backend and database, and name the weight of each in its `description` (performance rule). For Node.js:
  - Drizzle — lightweight, queries read like SQL, migrations included
  - Prisma — very readable schema file, more tooling, heavier
  - TypeORM — classic NestJS integration, works with decorators
  - No ORM — plain SQL through the database driver, plus a small migration script

  Which one is "(Recommended)" depends on the backend: "No ORM" for plain Node.js with SQLite (Node's built-in `node:sqlite` module needs no package; check that it works on this machine first), Drizzle otherwise.
- **Installable app (PWA)** (header "PWA"), only if "Mobile first" was chosen in round 1:
  - No, a normal website — nothing extra; recommended unless the goal mentions installing or offline use
  - Installable — icon on the home screen; needs a manifest, icons and a service worker (some extra code and a longer first load)
  - Installable and readable offline — also keeps loaded content available without internet; more code and more testing

  Name the costs in each `description` (performance rule). If the app has a login, the offline option stores data on the device: its `description` names that risk and it is never the recommended option (security rule).
- **Cloud provider** (header "Cloud"), only if "Cloud hosting" was chosen in round 1. Offer only providers that fit the stack: pure static hosts do not fit an app with its own backend server.

### Step 5: Confirm the plan

First check the tools on this machine (`node --version`, `git --version` and the chosen package manager). If one is missing or too old for the chosen frameworks, tell the user what to install and how. Do not install or upgrade system-wide tools without asking.

Before creating any files, summarize in the user's language:

- the project name, which is also the folder name (lowercase with hyphens); suggest one if the user has not given one
- the chosen stack, package manager and repository structure, one sentence of reasoning each
- the versions that will be used
- the official link of every chosen third-party tool, so the user can read up on it
- the test frameworks, the database tool, the CI system and what will be prepared for hosting
- the main framework best practices that will be applied
- everything that costs performance, with a lighter alternative
- the main security measures that will be built in, and everything that lowers security, with the safer alternative
- the main device, and whether the app becomes installable (PWA) and what that costs
- the accessibility target and what will be tested for it
- the AI files that will be created (`AGENTS.md`, `CLAUDE.md`, the project skill `new-feature`)
- the planned folder structure
- the branch name
- the first steps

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
2. Set up git:
   - The project needs its own repository. Run `git rev-parse --show-toplevel` inside the new folder: if the result is not the project folder itself (a generator skips `git init` when it runs inside another repository), run `git init -b main` there.
   - If the project folder lies inside another git repository, add the folder to that outer repository's `.gitignore`.
   - Make sure the first branch is called `main`, commit the generated skeleton there, then create the working branch.
3. Set up formatter, linter and `.gitignore`, and the simple root scripts (`dev`, `build`, `test`, `e2e`, `lint`, `format`).
4. If the app has configuration values: `.env` in `.gitignore`, a committed `.env.example`, and one config module that checks the values at startup.
5. Set up security as the security rule says. With a backend: input validation, security headers, CORS, request limits and error handling, before the first endpoint is written.
6. Set up i18n with English as default language, plus translation files for the other chosen languages.
7. If a database was chosen: set up the database tool, the schema, the first migration and the `db:migrate` script.
8. Build a small working example page (responsive, accessible, designed for the main device first, with a language switcher) and, if there is a backend, one example endpoint. If an installable app (PWA) was chosen, set it up now as the responsive rule says.
9. Set up the unit test framework and the E2E test framework, each with at least one test for the example, plus the tests the security rule and the accessibility rule ask for. The E2E test runs at a phone-sized and at a desktop-sized viewport.
10. If a CI system was chosen: add its workflow file. On every push and pull request it installs with the pinned Node.js and package manager versions, then runs `lint`, `test`, `build` and `e2e` through the root scripts, and the package manager's audit command. A fresh checkout has no `.env`, no database and no test browsers, so the workflow must first provide the config values (test values from `.env.example` or CI variables, never real secrets in the file), run `db:migrate` and install the E2E browsers.
11. Prepare hosting according to the round 1 answer. Only create files, never deploy:
    - **Local only** or **not sure yet**: nothing extra; the README says that deployment is not set up yet.
    - **Own server**: a `Dockerfile` (multi-stage build, small final image) and `.dockerignore`, plus a compose file if there is more than one service. Check `docker --version`; build the image once if Docker is installed.
    - **Cloud hosting**: the configuration file of the provider chosen in round 5.
12. Write `README.md` (English): what it is, how to start it, the table of scripts, how to run the tests, how configuration and `.env` work, how to deploy, how it is structured, and a table of the third-party tools used (name, what it is used for, official link).
13. Write the AI instructions as the rule "The project carries its own AI instructions" says: `AGENTS.md`, a `CLAUDE.md` that imports it, and the project skill `new-feature` in both folders. Check `AGENTS.md` against the list of fixed rules of this recipe: every rule that applies to the project must be in it as text.
14. Verify: run `lint`, `test`, `build` and `e2e` once (the E2E runner starts the app itself), and the package manager's audit command. Fix problems before finishing.
15. Check `git status` against the `.gitignore` rule, then commit on the working branch.

### Step 7: Wrap up

Tell the user in their language: how to start the project, how to run the tests, what was created, which branch is active, and a sensible next step. Mention the AI files: `AGENTS.md` holds the rules for every AI tool, and `/new-feature` starts the next feature in Claude Code and GitHub Copilot.

Say plainly what was not verified on this machine, e.g. the CI workflow (it only runs after a push), a Docker image that could not be built, cloud configuration that was never deployed, or installing and offline use of a PWA.

For security, list what was built in and the result of the audit. Do not call the app "secure": say that no security review or penetration test was done, and name what is still open (e.g. HTTPS depends on the hosting).

For accessibility, say which automated checks ran. Do not call the app "accessible": say that no test with a screen reader and no test with real users was done.
