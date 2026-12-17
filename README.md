<h1 align="center">Hi, I'm Avinash 👋</h1>
<h3 align="center">Backend, Linux systems, and applied AI — built from scratch so I actually know how it works</h3>

<p align="center">
  <i>B.Tech. CSE (AI & ML) @ VIT Bhopal · Daily-driving Arch Linux, shipping distributed backends, and hitting 5-hour AI credit limits</i>
</p>

<p align="center">
  <a href="https://avinashk47.me"><img src="https://img.shields.io/badge/Portfolio-avinashk47.me-black?style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/avinashkushwaha47/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="https://github.com/AvinashK47"><img src="https://img.shields.io/github/followers/AvinashK47?label=Follow&style=for-the-badge&logo=github"></a>
</p>

---

## 🧑‍💻 About Me

I'm a final-year CSE (AI & ML) student at **VIT Bhopal** (2023–2027, CGPA: 7.85) who prefers learning by building things from first principles instead of treating tools like magic black boxes.

Most of my time goes into Linux internals, asynchronous job queues, sandboxes, and privacy-first AI tooling—usually on a self-hosted Linux VM so deployments stay automated and transparent.

While I currently hold full-time campus offers from **TCS (TCS Digital)** and **Cognizant** with joining expected in late 2027, I'm actively looking for **immediate-joining** opportunities or stronger engineering-fit roles in **backend, systems, full-stack, and applied AI** where I can start shipping sooner and keep learning.

---

## 🚩 Flagship Builds

