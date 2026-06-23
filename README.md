# PrintMon — Monitoring d'impression et de scan pour entreprises

PrintMon centralise dans un **dashboard web** toutes les statistiques d'impression et de
scan des postes d'une entreprise. Des **agents locaux** (Windows/Linux) collectent
automatiquement les événements d'impression et les envoient à un **backend Flask** via une
**API REST sécurisée** (token agent + JWT pour l'admin).

```
┌────────────┐   logs PrintService / CUPS    ┌──────────────┐   API REST JSON   ┌──────────────┐
│  Postes    │ ───────────────────────────▶ │ Agent Golang │ ────────────────▶ │ Backend Flask│
│ Windows /  │                               │ (service)    │   X-Agent-Token   │  + Gunicorn  │
│  Linux     │                               └──────────────┘                   └──────┬───────┘
└────────────┘                                                                          │ SQLAlchemy
                                                                                  ┌──────▼───────┐
   Admin ◀── Dashboard (Bootstrap + Chart.js) ◀── JWT ◀──────────────────────────│  PostgreSQL  │
                                                                                  └──────────────┘
```

## Sommaire
- [Architecture](#architecture)
- [Structure du projet](#structure-du-projet)
- [Installation du backend](#1-installation-du-backend-flask)
- [Base de données PostgreSQL](#2-base-de-données-postgresql)
- [Compilation et installation de l'agent](#3-agent-golang)
- [API REST](#4-api-rest)
- [Déploiement (Render / Railway)](#5-déploiement)
- [Sécurité](#6-sécurité)

---

## Architecture

| Composant      | Technologie                                  |
|----------------|----------------------------------------------|
| Backend        | Flask (Python) + SQLAlchemy + Gunicorn       |
| Base de données| PostgreSQL                                   |
| Frontend       | HTML, CSS, JavaScript, Bootstrap 5, Chart.js |
| Agent local    | Golang (Windows + Linux)                      |
| Authentification | JWT (admin) + token (agent)                |

## Structure du projet

```
printmon/
├── backend/                  # Application Flask
│   ├── app/
│   │   ├── __init__.py        # app factory + commandes CLI (init-db, seed)
│   │   ├── models/            # modèles SQLAlchemy (users, printers, agents, print_logs, scan_logs)
│   │   ├── routes/            # blueprints : auth, ingest, stats, export, pages
│   │   └── utils/             # JWT, décorateurs, validation
│   ├── templates/             # login.html, dashboard.html
│   ├── static/                # css/ + js/ (auth.js, dashboard.js)
│   ├── config.py
│   ├── wsgi.py                # point d'entrée Gunicorn
│   ├── requirements.txt
│   ├── Procfile / Dockerfile / gunicorn.conf.py
│   └── .env.example
├── agent/                    # Agent Golang multiplateforme
│   ├── main.go, config.go, sender.go, state.go, event.go
│   ├── collector_linux.go     # lecture CUPS page_log
│   ├── collector_windows.go   # lecture EventLog PrintService (ID 307)
│   ├── printmon-agent.service # service systemd (Linux)
│   ├── install_windows.ps1    # installation service Windows
│   └── config.example.json
├── sql/                      # schema.sql + seed.sql
├── deploy/                   # render.yaml + railway.json
└── README.md
```

---

## 1. Installation du backend Flask

### Prérequis
- Python 3.12+
- PostgreSQL 13+ (ou SQLite pour des tests locaux)

### Étapes

```bash
cd backend
python -m venv .venv
source .venv/bin/activate          # Windows : .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env               # adaptez les valeurs (SECRET_KEY, DATABASE_URL, ADMIN_PASSWORD...)

# Crée les tables + l'administrateur par défaut
flask --app wsgi:app seed

# Démarrage en développement
python wsgi.py
# ou en production
gunicorn wsgi:app -c gunicorn.conf.py
```

Le dashboard est accessible sur `http://localhost:5000`.
Identifiants par défaut : **admin / admin123** (à changer via `ADMIN_PASSWORD`).

### Variables d'environnement

| Variable           | Description                                | Défaut                  |
|--------------------|--------------------------------------------|-------------------------|
| `SECRET_KEY`       | Clé secrète Flask                          | `change-me-...`         |
| `JWT_SECRET`       | Secret de signature des JWT                | = `SECRET_KEY`          |
| `JWT_EXPIRES_HOURS`| Durée de validité du JWT                   | `12`                    |
| `DATABASE_URL`     | URL PostgreSQL                             | localhost/printmon      |
| `ADMIN_USERNAME`   | Identifiant admin créé par `seed`          | `admin`                 |
| `ADMIN_PASSWORD`   | Mot de passe admin                         | `admin123`              |

---

## 2. Base de données PostgreSQL

Deux options :

**A. Laisser SQLAlchemy créer les tables** (recommandé) :
```bash
flask --app wsgi:app seed
```

**B. Utiliser les scripts SQL fournis** :
```bash
createdb printmon
psql -d printmon -f sql/schema.sql
psql -d printmon -f sql/seed.sql      # imprimantes/agents/utilisateurs de démo
```

### Tables
- **users** — admins (avec mot de passe haché) et utilisateurs détectés par les agents
- **printers** — imprimantes
- **agents** — agents enregistrés + leur `api_token`
- **print_logs** — événements d'impression (pages, couleur/N&B, copies, date)
- **scan_logs** — événements de scan

> Chaque agent a besoin d'un `api_token` unique. Insérez-le dans la table `agents` puis
> renseignez-le dans la config de l'agent.

```sql
INSERT INTO agents (name, hostname, os, api_token)
VALUES ('Agent-PC01', 'PC01.local', 'windows', 'UN_TOKEN_ALEATOIRE_LONG');
```

---

## 3. Agent Golang

L'agent fonctionne en **service** et envoie les événements toutes les `poll_seconds` secondes.

### Compilation (multiplateforme)

```bash
cd agent

# Linux
GOOS=linux   GOARCH=amd64 go build -o printmon-agent       .

# Windows
GOOS=windows GOARCH=amd64 go build -o printmon-agent.exe   .
```

### Configuration

Copiez `config.example.json` en `config.json` :
```json
{
  "server_url": "https://votre-app.onrender.com",
  "agent_token": "UN_TOKEN_ALEATOIRE_LONG",
  "poll_seconds": 30,
  "cups_log_path": "/var/log/cups/page_log"
}
```
Les variables `PRINTMON_SERVER_URL` et `PRINTMON_AGENT_TOKEN` surchargent le fichier.

### Linux (CUPS + systemd)
```bash
sudo mkdir -p /opt/printmon-agent
sudo cp printmon-agent config.json /opt/printmon-agent/
sudo cp printmon-agent.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now printmon-agent
journalctl -u printmon-agent -f
```
> L'agent lit `/var/log/cups/page_log`. Activez la journalisation des pages CUPS si besoin :
> `cupsctl PageLogFormat="%p %u %j [%T] %P %C"` (ou laissez le format par défaut).

### Windows (EventLog PrintService)
Dans une console PowerShell **Administrateur** :
```powershell
# Active le journal d'impression puis installe le service
.\install_windows.ps1
```
Le script active `Microsoft-Windows-PrintService/Operational`, copie le binaire et crée le
service `PrintMonAgent`. L'agent lit l'**Event ID 307** (document imprimé).

### Test manuel
```bash
./printmon-agent -config config.json -once   # une seule collecte puis quitte
```

---

## 4. API REST

### Authentification admin
| Méthode | Endpoint           | Description                      |
|---------|--------------------|----------------------------------|
| POST    | `/api/auth/login`  | `{username, password}` → `{token}` |
| GET     | `/api/auth/me`     | Profil admin (JWT requis)        |

### Ingestion (agents — header `X-Agent-Token`)
| Méthode | Endpoint             | Description                       |
|---------|----------------------|-----------------------------------|
| POST    | `/api/ingest/print`  | Un événement d'impression         |
| POST    | `/api/ingest/scan`   | Un événement de scan              |
| POST    | `/api/ingest/batch`  | `{prints:[...], scans:[...]}`     |

### Statistiques (JWT requis) — filtres : `?start=&end=&user=&printer=`
| Endpoint                    | Description                          |
|-----------------------------|--------------------------------------|
| `/api/stats/summary`        | Cartes (impressions/scans du jour, couleur/N&B, totaux) |
| `/api/stats/daily`          | Séries journalières (graphique)      |
| `/api/stats/color-split`    | Répartition couleur vs N&B           |
| `/api/stats/top-users`      | Classement utilisateurs              |
| `/api/stats/top-printers`   | Classement imprimantes               |
| `/api/stats/print-history`  | Historique impressions (paginé)      |
| `/api/stats/scan-history`   | Historique scans (paginé)            |

### Export (JWT requis)
| Endpoint                          | Description           |
|-----------------------------------|-----------------------|
| `/api/export/csv?kind=print|scan` | Export CSV            |
| `/api/export/pdf?kind=print|scan` | Export PDF (reportlab)|

Exemple :
```bash
# Login
TOKEN=$(curl -s -X POST http://localhost:5000/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"admin123"}' | jq -r .token)

# Envoi d'un événement (côté agent)
curl -X POST http://localhost:5000/api/ingest/print \
  -H 'X-Agent-Token: UN_TOKEN_ALEATOIRE_LONG' \
  -H 'Content-Type: application/json' \
  -d '{"username":"jdupont","printer":"Canon-Couleur","pages":3,"copies":2,"is_color":true}'

# Statistiques
curl http://localhost:5000/api/stats/summary -H "Authorization: Bearer $TOKEN"
```

---

## 5. Déploiement

### Render (blueprint)
1. Poussez le dépôt sur GitHub.
2. Render → **New** → **Blueprint** → sélectionnez le repo (utilise `deploy/render.yaml`).
3. Render provisionne automatiquement le service web **et** la base PostgreSQL,
   exécute `flask seed` puis lance Gunicorn.
4. Définissez `ADMIN_PASSWORD` dans les variables d'environnement (marqué `sync: false`).

### Railway
1. Railway → **New Project** → **Deploy from GitHub**.
2. Ajoutez un plugin **PostgreSQL** (fournit `DATABASE_URL`).
3. La config `deploy/railway.json` lance `flask seed` + Gunicorn.

### Docker
```bash
cd backend
docker build -t printmon .
docker run -p 5000:5000 -e DATABASE_URL=postgresql://... -e SECRET_KEY=... printmon
```

---

## 6. Sécurité

- **JWT** pour toutes les routes admin (`Authorization: Bearer <token>`), expiration configurable.
- **Token agent** dédié par agent (`X-Agent-Token`) vérifié en base ; un agent désactivé est rejeté.
- **Mots de passe hachés** (Werkzeug `pbkdf2`).
- **Validation** systématique des payloads d'ingestion (`utils/validators.py`).
- **HTTPS** géré par la plateforme (Render/Railway) ; l'agent peut vérifier le certificat TLS.
- Changez impérativement `SECRET_KEY`, `JWT_SECRET`, `ADMIN_PASSWORD` et les tokens d'agent en production.

---

## Licence
Projet fourni à titre d'exemple. Adaptez-le à vos besoins internes.
