# 🗂️ Tipuri de Aplicații

## Clasificarea Aplicațiilor

Când vrei să construiești ceva, primul pas e să identifici **ce tip de aplicație** ai nevoie. Fiecare tip are cerințe diferite și tehnologii potrivite.

```mermaid
mindmap
  root((Aplicații))
    🎮 Jocuri
      Jocuri 2D
      Jocuri text/quiz
      Jocuri puzzle
      Board games
    🌐 Web Apps
      Landing pages
      Portofolii
      Bloguri
      Dashboarduri
    📊 Apps de Date
      CRM-uri
      ERP-uri
      Inventar
      Facturare
    🤖 Automatizări
      Boți
      Web scrapers
      Procesare fișiere
      Email automation
    📱 Mobile
      iOS / Android
      Cross-platform
      PWA
    🧠 AI Apps
      Chatboți
      Procesare documente
      Generare conținut
```

---

## 1. 🎮 Jocuri

### Ce sunt?
Aplicații interactive unde utilizatorul se joacă, rezolvă puzzle-uri sau concurează.

### Sub-categorii

| Categorie | Complexitate | Exemple | Ce ai nevoie |
|-----------|:------------:|---------|--------------|
| Jocuri text | ⭐ | Quiz, Adventure text | Doar HTML + JS |
| Jocuri 2D simple | ⭐⭐ | Snake, Tic-Tac-Toe, Memory | HTML Canvas + JS |
| Jocuri puzzle | ⭐⭐ | Sudoku, Wordle, 2048 | HTML + CSS + JS |
| Board games | ⭐⭐⭐ | Șah, Table, Catan | Canvas/SVG + Logică |
| Jocuri 2D complexe | ⭐⭐⭐⭐ | Platformer, RPG | Game engine (Phaser, Godot) |
| Jocuri multiplayer | ⭐⭐⭐⭐⭐ | Multiplayer online | Backend + WebSockets |

### Arhitectura tipică

```mermaid
graph LR
    subgraph "Joc Simplu (doar client)"
        HTML[HTML] --> Canvas[Canvas/DOM]
        JS[JavaScript] --> GameLoop[Game Loop]
        GameLoop --> Canvas
    end
    
    style HTML fill:#e3f2fd,stroke:#1565c0
    style JS fill:#fff9c4,stroke:#f9a825
    style Canvas fill:#e8f5e9,stroke:#2e7d32
    style GameLoop fill:#fff3e0,stroke:#ef6c00
```

```mermaid
graph LR
    subgraph "Joc Multiplayer (client + server)"
        P1[Jucător 1] <-->|WebSocket| S[Server]
        P2[Jucător 2] <-->|WebSocket| S
        S <--> DB[(Scoruri/State)]
    end
    
    style P1 fill:#e3f2fd,stroke:#1565c0
    style P2 fill:#e3f2fd,stroke:#1565c0
    style S fill:#fce4ec,stroke:#c62828
    style DB fill:#f3e5f5,stroke:#6a1b9a
```

> 💡 **Cu Claude**: Poți construi jocuri 2D simple într-o singură sesiune! Snake, Memory, Quiz — toate sunt fezabile.

---

## 2. 🌐 Aplicații Web (Generale)

### Ce sunt?
Site-uri și aplicații care rulează în browser — de la pagini simple la aplicații complexe.

### Sub-categorii

| Categorie | Complexitate | Exemple | Ce ai nevoie |
|-----------|:------------:|---------|--------------|
| Landing page | ⭐ | Pagină firmă, produs | HTML + CSS |
| Portofoliu | ⭐⭐ | Site personal, CV online | HTML + CSS + JS |
| Blog / CMS | ⭐⭐⭐ | Blog, site știri | Framework + DB |
| SaaS | ⭐⭐⭐⭐ | Trello, Notion, Slack | Full-stack |
| E-commerce | ⭐⭐⭐⭐⭐ | Magazin online | Full-stack + Plăți |

### Arhitectura tipică

```mermaid
graph TD
    subgraph "Site Static"
        HTML2[HTML + CSS + JS] --> CDN[CDN / Hosting static]
        CDN --> U1[👤 Utilizator]
    end
    
    subgraph "Aplicație Full-Stack"
        U2[👤 Utilizator] --> FE[Frontend<br/>React / Next.js]
        FE <--> API2[API Routes /<br/>Server Actions]
        API2 <--> BE[Business Logic]
        BE <--> DB2[(PostgreSQL)]
        BE <--> EXT[Servicii Externe<br/>Email, Plăți, AI]
    end
    
    style HTML2 fill:#e3f2fd,stroke:#1565c0
    style CDN fill:#e8f5e9,stroke:#2e7d32
    style FE fill:#e3f2fd,stroke:#1565c0
    style API2 fill:#fff3e0,stroke:#ef6c00
    style BE fill:#fce4ec,stroke:#c62828
    style DB2 fill:#f3e5f5,stroke:#6a1b9a
    style EXT fill:#fff9c4,stroke:#f9a825
```

