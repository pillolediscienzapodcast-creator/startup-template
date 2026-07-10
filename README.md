# Startup Template

Template full-stack composto da:

- **Backend**: FastAPI + SQLAlchemy + PostgreSQL
- **Frontend**: Vue 3 (in arrivo)
- **Infrastruttura**: Docker Compose + GitHub Actions (in arrivo)

## Configurazione

### Variabili d'ambiente

Il file `backend/.env` **non è versionato** (contiene segreti). Va creato
localmente partendo dal template `backend/.env.example`.

```bash
# dalla cartella backend/
cp .env.example .env
```

Poi modifica i valori in `backend/.env` in base al tuo ambiente
(nome dell'app, credenziali del database, host, ecc.).

| Variabile           | Descrizione                        |
| ------------------- | ---------------------------------- |
| `APP_NAME`          | Nome dell'applicazione             |
| `APP_VERSION`       | Versione dell'applicazione         |
| `DEBUG`             | Abilita il logging SQL / debug     |
| `DATABASE_HOST`     | Host del database PostgreSQL       |
| `DATABASE_PORT`     | Porta del database                 |
| `DATABASE_NAME`     | Nome del database                  |
| `DATABASE_USER`     | Utente del database                |
| `DATABASE_PASSWORD` | Password del database              |
