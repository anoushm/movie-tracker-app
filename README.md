# Movie Tracker

**Angular movie app** with an artificial intelligence (AI) chatbot backed by a multi-agent .NET application programming interface (API), shipped through a staging slot that must pass Playwright end-to-end (E2E) tests before production via continuous integration and delivery (CI/CD).
API repo: [anoushm/movie-tracker-api](https://github.com/anoushm/movie-tracker-api). Live demo: https://green-mud-037bbdc1e.5.azurestaticapps.net.

## Features

The **pages** come from `src/app/app.routes.ts` and the sidebar in `src/app/app-shell/app-shell.component.html`.

| Page | Route | What it shows | Component folder |
| --- | --- | --- | --- |
| Popular | `/movies/popular` | The Movie Database (TMDb) popular list, searchable and paginated | `src/app/movie/movie-list-shell` |
| Top Rated | `/movies/top_rated` | TMDb top-rated list with star ratings | `src/app/movie/movie-list-shell` |
| Genre | `/movies/genre/:id` | TMDb discover filtered by genre id from the sidebar | `src/app/movie/movie-list-shell` |
| My Favorite | `/movies/favorite` | In-memory favorites added from any list | `src/app/movie/movie-list-shell` |
| Chatbot Search | `/movies/chatbot` | AI chat that answers movie questions and returns movie cards and trailers | `src/app/movie/movie-chatbot-shell` |

## Architecture

The **Angular single-page application (SPA)** calls TMDb directly for lists and the Container App API for chat.

```mermaid
flowchart LR
    U[User browser]
    SH[app-shell]
    LS[movie-list-shell]
    CS[movie-chatbot-shell]
    MS[movie.service.ts]
    ST[movie-store.ts<br/>NgRx signals]
    CH[chat.service.ts]
    T[TMDb REST<br/>representational state transfer<br/>api.themoviedb.org/3]
    A[Movie Tracker API<br/>Azure Container Apps]
    AG[Resolver + Main + Critic agents<br/>see API README]
    U --> SH
    SH --> LS
    SH --> CS
    LS --> ST
    CS --> ST
    ST --> MS
    ST --> CH
    MS --> T
    CH --> A
    A --> AG
```

Agent details live in [anoushm/movie-tracker-api](https://github.com/anoushm/movie-tracker-api).

## Chatbot flow

The **chat loop** is one `/start` call when `app-shell` provides a fresh `MovieStore` (the store's own `onInit` hook fires `loadChatId`), then one `/ask` POST per user message. The content component parses trailer links out of each message via `TrailerParser` before it renders.

```mermaid
sequenceDiagram
    participant U as User
    participant AS as app-shell
    participant CC as movie-chatbot-content
    participant ST as movie-store.ts
    participant SV as chat.service.ts
    participant API as Container App API
    AS->>ST: Provide MovieStore
    ST->>ST: onInit hook, loadChatId()
    ST->>SV: getChatId()
    SV->>API: GET /api/chat/start
    API-->>ST: { chatId }
    U->>CC: Open /movies/chatbot, type, send
    CC->>ST: sendChatMessage(text)
    ST->>SV: sendChatMessage(chatId, text)
    SV->>API: POST /api/chat/{chatId}/ask
    API-->>SV: { funnyFact?, messages[] }
    SV-->>ST: mapped messages, movieList
    ST-->>CC: chatResponse signal updates
    CC->>CC: TrailerParser splits text per message
    CC-->>U: Render answer, movie cards, trailer
```

## Tech stack

The **major versions** below come straight from `package.json`.

| Tech | Major version | Where |
| --- | --- | --- |
| Angular | 22 | `@angular/core` |
| TypeScript | 6 | `typescript` |
| Tailwind cascading style sheets (CSS) | 3 | `tailwindcss` |
| RxJS | 7 | `rxjs` |
| Playwright | 1 | `@playwright/test` |
| Azure Static Web Apps (SWA) deploy action | 1 | `.github/workflows/azure-static-web-apps-green-mud-037bbdc1e.yml` |

## CI/CD pipeline

The **push-to-main pipeline** (continuous integration and delivery, CI/CD) builds once, gates production on E2E against staging, then ships the same build.

```mermaid
flowchart TD
    P[Push to main]
    B[Checkout, Node 24.x<br/>npm ci --legacy-peer-deps<br/>playwright install]
    BL[npm run build]
    DS[Deploy to staging slot<br/>SWA deploy action v1]
    W[Wait, verify staging URL<br/>reject empty body or SWA 404]
    E[npm run e2e:ci<br/>against staging URL]
    F{E2E pass?}
    X[Fail job, no production deploy]
    DP[Deploy same build to production]
    P --> B --> BL --> DS --> W --> E --> F
    F -- no --> X
    F -- yes --> DP
```

A separate `close_pull_request_job` runs when a pull request (PR) targeting `main` closes and calls the SWA deploy action with `action: close`.

## E2E tests

The **Playwright suites** live under `e2e/`.

| Suite | What it covers |
| --- | --- |
| `e2e/popular` | `/movies/popular` loads, movie cards render with required elements |
| `e2e/top-rated` | `/movies/top_rated` shows 20 cards per page and expected titles |
| `e2e/my-favorite` | `/movies/favorite` empty state and search box |
| `e2e/genres` | Sidebar genre links navigate to `/movies/genre/:id` |
| `e2e/chatbot-search` | Chatbot page title and URL, heading, input and send-button visibility, funny-fact button when shown |
| `e2e/integration` | Shared navigation across the four main pages |

See [E2E-TESTING.md](./E2E-TESTING.md) for commands and troubleshooting.

## Run locally

The **two-terminal** flow: install once, keep the dev server running, then run Playwright in another terminal.

```bash
# Terminal 1: install, install Playwright browsers, start the dev server
npm ci
npm run e2e:install
npm start

# Terminal 2 (leave Terminal 1 running): run E2E against the local server
npm run e2e:local
```

`npm start` serves the app at `http://localhost:4200`. `npm run e2e:local` points Playwright at that URL via `cross-env`.
