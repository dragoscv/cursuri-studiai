# 🏗️ Arhitectura Sistemelor

## Ce Este Arhitectura?

> **Arhitectura** = modul în care organizezi componentele unei aplicații și cum comunică ele între ele.

E ca planul unei case — înainte să construiești, trebuie să știi:
- Câte camere ai nevoie?
- Unde pui bucătăria?
- Cum ajunge apa și curentul?

---

## Cele 3 Modele Principale

```mermaid
graph TD
    subgraph "1️⃣ Doar Frontend"
        A[Totul într-un singur fișier HTML/JS]
    end
    
    subgraph "2️⃣ Client-Server"
        B1[Frontend] <--> B2[Backend + DB]
    end
    
    subgraph "3️⃣ Full-Stack Framework"
        C[Next.js / Nuxt<br/>Frontend + Backend<br/>într-un singur proiect]
    end
    
    style A fill:#e8f5e9,stroke:#2e7d32
    style B1 fill:#e3f2fd,stroke:#1565c0
    style B2 fill:#fce4ec,stroke:#c62828
    style C fill:#f3e5f5,stroke:#6a1b9a
```

---

## 1️⃣ Doar Frontend (Static)

**Când?** Jocuri simple, landing pages, calculatoare, portofolii.

```
📁 proiect/
├── index.html      ← Structura paginii
├── style.css       ← Cum arată
└── script.js       ← Ce face (logica)
```

```mermaid
graph LR
    DEV[👨‍💻 Dezvoltator] -->|Scrie cod| FILES[HTML + CSS + JS]
    FILES -->|Upload| HOST[Hosting<br/>Vercel / Netlify / GitHub Pages]
    HOST -->|Servește| USER[👤 Utilizator<br/>Browser]
    
    style DEV fill:#e8f5e9,stroke:#2e7d32
    style FILES fill:#e3f2fd,stroke:#1565c0
    style HOST fill:#fff3e0,stroke:#ef6c00
    style USER fill:#f3e5f5,stroke:#6a1b9a
```

### Avantaje
- ✅ Cel mai simplu de înțeles și construit
- ✅ Hosting gratuit (GitHub Pages, Netlify, Vercel)
- ✅ Nu ai nevoie de server sau bază de date
- ✅ Ideal pentru a învăța

### Limitări
- ❌ Nu poți salva date permanent (fără backend)
- ❌ Nu poți avea conturi de utilizator
- ❌ Totul e vizibil în browser (nu poți ascunde secrete/chei API)

---

## 2️⃣ Client-Server (Separat)

**Când?** Aplicații unde frontend și backend sunt proiecte separate.

```
📁 frontend/          📁 backend/
├── src/              ├── src/
│   ├── App.tsx       │   ├── routes/
│   ├── pages/        │   ├── services/
│   └── components/   │   └── database/
├── package.json      ├── package.json
└── ...               └── ...
```

```mermaid
graph TB
    USER2[👤 Utilizator] --> BROWSER[Browser]
    BROWSER --> FE[Frontend<br/>React SPA<br/>port 3000]
    FE <-->|HTTP / REST API| BE[Backend<br/>Express / FastAPI<br/>port 8000]
    BE <--> DB5[(PostgreSQL<br/>port 5432)]
    
    style USER2 fill:#e8f5e9,stroke:#2e7d32
    style BROWSER fill:#e8f5e9,stroke:#2e7d32
    style FE fill:#e3f2fd,stroke:#1565c0
    style BE fill:#fce4ec,stroke:#c62828
    style DB5 fill:#f3e5f5,stroke:#6a1b9a
```

### Avantaje
- ✅ Separare clară (echipe diferite pot lucra în paralel)
- ✅ Backend-ul poate fi folosit de mai mulți clienți (web + mobil)
- ✅ Flexibilitate în alegerea tehnologiilor

### Limitări
- ❌ Mai complex de configurat (CORS, deployment separat)
- ❌ Două proiecte de menținut
- ❌ Mai greu de început pentru începători

