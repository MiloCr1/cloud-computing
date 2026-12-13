# Storingsmelder

Een klein meldingensysteem voor storingen. Je meldt een storing via een
formulier, je ziet de openstaande meldingen in een lijst, en je sluit ze af als
ze opgelost zijn.

Deze applicatie is het startpunt voor **Cloud computing (B-UCLL-MGN13A)**. Je
werkt er het hele semester mee. De applicatie zelf verandert bijna niet, wat
verandert is hoe en waar ze draait.

---

## Wat de applicatie nodig heeft

| | |
|---|---|
| Python | 3.11 of hoger |
| Pakketten | staan in `requirements.txt` |
| Poort | 8000, tenzij je `PORT` anders instelt |

## Instellingen

Alles wordt geregeld met environment variables. Er staat niets vast in de code,
en er is geen configuratiebestand dat je moet aanpassen.

| Variabele | Standaard | Wat het doet |
|---|---|---|
| `DATABASE_URL` | leeg | Leeg betekent opslaan in een SQLite-bestand. Vul je hier een PostgreSQL-adres in, dan gebruikt de applicatie die database |
| `SQLITE_PAD` | `/data/storingen.db` | Waar het SQLite-bestand komt te staan |
| `APP_TITEL` | `Storingsmelder` | De titel bovenaan de pagina |
| `PORT` | `8000` | De poort waarop de applicatie luistert |

### Twee standen

De applicatie draait met of zonder aparte database.

**Zonder `DATABASE_URL`** schrijft ze naar een SQLite-bestand. Dat werkt meteen
en je hebt niets anders nodig.

**Met `DATABASE_URL`** praat ze met PostgreSQL. Bijvoorbeeld:

```
DATABASE_URL=postgresql://storing:geheim@db:5432/storingen
```

Je hoeft de tabel niet zelf aan te maken. De applicatie doet dat bij het
opstarten als ze nog niet bestaat.

---

## Controleren of ze draait

Naast de gewone pagina is er een adres dat kort antwoordt of alles in orde is:

```
GET /health
```

Draait alles, dan krijg je `{"status": "ok", ...}` met code 200. Kan de
applicatie haar database niet bereiken, dan krijg je code 503.

---

## Storingsmelder opzetten op Kubernetes

Je hebt een draaiend Kubernetes-cluster nodig (bijvoorbeeld Docker Desktop met Kubernetes ingeschakeld) en `kubectl`. Verder niets.

```powershell
git clone [https://github.com/MiloCr1/cloud-computing.git](https://github.com/MiloCr1/cloud-computing.git)
cd cloud-computing
kubectl create namespace proef
kubectl apply -f k8s/ -n proef
```

Controleren dat alles draait:

```powershell
kubectl get pods -n proef
kubectl get services -n proef
```

Wacht tot `db-...` en beide `storingsmelder-...` pods op `1/1 Running` staan. Maak de applicatie daarna bereikbaar in je browser:

```powershell
kubectl port-forward service/storingsmelder 8000:80 -n proef
```

De applicatie staat nu op **http://localhost:8000**.

De applicatie bevestigt zelf dat ze met PostgreSQL praat (in een tweede terminalvenster):

```powershell
curl.exe -s http://localhost:8000/health
```

Antwoord: `{"status": "ok", "opslag": "PostgreSQL"}`

Opruimen na het testen:

```powershell
kubectl delete namespace proef
```

---

## Het image op ghcr.io

```
ghcr.io/milocr1/storingsmelder:1.0
```

Publiek, dus op te halen door het cluster zonder in te loggen:

```powershell
docker pull ghcr.io/milocr1/storingsmelder:1.0
```

Versie `1.0`, niet `latest`.

---

## Wat er in de repo zit

```
app.py                de applicatie, ongewijzigd uit het startpakket
requirements.txt      Flask en psycopg
templates/            de HTML
Dockerfile            bouwt het image van de applicatie
.dockerignore         houdt .git en lokale rommel uit de build context
compose.yaml          opzet uit opdracht 1 (Docker Compose)
.env.example          voorbeeldvariabelen voor Docker Compose
.gitignore            bevat .env, zodat het wachtwoord van compose niet in de repo komt
k8s/
  deployment.yaml     Deployment voor de webapplicatie (2 replicas)
  service.yaml        ClusterIP-Service voor de webapplicatie (poort 80 -> 8000)
  db-deployment.yaml  Deployment voor PostgreSQL (1 replica)
  db-service.yaml     ClusterIP-Service voor de database (poort 5432)
oefeningen.md         de antwoorden op de oefeningen van de labo's
```

---

## Wat ik gedaan heb

### Het image (week 1–3)

De Dockerfile vertrekt van `python:3.14-slim`.

`requirements.txt` wordt apart gekopieerd, vóór `pip install`, en pas daarna de rest van de code. Daardoor hangt de pip-laag alleen af van de dependencies en blijft die in de cache bij een codewijziging.

`pip install` krijgt `--no-cache-dir` mee. pip bewaart anders een wheel-cache die na de build nooit meer gebruikt wordt maar wel in de laag zit.

De applicatie draait niet als root maar als `appuser`. Omdat `/data` door root aangemaakt wordt, moet die map eerst aan die gebruiker gegeven worden, anders crasht de applicatie op `unable to open database file` zodra ze haar database wil wegschrijven.

Er zit een `HEALTHCHECK` in die `/health` opvraagt. Omdat er geen curl in het image zit, gebeurt dat met `urllib` uit de standaardbibliotheek.

`.dockerignore` houdt onder meer `.git` buiten de build context, zodat de volledige git-geschiedenis niet via `COPY . .` in een publiek image terechtkomt.

### Uitrollen op Kubernetes (week 4–5)

De applicatie draait niet langer via `compose.yaml`, maar declaratief via vier manifests in `k8s/`:

* **Applicatie (`deployment.yaml` en `service.yaml`):** Het Deployment haalt `ghcr.io/milocr1/storingsmelder:1.0` rechtstreeks op van GitHub Container Registry en draait twee replicas (`replicas: 2`). De Service van het type `ClusterIP` maakt de Pods binnen het cluster bereikbaar op poort `80` en stuurt verkeer door naar `targetPort: 8000`.
* **Database (`db-deployment.yaml` en `db-service.yaml`):** Het database-Deployment draait één replica (`replicas: 1`) van PostgreSQL, omdat een standaard databasecontainer zonder gedeelde opslag of replicatie niet op meerdere replicas tegelijk kan draaien. De Service `db` (`ClusterIP`, poort `5432`) geeft de database een vaste DNS-naam binnen het cluster.
* **Verbinding op naam:** In `DATABASE_URL` staat `db` als hostnaam (`postgresql://...@db:5432/...`), zodat de applicatie-Pods de database via Kubernetes DNS vinden ongeacht het tijdelijke IP-adres van de database-Pod.
