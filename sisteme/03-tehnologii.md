# ⚡ Tehnologii Recomandate Per Tip de Proiect

## Harta Tehnologiilor

```mermaid
graph TD
    subgraph "🎨 FRONTEND"
        HTML_CSS[HTML + CSS<br/>Baza oricărui site]
        JS[JavaScript<br/>Limbajul web-ului]
        TS[TypeScript ⭐<br/>JavaScript cu tipuri]
        REACT[React ⭐<br/>Componente UI]
        TAILWIND[Tailwind CSS ⭐<br/>Stiluri rapide]
    end
    
    subgraph "⚙️ FULL-STACK"
        NEXTJS[Next.js ⭐⭐⭐<br/>Framework complet]
    end
    
    subgraph "🗄️ DATE"
        PG2[PostgreSQL ⭐<br/>Baza de date]
        DRIZZLE[Drizzle ORM ⭐<br/>Type-safe DB]
    end
    
    subgraph "🔐 AUTH & VALIDARE"
        AUTHJS[Auth.js ⭐<br/>Autentificare]
        ZOD[Zod ⭐<br/>Validare date]
    end
    
    subgraph "🎮 JOCURI"
        CANVAS[HTML Canvas<br/>Grafică 2D]
        PHASER[Phaser.js<br/>Game engine]
    end
    
    subgraph "🤖 AI"
        OPENAI[OpenAI API]
        ANTHROPIC[Anthropic API<br/>Claude]
        VERCEL_AI[Vercel AI SDK ⭐]
    end
    
    HTML_CSS --> JS
    JS --> TS
    TS --> REACT
    REACT --> NEXTJS
    NEXTJS --> DRIZZLE
    DRIZZLE --> PG2
    NEXTJS --> AUTHJS
    NEXTJS --> ZOD
    JS --> CANVAS
    CANVAS --> PHASER
    NEXTJS --> VERCEL_AI
    VERCEL_AI --> OPENAI
    VERCEL_AI --> ANTHROPIC
    
    style NEXTJS fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
    style TS fill:#e3f2fd,stroke:#1565c0
    style REACT fill:#e3f2fd,stroke:#1565c0
    style PG2 fill:#f3e5f5,stroke:#6a1b9a
    style DRIZZLE fill:#fce4ec,stroke:#c62828
    style TAILWIND fill:#e0f7fa,stroke:#00838f
```

---

## Stack-uri Recomandate Per Tip de Proiect

### 🎮 Jocuri Simple

```mermaid
graph LR
    subgraph "Stack Joc Simplu"
        H[HTML5] --> C3[Canvas 2D]
        CSS3[CSS3] --> ANIM[Animații]
        JS2[JavaScript] --> LOGIC[Game Logic]
        LOGIC --> C3
    end
    
    style H fill:#e3f2fd,stroke:#1565c0
    style CSS3 fill:#e0f7fa,stroke:#00838f
    style JS2 fill:#fff9c4,stroke:#f9a825
    style C3 fill:#e8f5e9,stroke:#2e7d32
    style ANIM fill:#e0f7fa,stroke:#00838f
    style LOGIC fill:#fff9c4,stroke:#f9a825
```

| Tehnologie | De ce | Alternativă |
|-----------|-------|-------------|
| **HTML5 Canvas** | Desenare grafică, animații | SVG (pentru jocuri statice) |
| **JavaScript vanilla** | Simplu, fără dependențe | TypeScript (dacă e mai complex) |
| **CSS3** | Animații simple, layout | — |
| **localStorage** | Salvare scoruri local | — |

**Exemplu de jocuri fezabile într-o sesiune cu Claude:**
- Snake, Tetris, Pong, Memory, Tic-Tac-Toe
- Quiz interactiv, Wordle clone, 2048
- Minesweeper, Breakout, Flappy Bird clone

---

### 🌐 Landing Page / Portofoliu

```mermaid
graph LR
    subgraph "Stack Site Static"
        H2[HTML5] --> TW[Tailwind CSS ⭐]
        TW --> RESP[Responsive Design]
        JS3[JavaScript] --> INTER[Interactivitate]
    end
    
    subgraph "Hosting"
        VP[Vercel / Netlify<br/>GRATUIT]
    end
    
    style H2 fill:#e3f2fd,stroke:#1565c0
    style TW fill:#e0f7fa,stroke:#00838f
    style JS3 fill:#fff9c4,stroke:#f9a825
    style RESP fill:#e0f7fa,stroke:#00838f
    style INTER fill:#fff9c4,stroke:#f9a825
    style VP fill:#e8f5e9,stroke:#2e7d32
```