---

## 3. 📊 Aplicații de Date (CRUD)

### Ce sunt?
Aplicații centrate pe **gestionarea datelor** — creare, citire, actualizare, ștergere (CRUD). Sunt cele mai comune aplicații din lumea business.

### Sub-categorii

| Categorie | Complexitate | Exemple | Funcționalități cheie |
|-----------|:------------:|---------|----------------------|
| To-Do list | ⭐⭐ | Lista de sarcini | CRUD simplu |
| Inventar | ⭐⭐⭐ | Gestiune stocuri | CRUD + Filtre + Rapoarte |
| CRM | ⭐⭐⭐⭐ | Gestiune clienți | CRUD + Relații + Dashboard |
| ERP | ⭐⭐⭐⭐⭐ | Gestiune firmă completă | Module multiple integrate |
| Facturare | ⭐⭐⭐⭐ | e-Factura, contabilitate | CRUD + PDF + Integrări API |

### Ce înseamnă CRUD?

```mermaid
graph LR
    C[📝 Create<br/>Adaugă] --> R[👁️ Read<br/>Citește]
    R --> U3[✏️ Update<br/>Modifică]
    U3 --> D[🗑️ Delete<br/>Șterge]
    
    style C fill:#e8f5e9,stroke:#2e7d32
    style R fill:#e3f2fd,stroke:#1565c0
    style U3 fill:#fff3e0,stroke:#ef6c00
    style D fill:#fce4ec,stroke:#c62828
```

### Arhitectura tipică

```mermaid
graph TD
    U4[👤 Utilizator] --> FE2[Frontend<br/>Tabel + Formular + Filtre]
    FE2 <--> SA[Server Actions / API]
    SA <--> ORM[ORM<br/>Drizzle / Prisma]
    ORM <--> DB3[(PostgreSQL)]
    SA <--> AUTH[Autentificare<br/>Cine are acces?]
    SA <--> VAL[Validare<br/>Date corecte?]
    
    style U4 fill:#e8f5e9,stroke:#2e7d32
    style FE2 fill:#e3f2fd,stroke:#1565c0
    style SA fill:#fff3e0,stroke:#ef6c00
    style ORM fill:#fce4ec,stroke:#c62828
    style DB3 fill:#f3e5f5,stroke:#6a1b9a
    style AUTH fill:#fff9c4,stroke:#f9a825
    style VAL fill:#e0f7fa,stroke:#00838f
```

> 💡 **Cu Claude**: Aplicațiile CRUD sunt ideale pentru AI — sunt structurate, repetitive și bine documentate. Claude poate genera un modul complet (tabel + formular + API) în minute.

---

## 4. 🤖 Automatizări & Scripturi

### Ce sunt?
Programe care fac munca repetitivă în locul tău — fără interfață vizuală (sau cu una minimală).

### Sub-categorii

| Categorie | Complexitate | Exemple | Ce face |
|-----------|:------------:|---------|---------|
| Script simplu | ⭐ | Redenumire fișiere | Operație unică |
| Web scraper | ⭐⭐ | Extragere prețuri | Colectare date de pe web |
| Bot | ⭐⭐⭐ | Bot Discord/Telegram | Răspunde la comenzi |
| ETL Pipeline | ⭐⭐⭐⭐ | Procesare date | Extract → Transform → Load |
| Workflow automation | ⭐⭐⭐⭐ | Zapier-like | Conectează servicii |

### Arhitectura tipică

```mermaid
graph LR
    T[⏰ Trigger<br/>Timp / Eveniment] --> S2[📜 Script]
    S2 --> A1[Citește date<br/>API / Fișier / Web]
    A1 --> P[Procesează<br/>Transformă / Filtrează]
    P --> O[Output<br/>Salvează / Trimite / Raportează]
    
    style T fill:#fff3e0,stroke:#ef6c00
    style S2 fill:#fce4ec,stroke:#c62828
    style A1 fill:#e3f2fd,stroke:#1565c0
    style P fill:#f3e5f5,stroke:#6a1b9a
    style O fill:#e8f5e9,stroke:#2e7d32
```

