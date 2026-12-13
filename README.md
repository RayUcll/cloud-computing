# Pieterpost

Pieterpost is een kleine app om storingen te melden. Je vult een formulier in, je ziet de open meldingen in een lijst en je kan ze afsluiten als ze opgelost zijn.

De app draait op Kubernetes in twee pods en gebruikt PostgreSQL 17 als database.

## Bestanden

- `app.py`, `templates/` en `requirements.txt`: de app zelf
- `Dockerfile`: om het image te bouwen
- `compose.yaml`: de oude versie met Docker Compose
- `k8s/`: de bestanden voor Kubernetes (database, app en twee services)

## Starten op Kubernetes

Je hebt Git, kubectl en een Kubernetes-cluster nodig (bv. via Docker Desktop). De app gebruikt het image `ghcr.io/rayucll/storingsmelder:1.0`.

```powershell
git clone https://github.com/RayUcll/cloud-computing.git
cd cloud-computing
kubectl create namespace proef
kubectl apply -f k8s/ -n proef
kubectl rollout status deployment/db -n proef --timeout=5m
kubectl rollout status deployment/storingsmelder -n proef --timeout=5m
kubectl port-forward service/storingsmelder 8000:80 -n proef
```

Ga daarna naar http://localhost:8000 en maak een melding aan.

Op http://localhost:8000/health moet je `"status": "ok"` en `"opslag": "PostgreSQL"` zien.

## Hoe het werkt

De app vindt de database via de service `db` op poort 5432. De service `storingsmelder` stuurt poort 80 door naar poort 8000 van de app. De app-pods wachten eerst tot de database klaar is voor ze starten.

Let op: de database gebruikt tijdelijke opslag. Als de databasepod opnieuw start, zijn de meldingen weg.

## Problemen

```powershell
kubectl get pods -n proef
kubectl describe pod PODNAAM -n proef
kubectl logs deployment/db -n proef
```

## Opruimen

```powershell
kubectl delete namespace proef
```
