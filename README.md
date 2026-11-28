# PharmaSense

Hypertension-focused medication and nutrition label-scan prototype (Expo / React Native).

**Status: Built, not yet in an app store**

Drug data is informational only and not medical advice. Check with a pharmacist or doctor before changing medications, diet, or treatment. Blood-pressure flags are a small curated list for education demos and must be reviewed by a licensed pharmacist before any real use.

## What it does

- Caches ~200 OTC and prescription drugs locally in SQLite (seeded from OpenFDA and RxNorm) for Search, Flashcards, Drug of the Day, and drug detail screens
- Scans medication and nutrition labels via camera (native) or photo upload (web); extraction goes through a server Claude vision route (`src/app/api/scan+api.ts`); photos are not saved
- Keeps a local **My medications** list and a daily **Sodium watch** log on device (no accounts, no cloud sync)
- **Ask AI** chats with Claude through `src/app/api/ask+api.ts`, grounded only in the local drug cache (no invented doses or brands)
- Shows curated blood-pressure relevance flags from `src/data/bp-flags.json` when a match is found (never generated freeform by the model)

**Tech:** Expo / React Native, Claude API (Anthropic), expo-sqlite, expo-router. Server routes read `ANTHROPIC_API_KEY` from the environment (and optional `ANTHROPIC_MODEL`); the key is not bundled into the client.

---

## Quick start (website demo)

No phone build required.

```bash
git clone https://github.com/zaidmajkhan/PharmaSense.git
cd PharmaSense
npm install
cp .env.example .env
```

Put your real key in `.env` (this file is gitignored):

```bash
ANTHROPIC_API_KEY=sk-ant-...
```

```bash
npm run demo:web
```

Open the URL Expo prints (usually `http://localhost:8081`). On a laptop the UI is phone-framed; on web use **Scan → Upload label photo**.

### Deploy a shareable web demo

```bash
npm install -g eas-cli
eas login
eas env:create --name ANTHROPIC_API_KEY --environment production --visibility secret
npm run deploy:server
```

---

## Tabs and screens

- **Home** — Scan CTA, My medications and Sodium watch summaries, Drug of the Day, recently viewed
- **Ask AI** — Claude chat grounded in the local cache; thread saved on device
- **Scan** — camera or library/upload → scan API → result screen
- **Search** — name / class / brand search; add to My medications from drug detail
- **Flashcards** — swipeable study cards

Also: Scan result, My medications, About/safety, Privacy (`/privacy`).

---

## How Ask AI works

The app never holds an Anthropic key. Ask AI posts to `src/app/api/ask+api.ts`, which:

1. Validates the request (message limits + RxNorm ids)
2. Rate-limits per install id and per IP
3. Looks up drug context from the server copy of `drugs.json`
4. Calls Anthropic with `process.env.ANTHROPIC_API_KEY`

Safety behavior in the prompt path: no doses/brands from the model, “see a doctor if…” notes, severe symptoms redirect to care.

---

## How label scan works

Scan posts image data to `src/app/api/scan+api.ts`, which:

1. Validates mime type and size
2. Rate-limits per install id and per IP
3. Calls Claude vision with `process.env.ANTHROPIC_API_KEY`
4. Returns structured JSON only (`labelType`, medication fields, nutrition/sodium fields, `confidence`, `rawText`, `reason`)
5. Does **not** log image bytes or `rawText`

Then on device/browser: medication names are matched against the local SQLite cache; BP flags come only from curated `bp-flags.json`; nutrition sodium can be logged to today’s local total (2,300 mg / 1,500 mg reference bars).

---

## Privacy

- No accounts and no cloud sync for meds or sodium logs
- Scan images are not saved — processed in memory, then discarded
- Keep patient name/address out of the camera frame when possible
- No analytics or tracking SDKs
- API keys stay in `.env` / EAS secrets, never in the client bundle

---

## Native phone setup (optional)

Requires Node.js LTS.

```bash
npm install
cp .env.example .env   # set ANTHROPIC_API_KEY
npx expo start
```

Camera Scan needs a dev/native build (`expo-camera`, `expo-image-picker`, `expo-dev-client`):

```bash
npx expo run:ios
# or
npx expo run:android
# or EAS: development (iOS) / preview APK (Android)
```

### Drug cache

`src/data/drugs.json` ships ~200 common drugs with RxNorm RxCUIs and brand names when available.

```bash
npm run seed      # refresh from OpenFDA / RxNorm (Node)
npm run seed:py   # same, Python
```

---

## Checks

```bash
npm run lint
npm run typecheck
npm test          # unit tests (ask/scan validation, drug match, bp flags, sodium math, …)
npm run test:ai   # live Anthropic boundary checks (needs ANTHROPIC_API_KEY)
```

CI runs lint, typecheck, and unit tests on every push. `test:ai` is manual-only.

---

## Deploy / native builds

```bash
npm install -g eas-cli
eas login
eas init
eas env:create --name ANTHROPIC_API_KEY --environment production --visibility secret
eas env:create --name ANTHROPIC_API_KEY --environment preview --visibility secret
npm run deploy:server

eas build --profile preview -p android
eas build --profile production -p ios
eas submit -p ios
```

After a web deploy, the privacy page is at `https://<your-deployment>.expo.app/privacy`.

---

## Project layout (high level)

```
src/app/(tabs)/     Home, Ask AI, Scan, Search, Flashcards
src/app/api/        ask+api.ts, scan+api.ts (server routes)
src/data/           drugs.json, bp-flags.json
src/db/             SQLite helpers (meds, sodium, usage)
src/server/         Anthropic + request validation / rate limits
tests/              Jest unit tests
```
