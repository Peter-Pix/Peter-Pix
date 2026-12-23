# Petr Piskáček

**I build tools that run on the hardware you already own.**

Everyone else assumes a 4090 and 64 GB of RAM. I ship from an 8 GB MacBook Air — cloud models where it's cheaper, local-first where it's not your data to hand over. Not a flex. A design brief, and the reason whatever I built works on your machine too.

Everything below is public repo + running app, not a roadmap.

---

### Open source

**[devdeck](https://github.com/Peter-Pix/devdeck)** · `Next.js · TypeScript · MIT` · `npx @peterpix/devdeck`
Every local dev app you own, on one deck. Point it at a folder — it finds each project with a `dev` script, shows what's live on which port, starts and stops whole process trees, streams logs over SSE. No registry, no config file, no database, no telemetry. CI on Node 22/24.

**[kasparov-playchess](https://github.com/Peter-Pix/kasparov-playchess)** · `Next.js · Stockfish 19 WASM · Ollama`
Play chess against a real engine that has a personality. Not simulated moves — actual Stockfish 19 evaluating the actual position. Kašparov runs on a communication scheduler: cooldowns, a rolling average of how fast you play, and silence as a valid answer. He only speaks when the position gives him something to say.

**[Downloads-Folder-Brain](https://github.com/Peter-Pix/Downloads-Folder-Brain)** · `SwiftUI · Python · Ollama · sqlite-vec`
Your Downloads folder reorganizes itself: renamed from content, filed into `~/Downloads/Brain/<Category>/`, tagged with native Finder tags, embedded for natural-language search. Every move logged and reversible. Zero network calls. Working MVP — the daemon is solid, the SwiftUI frontend is a thin shell over its REST API.

**[OllamaWebBuilder](https://github.com/Peter-Pix/OllamaWebBuilder)** · `Ollama · Browser-only`
Chat with a local model, generate web apps, preview them live. No backend, no accounts, no telemetry.

---

### Czech & Slovak rap scene

**[rap-engine](https://github.com/Peter-Pix/rap-engine)** → live at **[4rap.cz](https://4rap.cz)**
The knowledge graph I actually use, as a rapper. **15 336 entities and 66 344 typed relations** across 12 284 tracks, 1 007 albums, 587 artists, 373 producers, 638 sourced claims, 145 labels, 116 genres, 83 interviews. D3-force graph map with precomputed layout, full-text search answering in under 100 ms, read/write REST API. Still growing weekly — the latest commit was SEO metadata for labels, genres and locations.

---

### Writing

**[architecture-of-mind](https://github.com/Peter-Pix/architecture-of-mind)** · `Vite + React · CC-BY-4.0`
*Dostrkaný* — a book about which direction your thoughts push you, and how to turn it around. **32 chapters across 8 parts, 61 000 words**, built on **108 claims** — each graded A–E by evidence strength (21 A, 55 B, 18 C, 14 D), each published with its counterargument attached. **18 hypotheses, 8 proposed experiments, 48 sources.** The rule I hold myself to: my own idea is a hypothesis, never a fact. Content is JSON/Markdown, the site is only a reader.

---

### How I work

- **Constraint as a design brief.** 8 GB is the machine most people actually have. If it doesn't fit there, it's not finished.
- **Local-first by default.** Data moves when there's a stated reason, not by default.
- **Own the backend.** Base44 out, Hono + SQLite + scrypt in. Nobody gets to shut my product down.
- **Ship the thing that runs.** The live link and the numbers in here beat any description of what it's going to be.
- **Open for tools, closed for client work.**

---

<p align="left">
  <a href="https://petrpiskacek.online"><img alt="Website" src="https://img.shields.io/badge/website-petrpiskacek.online-black?style=flat-square"></a>
  <a href="https://4rap.cz"><img alt="4rap.cz" src="https://img.shields.io/badge/scene-4rap.cz-c8962e?style=flat-square"></a>
</p>