### 🔱 [Trishanku](https://github.com/AvinashK47/trishanku) — Bare-Metal Linux Container Runtime & Simulator
> **Live Explorer:** [trishanku.avinashk47.me](https://trishanku.avinashk47.me) · **Stack:** C++20, Linux Kernel, Bun, Next.js 16, Turborepo

Built to understand what `docker run` is actually doing underneath—no Docker daemon, no `containerd`, just raw kernel primitives wrapped in a visual lab:

- **C++20 Runtime (`packages/runtime`):** Isolates processes directly with `clone()` (1 MB downward aligned stack), `CLONE_NEWPID | CLONE_NEWUTS | CLONE_NEWNS` namespaces, and a `pipe2(O_CLOEXEC)` sync gate so resource limits attach before the child executes.
- **Filesystem & Resource Caps:** Jails processes via `pivot_root(2)` and `umount2()` into an **8.1 MB Alpine mini-rootfs** with a fresh `/proc` mount, enforcing **cgroups v2** RAM, CPU, and PID caps (with a C memory-fault test binary that triggers deterministic OOM `SIGKILL`, exit `137`).
- **Bun Daemon & Visual Lab:** A `Bun.serve` HTTP/WebSocket supervisor streams live container stdout/stderr events to a Next.js 16 UI, which also serves a static browser step simulator on the public demo.

---

### ⚙️ [Exec-D](https://github.com/AvinashK47/exec-d) — Multi-Language Online Judge & Socratic AI Tutor
> **Live Demo:** [exec-d.avinashk47.me](https://exec-d.avinashk47.me) · **Stack:** TypeScript, Next.js 16, Express 5, BullMQ, Redis, PostgreSQL (Prisma 7), Docker, Vercel AI SDK

A Codeforces-style online coding judge across **32 problems** in **C++20, Python, Java 21, and JavaScript**, built as a Turborepo monorepo:

- **Async Evaluation Pipeline:** Next.js + Monaco Editor submits code to an **Express 5** API (Zod validation + JWT auth), persists state in **PostgreSQL** via **Prisma 7**, and enqueues jobs into **Redis** via **BullMQ**.
- **Isolated Docker Sandboxes:** Worker processes evaluate untrusted user code inside ephemeral containers with `NetworkMode: "none"`, `256 MB` swapless memory caps, CPU/time limits, and per-run runtime (`ms`) + memory (`KB`) telemetry.
- **Exec AI:** Embedded Socratic coding coach powered by the **Vercel AI SDK** and **Google Gemini 3.1 Flash Lite** that reads live editor code, constraints, and error verdicts to guide without spoiling the solution.
- **CI/CD:** Deployed via GitHub Actions + PM2 + Nginx on an Oracle Linux VM.

---

## 🛠️ More Projects

- **[SyncBoard](https://github.com/AvinashK47/excalidraw)** — Real-time collaborative vector canvas in a Turborepo monorepo (`Next.js`, `WebSockets`, `Express`, `PostgreSQL/Prisma`). Supports live multi-cursor presence, quadratic Bézier freehand smoothing, high-DPI rendering, PNG export, and an in-memory write-through room cache so late joiners hydrate immediately.
- **[Offline-First AI Voice Assistant](https://github.com/AvinashK47/ai-assistant-app-whisper)** — Privacy-first PWA running **Whisper speech-to-text locally in the browser** via WebAssembly inside Web Workers (16 kHz PCM resampling + browser model cache) so raw audio never leaves the device, paired with a Next.js BFF to cloud LLM/TTS routes.
- **[hold-dictate](https://github.com/AvinashK47/hold-dictate)** — Lightweight push-to-talk voice dictation daemon for Linux (**Wayland & X11**) built on local `whisper.cpp`, PipeWire, `ydotool`, and `wl-clipboard`—written so I can dictate dense prompts straight into terminals, editors, and browsers without cloud audio uploads.
- **[SuperKnowledge](https://github.com/AvinashK47/superknowledge)** ([Live](https://superknowledge.avinashk47.me)) — Audit-grade fact extraction and cross-document provenance engine (`Turborepo`, `Next.js 16`, `Express 5`, `Gemini`) that anchors extracted PDF claims verbatim to source pages.
- **[avinashk47.me](https://github.com/AvinashK47/personal-portfolio)** ([Live](https://avinashk47.me)) — Personal portfolio featuring deep-dive case studies, interactive Mermaid architecture diagrams, a `~` `zsh` drawer, and **Torven**, a custom route-aware AI portfolio assistant.
- **Other Builds:** **ShellShockedJS** (POSIX-compliant shell written from scratch in Node.js with pipelines, redirection, and `<10ms` overhead), **FloorPlan AI** (HackByte 3.0 Top 10 multimodal floorplan generator), **[Viridian](https://github.com/AvinashK47/viridian)** (carbon-aware multi-region AWS Lambda workload router), and **[Brain Tumor Classifier](https://github.com/AvinashK47/Brain-Tumor-Classification)** (TensorFlow/Keras MRI CNN reaching 97% validation accuracy).

---

## ⚙️ Tech Stack

| Area | Tools & Technologies |
| --- | --- |
| **Languages** | C++ (`C++20`), TypeScript, JavaScript, Python, Java, SQL, Bash |
| **Backend & Systems** | Linux Namespaces, `cgroups v2`, `pivot_root`, Node.js, Express 5, Bun, WebSockets, BullMQ, REST APIs |
| **Data & Infra** | PostgreSQL, Redis, MongoDB, Prisma ORM, Docker, AWS (`EC2`, `Lambda`, `DynamoDB`, `S3`), GitHub Actions, Nginx, PM2, Vercel |
| **Frontend & Edge AI** | Next.js (`15`/`16`), React 19, Tailwind CSS, WebAssembly (`WASM`), Web Workers, Vercel AI SDK, Google Gemini API, Whisper (`whisper.cpp` / WASM) |
| **Editor & AI Workflow** | VS Code, `zsh` (Oh My Zsh), `agy` CLI, `opencode`, Claude Code, Gemini CLI |

---

## 🐧 Linux, Or: How I Learned to Stop Worrying and Love the Chroot

I got into Linux before college out of curiosity about how systems and security actually worked underneath. I wiped Windows off the family computer, installed Ubuntu, and three days later—without knowing what a `.deb` package was—jumped straight to **Arch Linux** because I heard that's what serious users ran. I broke it roughly a hundred times reading the Arch Wiki, rebuilt it every time, and never went back.

- **Daily Driver (4+ yrs):** **Arch Linux** (`x86_64`, `amnesia`) running **KDE Plasma (Wayland)**, Konsole, and `zsh` with Oh My Zsh — after earlier stints daily-driving **Hyprland**, **i3wm**, and **Gentoo** (compiling my own kernel for fun).
- **Hardware:** Lenovo IdeaPad Gaming 3 (`Ryzen 5 7535HS`, `RTX 2050`, `16 GB RAM`, `120 Hz`), plus a Google Pixel 9 (GrapheneOS next).
- **Recent Save:** Recovered a kernel-panicked Arch install with a corrupted `initramfs` after an interrupted `pacman` transaction via live-USB `chroot`, `mkinitcpio` rebuild, and DKMS Nvidia module reinstall. Nothing was backed up. Everything survived.

---

## 🏆 Research, Competitions & Credentials

- **GenAICHI 2025:** Co-authored a 23-page systematic survey manuscript on Generative AI for architectural floor planning.
- **HackByte 3.0 (IIITDM Jabalpur):** Top 10 Finalist (built **FloorPlan AI** in 36 hours).
- **TCS CodeVita Season 13 (2026):** Global Rank **3,135**.
- **Certifications:** Oracle Cloud Infrastructure (OCI) 2025 Foundations Associate · Applied Machine Learning in Python (UMich) · Google IT Support · Postman API Fundamentals Student Expert · School of Solana S8 (Ackee) · NPTEL Cloud & IoT · IBM (Python, React, Blockchain).

---

## ☕ Off the Keyboard

- **Fuel:** Coffee (strictly over chai).
- **Football:** Played LB/CB at district & zonal level and CB/DMF in college — *"put me anywhere on the pitch, I just like to play."* Real Madrid & CR7 fan.
- **Downtime:** *Shutter Island*, *Horizon Zero Dawn*, *Dead Cells*, *eFootball*, and repeating late-2000s playlists until Spotify calls my listening age 34.

---

## 🤝 Let's Connect

<p align="left">
  <a href="mailto:avinash.kushwaha1501@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white">
  </a>
  <a href="https://www.linkedin.com/in/avinashkushwaha47/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white">
  </a>
  <a href="https://avinashk47.me">
    <img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white">
  </a>
</p>

<p align="center"><i>If it's broken, I probably broke it myself first, on purpose, to see how it works.</i></p>
