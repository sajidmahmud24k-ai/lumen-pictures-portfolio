# LUMEN PICTURES — Animated Portfolio (Movie)

A fictional indie film studio portfolio site, built as a portfolio demo. The whole site is designed like a projection booth and edit bay: warm amber light in charcoal darkness, film grain, sprocket motifs, and a live timecode running in the navigation.

**Live demo:** https://sajidmahmud24k-ai.github.io/lumen-pictures-portfolio/

> LUMEN PICTURES is a fictional concept. The studio, films, and crew are invented for this demo — no real festivals, awards, or clients are claimed.

## Concept

- **Signature mechanic:** a live timecode HUD (`HH:MM:SS:FF` at 24fps) in the nav, with section slates showing their own TC ranges — the site feels like one long edit.
- **Palette:** charcoal `#0E0D0C`, ink `#181614`, amber `#E8A33D`, gold `#C9A04A`, cream `#F1E7D2`, maroon `#5A1A1F`.
- **Fonts:** Fraunces (display serif titles), Archivo (body/UI), JetBrains Mono (timecode and HUD labels).

## Sections

1. Film-leader preloader (3·2·1 countdown, under 1.2s)
2. Hero — counter-parallax film slider with per-film accent tint
3. Featured film — poster → footage morph with a 3-act ink-fill story
4. Films index — 4 fictional films with a Poster/Footage toggle
5. Sprocket filmstrip — native horizontal scroll-snap strip with a frame counter
6. Crew — 3 fictional portrait cards
7. Counters, screening-ticket CTA with demo email validation, FAQ
8. Footer — LUMEN wordmark as a screen (still montage clipped inside the letters)

## Tech

- One self-contained `index.html` — no build step
- GSAP 3.12.5 + ScrollTrigger for the slider, morph, counters, and timecode
- CSS scroll-driven animations (`animation-timeline`) inside `@supports` for the quiet layer (reveals, parallax, progress), with a visible base state on older browsers
- Lenis smooth scroll on desktop wheel only; native touch scroll on phones
- Transform/opacity-only animation, one motion at a time, pauses off-screen
- Self-hosted WebP stills (≤1200w, lazy-loaded), film-leader grain hidden on small screens
- Reduced-motion rest state, zero console errors, no horizontal overflow at 390px or 320px

## Fictional films

- **THE LAST PROJECTIONIST** — Drama · 98 min
- **MONSOON LETTERS** — Romance drama · 104 min
- **THE RICKSHAW PAINTER** — Fantasy drama · 111 min
- **STATIC** — Thriller · 92 min

Built by Sajid Mahmud as an animated-portfolio demo (Subject 2 — Movie).

## Folder guide

- `index.html` — the whole site (HTML + CSS + JS in one file, no build step)
- `assets/` — the 9 WebP stills the page uses: `hero-booth.webp` (hero),
  `poster-projectionist.webp` + `film-*.webp` (the 4 fictional films),
  `crew-*.webp` (the 3 crew portraits)
- `README.md` — this file

Nothing else is needed to run the site; GitHub Pages serves `index.html`
and `assets/` as-is.
