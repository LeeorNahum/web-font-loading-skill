---

## name: web-font-loading-skill

description: Guides correct font loading decisions to prevent FOUT (Flash of Unstyled Text). Use when choosing fonts, setting up typography, or working on any web surface where custom fonts are involved.
metadata:
  author: Leeor Nahum
  version: "1.0"

The goal on every surface is zero FOUT (Flash of Unstyled Text) — when a browser renders text in a fallback font before the custom font downloads, then "flashes" to the brand font. The right strategy is determined entirely by when and how the environment renders text.

## By environment


| Environment                               | FOUT risk                 | Notes                                                                                                                                                                                                                     |
| ----------------------------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Next.js (SSR)**                         | None with `next/font`     | Downloads font at build time, self-hosts, injects preload before first paint. Custom fonts safe.                                                                                                                          |
| **Nuxt (SSR)**                            | None with `@nuxt/fonts`   | Same build-time model as Next.js. Custom fonts safe.                                                                                                                                                                      |
| **Remix / React Router 7**                | Low if handled correctly  | No dedicated font module — fonts must be self-hosted and preloaded manually via route `links`. Avoid CDN.                                                                                                                 |
| **Astro / Gatsby (SSG)**                  | Manageable                | Fully static output; preloading in layout `<head>` works well. Self-hosting beats CDN.                                                                                                                                    |
| **Vite / CRA / plain SPA**                | High                      | Fonts load async after JS hydration, after first paint. System fonts only unless FOUT is explicitly handled.                                                                                                              |
| **Static HTML**                           | Risk unless preloaded     | Preload hints in `<head>` help. Self-hosted loads faster than CDN.                                                                                                                                                        |
| **WordPress / server-rendered PHP**       | Low if enqueued correctly | Server-rendered — preloading in `<head>` template eliminates most risk.                                                                                                                                                   |
| **Chrome extension popup/options/drawer** | None                      | Fonts bundle as local extension assets, load from local URL instantly. Custom fonts safe.                                                                                                                                 |
| **Injected content script**               | High                      | Runs inside an unknown host page. Host CSP may block font requests; `@font-face` injection is unreliable. System fonts only.                                                                                              |
| **Electron renderer**                     | None                      | Assets are local to the app bundle. Custom fonts safe.                                                                                                                                                                    |
| **Email clients**                         | Fragmented                | Apple Mail, iOS Mail, Samsung Mail support `@font-face`. Gmail (web + Android), Outlook (Windows), and Yahoo strip custom fonts entirely. Treat as progressive enhancement — expect fallback on a large share of clients. |
| **React Native / Expo**                   | Different model           | Font loading is async and must complete before text renders. Platform-specific loading APIs handle this; FOUT is not the concern — unloaded fonts simply block render.                                                    |


## Font sources

- **Raw CDN** (`fonts.googleapis.com` `<link>`) — always a runtime network request → FOUT risk on any surface, plus cross-origin latency and a third-party dependency
- **Build-time fetch** (`next/font/google`, `@nuxt/fonts`) — framework fetches from the CDN at build time and self-hosts the result; no runtime CDN call; safe
- **Self-hosted** — fastest, no cross-origin, no third-party dependency; best choice when no framework font utility exists

## Related: FOIT

FOIT (Flash of Invisible Text) — text is hidden while the font loads, then appears. The opposite trade-off from FOUT: no layout flash, but content is invisible during load. Generally worse for perceived performance than FOUT. Controlled by font-display behavior.