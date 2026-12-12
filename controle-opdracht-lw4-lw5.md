# Controle tegen de opdracht

## LW4
- [x] `k8s/whoami.yaml`: Deployment whoami, opgeschoond manifest zonder status/uid/timestamps.
- [x] `k8s/deployment.yaml`: kind Deployment, naam storingsmelder.
- [x] 2 replicas.
- [x] Image met versienummer, geen latest: `ghcr.io/a-h-studies/storingsmelder:1.0` (naam/versie nog te bevestigen tegen je eigen ghcr-package).
- [x] containerPort 8000, de poort waarop app.py luistert.
- [x] Labels aan beide kanten gelijk: selector `app: storingsmelder` = template-label `app: storingsmelder`.
- [x] Oefenvragen 1-7 beantwoord in notities-lw4-lw5.md.

## LW5
- [x] `k8s/whoami-service.yaml`: kind Service, selector `app: whoami`, port 80, targetPort 80.
- [x] `k8s/service.yaml`: selector naar Storingsmelder-Pods, port 80, targetPort 8000.
- [x] `k8s/db-deployment.yaml`: Deployment, 1 replica, image `postgres:18` met versienummer.
- [x] PostgreSQL env vars: POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB.
- [x] containerPort 5432.
- [x] `k8s/db-service.yaml`: Service met naam `db`, port 5432, targetPort 5432, type ClusterIP (standaard, geen type opgegeven).
- [x] DATABASE_URL in deployment.yaml: host is `db` (naam van de db-Service), geen localhost, geen IP.
- [x] Gebruiker/wachtwoord/database in DATABASE_URL komen overeen met db-deployment.yaml.
- [x] TODO bij het wachtwoord in het manifest, volgende week naar Secret.
- [x] Oefenvragen 1-7 beantwoord in notities-lw4-lw5.md.
- [x] Alle YAML gevalideerd (parseerbaar, juiste kind/naam per bestand).

## Nog alleen op jouw laptop te doen
- Cluster aanzetten in Docker Desktop, context docker-desktop.
- `kubectl apply -f k8s/`, endpoints controleren, testpod nslookup/wget, kapotte selector proberen en herstellen, port-forward en /health controleren op PostgreSQL.
- Daarna whoami opruimen: `kubectl delete deployment whoami` en `kubectl delete service whoami`.
- Lege-cluster-test: `kubectl delete -f k8s/` daarna `kubectl apply -f k8s/`.
