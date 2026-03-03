# 🧭 Ghid de Decizie: Ce Construiesc și Cum?

## Flowchart Principal

Când ai o idee, parcurge acești pași:

```mermaid
flowchart TD
    START["💡 Am o idee!"] --> Q1{"Are interfață vizuală<br/>(vede utilizatorul ceva)?"}
    
    Q1 -->|"Nu (script, bot, automatizare)"| PATH_SCRIPT
    Q1 -->|"Da"| Q2{"Rulează în browser<br/>sau pe telefon?"}
    
    Q2 -->|"Browser"| Q3{"Trebuie să salvez date<br/>(utilizatori, produse, etc.)?"}
    Q2 -->|"Telefon"| PATH_MOBILE
    
    Q3 -->|"Nu"| Q4{"E un joc?"}
    Q3 -->|"Da"| PATH_FULLSTACK["⭐ Next.js Full-Stack<br/>+ PostgreSQL + Drizzle"]
    
    Q4 -->|"Da"| PATH_GAME["🎮 HTML + Canvas + JS"]
    Q4 -->|"Nu"| PATH_STATIC["🌐 HTML + Tailwind + JS"]
    
    PATH_SCRIPT["🤖 Script / Automatizare"]
    PATH_MOBILE{"Nevoie de cameră,<br/>GPS, notificări?"}
    
    PATH_MOBILE -->|"Nu"| PATH_PWA["📱 PWA cu Next.js"]
    PATH_MOBILE -->|"Da"| PATH_NATIVE["📱 React Native + Expo"]
    
    PATH_SCRIPT --> Q5{"Procesez date tabelare<br/>sau fac ML/AI?"}
    Q5 -->|"Da"| PATH_PYTHON["🐍 Python"]
    Q5 -->|"Nu"| PATH_NODE["📗 Node.js + TypeScript"]
    
    style START fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style PATH_FULLSTACK fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
    style PATH_GAME fill:#e8f5e9,stroke:#2e7d32
    style PATH_STATIC fill:#e8f5e9,stroke:#2e7d32
    style PATH_PWA fill:#e8f5e9,stroke:#2e7d32
    style PATH_NATIVE fill:#e8f5e9,stroke:#2e7d32
    style PATH_PYTHON fill:#e8f5e9,stroke:#2e7d32
    style PATH_NODE fill:#e8f5e9,stroke:#2e7d32
```

---

## Scenarii Practice: De La Idee La Stack

### Scenariul 1: "Vreau un joc de trivia"

```mermaid
graph LR
    IDEA1["💡 Joc trivia<br/>cu întrebări și scor"] --> ANAL1["✅ Interfață: DA<br/>❌ Date permanente: NU<br/>✅ Joc: DA"]
    ANAL1 --> STACK1["📦 HTML + CSS + JS<br/>Un singur fișier!"]
    
    style IDEA1 fill:#fff3e0,stroke:#ef6c00
    style ANAL1 fill:#e3f2fd,stroke:#1565c0
    style STACK1 fill:#e8f5e9,stroke:#2e7d32
```

**Ce îi spui lui Claude:**
> "Creează un joc de trivia cu 10 întrebări despre geografie, cu scor, timer de 15 secunde per întrebare, și animații. Totul într-un singur fișier HTML."

---

### Scenariul 2: "Vreau o aplicație de gestiune clienți"

```mermaid
graph LR
    IDEA2["💡 Gestiune clienți<br/>cu contacte și note"] --> ANAL2["✅ Interfață: DA<br/>✅ Date permanente: DA<br/>✅ Autentificare: DA"]
    ANAL2 --> STACK2["📦 Next.js + Drizzle<br/>+ PostgreSQL + Auth.js"]
    
    style IDEA2 fill:#fff3e0,stroke:#ef6c00
    style ANAL2 fill:#e3f2fd,stroke:#1565c0
    style STACK2 fill:#e8f5e9,stroke:#2e7d32
```

**Ce îi spui lui Claude:**
> "Creează o aplicație Next.js de gestiune clienți cu: lista de clienți (tabel cu sortare și filtrare), formular de adăugare/editare client, pagină de detalii client cu note. Folosește Drizzle + PostgreSQL, shadcn/ui pentru UI, și Auth.js pentru login."