| Tehnologie | De ce | Alternativă |
|-----------|-------|-------------|
| **HTML + CSS** | Baza | — |
| **Tailwind CSS** | Stiluri rapide cu clase utilitare | CSS pur / Bootstrap |
| **JavaScript** | Animații, interactivitate | — |
| **Vercel** | Hosting gratuit, simplu | Netlify, GitHub Pages |

---

### 📊 Aplicație de Date (CRUD) — **Cea Mai Comună**

```mermaid
graph TD
    subgraph "Stack Aplicație CRUD ⭐"
        NEXT2[Next.js 16<br/>Framework] --> REACT2[React 19<br/>UI Components]
        REACT2 --> SHADCN[shadcn/ui<br/>Componente pre-făcute]
        SHADCN --> TW2[Tailwind CSS 4<br/>Stiluri]
        NEXT2 --> SA2[Server Actions<br/>Mutații]
        SA2 --> ZOD2[Zod<br/>Validare]
        SA2 --> DRIZZLE2[Drizzle ORM<br/>Database queries]
        DRIZZLE2 --> PG3[(PostgreSQL<br/>Neon / Supabase)]
        NEXT2 --> AUTH2[Auth.js v5<br/>Login/Register]
    end
    
    style NEXT2 fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
    style REACT2 fill:#e3f2fd,stroke:#1565c0
    style SHADCN fill:#f3e5f5,stroke:#6a1b9a
    style TW2 fill:#e0f7fa,stroke:#00838f
    style SA2 fill:#fff3e0,stroke:#ef6c00
    style ZOD2 fill:#fff9c4,stroke:#f9a825
    style DRIZZLE2 fill:#fce4ec,stroke:#c62828
    style PG3 fill:#f3e5f5,stroke:#6a1b9a
    style AUTH2 fill:#fff9c4,stroke:#f9a825
```

| Tehnologie | Rol | De ce această alegere |
|-----------|-----|----------------------|
| **Next.js** | Framework full-stack | Frontend + Backend într-un proiect |
| **React** | Componente UI | Cel mai popular, documentație vastă |
| **TypeScript** | Limbaj | Previne erori, autocomplete |
| **Tailwind CSS** | Stiluri | Rapid, consistent, responsive |
| **shadcn/ui** | Componente pre-făcute | Tabele, formulare, dialoguri, butoane |
| **Drizzle ORM** | Acces bază de date | Type-safe, performant |
| **PostgreSQL** | Bază de date | Robust, gratuit, scalabil |
| **Zod** | Validare date | Validare pe server și client |
| **Auth.js** | Autentificare | Login cu Google, GitHub, email |

> 💡 **Acesta e "Golden Stack"-ul** — funcționează pentru 80% din aplicațiile pe care le vei construi.

---

### 🤖 Automatizări & Scripturi

```mermaid
graph LR
    subgraph "Stack Automatizare"
        NODE[Node.js / Bun<br/>Runtime]
        TS2[TypeScript<br/>Limbaj]
        
        NODE --> FETCH[fetch API<br/>HTTP requests]
        NODE --> FS[fs module<br/>Fișiere]
        NODE --> CRON[node-cron<br/>Programare]
    end
    
    subgraph "Alternativă Python"
        PY[Python]
        PY --> REQ[requests<br/>HTTP]
        PY --> PANDAS[pandas<br/>Date tabelare]
        PY --> BS[BeautifulSoup<br/>Web Scraping]
    end
    
    style NODE fill:#e8f5e9,stroke:#2e7d32
    style TS2 fill:#e3f2fd,stroke:#1565c0
    style PY fill:#fff9c4,stroke:#f9a825
```

| Scenariu | Limbaj recomandat | De ce |
|----------|------------------|-------|
| Web scraping | **Python** | BeautifulSoup, Playwright |
| Procesare CSV/Excel | **Python** | pandas e regele datelor |
| Bot Discord/Telegram | **Node.js** | Librării mature, async nativ |
| Procesare fișiere | **Node.js** sau **Python** | Ambele excelente |
| API integration | **Node.js** (TypeScript) | Type safety, fetch nativ |

---

### 🧠 Aplicații AI

```mermaid
graph TD
    subgraph "Stack Aplicație AI"
        NEXT3[Next.js] --> VERCEL_AI2[Vercel AI SDK ⭐<br/>Streaming, hooks]
        VERCEL_AI2 --> PROVIDERS{Provider AI}
        PROVIDERS --> CLAUDE2[Anthropic<br/>Claude]
        PROVIDERS --> GPT[OpenAI<br/>GPT-4]
        PROVIDERS --> GEMINI[Google<br/>Gemini]
        
        NEXT3 --> UPLOAD[Uploadthing<br/>File uploads]
        NEXT3 --> VECTOR[Vector DB<br/>Pinecone / pgvector]
    end
    
    style NEXT3 fill:#e8f5e9,stroke:#2e7d32
    style VERCEL_AI2 fill:#e3f2fd,stroke:#1565c0,stroke-width:3px
    style CLAUDE2 fill:#f3e5f5,stroke:#6a1b9a
    style GPT fill:#fff9c4,stroke:#f9a825
    style GEMINI fill:#e0f7fa,stroke:#00838f
    style UPLOAD fill:#fff3e0,stroke:#ef6c00
    style VECTOR fill:#fce4ec,stroke:#c62828
```

