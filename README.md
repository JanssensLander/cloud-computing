# Storingsmelder in containers

Lander Janssens
Cloud computing, opdracht 2

De applicatie Storingsmelder draait in een kubernetes-cluster samen met een PostgreSQL-database.

## Vanaf nul starten

```
git clone https://github.com/JanssensLander/cloud-computing.git
cd cloud-computing
kubectl create namespace proef
kubectl apply -f k8s/ -n proef
kubectl get pods -n proef
```

## Controleren

kubectl port-forward service/storingsmelder 8000:80 -n proef

De applicatie staat op http://localhost:8000 en http://localhost:8000/health voor health check.

## Wat er in deze repo zit

Dockerfile: Bouwt de image van de applicatie |
.dockerignore: Houdt .git, lokale data en .env uit het image
compose.yaml: Start de applicatie (web) en de database (db) samen
.env.example: Toont welke variabelen je in .env moet invullen
app.py requirements.txt templates/ : Zijn de applicatie zelf

## Opmerking

Het tijdelijk wachtwoord van de database staat voor nu in de manifest dit word nog veranderd.