---

### Scenariul 3: "Vreau un bot care îmi trimite prețurile zilnic"

```mermaid
graph LR
    IDEA3["💡 Bot de prețuri<br/>zilnic pe email"] --> ANAL3["❌ Interfață: NU<br/>✅ Web scraping: DA<br/>✅ Email: DA"]
    ANAL3 --> STACK3["📦 Node.js + TypeScript<br/>+ Playwright + Resend"]
    
    style IDEA3 fill:#fff3e0,stroke:#ef6c00
    style ANAL3 fill:#e3f2fd,stroke:#1565c0
    style STACK3 fill:#e8f5e9,stroke:#2e7d32
```

**Ce îi spui lui Claude:**
> "Creează un script Node.js cu TypeScript care: 1) Intră pe emag.ro și extrage prețul la 3 produse specifice, 2) Compară cu prețul de ieri (salvat în SQLite), 3) Trimite un email cu diferențele folosind Resend."

---

### Scenariul 4: "Vreau un chatbot AI pentru firma mea"

```mermaid
graph LR
    IDEA4["💡 Chatbot AI<br/>pentru suport clienți"] --> ANAL4["✅ Interfață: DA<br/>✅ AI API: DA<br/>✅ Date firmă: DA"]
    ANAL4 --> STACK4["📦 Next.js + Vercel AI SDK<br/>+ Claude API + pgvector"]
    
    style IDEA4 fill:#fff3e0,stroke:#ef6c00
    style ANAL4 fill:#e3f2fd,stroke:#1565c0
    style STACK4 fill:#e8f5e9,stroke:#2e7d32
```

**Ce îi spui lui Claude:**
> "Creează o aplicație Next.js cu un chatbot AI care răspunde la întrebări despre produsele firmei mele. Folosește Vercel AI SDK cu Claude. Încarcă documentele firmei în pgvector pentru căutare semantică."

---

## Cheat Sheet: Stack Per Complexitate

```mermaid
graph TD
    subgraph "⭐ NIVEL 1 — Începător"
        direction LR
        L1A[Joc simplu]
        L1B[Landing page]
        L1C[Calculator]
        L1D[Quiz]
    end
    
    subgraph "⭐⭐ NIVEL 2 — Intermediar"
        direction LR
        L2A[Blog]
        L2B[To-Do app]
        L2C[Portofoliu dinamic]
        L2D[Bot simplu]
    end
    
    subgraph "⭐⭐⭐ NIVEL 3 — Avansat"
        direction LR
        L3A[CRM]
        L3B[E-commerce]
        L3C[Dashboard analytics]
        L3D[Chatbot AI]
    end
    
    subgraph "⭐⭐⭐⭐ NIVEL 4 — Expert"
        direction LR
        L4A[SaaS complet]
        L4B[Marketplace]
        L4C[ERP]
        L4D[Agent AI autonom]
    end
    
    style L1A fill:#e8f5e9,stroke:#2e7d32
    style L1B fill:#e8f5e9,stroke:#2e7d32
    style L1C fill:#e8f5e9,stroke:#2e7d32
    style L1D fill:#e8f5e9,stroke:#2e7d32
    style L2A fill:#e3f2fd,stroke:#1565c0
    style L2B fill:#e3f2fd,stroke:#1565c0
    style L2C fill:#e3f2fd,stroke:#1565c0
    style L2D fill:#e3f2fd,stroke:#1565c0
    style L3A fill:#fff3e0,stroke:#ef6c00
    style L3B fill:#fff3e0,stroke:#ef6c00
    style L3C fill:#fff3e0,stroke:#ef6c00
    style L3D fill:#fff3e0,stroke:#ef6c00
    style L4A fill:#fce4ec,stroke:#c62828
    style L4B fill:#fce4ec,stroke:#c62828
    style L4C fill:#fce4ec,stroke:#c62828
    style L4D fill:#fce4ec,stroke:#c62828
```

