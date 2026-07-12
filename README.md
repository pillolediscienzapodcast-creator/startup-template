# Startup Template

Template **full-stack pronto all'uso** pensato come base solida per avviare nuovi
progetti senza ripartire da zero. Fornisce un'API REST versionata, una Single Page
Application, un database relazionale con migrazioni gestite e un ambiente
containerizzato riproducibile, il tutto già collegato end-to-end: al primo avvio la
homepage interroga l'endpoint di *health* del backend e ne mostra lo stato in tempo reale.

Lo scopo è offrire uno scheletro **minimale ma completo e professionale** — con
convenzioni chiare, separazione dei livelli, CI e best practice di sicurezza (immagini
Docker pinnate per digest, utenti non privilegiati, segreti fuori dal versionamento) —
su cui costruire la logica di dominio specifica del proprio prodotto.

## Indice

- [Stack tecnologico](#stack-tecnologico)
- [Architettura](#architettura)
- [Prerequisiti](#prerequisiti)
- [Avvio rapido (Docker)](#avvio-rapido-docker)
- [Configurazione](#configurazione)
- [Migrazioni database (Alembic)](#migrazioni-database-alembic)
- [Sviluppo locale (senza Docker)](#sviluppo-locale-senza-docker)
- [API disponibili](#api-disponibili)
- [Test e qualità](#test-e-qualità)
- [Integrazione continua](#integrazione-continua)
- [Struttura del progetto](#struttura-del-progetto)
- [Licenza](#licenza)

## Stack tecnologico

### Backend

| Tecnologia         | Versione   | Ruolo                                              |
| ------------------ | ---------- | -------------------------------------------------- |
| Python             | 3.14       | Linguaggio                                         |
| FastAPI            | ≥ 0.128    | Framework web / API REST                           |
| Uvicorn (standard) | ≥ 0.39     | Server ASGI                                        |
| SQLAlchemy         | ≥ 2.0      | ORM (stile dichiarativo 2.0, `Mapped[...]`)        |
| Alembic            | ≥ 1.16     | Migrazioni dello schema database                   |
| psycopg (binary)   | ≥ 3.2      | Driver PostgreSQL                                  |
| Pydantic Settings  | ≥ 2.11     | Configurazione tipizzata da `.env`                 |
| uv                 | 0.11.x     | Gestione dipendenze, virtualenv ed esecuzione      |
| Ruff               | ≥ 0.8      | Linter e formatter                                 |
| pytest + httpx     | ≥ 8.3 / ≥ 0.28 | Test e client HTTP di test                     |

### Frontend

| Tecnologia         | Versione   | Ruolo                                              |
| ------------------ | ---------- | -------------------------------------------------- |
| Node.js            | 22 LTS     | Runtime                                            |
| Vue                | 3.5        | Framework UI (Composition API, `<script setup>`)   |
| TypeScript         | 5.7        | Linguaggio                                         |
| Vite               | 7          | Dev server e bundler                               |
| Pinia              | 3          | State management                                   |
| Vue Router         | 4          | Routing (rotte lazy-loaded)                        |
| vue-tsc            | 2.2        | Type-checking dei componenti `.vue`                |

### Infrastruttura

| Tecnologia         | Versione   | Ruolo                                              |
| ------------------ | ---------- | -------------------------------------------------- |
| PostgreSQL         | 16 (alpine)| Database relazionale                               |
| Docker Compose     | v2         | Orchestrazione dei servizi                         |
| GitHub Actions     | —          | Integrazione continua (lint, test, build)          |

> Tutte le immagini Docker sono **pinnate per digest** (mai `latest`) per garantire
> build riproducibili, e i container girano con **utenti non privilegiati**.

## Architettura

```
┌────────────────┐        /api (proxy Vite)        ┌────────────────┐        psycopg        ┌──────────────┐
│    Frontend    │ ──────────────────────────────▶ │    Backend     │ ───────────────────▶ │  PostgreSQL  │
│  Vue 3 + Vite  │ ◀────────────────────────────── │    FastAPI     │ ◀─────────────────── │      16      │
│  :5173         │            JSON REST            │    :8000       │      SQLAlchemy       │   :5432      │
└────────────────┘                                 └────────────────┘                       └──────────────┘
```

- **Backend** — API a livelli: `routes` (endpoint) → `services` (accesso ai dati,
  pattern *repository*) → `models` (SQLAlchemy) ⇄ `schemas` (Pydantic per I/O).
  La configurazione è centralizzata in `core/config.py` (Pydantic Settings) e la
  sessione DB è iniettata per-request tramite la dependency `get_db`.
- **Frontend** — SPA con client API riutilizzabile (`services/api.ts`), stato gestito
  con Pinia (`stores/`) e rotte lazy-loaded (`router/`). In sviluppo le chiamate a
  `/api` sono inoltrate al backend dal proxy di Vite, evitando problemi di CORS.
- **Database** — schema gestito **esclusivamente** con migrazioni Alembic (nessun
  `create_all` a runtime).

## Prerequisiti

Sono previsti due percorsi. Scegli quello adatto al tuo caso d'uso.

### Percorso A — Docker (consigliato)

L'unico requisito è Docker: non serve installare Python, Node o PostgreSQL sull'host.

- [Docker Engine / Docker Desktop](https://www.docker.com/)
- **Docker Compose v2** (incluso in Docker Desktop; verifica con `docker compose version`)
- [Git](https://git-scm.com/) per clonare il repository

### Percorso B — Sviluppo locale (senza Docker)

- [Git](https://git-scm.com/)
- [**uv**](https://docs.astral.sh/uv/) — gestisce automaticamente Python 3.14, il
  virtualenv e le dipendenze del backend
  (installazione: `curl -LsSf https://astral.sh/uv/install.sh | sh`)
- [**Node.js 22 LTS**](https://nodejs.org/) con `npm` per il frontend
- Un'istanza **PostgreSQL 16** raggiungibile secondo i valori in `backend/.env`

## Avvio rapido (Docker)

Dalla radice del repository, **nell'ordine indicato**:

```bash
# 1. Crea la configurazione del backend a partire dal template.
#    (senza questo file docker compose non parte)
cp backend/.env.example backend/.env

# 2. Costruisce le immagini e avvia i tre servizi (db, backend, frontend).
#    Il backend attende che il database sia "healthy" prima di partire.
docker compose up --build
```

> **Prima esecuzione**: lo schema del database va creato applicando le migrazioni
> (vedi [Migrazioni database](#migrazioni-database-alembic)). In una **seconda shell**,
> con lo stack in esecuzione:
> ```bash
> docker compose exec backend uv run alembic upgrade head
> ```

Servizi disponibili una volta avviato lo stack:

| Servizio    | URL                                   |
| ----------- | ------------------------------------- |
| Frontend    | http://localhost:5173                 |
| Backend     | http://localhost:8000                 |
| API docs    | http://localhost:8000/docs            |
| Healthcheck | http://localhost:8000/api/v1/health   |
| PostgreSQL  | localhost:5432                        |

> La homepage mostra lo stato del backend (🟢 Online / 🔴 Offline) leggendo l'endpoint
> di health all'avvio.

Per fermare lo stack:

```bash
docker compose down        # ferma e rimuove i container, mantiene i dati del database
docker compose down -v     # rimuove anche il volume dati (pgdata) → database azzerato
```

Comandi Docker utili durante lo sviluppo:

```bash
docker compose up --build -d        # avvia in background (detached)
docker compose logs -f backend      # segue i log di un servizio
docker compose ps                   # stato dei servizi
docker compose exec backend sh      # shell dentro il container backend
```

## Configurazione

`backend/.env` è la **sorgente unica** della configurazione e **non è versionato**
(contiene segreti). Va creato copiando il template:

```bash
cp backend/.env.example backend/.env
```

| Variabile           | Descrizione                                | Default (`.env.example`) |
| ------------------- | ------------------------------------------ | ------------------------ |
| `APP_NAME`          | Nome dell'applicazione (titolo API)        | `Startup Template`       |
| `APP_VERSION`       | Versione dell'applicazione                 | `0.1.0`                  |
| `DEBUG`             | Abilita il logging SQL (echo SQLAlchemy)   | `true`                   |
| `DATABASE_HOST`     | Host del database PostgreSQL               | `localhost`              |
| `DATABASE_PORT`     | Porta del database                         | `5432`                   |
| `DATABASE_NAME`     | Nome del database                          | `startup_template`       |
| `DATABASE_USER`     | Utente del database                        | `postgres`               |
| `DATABASE_PASSWORD` | Password del database                      | `postgres`               |

> In Docker, `DATABASE_HOST` viene automaticamente sovrascritto a `db` (nome del
> servizio) — non serve modificarlo nel `.env`. I default delle credenziali in
> `docker-compose.yml` coincidono con `.env.example`, così `docker compose up` funziona
> senza flag aggiuntivi. Se cambi le credenziali, aggiorna `backend/.env` e ricrea il
> volume del database con `docker compose down -v`.

Il **frontend** ha una propria configurazione opzionale in `frontend/.env`
(`VITE_API_BASE_URL`, default `/api/v1`). In sviluppo il valore di default sfrutta il
proxy di Vite; in produzione va impostato l'URL completo dell'API.

## Migrazioni database (Alembic)

Lo schema del database viene gestito **esclusivamente** con Alembic (nessun
`create_all` a runtime). Con lo stack Docker in esecuzione, applica le migrazioni con:

```bash
docker compose exec backend uv run alembic upgrade head
```

Comandi utili (in **sviluppo locale**, dalla cartella `backend/`):

```bash
uv run alembic upgrade head                        # applica tutte le migrazioni pendenti
uv run alembic revision --autogenerate -m "descr"  # genera una migrazione dai modelli
uv run alembic downgrade -1                         # rollback di un passo
uv run alembic current                              # mostra la revisione attualmente applicata
uv run alembic history                              # elenca la cronologia delle migrazioni
```

> L'entrypoint del container (`backend/docker-entrypoint.sh`) è **predisposto** per
> l'auto-migrazione all'avvio: la riga `uv run alembic upgrade head` è presente ma
> commentata. Va abilitata solo dopo aver verificato le migrazioni end-to-end.

## Sviluppo locale (senza Docker)

Richiede un PostgreSQL 16 raggiungibile secondo i valori in `backend/.env`.

### Backend

```bash
cd backend
cp .env.example .env                     # 1. configurazione (non versionata)
uv sync                                  # 2. crea il virtualenv e installa le dipendenze (Python 3.14)
uv run alembic upgrade head              # 3. crea/aggiorna lo schema del database
uv run uvicorn app.main:app --reload     # 4. avvia l'API con hot-reload → http://localhost:8000
```

### Frontend

```bash
cd frontend
cp .env.example .env                     # 1. configurazione (opzionale)
npm install                              # 2. installa le dipendenze
npm run dev                              # 3. avvia il dev server → http://localhost:5173
```

Script npm disponibili:

```bash
npm run dev          # dev server con hot-reload
npm run build        # type-check (vue-tsc) + build di produzione (output in dist/)
npm run preview      # anteprima locale della build di produzione
npm run type-check   # solo controllo dei tipi (vue-tsc --noEmit)
```

## API disponibili

Tutti gli endpoint sono versionati sotto il prefisso `/api/v1`. Documentazione
interattiva (Swagger UI) su http://localhost:8000/docs.

| Metodo | Endpoint            | Descrizione                          | Esito                       |
| ------ | ------------------- | ------------------------------------ | --------------------------- |
| GET    | `/health`           | Stato del servizio                   | `200 {"status": "ok"}`      |
| GET    | `/users`            | Elenco utenti (`skip`, `limit`)      | `200`                       |
| GET    | `/users/{id}`       | Dettaglio di un utente               | `200` / `404`               |
| POST   | `/users`            | Crea un utente                       | `201` / `409` (email esistente) |
| PUT    | `/users/{id}`       | Aggiorna un utente (campi opzionali) | `200` / `404` / `409`       |
| DELETE | `/users/{id}`       | Elimina un utente                    | `204` / `404`               |

> La risorsa `users` è inclusa come **esempio CRUD completo** di riferimento
> (route → service → model/schema) da adattare o rimuovere.

## Test e qualità

Backend (dalla cartella `backend/`):

```bash
uv run ruff check .          # lint (regole E, F, I)
uv run ruff format --check . # verifica la formattazione (senza modificare i file)
uv run ruff format .         # applica la formattazione
uv run pytest                # esegue la suite di test
```

Frontend (dalla cartella `frontend/`):

```bash
npm run type-check           # verifica i tipi TypeScript / Vue
npm run build                # type-check + build (fallisce se la build non passa)
```

## Integrazione continua

La pipeline GitHub Actions (`.github/workflows/ci.yml`) esegue a ogni `push` su `main`
e a ogni pull request tre job in parallelo:

- **backend** — `uv sync --frozen --dev` · lint (`ruff check`) · format check
  (`ruff format --check`) · test (`pytest`), con cache delle dipendenze `uv`.
- **frontend** — `npm ci` · `npm run build`, con cache npm.
- **docker** — build (senza push) delle immagini backend e frontend con cache
  GitHub Actions.

## Struttura del progetto

```
startup-template/
├── backend/                  # API FastAPI (uv, SQLAlchemy 2, Alembic)
│   ├── app/
│   │   ├── api/
│   │   │   ├── deps.py        # dependency get_db (sessione DB per-request)
│   │   │   └── v1/
│   │   │       ├── router.py  # aggregazione dei router versionati
│   │   │       └── routes/    # endpoint: health, users
│   │   ├── core/config.py     # configurazione tipizzata (Pydantic Settings)
│   │   ├── db/                # engine, SessionLocal, Base dichiarativa
│   │   ├── models/            # modelli SQLAlchemy (es. User)
│   │   ├── schemas/           # schemi Pydantic (I/O API)
│   │   ├── services/          # accesso ai dati (pattern repository)
│   │   └── main.py            # istanza FastAPI + montaggio router
│   ├── alembic/               # migrazioni database + env.py
│   ├── tests/                 # test (pytest)
│   ├── Dockerfile             # immagine Python 3.14 slim, non-root, uv
│   ├── docker-entrypoint.sh   # entrypoint (auto-migrazione predisposta)
│   └── pyproject.toml         # dipendenze e configurazione tool
├── frontend/                 # SPA Vue 3 + TypeScript (Vite)
│   ├── src/
│   │   ├── router/            # rotte (lazy-loaded)
│   │   ├── stores/            # store Pinia (es. stato del backend)
│   │   ├── services/          # client API riutilizzabile (fetch)
│   │   ├── views/             # pagine (es. HomeView)
│   │   ├── components/        # componenti condivisi
│   │   └── assets/            # stili
│   ├── Dockerfile             # immagine Node 22 alpine, non-root
│   ├── vite.config.ts         # dev server + proxy /api → backend
│   └── package.json           # dipendenze e script npm
├── docker-compose.yml        # orchestrazione db + backend + frontend
├── .github/workflows/ci.yml  # pipeline CI (lint, test, build)
└── LICENSE                   # MIT
```

## Licenza

[MIT](LICENSE) © 2026 Massimo Dell'Erba