---

## 3️⃣ Full-Stack Framework (Recomandat!) ⭐

**Când?** Majoritatea aplicațiilor web. **Asta recomandăm cu Claude!**

```
📁 proiect-nextjs/
├── app/                    ← Pagini și rute
│   ├── page.tsx            ← Homepage
│   ├── layout.tsx          ← Layout comun
│   ├── dashboard/
│   │   └── page.tsx        ← /dashboard
│   └── api/
│       └── webhooks/       ← API endpoints (doar pt webhooks)
├── components/             ← Componente reutilizabile
├── lib/                    ← Utilități, funcții helper
│   ├── db.ts              ← Conexiune bază de date
│   └── auth.ts            ← Autentificare
├── package.json
└── next.config.ts
```

```mermaid
graph TD
    USER3[👤 Utilizator] --> NEXT[Next.js App]
    
    subgraph NEXT_APP["Next.js (un singur proiect)"]
        RSC[React Server Components<br/>Rulează pe SERVER] 
        RCC[React Client Components<br/>Rulează în BROWSER]
        SA[Server Actions<br/>Funcții server apelate din client]
        RSC --> HTML[HTML generat pe server]
        RCC --> INT[Interactivitate în browser]
        SA --> MUT[Mutații de date]
    end
    
    RSC <--> DB6[(PostgreSQL)]
    SA <--> DB6
    
    style USER3 fill:#e8f5e9,stroke:#2e7d32
    style RSC fill:#fce4ec,stroke:#c62828
    style RCC fill:#e3f2fd,stroke:#1565c0
    style SA fill:#fff3e0,stroke:#ef6c00
    style HTML fill:#f3e5f5,stroke:#6a1b9a
    style INT fill:#e3f2fd,stroke:#1565c0
    style MUT fill:#fff9c4,stroke:#f9a825
    style DB6 fill:#f3e5f5,stroke:#6a1b9a
```

### Avantaje
- ✅ **Un singur proiect** = mai ușor de gestionat
- ✅ Frontend + Backend în același loc
- ✅ Server Components = performanță excelentă
- ✅ Server Actions = nu mai scrii API manual
- ✅ **Cel mai bine suportat de Claude** (documentație vastă)

### Limitări
- ❌ Legat de un ecosistem (React/Next.js)
- ❌ Curbă de învățare pentru conceptele avansate

---

## Cum Comunică Componentele?

### REST API (cel mai comun)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    
    Note over C,S: CRUD = 4 operații HTTP
    
    C->>S: GET /api/produse
    S-->>C: Lista de produse
    
    C->>S: POST /api/produse {nume: "Laptop"}
    S-->>C: Produs creat (id: 1)
    
    C->>S: PUT /api/produse/1 {pret: 2999}
    S-->>C: Produs actualizat
    
    C->>S: DELETE /api/produse/1
    S-->>C: Produs șters
```

| Metodă HTTP | Operație CRUD | Ce face |
|-------------|:------------:|---------|
| `GET` | Read | Citește date |
| `POST` | Create | Creează date noi |
| `PUT` / `PATCH` | Update | Modifică date existente |
| `DELETE` | Delete | Șterge date |

### Server Actions (modern, recomandat cu Next.js)

```mermaid
sequenceDiagram
    participant C as Client Component
    participant SA as Server Action
    participant DB as Database
    
    C->>SA: apelează funcția createProduct()
    SA->>SA: Validare cu Zod
    SA->>DB: INSERT INTO products...
    DB-->>SA: OK
    SA-->>C: {success: true}
    
    Note over C,SA: Nu mai scrii API routes!<br/>Funcția server e apelată<br/>direct din client.
