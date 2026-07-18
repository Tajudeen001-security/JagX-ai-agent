# JagX — AI Coding Agent

A stateless coding assistant with two tiers (**JagX v1**, **JagX Pro**) powered by
NVIDIA's hosted model API. Web app deploys to Vercel; a native Android app
calls the same backend. No signup, no database, no stored conversations.

## 0. Rotate your NVIDIA API key first

The key you shared earlier is now compromised (it was pasted into a chat).
Go to https://build.nvidia.com → account/API keys → **revoke it** and
generate a fresh one before doing anything below.

## 1. Web app → Vercel

The Next.js app now lives at the **repo root** (not in a `web/` subfolder) —
this avoids the #1 mistake people hit: Vercel building the wrong directory
and failing with "No Next.js version detected."

```
npm install
```

Deploy:
1. Push this repo to GitHub.
2. Import it in Vercel (vercel.com → New Project → pick the repo).
3. **Leave Root Directory as `./`** (this is now correct since the app is at the root).
4. In Vercel → Project Settings → Environment Variables, add:
   - `NVIDIA_API_KEY` = your new key (never commit this — it's already in `.gitignore` via `.env.local`)
5. Deploy. You'll get a URL like `https://jagx-yourname.vercel.app`.

Test locally first if you want:
```
cp .env.example .env.local   # paste your real key into .env.local
npm run dev
```

## 2. Point the mobile app at your deployed API

Edit `mobile/app.json` → `expo.extra.JAGX_API_URL` to your real Vercel URL,
e.g. `https://jagx-yourname.vercel.app/api/chat`.

Or, better: don't hardcode it — set a GitHub Actions secret instead (next step),
so you never need to edit code to change environments.

## 3. GitHub Actions → build the APK

1. Repo → Settings → Secrets and variables → Actions → New repository secret:
   - Name: `JAGX_API_URL`
   - Value: `https://jagx-yourname.vercel.app/api/chat`
2. Push to `main` (or run the workflow manually from the Actions tab).
3. When it finishes, open the workflow run → **Artifacts** → download
   `jagx-debug-apk`. That's your installable APK.

This ships a **debug** APK (installable on any Android device, not signed
for the Play Store). See the comment in
`.github/workflows/build-apk.yml` for how to add real release signing
when you're ready to publish.

## Changing / switching models

Everything about which real model powers each tier lives in one file:
`web/lib/models.ts`. Change `nvidiaModel` for `jagx-v1` or `jagx-pro` to any
model ID from https://build.nvidia.com — nothing else needs to change, and
existing users of the app immediately get the new model under the same
familiar name.

## What "no data storage" means here

- The API route is stateless (`runtime = "edge"`, no DB call, no logging of message content).
- Vercel's own infrastructure logs are outside this app's control (standard for any host) — if you need zero-log guarantees, check Vercel's log retention settings for your plan.
- The mobile and web apps keep chat history only in memory, cleared on refresh/app close.

## Project structure

```
app/                 Next.js pages/routes (Vercel — repo root)
lib/                 Shared config (model mapping)
mobile/              Expo/React Native app — native Android chat client
.github/workflows/   CI that builds the APK on push
```
