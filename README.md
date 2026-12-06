<h1 align="center">Hi, I'm Fady 👋</h1>
<h3 align="center">Full Stack Engineer turning desktop engineering software into one secure, real-time web platform</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1000&color=D4AF37&center=true&vCenter=true&width=700&lines=Full+Stack+TypeScript+Engineer;Next.js+16+%2B+Node.js+%2B+Prisma+%2B+PostgreSQL;10+services%2C+8+engineering+tools%2C+1+sign-in;Desktop+apps+%E2%86%92+React%2C+with+parity+tests" alt="Typing SVG" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=FadyEzzat4923&color=D4AF37&style=flat-square&label=Profile+views" alt="Profile views" />
  <img src="https://img.shields.io/badge/Focus-Engineering%20Platforms-D4AF37?style=flat-square" />
  <img src="https://img.shields.io/badge/Based%20in-Giza%2C%20Egypt-1f2937?style=flat-square" />
</p>

---

### 🧑‍💻 About Me

- 🏗️ I build **AI System**: one web platform where HVAC, fire, structural, electrical and BIM engineers sign in once and open every tool they've been given
- 🔁 My specialty is taking **desktop engineering apps** (PowerShell, Python, C#, single-file HTML) and rebuilding them as **React + Node.js** services, proven identical with automated parity tests
- 🔐 I care about the hard parts: concurrency, upload security, device licensing and real-time sync
- 💼 Previously at **Gold Era**: internal tools and e-commerce for a gold investment company (Egypt, KSA, UAE)
- 🎨 Still in love with dark themes with gold accents ✨

---

### 🏗️ What I'm Building Now: AI System

> 1 Next.js frontend • 1 auth server • 8 tool servers • 1 HTTPS gateway

```mermaid
flowchart TB
    U(["👷 Engineers<br/>HVAC · Fire · Structure · Electrical · BIM"])
    G{{"🔐 HTTPS gateway (Caddy)"}}
    F["⚛️ Next.js 16 frontend<br/>one sign-in · tools per department · per-user themes"]
    A["🛡️ Auth server<br/>users · departments · tools · health checks"]
    subgraph T["🧰 8 tool servers · Express 5 + Prisma + PostgreSQL"]
        direction LR
        T1["❄️ HAP"] ~~~ T2["🔥 Fire"] ~~~ T3["🏢 Structure"] ~~~ T4["⚡ ETAB"]
        T5["🌬️ Air"] ~~~ T6["📐 ADFD"] ~~~ T7["🔑 Licenses"] ~~~ T8["🧩 Revit"]
    end
    E[["⚙️ Engines: Python · PowerShell · C#"]]
    D["💻 Desktop: ETAB Agent · Revit add-ins"]

    U --> G --> F
    F -- "JWT" --> A
    F -- "REST + Socket.IO live updates" --> T
    A -- "sync users & departments" --> T
    T -- "child processes" --> E
    D <-->|"signed tickets · long-polling"| T

    classDef gold fill:#1a1b26,stroke:#D4AF37,stroke-width:2px,color:#f5f5f5
    class U,G,F,A,E,D,T1,T2,T3,T4,T5,T6,T7,T8 gold
    style T fill:#11121a,stroke:#D4AF37,stroke-dasharray:4 3,color:#D4AF37
```

| Tool | What it does |
|---|---|
| ❄️ **HAP** | HVAC load estimation on top of Carrier HAP 5.2: weather, spaces, air systems, equipment, VRF zoning, 3D view, DXF in/out, Word & PDF reports |
| 🔥 **Elite Fire** | Turns isometric pipe drawings (DXF) and pipe tables (CSV/XLSX) into native fire-sprinkler project files |
| 🏢 **Ultimate Structure** | Concrete beam & column design: ECP/ACI checks, P-M-M interaction, multi-model design from ETABS models |
| ⚡ **ETAB** | ETAP one-line PDF → XML, plus a desktop **Agent** that draws into ETAP, verifies the result and runs studies |
| 🌬️ **Air Recovery** | ASHRAE Ch.26 energy-recovery calculator, verified against the handbook's worked examples |
| 📐 **ADFD** | ASHRAE duct pressure-loss reports from Revit 3D PDFs (Python engine behind a web UI) |
| 🔑 **Licenses** | Decides which PCs may run our Revit add-in; every check answered with a signed ticket |
| 🧩 **Revit Tools** | Publishes Revit add-in packages per department with a one-time-code Setup bound to one PC |

---

### 🧠 Problems I've Solved

- 🔄 **Rebuilt a 2 MB legacy iframe app in React, with zero behaviour change.** The HAP tool's drawing, equipment, VRF zoning, 3D and report screens were moved over with code generators (Python + Acorn AST) and checked with **Puppeteer parity harnesses** that ran the old and new code side by side. Reports came out byte-identical, and a 121 MB drawing parses the same.
- 🔒 **Fixed edit race conditions across every tool.** I designed one lock pattern (per-tab token, 60 s heartbeat, 2 min TTL, every change a single conditional `updateMany`) so two engineers can never overwrite each other. Lost locks are refused with `409 LOCK_LOST`.
- 🛡️ **Locked down uploads.** Files are checked by **content**, not extension: magic bytes, JSON validity, zip-bomb detection (unpacked size, ratio, entry count, `../` paths). Size limits are set from measured real files.
- ⚙️ **Made a slow Windows engine feel instant.** I kept warm PowerShell engine processes in a pool and cached reads by file content hash, so results are never stale and repeat opens skip the engine entirely.
- 🧵 **Found a hidden data race.** Two engine processes shared one temp Access database copy, and city lists silently vanished. I replaced it with an exported JSON dataset.
- 💻 **Shipped a desktop Agent that antivirus doesn't kill.** The first tray installer got quarantined, so I rebuilt it as a plain C# window app: per-device keys bound to one PC, DPAPI-encrypted config, long-polling to the server.
- 🌐 **Real-time that survives drops.** Socket.IO clients that disconnect briefly get the missed events replayed on reconnect.
- 🎨 **Per-user themes without breaking the original look.** I disabled Tailwind's default palette and moved everything to semantic tokens, so each user picks a palette and the default stays pixel-identical.

---

### 🚀 What I Work With

<p align="left">
  <img src="https://skillicons.dev/icons?i=ts,react,nextjs,nodejs,express,nestjs,postgres,prisma,tailwind,threejs,python,cs,powershell,git" />
</p>

| Area | Tools |
|---|---|
| 🎨 **Frontend** | Next.js 16 (App Router, React Compiler) · React 19 · TypeScript · TanStack Query · Tailwind CSS 4 · Motion · three.js · Zod |
| 🛠️ **Backend** | Node.js · Express 5 · NestJS · Prisma 7 · PostgreSQL · Socket.IO · JWT · Helmet · Multer |
| ⚙️ **Engines & Desktop** | Python (ezdxf, openpyxl, reportlab) · PowerShell · C# (Windows apps, Revit add-ins) |
| 📄 **Files & Reports** | DXF · PDF · Excel (ExcelJS, SheetJS) · Word (.docx) · Puppeteer |
| 🌐 **Infra** | Caddy reverse proxy · Windows servers · Cloudflare |
| 🛒 **Also** | WordPress/WooCommerce · Elementor · WPML · SMS APIs (Vodafone, Orange) |

---

### 🌟 Featured Projects

#### 🏗️ AI System *(private, in production)*
A multi-service engineering platform: one auth server, 8 tool servers, a Next.js frontend and native engines in Python, PowerShell and C#.<br/>
`Next.js` `React 19` `Express 5` `Prisma` `PostgreSQL` `Socket.IO` `Python` `C#`

#### 🗂️ Assets Manager System
Internal asset management platform built over several versioned releases, with real-time updates, barcode printing and role-based access.<br/>
`Next.js` `TypeScript` `Prisma` `Socket.IO` `PostgreSQL`

#### 📋 License Manager System
License tracking with roles (Viewer/Editor/Admin), optimistic locking for concurrent edits, audit logging, and expiry alerts by SMS and email.<br/>
`Next.js` `TypeScript` `Prisma` `Socket.IO`

#### 🛒 [Bundle Builder](https://github.com/FadyEzzat4923/Bundle_Builder)
A multi-step security-system bundle builder with variant-aware selection, live pricing and saved progress.<br/>
`React` `TypeScript` `Zustand` `Tailwind CSS`

---

### 📊 GitHub Stats

<p align="center">
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=FadyEzzat4923&theme=tokyonight" alt="Profile details" />
</p>
<p align="center">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=FadyEzzat4923&theme=tokyonight" alt="GitHub stats" />
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=FadyEzzat4923&theme=tokyonight" alt="Most used languages" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=FadyEzzat4923&theme=tokyonight&ring=D4AF37&fire=D4AF37&currStreakLabel=D4AF37&hide_border=true" />
</p>

---

### 📫 Let's Connect

<p align="left">
  <a href="mailto:fadyezzat2483@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://linkedin.com/in/fadyezzat"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
</p>

---

<p align="center"><em>⭐️ Thanks for stopping by. Feel free to explore my pinned repos below!</em></p>
