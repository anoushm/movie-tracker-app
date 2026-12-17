# README Showcase (frontend): Prompt

Run in Claude CLI from `C:\projects\dev\movie-tracker-app`. Step 0 creates the branch `docs/readme-showcase` from `main`.
Goal: replace the two-line `README.md` with a visual showcase of the Angular app, the AI chatbot, and the CI/CD pipeline that deploys to a staging slot, runs Playwright E2E (end-to-end) tests there, and only then deploys the same build to production.
This is a docs-only change. No code, config or workflow file changes.

---

## Rules

- Git and `gh` run from Windows only.
- Commit messages and PR text: no Claude attribution (no `Co-Authored-By`, no `Claude-Session`, no "Generated with Claude Code", no mention of Claude).
- Do not touch `.gitignore`.
- Edit only `README.md`. Commit this prompt file with it.
- Never stage or commit these pre-existing local changes: `.vscode/settings.json`, `copilot-instructions.md`, `movietracker-demo.mp4`. Leave them as they are.
- Temp files only in `C:\projects\temp`. Delete them when done.
- Do not delete branches, workflow runs or anything else. Do not merge the PR.
- Keep the file's existing line endings.
- Every fact must match the code on `main`: routes, components, services, endpoints called, package versions, workflow steps. Read the source before writing a line about it. If you cannot verify something, leave it out and list it in the report.
- Do not add anything not listed in Scope (no badges, no images, no new files, no extra sections). Name any extra idea in one line in the report.

## Writing style

- Visual first: Mermaid diagrams and tables over prose. GitHub renders Mermaid natively.
- Each diagram stays small and readable: about 12 nodes or fewer, short labels.
- Prose: max 2 sentences per paragraph. Short, plain, no filler.
- No em dashes anywhere.
- Spell out every acronym on first use, for example SWA (Azure Static Web Apps), E2E (end-to-end).
- Bold the key term in each section so a reader can scan.

## Scope: `README.md` (sections in this order)

1. **Title + TL;DR**: 2 lines. An Angular movie app with an AI chatbot backed by a multi-agent .NET API, shipped through a staging slot that must pass Playwright E2E tests before production. Link the API repo `anoushm/movie-tracker-api`. Link the live demo using the production URL from the latest successful `main` run of the SWA workflow (`gh run view --log`, line `Production URL:`); if you cannot confirm it, leave the link out.
2. **Demo**: before writing this section, ask the owner for a public video URL. `movietracker-demo.mp4` is about 405 MB, above GitHub's 100 MB file limit, so it must not be committed. If the owner gives no URL, leave this section out.
3. **Features**: table, one row per page from `src/app/app.routes.ts` (popular, top rated, genre, favorites, AI chatbot) with what it shows and the main component folder.
4. **Architecture**: flowchart. Angular components and services (`movie.service.ts`, `movie-store.ts`, `chat.service.ts`) calling TMDb (The Movie Database) directly for lists, and the Container App API for chat. Name the API's three agents in one node and link the API README for the details.
5. **Chatbot flow**: sequence diagram from the chatbot shell through `chat.service.ts`: start a chat, ask, render the answer, movie cards and trailer. Use the real endpoint paths from the code.
6. **Tech stack**: table from `package.json` with real major versions: Angular, TypeScript, Tailwind CSS, RxJS, Playwright, Azure Static Web Apps.
7. **CI/CD pipeline**: flowchart of `.github/workflows/azure-static-web-apps-*.yml` on push to `main`: build once, deploy to the `staging` slot, wait and verify the staging URL, run `npm run e2e:ci` against staging, then deploy the same build to production; a failing E2E stops the pipeline. Add the PR-close cleanup job in one line. Describe the push-to-`main` path only.
8. **E2E tests**: table of the suites under `e2e/` with what each covers, then one line linking `E2E-TESTING.md`. Do not edit `E2E-TESTING.md`; list anything stale in it in the report only.
9. **Run locally**: `npm ci`, `npm start`, and the local E2E command from `package.json`.

## Out of scope

- Any code, config, workflow or `E2E-TESTING.md` change.
- Images, GIFs, badges, screenshots, committing the video.
- The API repo (it has its own prompt).

---

## Steps

0. **Branch**: `git fetch`, switch to `main`, pull. Confirm `ci/fix-staging-url-handoff` is merged into `main`; if it is not, stop and report. Confirm the only local changes are the three files named in Rules (plus the untracked `speckit/readme-showcase/` folder, which comes along). Create and switch to `docs/readme-showcase`. If any check fails, stop and report.
1. **Facts first**: read the source for every item in Scope and write a short fact list to `C:\projects\temp\readme-app-facts.md`. Ask the owner for the demo video URL (Scope item 2). Write the README only from the fact list.
2. **Write** `README.md`.
3. **Validate**:
   - Every Mermaid block parses: from `C:\projects\temp`, run `npx -y @mermaid-js/mermaid-cli` on each block. Fix any that fail.
   - Every relative link and file path exists in the repo.
   - No em dashes: search the file for the em dash character.
4. **Codex review (local)**: run `codex exec`. Write the review prompt to a file in `C:\projects\temp` and pass it from that file with stdin closed (never inline, backticks break bash).
   Ask Codex to check: facts against the code, diagram accuracy, readability for a visitor, and the Writing style rules.
   Guardrails: stay focused on the README, cut inflated or overkill content, keep it simple without losing any section in Scope.
   Fix the findings and review again, up to 6 rounds, stopping early on approval. If Codex and you disagree on something you cannot resolve, stop and ask the owner instead of forcing approval.
5. **Commit and push**: stage only `README.md` and `speckit/readme-showcase/prompt.md`. Commit message:
   `docs: README showcase - features, AI chatbot flow, staging-slot E2E pipeline`
   Push `docs/readme-showcase` to `origin`.
6. **PR**: open a PR from `docs/readme-showcase` to `main`. Body: what changed, the list of diagrams added, and that no code changed.
7. **GitHub Codex review**: comment `@codex review` and wait. For every comment, fix it or reply with a short reason. Commit and push fixes, then request the review again. Repeat until Codex approves with no open comments, up to 6 rounds.
8. **Check rendering**: open the PR's rendered README on GitHub and confirm every diagram renders. Fix any that do not.
9. **Report** to the owner: PR link, Codex rounds (local and GitHub) with each finding and its fix or reply, facts you could not verify, stale items in `E2E-TESTING.md`, and the PR check status.

## Hard stops (report to the owner, then stop)

- Step 0 fails.
- Codex has not approved after 6 rounds, locally or on GitHub.
- You disagree with a Codex comment and one more round does not settle it.
- A Codex comment asks for a change outside this scope.

## Done when

- `README.md` opens with the TL;DR and shows the features, architecture, chatbot flow and CI/CD diagrams, all rendering on GitHub.
- Every fact matches the code on `main`.
- The PR is open, Codex-approved, with checks passing, and not merged.
