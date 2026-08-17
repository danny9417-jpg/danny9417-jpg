# Daniel A. Cruz Romero
**Data Analytics & Machine Learning | Agentic AI & LLMs | Behavioral-Science Foundation**

I build and ship working software by **orchestrating AI** — directing agentic tools like Claude, Claude Code, Cowork, and OpenClaw to design, build, debug, and release real projects. I pair that with a behavioral-science foundation (psychology + pharmacovigilance research) and a growing data/ML toolkit. I run local LLMs with Ollama on my own Linux workstation and design the multi-model workflows that make them productive — with a human in the loop at every step.

Bilingual English/Spanish, dual U.S./El Salvador citizen, currently learning German. Open to data, ML, and AI roles across industries.

---

## 🔧 What I'm Working On
- Shipping projects by orchestrating agentic AI (Claude, Claude Code, OpenClaw) on Linux
- Running local LLMs with Ollama and designing multi-model agentic workflows
- *Parametric Memory* — an ongoing research program on prompted vs. in-weights personas; first public artifact: [Holmes r1](https://huggingface.co/danny9417/gemma-4-e4b-it-holmes-r1) on Hugging Face
- Deepening my data analytics & ML toolkit (Python, SQL, PyTorch)
- Learning German (targeting A2 certification by end of 2026) — now drilling daily with [Deutscher Trainer](https://github.com/danny9417-jpg/deutscher-trainer), the Anki add-on I shipped for exactly that

## 🚀 Featured Projects

### [Tablero de Mortalidad](https://github.com/danny9417-jpg/tablero-mortalidad) — Public-Health Dashboards · [Live demos](https://danny9417-jpg.github.io/tablero-mortalidad/)
Two interactive, **Spanish-language mortality-surveillance dashboards**, each a single self-contained HTML file with **every chart hand-drawn in vanilla JavaScript (SVG + canvas) — no chart libraries, no dependencies, no build step**. v1 designs a national mortality dashboard for a fictional country around **three decision tiers** (strategic / tactical / operational): SDG-2030 goal semaphore, OECD avoidable-mortality classification, a canvas-rendered Lexis surface, weekly excess-mortality detection, and a data-quality panel — all fed by a **seeded synthetic demographic model** (Gompertz mortality, infant component, male external-cause hump, COVID-era shock), so every number is reproducible and clearly labeled as simulated. v2 ([El Salvador](https://danny9417-jpg.github.io/tablero-mortalidad/el-salvador.html)) restructures the concept into **six epidemiological sections** across the country's 14 real departments — premature NCD mortality, maternal mortality, incidence (dengue endemic corridor and week×year heatmap, chronic-kidney-disease hotspot), prevalence, age-adjusted vs. crude rates, and 2026–2035 fan-chart projections. Every chart has an accessible data-table twin; ships with a methodological manual and PDF exports. I set the audience framing, the decision-tier architecture, the section structure, and the chart selection, and directed Claude to build it.

### [Night Paws: Globe Trotter](https://github.com/danny9417-jpg/night-paws-globe-trotter) — Procedural Platformer · Multi-Agent Build
A pygame-ce platformer — a golden retriever's world tour across **14 levels in 7 countries** with **zero downloaded assets**: every sprite, skyline, font glyph, and the Globe's coastlines are drawn by code, and all **16 music tracks** (regional originals plus symphonic-rock concert arrangements — NYC swing, Paris musette, Dutch draaiorgel, Berlin techno, Salvadoran xuc, Tokyo city-pop/koto, Buenos Aires tango) are synthesized from oscillators and noise on first boot. The deeper showcase is the workflow: **AI agents from two different vendors (Anthropic's Claude and OpenAI's Codex) co-work the same repo** under a shared signed lab notebook and a binding repo contract — protected physics pinned by hash, plan-first changes with measured performance costs, and **executable acceptance proofs**: a BFS prover that every collectible is reachable and an autopilot that must beat all 14 levels inside the real engine before work lands. I set direction and standards, pick between audited options, and take every decision; the full audit trail is public in the repo's [NOTEBOOK.md](https://github.com/danny9417-jpg/night-paws-globe-trotter/blob/master/NOTEBOOK.md).

### [Holmes r1](https://huggingface.co/danny9417/gemma-4-e4b-it-holmes-r1) — QLoRA Persona Adapter · Hugging Face
A rank-32 **QLoRA adapter** that trains the Sherlock Holmes persona into Google's **Gemma 4 E4B** — Stage 1 of *Parametric Memory*, my research program on what actually changes when a character lives in a model's weights instead of its prompt. Trained on a **fully synthetic, judge-filtered corpus** (384 exemplars across an 8-scenario × 4-register grid, 99.5% keep rate under a canon-anchored five-dimension rubric; public-domain Conan Doyle anchors only, zero copyrighted text) in ~12 minutes on my RTX 5090. Evaluated like an experiment, not a vibe check: **canon perplexity −86%**, crutch-tic rate cut 37.5 → 6.2 per 100 replies against canon's own rate of 0.3, a 16/16 probe gate before deployment into a working chess app, and **two full studies shipped as PDFs in the repo** — an activation-geometry analysis showing prompted and trained personas are geometrically *different objects*, and a pre-registered 978-tick autonomous-persistence experiment with blinded judging. The model card leads with the measured failure (a refusal-discipline regression with a known mechanism and a scheduled fix), because that is what a real lab report does. Directed end-to-end — corpus, training pipeline, instruments, experiments, reports — with every design decision mine.

### [Deutscher Trainer](https://github.com/danny9417-jpg/deutscher-trainer) — v1.0.0
An **Anki add-on** that turns Rosetta Stone German sessions into well-formed flashcards. I wrote the build specification from my own tutoring history — a 34-concept grammar taxonomy with my documented recurring errors — and directed Claude to build it phase by phase: a **deterministic fact engine** (102k-lemma dictionary compiled to SQLite, rule conjugator, rule-based pronunciation guide) paired with a **local LLM** via Ollama that writes only example sentences and glosses, with every model-asserted fact flagged for human review. Ships with **86 automated tests**, a live regression run over my real course corpus, and self-contained design & usage docs. Released end-to-end from Linux: spec → phased build → test gates → tagged v1.0.0.

### [Project FORGE](https://github.com/danny9417-jpg/ProjectFORGE)
An AlphaZero-style reinforcement-learning agent that teaches itself Connect Four through self-play. I directed agentic AI tooling (OpenClaw + Claude) to build it in **PyTorch** — making the architecture calls, running ~100 self-play training cycles on an RTX 5090, and diagnosing a silent CUDA-to-CPU fallback by working through the logs. **After 7,500 self-play games: a 100% win rate vs. random play and 89% vs. a heuristic opponent.** Includes a custom GUI for inspecting how the network's strategy evolves across training.

### [VRAM Fit Tester](https://github.com/danny9417-jpg/vram-fit-tester) — v2.0
A Python/Tkinter desktop app that answers two questions about local Ollama models: does each one fit in GPU VRAM, and **how many tokens of context it can hold before spilling into system RAM** and slowing down. v2.0 ships the measurement v1 had to cut — it exploits Ollama's up-front KV-cache allocation to **binary-search the exact spill threshold** per model (measured example: phi3 on a 24 GB RTX 5090 holds 47,104 tokens, just 36% of its advertised 128K window, and runs 19.4× slower past that point), plus a **two-probe estimate mode** built on the discovery that Ollama's allocation is exactly linear in `num_ctx` — validated at 0.00% error against the full search. Adds full hardware auto-detection (multi-GPU totals, other vendors named in errors, VRAM-squatter warnings), a redesigned instrument-panel UI, a headless CLI, and PDF reports that carry the probe evidence behind every number. Directed end-to-end with agentic AI; my first versioned update shipped to GitHub — v1.0 → v2.0 with changelog, tagged release, and refreshed documentation.

## 🎓 Education
- **Graduate Certificate in Pharmacovigilance** — Loyola University Chicago
- **B.A. in Psychology** — Emory University

## 📜 Certifications
| Certificate | Source | Status |
|---|---|---|
| Python Programming Proficiency | College of DuPage | ✅ Obtained Dec 2024 |
| Microsoft Office Specialist: Excel | Microsoft | ✅ Obtained Dec 2024 |
| Machine Learning | College of DuPage | ✅ Obtained Dec 2025 |
| Data Analytics | College of DuPage | ✅ Obtained May 2026 |
| Database Proficiency | College of DuPage | ✅ Obtained May 2026 |

## 🛠️ Technical Skills
**Languages:** Python, SQL, Bash

**AI & LLM Tooling:** Claude (Anthropic API & Claude Code), Cowork, OpenClaw, Ollama, Hugging Face (PEFT/QLoRA fine-tuning, model publishing), prompt engineering, multi-model agentic workflow design

**ML & Data:** PyTorch, Machine Learning, Reinforcement Learning, Monte Carlo Tree Search, Data Visualization (hand-built SVG/canvas dashboards), Tableau, Power BI, Excel

**Tools & Platforms:** Git/GitHub, Linux (Ubuntu 24.04), VS Code, Docker (basic), PostgreSQL, SQLite, Tkinter, Anki add-on development (PyQt6)

**Domains:** Data Analytics, Machine Learning, Behavioral Science / Research Methods, Pharmacovigilance

## 📫 Connect With Me
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Daniel_Cruz_Romero-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/danielcruzromero/)
[![Email](https://img.shields.io/badge/Email-cruz.daniel01@gmail.com-EA4335?style=flat&logo=gmail)](mailto:cruz.daniel01@gmail.com)
