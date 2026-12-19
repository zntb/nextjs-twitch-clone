# Next.js Twitch‑Style Livestreaming Starter

[![Next.js](https://img.shields.io/badge/Next.js-App%20Router-000)](https://nextjs.org/) [![TypeScript](https://img.shields.io/badge/TypeScript-Strict-3178C6)](https://www.typescriptlang.org/) [![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC)](https://tailwindcss.com/) [![Clerk](https://img.shields.io/badge/Auth-Clerk-6C47FF)](https://clerk.com/) [![Prisma](https://img.shields.io/badge/ORM-Prisma-2D3748)](https://prisma.io/) [![LiveKit](https://img.shields.io/badge/RTC-LiveKit-FF4D4D)](https://livekit.io/) [![UploadThing](https://img.shields.io/badge/Uploads-UploadThing-000)](https://uploadthing.com/)

A minimal, modern foundation for building a Twitch‑like livestreaming app with **Next.js 14 App Router + TypeScript**, **Clerk** for auth, **Prisma** for data (PostgreSQL), **LiveKit** for real‑time video, **UploadThing** for thumbnails, and **Tailwind CSS** for styling.

---

## Problem statement

Building a production‑feel livestreaming platform requires stitching together many moving parts—authentication, real‑time video, channel metadata, thumbnails, role‑based access, and a database that plays nicely with server components. Most examples focus on one piece at a time, which makes it hard to see **how the whole stack fits together**.

> This repository provides a **clean, end‑to‑end starting point** showing how to combine these tools into a cohesive app: creators sign in, set up LiveKit stream keys, go live, and viewers open a channel page to watch and chat.

---

## Live demo

- Preview: **[https://nextjs-twitch-clone-one.vercel.app](https://nextjs-twitch-clone-one.vercel.app)**

> Note: This is a developer preview. Some actions (e.g. starting a stream) depend on your environment keys/roles.

---

## Feature matrix

| Area      | Creator                                                       | Viewer                                                          |
| --------- | ------------------------------------------------------------- | --------------------------------------------------------------- |
| Auth      | Clerk sign‑in/sign‑up (webhook syncs users to the database)   | Home and search are public; sign in to watch channels           |
| Discovery | –                                                             | Recommended streams sidebar and search                          |
| Channels  | Dashboard: stream title, thumbnail, and chat settings         | Channel page with stream info and follow button                 |
| Streaming | LiveKit ingress (RTMP or WHIP) for OBS or another encoder     | Live playback from the LiveKit room                             |
| Chat      | Enable/disable chat, followers‑only mode, slow mode           | Live chat over LiveKit plus a community list                    |
| Social    | Community list                                                | Follow/unfollow and block users                                 |
| Data      | Prisma models: `User`, `Stream`, `Follow`, `Block`            | –                                                               |
| UI        | Tailwind CSS and Radix‑based UI components                    | Responsive channel/watch pages                                  |

> Scope is intentionally lean so you can extend it (VODs, notifications, analytics, categories, etc.).

---

## What’s inside

- **Next.js App Router** with Server Components and Server Actions
- **Clerk** authentication with webhook user sync
- **Prisma** schema for PostgreSQL (`User`, `Stream`, `Follow`, `Block`)
- **LiveKit** playback with `@livekit/components-react` and RTMP/WHIP ingress keys for publishing
- **Live chat** with followers‑only mode and slow mode
- **Follows, blocking, and a community list**
- **Search** and a recommended stream sidebar
- **UploadThing** for stream thumbnails
- **Tailwind CSS** utility‑first styling and **Zustand** for client state

### Project structure

```text
actions/      # Server Actions (stream, ingress, follow, block, token, user)
app/          # Routes (App Router), layouts, pages, API routes, webhooks
components/   # Reusable UI components (stream player, chat, UI kit)
hooks/        # Custom React hooks
lib/          # Server utilities, services, Prisma client
prisma/       # Prisma schema (PostgreSQL)
public/       # Static assets and screenshots
store/        # Client state (Zustand)
```

---

## Quickstart

### 1) Prerequisites

- **Node.js** ≥ 18.17
- A **PostgreSQL** database (for example Neon or a local Postgres server)
- **Clerk** app (auth)
- **LiveKit** (Cloud or self‑hosted) for WebRTC and ingress
- **UploadThing** account (thumbnails)

### 2) Clone & install

```bash
git clone https://github.com/zntb/nextjs-twitch-clone
cd nextjs-twitch-clone
npm install
# or pnpm i / yarn / bun i
```

`npm install` also runs `prisma generate` through the `postinstall` script.

### 3) Environment variables

Create `.env` (or `.env.local`) in the project root:

```dotenv
# Auth (Clerk)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
CLERK_WEBHOOK_SECRET=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_SIGN_IN_FALLBACK_REDIRECT_URL=/
NEXT_PUBLIC_CLERK_SIGN_UP_FALLBACK_REDIRECT_URL=/

# Database (Prisma / PostgreSQL)
DATABASE_URL=
DIRECT_URL=

# LiveKit
NEXT_PUBLIC_LIVEKIT_WS_URL=
LIVEKIT_API_URL=
LIVEKIT_API_KEY=
LIVEKIT_API_SECRET=

# UploadThing (v6)
UPLOADTHING_SECRET=
```

> **Tip:** The Prisma schema targets PostgreSQL and uses `DIRECT_URL` for a direct database connection (Neon needs this for migrations/admin commands).

### 4) Database setup

```bash
npx prisma generate
npx prisma db push
# optional: npx prisma studio
```

Apply the schema to your database. Then set these webhook URLs:

- **Clerk** → `/api/webhooks/clerk` (syncs Clerk users into the database)
- **LiveKit** → `/api/webhooks/livekit` (updates stream live status)

### 5) Run dev server

```bash
npm run dev
# open http://localhost:3000
```

---

## How the streaming flow works

1. **Creator** signs in with Clerk and opens the creator dashboard (`/u/<username>`).
2. **Keys page**: the creator picks **RTMP** or **WHIP**. The app creates a LiveKit ingress and saves the ingress ID, server URL, and stream key in Prisma.
3. **Encoder**: the creator copies the server URL and stream key into OBS or another encoder and starts streaming.
4. **Live status**: LiveKit sends `ingress_started` / `ingress_ended` events to `/api/webhooks/livekit`, and the app updates `isLive`.
5. **Viewer** signs in, opens `/<username>`, and watches the LiveKit room. Chat appears when the creator enables it.

Exact workflows will vary with your LiveKit deployment (rooms, ingress, keys). Start simple locally, then harden for prod.

---

## Scripts

Common scripts (see `package.json` for the full list):

- `dev` – start local development
- `build` – production build
- `start` – run the production server
- `lint` – lint the codebase
- `postinstall` – run `prisma generate`

---

## Screenshots

### Home

![Home page with recommended live streams](public/screenshots/home.png)

### Search

![Search results for a stream](public/screenshots/search.png)

### Creator dashboard

![Creator dashboard with stream settings and chat](public/screenshots/channel.png)

### Sign in and sign up

![Sign in page](public/screenshots/sign-in.png)

![Sign up page](public/screenshots/sign-up.png)

---

## Roadmap ideas

- VODs and past broadcasts
- Channel about and schedule sections
- Notifications for followed channels
- Categories and tags
- Stream health and viewer analytics
- More sign-in providers and account settings

Contributions and issues are welcome!

---

## Troubleshooting

- **Prisma in Next.js dev**: Ensure a single Prisma client instance (`lib/db.ts`) and valid `DATABASE_URL` and `DIRECT_URL` values.
- **Prisma schema target**: The schema uses `postgresql`; SQLite and MySQL are not supported without changing the schema.
- **LiveKit connectivity**: Verify `NEXT_PUBLIC_LIVEKIT_WS_URL`, `LIVEKIT_API_URL`, `LIVEKIT_API_KEY`, and `LIVEKIT_API_SECRET`. Make sure your ingress/room is reachable from clients (use a tunnel for local testing).
- **Live status not updating**: Add a LiveKit webhook that points to `/api/webhooks/livekit`.
- **Clerk redirect URLs**: Add local and production URLs in Clerk (including `/sign-in` and `/sign-up`), and point the Clerk webhook to `/api/webhooks/clerk` with the matching `CLERK_WEBHOOK_SECRET`.
- **UploadThing errors**: This project uses `uploadthing` v6, so it needs `UPLOADTHING_SECRET` (not the `UPLOADTHING_TOKEN` used by v7).

---

## License

This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.

---

## Acknowledgements

Thanks to the teams behind Next.js, Clerk, Prisma, LiveKit, UploadThing, and Tailwind CSS. If you ship something with this starter, consider sharing your learnings with the community.