---

## 5. 📱 Aplicații Mobile

### Ce sunt?
Aplicații ce rulează pe telefon (iOS / Android).

### Abordări

```mermaid
graph TD
    subgraph "Opțiuni Mobile"
        N[📱 Nativă<br/>Swift / Kotlin] 
        C2[📱 Cross-Platform<br/>React Native / Flutter]
        P2[📱 PWA<br/>Web app instalabilă]
    end
    
    N --> PERF[Performanță maximă]
    C2 --> SHARE[Un cod, două platforme]
    P2 --> EASY[Cel mai ușor de făcut]
    
    style N fill:#e3f2fd,stroke:#1565c0
    style C2 fill:#fff3e0,stroke:#ef6c00
    style P2 fill:#e8f5e9,stroke:#2e7d32
    style PERF fill:#e3f2fd,stroke:#1565c0
    style SHARE fill:#fff3e0,stroke:#ef6c00
    style EASY fill:#e8f5e9,stroke:#2e7d32
```

| Abordare | Pro | Contra | Ideal pentru |
|----------|-----|--------|-------------|
| **PWA** (Progressive Web App) | Ușor, un singur cod | Acces limitat la hardware | MVP, aplicații simple |
| **Cross-platform** (React Native) | Un cod = iOS + Android | Performanță mai slabă ca nativul | Majoritatea aplicațiilor |
| **Nativă** (Swift/Kotlin) | Performanță maximă | Cod separat per platformă | Jocuri, apps complexe |

> 💡 **Cu Claude**: Recomandare pentru începători — fă mai întâi o **aplicație web** (Next.js), apoi transformă în PWA. E cel mai rapid drum.

---

## 6. 🧠 Aplicații AI

### Ce sunt?
Aplicații care folosesc inteligența artificială pentru funcționalități inteligente.

### Sub-categorii

| Categorie | Complexitate | Exemple | API-uri folosite |
|-----------|:------------:|---------|-----------------|
| Chatbot | ⭐⭐ | Asistent conversațional | OpenAI, Anthropic |
| Procesare documente | ⭐⭐⭐ | Extragere date din facturi | Vision AI, OCR |
| Generare conținut | ⭐⭐⭐ | Texte, imagini, cod | GPT, Claude, DALL-E |
| Recomandări | ⭐⭐⭐⭐ | Produse similare | Embeddings + Vector DB |
| Agent AI | ⭐⭐⭐⭐⭐ | Agent autonom | LangChain, CrewAI |

### Arhitectura tipică

```mermaid
graph TD
    U5[👤 Utilizator] --> FE3[Frontend<br/>Chat / Upload / Form]
    FE3 <--> BE2[Backend]
    BE2 <--> AI[🧠 AI API<br/>OpenAI / Anthropic / Google]
    BE2 <--> DB4[(Bază de date<br/>+ Vector Store)]
    BE2 <--> FILES[📁 Fișiere<br/>PDF, Imagini]
    
    style U5 fill:#e8f5e9,stroke:#2e7d32
    style FE3 fill:#e3f2fd,stroke:#1565c0
    style BE2 fill:#fce4ec,stroke:#c62828
    style AI fill:#fff9c4,stroke:#f9a825
    style DB4 fill:#f3e5f5,stroke:#6a1b9a
    style FILES fill:#fff3e0,stroke:#ef6c00
```

---

## Rezumat Vizual — Complexitate vs Impact

```mermaid
quadrantChart
    title Complexitate vs Utilitate Business
    x-axis "Simplu" --> "Complex"
    y-axis "Personal" --> "Business"
    quadrant-1 "Produse SaaS"
    quadrant-2 "Tools Interne"
    quadrant-3 "Proiecte Fun"
    quadrant-4 "Enterprise"
    "Landing Page": [0.15, 0.3]
    "Joc Quiz": [0.2, 0.15]
    "Snake Game": [0.25, 0.1]
    "To-Do App": [0.3, 0.35]
    "Blog": [0.35, 0.4]
    "Portofoliu": [0.2, 0.25]
    "Bot Discord": [0.3, 0.2]
    "Web Scraper": [0.35, 0.5]
    "CRM": [0.65, 0.75]
    "E-commerce": [0.7, 0.8]
    "Facturare": [0.6, 0.85]
    "Chatbot AI": [0.5, 0.6]
    "ERP": [0.85, 0.9]
    "Joc Multiplayer": [0.75, 0.3]
```

---

**← [Introducere](./00-introducere.md)** | **[Arhitectura Sistemelor →](./02-arhitectura.md)**