| Tehnologie | Rol | Notă |
|-----------|-----|------|
| **Vercel AI SDK** | Streaming, chat UI, tool calling | Abstractizează API-urile AI |
| **Anthropic (Claude)** | LLM principal | Excelent la cod și raționament |
| **OpenAI (GPT-4)** | LLM alternativ | Bun la generare text |
| **pgvector** | Căutare semantică | Extensie PostgreSQL gratuitaă |

---

### 📱 Aplicație Mobilă

```mermaid
graph TD
    subgraph "Opțiuni Mobile"
        direction TB
        OPT1["🥇 PWA (Recomandat pentru începători)<br/>Next.js + manifest.json"]
        OPT2["🥈 React Native + Expo<br/>Cross-platform nativ"]
        OPT3["🥉 Flutter<br/>Cross-platform, Dart"]
    end
    
    OPT1 --> NOTE1[Cel mai ușor dacă știi deja Next.js<br/>Se instalează ca app pe telefon]
    OPT2 --> NOTE2[Dacă ai nevoie de acces la cameră,<br/>GPS, notificări push]
    OPT3 --> NOTE3[Performanță bună, dar limbaj nou<br/>de învățat - Dart]
    
    style OPT1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
    style OPT2 fill:#e3f2fd,stroke:#1565c0
    style OPT3 fill:#fff3e0,stroke:#ef6c00
```

---

## Comparație Rapidă: Când Ce Folosești

```mermaid
graph TD
    Q[Ce construiesc?] --> G{Joc?}
    G -->|Da, simplu| GS[HTML + Canvas + JS]
    G -->|Da, complex| GC[Phaser.js / Godot]
    G -->|Nu| W{Aplicație web?}
    
    W -->|Da, fără date| WS[HTML + Tailwind + JS]
    W -->|Da, cu date| WD[Next.js + Drizzle + PostgreSQL ⭐]
    W -->|Nu| S{Script / Bot?}
    
    S -->|Date/ML| SP[Python]
    S -->|Web/API| SN[Node.js + TypeScript]
    S -->|Nu| M{Mobile?}
    
    M -->|Simplu| PWA2[PWA cu Next.js]
    M -->|Complex| RN[React Native + Expo]
    
    style Q fill:#f3e5f5,stroke:#6a1b9a
    style GS fill:#e8f5e9,stroke:#2e7d32
    style GC fill:#e8f5e9,stroke:#2e7d32
    style WS fill:#e8f5e9,stroke:#2e7d32
    style WD fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
    style SP fill:#e8f5e9,stroke:#2e7d32
    style SN fill:#e8f5e9,stroke:#2e7d32
    style PWA2 fill:#e8f5e9,stroke:#2e7d32
    style RN fill:#e8f5e9,stroke:#2e7d32
```

---

## Tabel Rezumat Complet

| Tip Proiect | Frontend | Backend | DB | Limbaj | Framework |
|------------|----------|---------|-----|--------|-----------|
| 🎮 Joc simplu | HTML Canvas | — | — | JavaScript | Vanilla |
| 🎮 Joc complex | Canvas/WebGL | Node.js | PostgreSQL | TypeScript | Phaser.js |
| 🌐 Landing page | HTML | — | — | CSS + JS | Tailwind |
| 🌐 Blog | React | Next.js | PostgreSQL | TypeScript | Next.js |
| 📊 CRUD App | React | Next.js | PostgreSQL | TypeScript | Next.js + Drizzle |
| 📊 CRM/ERP | React | Next.js | PostgreSQL | TypeScript | Next.js + Drizzle |
| 🤖 Bot | — | Node.js | Optional | TypeScript | discord.js |
| 🤖 Scraper | — | Python | Optional | Python | BeautifulSoup |
| 🧠 AI Chat | React | Next.js | PostgreSQL | TypeScript | Vercel AI SDK |
| 📱 Mobile simplu | React | Next.js | PostgreSQL | TypeScript | PWA |
| 📱 Mobile complex | React Native | Expo | PostgreSQL | TypeScript | Expo Router |

---

**← [Arhitectura Sistemelor](./02-arhitectura.md)** | **[Ghid de Decizie →](./04-ghid-decizie.md)**
