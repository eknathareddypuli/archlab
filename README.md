# ⬡ ArchLab — AI Architecture Diagram Generator

> **[arch.eknathalabs.com](https://arch.eknathalabs.com)** · Part of the [eknathalabs.com](https://eknathalabs.com) DevOps learning platform

Describe an architecture (or pick a template) and get an editable, animated diagram with real vendor icons, nested VPC / subnet / cluster boundaries, security and cost lenses, threat modelling, failure simulation and Terraform / Kubernetes / Compose scaffolds. Runs in one HTML file — no build step, no server. **Offline by default**: installable as an app, works with the network off, and makes no third-party requests. AI is opt-in (Claude with your own key, or a local model through Ollama).

![ArchLab](og-image.png)

## Features

**Generate**
- **AI mode** — Claude produces the diagram as JSON. Output is schema-validated and sanitised; on a malformed reply ArchLab retries once, then falls back to the offline parser. Pick Sonnet 5.5 (default), Opus 5.5, Haiku 5.5 or a custom model id.
- **Offline mode** — 29 templates plus a keyword parser; nothing leaves your browser.
- **Template browser** — searchable gallery with live thumbnails (press `T`).
- **Refine chat** — "add a cache after the API", "remove the CDN", "rename X to Y", "connect A to B". AI mode sends the current diagram to Claude; offline mode understands add / remove / rename / connect.

**Edit** (`E`)
- Drag nodes, connect, rename, duplicate, delete, add from a catalog with vendor icons; drop a node into a container to re-parent it. Full undo / redo, autosave to your browser.
- **Containers & boundaries** — groups nest (region → VPC → subnet / AZ / namespace) and are laid out as boundaries.
- Layout direction toggle (left→right / top→bottom) with animated morph.

**Understand**
- **Lenses** — Default, Security, Cost, Data, Blast, Latency; strokes and badges cross-fade in place.
- **Blast radius** — click a node and watch the impact ripple out hop by hop.
- **Failure simulation** — kill nodes or whole zones, run chaos mode, find single points of failure; shows degraded / down nodes and path availability.
- **Anti-patterns overlay** — heuristic checks (SPOF, exposed datastore, missing cache / queue / WAF, …).
- **Threat model** — STRIDE per component plus trust-boundary crossings; export as Markdown.
- **Explain this architecture** — typed narration (AI or offline) that walks the flow node by node.
- Step-by-step build, sequence view, minimap, DSL view.

**Build / Export** — every export carries an ArchLab watermark (see below)
- **IaC scaffolds** — Terraform (AWS / Azure / GCP), Kubernetes YAML, Docker Compose, Mermaid. Scaffolds are a starting point, not production-ready.
- SVG, PNG, PDF (print), design document (HTML / Markdown), DSL, project file (`.archlab.json`, re-openable).
- **Share link** — the whole diagram is compressed into the URL hash (`#s=`), nothing is uploaded.
- **Embed** — `?embed=1` read-only viewer with a "Made with ArchLab" badge; copy the iframe snippet from Export → Embed. `badge.svg` is included for READMEs.

**Polish** — animated edges and staggered node entrance, command palette (`Ctrl/⌘+K`), keyboard shortcuts (`?`), light / dark theme, minimap, `prefers-reduced-motion` respected, ARIA labels and visible focus rings.

**Offline & local (v3.1)**
- **Installable PWA** — `sw.js` caches the app on first visit; the header chip shows *Offline-ready*. Updates arrive through a "new version" bar, never silently.
- **Download a copy** — Export → *Download ArchLab* saves the whole app as one file; *with this diagram* embeds the current design so the file opens straight to it.
- **My library** — diagrams and up to 25 versions each, kept in your browser (IndexedDB). Rename, tag, search, restore, and **compare any version with the current diagram** (added / changed shown on the canvas).
- **Import** — Terraform (VPC/subnet nesting from references), docker-compose, Kubernetes YAML and Mermaid flowcharts (including `A & B` and subgraphs). Everything is parsed locally.
- **Export for other tools** — draw.io (`.drawio`) and Excalidraw (`.excalidraw`), both watermarked.
- **Cost estimate** and **compliance checklist** (PCI DSS v4, CIS v8, ISO 27001:2022, SOC 2 control families) — rough ranges and informational mappings, not a bill or an audit.
- **Present mode** (slides from the explanation, blast-radius slide, laser pointer) and **Quiz mode**.
- 12 architecture patterns with *use when / breaks when* notes, first-run tour, clickable lens counts, flow particles, inspector tabs, pinch / long-press on touch, print options (A3/A4/Letter/Tabloid, title block, legend), command-palette recents.
- **Local AI (optional)** — choose *Local model (Ollama)* in the AI box. Only `http://localhost:11434` / `127.0.0.1:11434` is allowed; start Ollama with `OLLAMA_ORIGINS` set to this site's origin.

**Case studies (v3.4, extended in v3.5)** — top-bar **Case studies** button, the hero card on the empty canvas, *Explore → Case studies*, or a link like `#case=uber&step=3`
- **34 system-design walkthroughs**, each built up from a single server in 5–6 stages with a scale label (“1 K users” → “1 B users”), animated flow, and an explanation of why each component arrives: URL shortener, rate limiter, notifications, WhatsApp, Uber, Netflix, Instagram, YouTube, Google Maps, Ticketmaster, Dropbox, food delivery, BookMyShow, train ticket booking (IRCTC-style), temple darshan ticketing, UPI-style payments, Twitter timeline, search autocomplete, web crawler, LLM chat — plus (v3.5) key-value store, leader election / locks, Google-Docs-style collaborative editing, stock matching engine, metrics monitoring, log aggregation, video conferencing, live streaming, e-commerce flash sale, multi-tenant SaaS, CI/CD platform, ad serving / RTB, recommendation system, digital identity / KYC.
- **v3.5 additions**: **Spot the flaw** (the final design is altered to hide one mistake; read the symptom, click the culprit), **Compare** (two final architectures side by side with a metrics table and shared/unique patterns; exports a watermarked .md), **Design** tab (API sketch, data model, “Why not X?” cards), **Regions** tab (choose deployment regions, see per-city read/write latency against the case’s budget — a distance-based teaching model, not a measurement), **Sources** tab (reading list: titles, publishers and years only, no links — verify before citing), **Share this step** deep links, and a progress badge on the top-bar button.
- Every stage adds components with a spring-in highlight and shows how much traffic it holds (computed by the Load simulation model, not hand-typed). Scrub, step, or press Auto.
- **What breaks at 10×** opens the load view at ten times the stage’s traffic. **Predict** asks you to click the component that saturates first, then reveals the answer.
- **Decision cards**, **request replay** (a dot travels the real edges with a caption per hop), **estimation drills**, a **quiz**, **interview mode** (pick the components for your design from a mixed list; scored on precision and recall), progress tracking, a simple review schedule, and a watermarked **scorecard** PNG.
- **Fork** copies any stage into the editor; **Design doc** exports the whole walkthrough as markdown; **Build-up GIF** and **animated SVG** export it (watermarked). 🔊 reads each stage aloud using the browser’s speech engine, where available.
- Your own diagram is untouched: it is restored on exit and is not auto-saved over while a case is open.
- Numbers and designs are **teaching simplifications**, not statements about any real company’s internals.

**Motion & polish (v3.2)**
- **Build-up** — groups first, then components in dependency order with a small spring, then connections draw themselves. Repeat visits skip the long version.
- **Typewriter prompt** (Tab accepts the suggestion), a **progress sweep and check** on the Generate button, and a **ghost skeleton** while an AI model is thinking.
- **Direct manipulation** — magnetic connect (snaps to the nearest target), alignment guides with gap labels while dragging, settle on drop, nodes shrink out on delete and spring back on undo, hover trace of the full upstream / downstream path with faster particles.
- **Failure simulation** — damage ripples hop by hop, dropped traffic scatters at the break, recovery heals in a green wave, and a timeline scrubber (with play) steps through the failure.
- **Analysis** — radial lens wipe, rolling lens counts, pulsing severe findings, cost bars and total that count up, a clickable compliance ring that filters the checklist.
- **Shell** — context bar with a real saved-state dot, progressive toolbar, panels that nudge the canvas, compact / comfortable density, a View-Transition theme reveal, an offline chip that shows a plug when the network drops, and a watermark stamp on every export.
- **Touch** — panels become draggable bottom sheets with snap points, one-time pinch / long-press hint, light haptics where the browser supports them.
- **Sound** is off by default (palette → *Toggle sound effects*). All motion uses shared timing tokens and turns off with *Reduce motion* or the system setting.

## Watermarks

Everything that leaves the app carries a visible "ArchLab · arch.eknathalabs.com" mark: SVG, PNG, animated SVG, GIF and WebM (every frame), PDF/print (tiled), design doc, DSL, project files, draw.io / Excalidraw files, every IaC scaffold and every report (load, availability, scorecard, failure scope, plan impact, story). A watermark is a deterrent and attribution, not protection — it cannot stop screenshots.

## Privacy & security

- No analytics, no visitor counter, no fonts or scripts from other sites. In the default build the only places the page may connect are itself, `api.anthropic.com` (only when you choose Claude AI) and your own Ollama on localhost.
- **Strict build:** `ARCHLAB_OFFLINE_ONLY=1 python3 build/build.py` sets `connect-src 'self'` and hides the AI button entirely.
- Your API key lives in `sessionStorage` (this tab only) unless you tick **Remember on this device**. It is sent only to `api.anthropic.com`.
- The CSP still needs `'unsafe-inline'` for scripts because the app uses inline handlers.
- AI output, imports and share-link payloads are validated and sanitised (markup stripped, colours whitelisted, reserved ids rejected, unknown edges dropped) before rendering.
- The service worker only handles same-origin requests and never touches cross-origin traffic. The privacy button in the header lists everything stored.

## Keyboard shortcuts

Press `?` in the app for the full list. Highlights: `Ctrl/⌘+K` command palette · `T` templates · `E` edit · `C` connect · `B` blast · `S` simulate · `X` explain · `A` anti-patterns · `I` IaC · `R` refine chat · `L` cycle lens · `M` minimap · `Ctrl+Z / Y` undo / redo · `Ctrl+S` save project · `Ctrl+P` print / PDF · `Ctrl+wheel` zoom · `Esc` close.

## Getting started

Use the hosted site, or open `index.html` locally. To self-host, serve the folder from any static host (GitHub Pages with the included `CNAME`, Netlify, S3…).

**Deploy these files together** (the service worker and manifest are separate files): `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `og-image.png`, `badge.svg`. The service worker registers only over http(s); opened from `file://` the app still works, it just isn't installable.

For AI mode paste an Anthropic key from [console.anthropic.com](https://console.anthropic.com) into the AI box. Offline mode needs nothing.

## Icons & licensing

Brand marks are the [Simple Icons](https://simpleicons.org) set (CC0 1.0), 65 brands embedded as SVG paths. AWS, Azure, Slack and similar brands that Simple Icons does not carry use original generic glyphs tinted in the vendor colour. Product names and logos remain the property of their owners and are used only to identify the technology. ArchLab itself is MIT-licensed.

## Tech stack

Vanilla HTML / CSS / JS, inline SVG. No framework, no bundler, no runtime dependencies. Share links use the browser's `CompressionStream`. Fonts: Syne, JetBrains Mono.

## Changelog

### v4.0 — animated explanations
- **Watch** (every case): auto-narrated build-up. Components appear one by one with their reason, requests flow through each step, then trade-offs. Pause, step, 1x/1.5x/2x, optional voice (browser speech, offline).
- **Flow** (every step of every case, and any diagram): requests animate hop by hop with link labels. **Break a component** to see where traffic stops and how much still works.
- **Load story** (every case): traffic ramps on each step's design until the first component fills, then the next step lifts the limit. Shows "holds to X req/s" per step.
- **Explain this diagram** (any template or your own): tier-by-tier tour (entry, security, compute, data, observability), request flow, worst single failure, load ramp, and a review grade. Status bar button, ⋯ menu and Ctrl K.
- All animations are rendered from the diagram data at runtime (no media files), respect reduced-motion, and are labelled simulated.

## v3.9
- **10 new case studies (44 total):** job scheduler, object store, payment gateway and ledger, Kafka-style log, multi-region active-active and DR, internal developer platform, feature flags and A/B, leaderboard, email delivery, config and service discovery. Each has steps, drills, quiz, replay, API, data model, why-not, sources, spot-the-flaw.
- **8 more internals lessons (16):** B-tree, Kafka log, TCP/TLS cost, connection pooling, CDN hit/miss, MVCC, replication lag, cache stampede.
- **Practice hub:** failure drills (answers computed from the diagram engine), estimation drills, trade-off cards, printable cheat sheets (latency, CAP/PACELC, HTTP, database picker).
- **About and limits** (illustrative figures, simulated results, simplified cases, interview use, privacy and data, exports, legal and trust), first-use notice, "Illustrative"/"Simulated" tags, disclaimers in the review report, local data backup file.

## v3.8
- Header: visible "Search or run a command" bar, **⋯** menu (Privacy, study plan, lessons, calculator); platform picker collapsed to a dropdown.
- Home: proof strip; returning-user dashboard (mastered, lessons, review due, streak, today's pick).
- Bottom status bar: components/links, holds-to req/s, single points of failure; **Layers** panel; **Comments** pins (stored locally, never exported); **Review** report (grade, pillars, findings; copy markdown, HTML, PDF).
- Export preview modal; presentation mode (arrow keys, Esc); roadmap stepper in the case library.
- Component swap as option cards; interview mode timer and live rubric; mobile **Today** tab.

## v3.7 (current)
- **Fixes to the v3.6 redesign** — a fresh visit now lands on the home screen (it used to auto-draw a template over it); the mobile header fits on one row; a stray panel shadow on the right edge is gone; toolbar buttons no longer truncate in edit mode.
- **Mermaid editor** — Export → Mermaid code: edit the code, apply it back to the canvas, copy as text or a markdown block, download `.mmd`.
- **Capacity calculator** — users, requests, read share, peak factor, payload, retention, replication → QPS, storage, bandwidth, cache and server count, each with its formula. One click sends the peak to the load model.
- **Design it yourself** — pick a case (✎ on a card, Practice tab, or "Interview me"), draw on a blank canvas, press Check for a score, what you have, what is missing and structural notes. Best score is kept per case.
- **Component swap** — click a database, cache, queue or load balancer, then Swap…: compare options side by side and see where the whole system saturates with each.
- **Internals mini-lessons** — 8 animated lessons (consistent hashing, Raft, quorum, two-phase commit, LSM write path, Bloom filter, token bucket, cache patterns) with a check question each.
- **Study flow** — stars and a Starred filter, per-step notes, a 2/4/8-week study plan that mixes cases and lessons, text size controls.

### v3.6
- **Home screen** — one prompt, three intents (Learn, Template, Import), Continue card for your last diagram, five starter chips.
- **Simpler top bar** — Export is primary, Lens collapses to the active lens, "Learn" shows progress.
- **Learning path** — case library in lanes, with a Resume card for your last case.
- **Focus mode** — `\` hides chrome; floating dock (Select, Add, Connect, Analyze, Learn, Ctrl K, Exit).
- **Case player** — segmented step timeline; panel docks beside the diagram instead of covering it.
- **Node card** — click a node for load, capacity, replicas, availability, and quick actions.
- **Mobile** — bottom tabs (Home, Canvas, Learn, Export); Home opens the tools sheet.

### v3.5
- **14 more case studies** (34 total) — key-value store, leader election / locks, collaborative editing, matching engine, metrics, logs, video calls, live streaming, flash sale, multi-tenant SaaS, CI/CD, ad serving, recommendations, identity / KYC.
- **Spot the flaw**, **Compare**, **API / Data model / Why-not** tab, **Regions & latency** tab, **Sources** tab, deep links (`#case=<id>&step=<n>`), top-bar **Case studies** button with progress count, and a hero card on the empty canvas.
- Every comparison export remains watermarked; mini-diagrams in Compare carry the ArchLab stamp.

### v3.4
- **Case studies** — 20 staged system-design walkthroughs with animated build-up, 10× load view, predict game, decision cards, request replay, estimation drills, quiz, interview mode, progress and scorecard, fork-to-editor, design-doc / GIF / animated-SVG export (all watermarked).
- Nodes accept `replicas` (fixed instance count) alongside `capacity` and `sla`; Load simulation honours it.
- Fixed: node-role detection no longer treats labels such as “Alpha” or “Charlie” as redundant clusters.

### v3.3
- **Load simulation** — an RPS slider (log scale) pushes traffic through the graph. Every component gets a capacity (service table, or `capacity` on the node), a fill bar and a replica badge; stateless tiers autoscale, databases don't. Saturated nodes glow and show a queue, particles wait in front of them and release in bursts (backpressure); edge thickness follows flow. A daily-curve slider replays 24 h of traffic. Reports the req/s where the first component saturates.
- **Availability math** — composite availability of the weakest request path (series multiply, parallel replicas combine as 1−(1−a)²), downtime per month/year, the weakest links, and what a second replica would buy. Override any component with `sla` (percent) on the node.
- **Well-Architected radar** — Reliability, Security, Cost, Performance and Operability scored from evidence in the diagram (every point is explained). The radar animates between the current design, a baseline you set, or any saved library version.
- **Failure scope** — fail an availability zone or a whole region; an RTO/RPO timeline plays recovery on a scrubber (standby promotion, rescheduling, restore-from-backup, rebuild-from-IaC) with the diagram repainting at each step.
- **Plan drift** — import `terraform show -json` output; creates, updates, destroys, replacements and out-of-band drift overlay on the diagram (green / amber / red / violet / dashed). With no diagram open, one is drawn from the plan.
- **Semantic zoom (C4)** — System context → Containers → Detail, with nodes merging into and expanding out of their boundary. Click a container to open it, Esc to fold it back; optional "zoom changes level". The diagram itself is never modified; exports show the level on screen.
- **Animation touches** — organic force-directed layout; story recorder (capture lens / zoom / failure / load / C4 as keyframes and replay with eased camera moves); cinematic present mode (eased camera, depth-of-field); chaos game (a failure is announced, add redundancy before the outage bar fills); keyboard and screen-reader traversal with a live-text cascade narration; large-diagram mode (pooled particles, no shadows) above 300 components.
- **Animated exports** — animated SVG (SMIL), GIF and WebM of the build-up or the failure cascade, recorded locally. The watermark is drawn on every frame.
- **Every export is watermarked** — images, PDFs, reports, project files and animation frames. A safety net stamps any text file that would otherwise leave the app unmarked.

### v3.2
- Motion system (tokens, reduced-motion), build-up choreography, typewriter prompt, generate progress + skeleton
- Magnetic connect, alignment guides, hover path trace, delete / undo animation
- Cascading failure with heal and timeline scrubber; lens wipe; risk pulse; animated cost bars; compliance ring
- Context bar, progressive toolbar, density toggle, theme reveal, stamp on export, offline plug chip
- Bottom sheets, gesture hint, haptics, optional sound

### v3.1
- Offline-first: PWA + service worker, no third-party requests, analytics and visitor counter removed, strict `OFFLINE_ONLY` build
- Library with versions and diff; importers (Terraform, Compose, K8s, Mermaid); draw.io and Excalidraw export
- Cost estimate, compliance checklist, present mode, quiz mode, 12 patterns, tour, print options, touch gestures
- Optional local AI via Ollama; downloadable self-contained copy
- Fixes found in testing: print options were not applied, library search had no handler, version-compare overlay was cleared immediately, `A & B` Mermaid shorthand now imports, generate button label kept its provider text

### v3.0
- Animated edges, staggered node entrance, cross-fading lenses, blast-radius ripple, layout morphing
- Editable canvas with undo / redo and autosave; containers and nested boundaries; real vendor icons
- IaC scaffolds, failure simulation, refine chat, explain-this-architecture, anti-pattern overlay, threat model
- Template browser, command palette, redesigned toolbar menus, theme polish, minimap polish
- Share links, embed mode + badge, project files; watermark on every export
- Model picker, AI output validation with retry and offline fallback, sanitised rendering, session-scoped key, CSP
- Privacy-respecting optional analytics; OG / Twitter / canonical meta; accessibility pass; mobile header fix

### v2.x
- AI mode, offline mode, dark / light theme, mobile drawer, step-by-step build, blast radius, node expand, sequence view, minimap, Azure / GCP / Kubernetes templates

## Related tools — eknathalabs.com

K8s Lab, CI/CD Lab, ChaosLab, Docker Lab, Linux Lab, Blog and Learn live at `*.eknathalabs.com`.

## License

MIT — see `LICENSE`.

<div align="center">Built by <a href="https://eknathalabs.com">Eknatha Reddy Puli</a> · <a href="https://github.com/eknatha">@eknatha</a></div>