| Nivel | Stack | Timp estimat cu Claude |
|-------|-------|----------------------|
| ⭐ Începător | HTML + CSS + JS | 10-30 min |
| ⭐⭐ Intermediar | Next.js simplu + SQLite | 1-3 ore |
| ⭐⭐⭐ Avansat | Next.js + Drizzle + PostgreSQL + Auth | 1-3 zile |
| ⭐⭐⭐⭐ Expert | Full SaaS cu plăți, AI, multi-tenant | 1-4 săptămâni |

---

## Cele 5 Întrebări Magice

Înainte de a începe orice proiect, răspunde la aceste întrebări:

```mermaid
graph TD
    Q1_2["1️⃣ Cine folosește aplicația?<br/>(eu, clienți, public)"] --> Q2_2["2️⃣ Ce date trebuie salvate?<br/>(nimic, puțin, mult)"]
    Q2_2 --> Q3_2["3️⃣ Trebuie autentificare?<br/>(da/nu)"]
    Q3_2 --> Q4_2["4️⃣ Trebuie să funcționeze pe mobil?<br/>(da/nu)"]
    Q4_2 --> Q5_2["5️⃣ Trebuie integrări externe?<br/>(plăți, email, AI, API-uri)"]
    
    Q5_2 --> READY["✅ Acum știi ce stack ai nevoie!"]
    
    style Q1_2 fill:#e3f2fd,stroke:#1565c0
    style Q2_2 fill:#e3f2fd,stroke:#1565c0
    style Q3_2 fill:#e3f2fd,stroke:#1565c0
    style Q4_2 fill:#e3f2fd,stroke:#1565c0
    style Q5_2 fill:#e3f2fd,stroke:#1565c0
    style READY fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
```

### Exemplu rapid de răspunsuri:

| Întrebare | Joc Snake | CRM Clienți | Bot Prețuri |
|-----------|-----------|-------------|-------------|
| Cine folosește? | Eu / Public | Echipa firmei | Eu |
| Date salvate? | Nimic (scor local) | Clienți, contracte, note | Prețuri zilnice |
| Autentificare? | Nu | Da (roluri) | Nu |
| Mobil? | Nice to have | Da | Nu |
| Integrări? | Nu | Email, poate PDF | Web scraping, Email |
| **→ Stack** | HTML + JS | Next.js full-stack | Node.js script |

---

## Cum Comunici Cu Claude Eficient

### Template de prompt pentru proiect nou:

```
Vreau să construiesc [DESCRIERE SCURTĂ].

Context:
- Tip: [joc / aplicație web / script / chatbot]
- Utilizatori: [eu / echipa / public]
- Date: [ce trebuie salvat]
- Autentificare: [da/nu]
- Integrări: [email, plăți, AI, etc.]

Funcționalități principale:
1. [Feature 1]
2. [Feature 2]
3. [Feature 3]

Tehnologii preferate: [sau "recomandă tu"]
```

### Exemplu concret:

```
Vreau să construiesc o aplicație de gestiune inventar pentru 
un magazin mic.

Context:
- Tip: aplicație web
- Utilizatori: 2-3 angajați
- Date: produse, categorii, stocuri, furnizori
- Autentificare: da, cu roluri (admin + angajat)
- Integrări: export PDF și Excel

Funcționalități principale:
1. Lista produse cu căutare și filtrare
2. Adăugare/editare produs cu imagine
3. Alertă stoc minim
4. Raport inventar exportabil

Tehnologii: Next.js + Drizzle + PostgreSQL + shadcn/ui
```

---

## De Reținut

> 🎯 **Regula de aur**: Începe cu cea mai simplă variantă care funcționează.
>
> - Nu ai nevoie de PostgreSQL pentru un to-do list → folosește `localStorage`
> - Nu ai nevoie de autentificare pentru un tool personal → adaug-o mai târziu
> - Nu ai nevoie de React pentru o pagină statică → HTML + CSS ajunge
>
> **Poți oricând adăuga complexitate mai târziu. Nu poți simplifica ușor ceva complex.**

---

**← [Tehnologii Recomandate](./03-tehnologii.md)** | **[Înapoi la Introducere](./00-introducere.md)**
