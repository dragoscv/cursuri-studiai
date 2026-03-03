# 🎯 Ce Este Un Sistem (Software)?

## Definiție Simplă

> **Un sistem software** = un set de componente care lucrează împreună pentru a rezolva o problemă sau a oferi o funcționalitate utilizatorului.

Gândește-te la un **restaurant**:

| Restaurant | Sistem Software |
|---|---|
| Sala de mese (unde stă clientul) | **Frontend** — ce vede utilizatorul |
| Bucătăria (unde se prepară mâncarea) | **Backend** — logica din spate |
| Frigiderul / Depozitul | **Baza de date** — unde se stochează datele |
| Meniul | **API** — interfața prin care comunici |
| Chelnerul | **Request / Response** — mesajele între componente |

---

## Componentele De Bază Ale Oricărui Sistem

```mermaid
graph LR
    U[👤 Utilizator] --> F[🖥️ Frontend]
    F <--> A[🔌 API]
    A <--> B[⚙️ Backend]
    B <--> D[(🗄️ Bază de Date)]
    
    style U fill:#e8f5e9,stroke:#2e7d32
    style F fill:#e3f2fd,stroke:#1565c0
    style A fill:#fff3e0,stroke:#ef6c00
    style B fill:#fce4ec,stroke:#c62828
    style D fill:#f3e5f5,stroke:#6a1b9a
```

### 1. Frontend (Interfața)
- **Ce este**: Tot ce vede și atinge utilizatorul
- **Exemple**: Pagina web, aplicația mobilă, interfața unui joc
- **Tehnologii**: HTML, CSS, JavaScript, React, Next.js

### 2. Backend (Serverul)
- **Ce este**: Logica din spatele aplicației — procesează date, verifică permisiuni, face calcule
- **Exemple**: Verifică parola, calculează prețul, trimite email-uri
- **Tehnologii**: Node.js, Python, Java, Go

### 3. Baza de Date
- **Ce este**: Unde se salvează datele permanent
- **Exemple**: Lista de utilizatori, produse, comenzi, scoruri
- **Tehnologii**: PostgreSQL, MySQL, MongoDB, SQLite

### 4. API (Interfața de Programare)
- **Ce este**: "Contractul" prin care frontend-ul vorbește cu backend-ul
- **Analogie**: Meniul restaurantului — știi ce poți cere, dar nu trebuie să știi cum se prepară

---

## Nu Toate Aplicațiile Au Toate Componentele!

```mermaid
graph TD
    subgraph "🎮 Joc Simplu (doar Frontend)"
        J[HTML + CSS + JS]
    end
    
    subgraph "📝 Aplicație cu Date (Frontend + Backend + DB)"
        AF[Frontend] <--> AB[Backend]
        AB <--> AD[(Database)]
    end
    
    subgraph "🤖 Script Automat (doar Backend)"
        S[Script Python/Node.js]
        S --> API_EXT[API Extern]
    end
    
    style J fill:#e3f2fd,stroke:#1565c0
    style AF fill:#e3f2fd,stroke:#1565c0
    style AB fill:#fce4ec,stroke:#c62828
    style AD fill:#f3e5f5,stroke:#6a1b9a
    style S fill:#fce4ec,stroke:#c62828
    style API_EXT fill:#fff3e0,stroke:#ef6c00
```

| Tip | Frontend | Backend | Bază de Date | Exemplu |
|-----|:--------:|:-------:|:------------:|---------|
| Joc simplu | ✅ | ❌ | ❌ | Tic-Tac-Toe, Snake |
| Landing page | ✅ | ❌ | ❌ | Pagină de prezentare |
| Aplicație web | ✅ | ✅ | ✅ | CRM, magazin online |
| Script automation | ❌ | ✅ | ❌/✅ | Bot, web scraper |
| API service | ❌ | ✅ | ✅ | Serviciu de plăți |

---

## Conceptul Cheie: Client vs Server

```mermaid
sequenceDiagram
    participant C as 👤 Client (Browser)
    participant S as 🖥️ Server (Backend)
    participant D as 🗄️ Baza de Date
    
    C->>S: Vreau lista de produse
    S->>D: SELECT * FROM produse
    D-->>S: [Produs1, Produs2, Produs3]
    S-->>C: Iată produsele (JSON)
    
    Note over C: Afișează produsele<br/>pe ecran
```

- **Client** = aplicația care rulează pe dispozitivul utilizatorului (browser, telefon)
- **Server** = computerul care procesează cererile și trimite răspunsuri
- **Comunicarea** se face prin **HTTP** (ca o conversație structurată)

---

## De Reținut

> 💡 **Nu trebuie să știi totul de la început!**
>
> Când lucrezi cu Claude (sau alt AI), el știe cum funcționează aceste componente.
> Tu trebuie doar să înțelegi **ce piese există** și **ce face fiecare**, ca să poți descrie ce vrei să construiești.
>
> Gândește-te la tine ca la un **arhitect** — nu trebuie să pui cărămizile, dar trebuie să știi din ce e făcută o casă.

---

**Următorul pas**: [Tipuri de Aplicații →](./01-tipuri-aplicatii.md)
