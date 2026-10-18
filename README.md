# Storingsmelder in containers

Lander Janssens
Cloud computing

De applicatie Storingsmelder draait in een docker container met een PostgreSQL-database.
De meldingen blijven bewaard na opnieuw opstarten.

## Vanaf nul starten

Docker Desktop moet draaien.

git clone https://github.com/JanssensLander/cloud-computing.git
cd cloud-computing

copy .env.example .env
Vul in .env een wachtwoord in achter POSTGRES_PASSWORD=.
Gebruik alleen letters en cijfers anders werkt het niet.

docker compose up -d --build
docker compose ps

Bij db moet staan (healthy) en bij web moet staan Up.
De applicatie staat op http://localhost:8000 en http://localhost:8000/health toont of alles in orde is.

## Stoppen

docker compose down
alles stopt maar de meldingen die gemaakt zijn worden behouden

docker compose down -v
Alles stopt en de meldingen worden ook verwijderd.

## Wat er in deze repo zit

Dockerfile: Bouwt de image van de applicatie |
.dockerignore: Houdt .git, lokale data en .env uit het image
compose.yaml: Start de applicatie (web) en de database (db) samen
.env.example: Toont welke variabelen je in .env moet invullen
app.py requirements.txt templates/ : Zijn de applicatie zelf

## Wat ik gedaan heb en waarom

**Dockerfile.** python:3.14-slim wordt gebruikt ipv python:3.14 omdat deze veel kleiner is en het heeft geen compileerproblemen zoals Alpine kan geven.
Eerst wordt requirements.txt gekopieerd en worden de pakketten geïnstalleerd pas daarna de rest van de code.

**Poort 5432 niet open.** Alleen de applicatie moet aan de database kunnen.
Alleen poort 8000 van de applicatie is open.

**Volumes.** De data van de database staat in het volume pgdata verbonden aan /var/lib/postgresql.
Het volume storingsdata hangt aan /data van de applicatie.
Omdat volumes niet in de container zitten blijven de meldingen staan na docker compose down.

**Wachtwoord buiten de repo.** Het wachtwoord staat in .env en dat bestand staat in .gitignore dus het komt nooit op GitHub.
.env staat ook in .dockerignore zodat het wachtwoord nooit in de publieke image kan terechtkomen.

## Image

De image staat publiek op GitHub:
docker pull ghcr.io/janssenslander/storingsmelder:1.0