```

> **Server Actions** sunt funcții care rulează pe server dar pot fi apelate direct din componente React. E ca și cum ai avea o telecomandă directă către server!

---

## Baza de Date — Unde Salvăm Datele?

### Tipuri de baze de date

```mermaid
graph TD
    DB_ROOT[Baze de Date] --> SQL[SQL / Relaționale]
    DB_ROOT --> NOSQL[NoSQL / Non-relaționale]
    
    SQL --> PG[PostgreSQL ⭐<br/>Cea mai bună alegere generală]
    SQL --> MYSQL[MySQL<br/>Popular, mai simplu]
    SQL --> SQLITE[SQLite<br/>Fișier local, ultra-simplu]
    
    NOSQL --> MONGO[MongoDB<br/>Documente JSON]
    NOSQL --> REDIS[Redis<br/>Cache, ultra-rapid]
    NOSQL --> FIRE[Firebase/Firestore<br/>Real-time, rapid de configurat]
    
    style DB_ROOT fill:#f3e5f5,stroke:#6a1b9a
    style SQL fill:#e3f2fd,stroke:#1565c0
    style NOSQL fill:#fff3e0,stroke:#ef6c00
    style PG fill:#e8f5e9,stroke:#2e7d32
    style MYSQL fill:#e3f2fd,stroke:#1565c0
    style SQLITE fill:#e3f2fd,stroke:#1565c0
    style MONGO fill:#fff3e0,stroke:#ef6c00
    style REDIS fill:#fff3e0,stroke:#ef6c00
    style FIRE fill:#fff3e0,stroke:#ef6c00
```

### Când folosești ce?

| Baza de date | Ideal pentru | Exemplu |
|-------------|-------------|---------|
| **PostgreSQL** ⭐ | Orice aplicație cu relații între date | CRM, E-commerce, Facturare |
| **SQLite** | Proiecte mici, prototipuri, aplicații locale | To-do, Notes, Jocuri cu scoruri |
| **MongoDB** | Date nestructurate, flexibile | CMS, Logging, IoT |
| **Firebase** | Prototipuri rapide, real-time | Chat, Notificări live |
| **Redis** | Cache, date temporare, sesiuni | Coș de cumpărături, Rate limiting |

---

## ORM — Cum Vorbim cu Baza de Date?

> **ORM** (Object-Relational Mapping) = scrii cod TypeScript/JavaScript în loc de SQL direct.

```mermaid
graph LR
    CODE[Cod TypeScript] -->|ORM traduce| SQL_Q[SQL Query]
    SQL_Q --> DB7[(Database)]
    
    style CODE fill:#e3f2fd,stroke:#1565c0
    style SQL_Q fill:#fff3e0,stroke:#ef6c00
    style DB7 fill:#f3e5f5,stroke:#6a1b9a
```

**Exemplu Drizzle ORM:**
```typescript
// În loc de: SELECT * FROM users WHERE email = 'test@test.com'
const user = await db.query.users.findFirst({
  where: eq(users.email, 'test@test.com')
});

// În loc de: INSERT INTO users (name, email) VALUES ('Ion', 'ion@test.com')
await db.insert(users).values({
  name: 'Ion',
  email: 'ion@test.com'
});
```

---

## De Reținut

```mermaid
graph TD
    START[Ce vrei să construiești?] --> Q1{Ai nevoie să<br/>salvezi date?}
    Q1 -->|Nu| STATIC[Doar Frontend<br/>HTML + CSS + JS]
    Q1 -->|Da| Q2{E o aplicație web?}
    Q2 -->|Da| NEXT[Full-Stack<br/>Next.js ⭐]
    Q2 -->|Nu, e un script| SCRIPT[Backend only<br/>Node.js / Python]
    
    style START fill:#f3e5f5,stroke:#6a1b9a
    style Q1 fill:#fff3e0,stroke:#ef6c00
    style Q2 fill:#fff3e0,stroke:#ef6c00
    style STATIC fill:#e8f5e9,stroke:#2e7d32
    style NEXT fill:#e8f5e9,stroke:#2e7d32
    style SCRIPT fill:#e8f5e9,stroke:#2e7d32
```

---

**← [Tipuri de Aplicații](./01-tipuri-aplicatii.md)** | **[Tehnologii Recomandate →](./03-tehnologii.md)**
