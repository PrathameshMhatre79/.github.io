# Sneha's Birthday Surprise — unlock-at-midnight website

A responsive Next.js/React birthday experience for Sneha, made by Prathamesh. The pre-birthday screen renders ONLY the full-screen countdown. The birthday experience is not rendered into the page until 14 December 2026, 00:00 India Standard Time (UTC+05:30).

## Run locally

```bash
npm install
npm run dev
```
Open http://localhost:3000

## Build a static site

```bash
npm run build
```
The project exports a static site to `out/`. Upload the contents of `out/` to Netlify, Vercel static hosting, or another static host. This uses Next.js static export.

## Photos

The gallery contains 53 unique photographic images extracted from the uploaded 22-page photobook PDF. Photos are in `public/photos/` as optimized WebP files. The gallery, timeline and memory sky reuse this collection.

## Music

Add an MP3 you own or are licensed to use at `public/audio/romantic-instrumental.mp3`. The player button is included and remains muted until the visitor taps it (browser autoplay restrictions).

## Important date

The unlock timestamp is in `app/page.tsx`:
`2026-12-14T00:00:00+05:30`
Change it only if the birthday date/time changes. The app uses the browser's current clock; a device with an incorrect clock can affect local unlock timing. For strict server-enforced secrecy, use a server-side gate and do not deploy the full assets publicly before unlock.

## Tech

Next.js, React, Tailwind CSS v4, Framer Motion, GSAP, Lucide icons, CSS animations.
