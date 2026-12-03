<div align="center">

<img src="public/favicon.svg" width="88" alt="Pop Nikki logo: a sprout in an orange pot">

# Pop Nikki

**A private plant diary for a dance team.**<br>
Tap the pot to log in. Dance to post.

[![CI](https://github.com/ReKey1/popNikki/actions/workflows/ci.yml/badge.svg?branch=dev)](https://github.com/ReKey1/popNikki/actions/workflows/ci.yml)
![Vue 3](https://img.shields.io/badge/Vue_3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Hono](https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white)
![D1 and R2](https://img.shields.io/badge/D1_%2B_R2-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)

</div>

Every member of the team got a plant, and every pot has an NFC sticker. Tapping it on a phone logs that member in. They post a photo of how their plant is growing, and a roulette rolls how long to dance (zero to three minutes) and to which song. The post, a _nikki_ (日記, "diary"), goes live in the shared garden once the dance is done.

It is a mobile-first web app running at [pop-nikki.party](https://pop-nikki.party), with one Cloudflare Worker serving both the Vue front end and the Hono API.

<table>
  <tr>
    <td align="center" width="25%"><img src="docs/screenshots/login.png" alt="Login screen asking the visitor to tap their plant's tag"><br><sub><b>Tap the pot</b> to log in</sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/garden.png" alt="The garden: a grid of every member's latest plant photo"><br><sub><b>The garden</b>, with new posts sealed until opened</sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/nikki.png" alt="A plant's diary with emoji reactions and earlier posts"><br><sub><b>A plant's diary</b>, with reactions</sub></td>
    <td align="center" width="25%"><img src="docs/screenshots/practice.png" alt="The practice screen counting down while a song plays"><br><sub><b>The practice</b> that publishes the post</sub></td>
  </tr>
</table>

<sub>Screenshots use sample members and illustrated plants. No real photos or member data are in this repo.</sub>

## Highlights

- **Passwordless NFC login.** A tag holds a random 128-bit token. The server stores only its SHA-256 hash, swaps it for an `HttpOnly` session cookie and redirects, so the token never stays in the address bar.
- **A timer the browser can't skip.** The dance time is rolled and stored on the server, and publishing is checked against the server's clock. The client's countdown is only for show.
- **Opens instantly.** The last garden is drawn from the device's cache while the API refreshes it, every page a member moves between is in the main bundle, and the Japanese font loads after the first paint.
- **No waiting on uploads.** The photo uploads in the background while the member spins the roulette. A failed upload can be retried without retaking the photo.
- **Private by default.** Photos are re-encoded in the browser to strip EXIF and GPS data, the storage bucket is private, and every file is served through the Worker after a session check.
- **Built to sit idle.** Everything runs on Cloudflare's serverless platform, which scales to zero and is sized for the free tier, so the site can go quiet for months with nothing to pay for or restart.

## Tech stack

| Layer         | Technology                                                                                                                                                                                                                             |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Front end** | [Vue 3](https://vuejs.org) (`<script setup>`, Composition API), TypeScript, [Vue Router](https://router.vuejs.org), [Pinia](https://pinia.vuejs.org), [VueUse](https://vueuse.org), [Vite](https://vite.dev)                           |
| **API**       | [Hono](https://hono.dev) on [Cloudflare Workers](https://developers.cloudflare.com/workers/), with Hono's cookie, CSRF, body-limit and secure-headers middleware                                                                       |
| **Database**  | [Cloudflare D1](https://developers.cloudflare.com/d1/) (SQLite), changed only through versioned migrations                                                                                                                             |
| **Files**     | [Cloudflare R2](https://developers.cloudflare.com/r2/) for photos, thumbnails and music, kept private and streamed through the Worker with HTTP Range support                                                                          |
| **Web APIs**  | Camera (`getUserMedia`), Canvas re-encoding, Web Audio fades, Screen Wake Lock and Vibration in the browser; Web Crypto in the Worker                                                                                                  |
| **Testing**   | [Vitest](https://vitest.dev): jsdom and Vue Test Utils for the app, and [`@cloudflare/vitest-plugin`](https://developers.cloudflare.com/workers/testing/vitest-integration/) to run API tests inside `workerd` against local D1 and R2 |
| **Tooling**   | `vue-tsc` type-checking, oxlint and ESLint, Prettier, GitHub Actions CI, Dependabot, Wrangler                                                                                                                                          |
| **Design**    | A token-based design system (`src/assets/tokens.css`) with self-hosted fonts from Fontsource: Archivo, Bungee, Rubik Spray Paint, JetBrains Mono and Zen Kaku Gothic New                                                               |

## Architecture

```mermaid
flowchart LR
  tag(["NFC tag on the pot"]) -- "tap: /tag?t=token" --> spa

  subgraph phone["Phone"]
    spa["Vue 3 SPA<br/>Pinia · Vue Router · VueUse"]
  end

  subgraph cf["Cloudflare · pop-nikki.party"]
    assets["Static assets<br/>SPA shell, CSP from _headers"]
    worker["Worker: Hono API<br/>/api/* and /tag"]
    d1[("D1 (SQLite)<br/>users · sessions · posts<br/>rolls · tracks · reactions")]
    r2[("R2, private<br/>photos · thumbnails · music")]
  end

  spa -- "page loads" --> assets
  spa -- "fetch + session cookie" --> worker
  worker --> d1
  worker -- "after a session check" --> r2
```

- **One Worker, two halves.** Vite builds the SPA in `src/` into static assets, and `server/` is the Hono app. In [`wrangler.jsonc`](wrangler.jsonc), `run_worker_first` sends `/api/*` and `/tag` to the Worker, and every other path falls back to `index.html` without running it.
- **Headers on both sides.** The Worker's responses get a strict CSP, `no-referrer` and `Cache-Control: no-store` from Hono middleware. The static pages get theirs from [`public/_headers`](public/_headers), with a year of immutable caching for Vite's hashed files.
- **The server decides.** Sessions, the roulette, the dance clock, draft limits and username rules all live in the Worker. The front end keeps only what it needs to draw the first screen.

### Posting a nikki

```mermaid
sequenceDiagram
  actor M as Member
  participant A as Vue app
  participant W as Worker (Hono)
  participant S as D1 + R2

  M->>A: Take a photo, write a note, send
  A->>A: Re-encode on a canvas (drops EXIF and GPS)
  A-)W: POST /api/posts, in the background
  W->>S: JPEGs to R2, a draft row to D1
  M->>A: Spin
  A->>W: POST /api/roll
  W->>S: Roll once and keep it until a post is published
  W-->>A: Dance time and song
  M->>A: Start
  A->>W: POST /api/posts/:id/start
  W->>S: Save music_started_at
  Note over M,A: Dance. The music fades in and out and the screen stays awake.
  A->>W: POST /api/posts/:id/publish
  W->>W: Has the rolled time passed on the server's clock?
  W->>S: Set published_at
  W-->>A: The nikki is live in the garden
```

### Data model

```mermaid
erDiagram
  users ||--o{ sessions : "logs in on"
  users ||--o{ posts : writes
  users ||--o| rolls : "has the next"
  users ||--o{ reactions : leaves
  users ||--o{ plant_views : "has seen"
  posts ||--o{ reactions : gets
  tracks ||--o{ posts : "danced to"
  tracks ||--o{ rolls : "picked in"

  users {
    int id PK
    text token_hash "SHA-256 of the tag token"
    text username "unique, NFKC-normalised"
    int revoked_at
  }
  sessions {
    text token_hash PK "SHA-256 of the cookie"
    int user_id FK
    int expires_at
  }
  posts {
    int id PK
    int user_id FK
    text photo_key "R2 key"
    int music_started_at
    int dance_seconds
    int published_at "NULL while a draft"
  }
  rolls {
    int user_id PK, FK
    int seconds
    int track_id FK
  }
```

The schema is in [`migrations/`](migrations). Timestamps are Unix epoch milliseconds, and a member's rows are removed with them (`ON DELETE CASCADE`).

## Security and privacy

The repo is public, so it holds no tokens, login links, photos, music or member data.

- **Logins:** only SHA-256 hashes of tag and session tokens are stored. An unknown or revoked tag gets a generic 404, and a tag tap replaces the session that device had.
- **Sessions:** `HttpOnly; Secure; SameSite=Lax` cookies set by the server. Logging out sends `Clear-Site-Data`, which removes the photos the browser cached.
- **Requests:** CSRF protection on the API, a strict Content Security Policy, `frame-ancestors 'none'`, `nosniff` and `Referrer-Policy: no-referrer`.
- **Uploads:** the server checks the type, the size and that the bytes start like a JPEG, and caps each member at 20 unposted drafts.
- **Usernames:** tidied on the server (NFKC, no invisible or control characters), so one name can't pass for another.
- **Lost tags:** one command revokes a tag and logs out every device it was used on. It can also issue a new tag for the same account.

## Project structure

```text
src/                Vue SPA
├── views/          one component per page: garden, plant, new post, practice, profile, claim
├── components/     Base* design-system components and feature components
├── composables/    roulette, polling, page colour
├── stores/         Pinia stores: session, garden, upload in progress
├── lib/            API client, image re-encoding, formatting
└── assets/         design tokens, motion and fonts
server/             Cloudflare Worker (Hono)
├── routes/         auth, posts, reactions, roll, tracks
└── lib/            sessions, tokens, roulette
migrations/         D1 schema, applied in order
scripts/            admin CLI: create tags, revoke tags, upload tracks
public/_headers     security and caching headers for the static pages
```

Tests sit next to the code they cover in `__tests__/` folders.

## Quality

- **Tests ship with every change.** Client tests mount real components with Vue Test Utils. Server tests call the Hono app inside `workerd`, Cloudflare's runtime, with the migrations applied before each test file.
- **CI** runs lint, the format check, type-checking, the tests and a production build on every push and pull request.
- **Branches:** work lands on `dev`, the default branch. `prod` is protected by a ruleset and changes only through a pull request with passing CI. Deploys are made by hand from `prod`.

## Getting started

Requires Node 22.18+ or 24.12+ (see [`.nvmrc`](.nvmrc)). Local development uses Cloudflare's local simulations of D1 and R2, so no Cloudflare account is needed.

```sh
npm install
npx wrangler d1 migrations apply popnikki --local   # create the local database
npm run users:create -- 1                            # make a tag and print its login link
npm run dev                                          # open the printed link to log in
```

| Task                          | Command              |
| ----------------------------- | -------------------- |
| Dev server (Vite + `workerd`) | `npm run dev`        |
| All tests                     | `npm test`           |
| Lint, with fixes              | `npm run lint`       |
| Type-check                    | `npm run type-check` |
| Production build              | `npm run build`      |
| Production build in `workerd` | `npm run preview`    |
| Deploy                        | `npm run deploy`     |

Login links are saved in `secrets/`, which is gitignored.

<details>
<summary><b>Running the site</b>: dance tracks and lost tags</summary>

### Add a dance track

Only upload a track the owner has confirmed permission for, and keep that record outside the repo.

Put `.mp3` (or `.m4a`) files in `music/`, which is gitignored. The file name becomes the title, so `music/Golden Hour.mp3` plays as "Golden Hour". Any length works: the music fades in, fades out when the practice ends, and loops if the song is shorter. Then run:

```sh
npm run tracks:add               # local, for the dev server
npm run tracks:add -- --remote   # production
```

It uploads each file to R2 and adds it to the `tracks` table. Running it again re-uploads the files but doesn't add duplicates. With no tracks, the server publishes a post as soon as its practice starts.

### Shut out a lost tag

If a tag is lost or its link gets out, revoke it. The tag stops working and every device it logged in is logged out.

```sh
npm run users:revoke -- <username> --remote
```

To move the member to a new tag instead, add `--replace --base-url https://pop-nikki.party`. It prints a new link for the same account, which keeps its name and nikki. The link is also saved in `secrets/`, which is gitignored.

</details>

## Further reading

- [plant-platform-plan.md](plant-platform-plan.md): requirements, design decisions and the reasoning behind the hosting choice
- [CLAUDE.md](CLAUDE.md): project conventions
