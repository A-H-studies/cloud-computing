# Notities LW6 — Configuratie, Secrets en opslag

## Keuzes in mijn manifests
- ConfigMap `app-config` (`k8s/configmap.yaml`): APP_TITEL, POSTGRES_DB, POSTGRES_USER, DB_HOST=db. Alles wat niet geheim is.
- Secret `db-secret`: alleen POSTGRES_PASSWORD. `k8s/secret.yaml` staat in `.gitignore`, `k8s/secret.example.yaml` met lege waarde gaat wel mee in Git. README legt uit hoe je het Secret aanmaakt.
- DATABASE_URL wordt opgebouwd uit losse stukken: gebruiker, database en host uit de ConfigMap, alleen het wachtwoord uit het Secret, samengevoegd met `$(...)`-expansie in deployment.yaml. Zo staat er nergens een samengestelde waarde met wachtwoord in Git en blijft zichtbaar waar elk stuk vandaan komt.
- PersistentVolumeClaim `db-data`: 1Gi, ReadWriteOnce, gemount op `/var/lib/postgresql` (pad bij PostgreSQL 18, zelfde als in compose week 3).
- db-Deployment heeft `strategy: type: Recreate`, zodat de oude database-Pod eerst stopt voor de nieuwe start en er nooit twee PostgreSQL-servers op dezelfde datamap draaien.
- whoami-oefening staat in `oefening/` (whoami.yaml met 1 replica + whoami-config.yaml met WHOAMI_NAME uit een ConfigMap), niet meer in `k8s/`, zodat `kubectl apply -f k8s/` alleen de applicatie en database neerzet.

## Oefeningen
1. **Waarom base64 geen beveiliging is**
   Base64 is alleen een manier om tekst als tekens op te slaan, zoals een brief in een doorzichtige envelop: iedereen kan hem lezen, er is geen sleutel nodig om het terug te draaien. Wie het Secret-object kan lezen, heeft het wachtwoord. Daarom hoort een Secret-bestand niet in je repo, ook al ziet de waarde er onleesbaar uit.

2. **ConfigMap vs Secret**
   Technisch werken ze bijna identiek: sleutel-waardeparen die een Pod als environment variable uitleest. Het verschil: een Secret wordt door de cluster anders behandeld (rechten, niet tonen in overzichten, base64 in de opslag) en is bedoeld voor wachtwoorden en tokens. In hoe ik ermee omga: ConfigMap mag in Git, Secret nooit; daarvan gaat alleen een leeg voorbeeld mee.

3. **DATABASE_URL opbouw**
   Opgebouwd uit losse stukken, alleen het wachtwoord uit het Secret. Reden: de hele URL in het Secret zetten kan ook, maar dan staan gebruiker, host en database dubbel (ook in de ConfigMap) en moet je bij elke wijziging het Secret aanpassen. Nu is er één bron per waarde en zie je in het manifest precies waar elk stuk vandaan komt, zonder dat het wachtwoord ergens leesbaar staat.

4. **ConfigMap wijzigen**
   De Pods herstarten niet vanzelf en zien de nieuwe waarde dus niet. Na `kubectl apply` van de ConfigMap moet je `kubectl rollout restart deployment/storingsmelder` doen (en voor de database `deployment/db`), zodat nieuwe Pods de nieuwe waarde inlezen.

5. **PersistentVolume vs PersistentVolumeClaim**
   Het PersistentVolume is het echte stuk opslag (schijf, share, cloud-volume), meestal aangemaakt door de StorageClass. De Claim is mijn aanvraag: zoveel ruimte, op deze manier (1Gi, ReadWriteOnce). Ik schrijf alleen de claim; de cluster koppelt er een volume aan. Daardoor blijft mijn manifest onafhankelijk van de machine.

6. **ReadWriteOnce en 3 db-replicas**
   ReadWriteOnce betekent één node tegelijk, niet één Pod. Op een cluster met één node starten alle drie de Pods dus gewoon en mounten ze dezelfde datamap. Kubernetes houdt dat niet tegen. In de logs zie je dan dat meerdere PostgreSQL-servers op dezelfde bestanden proberen te draaien, met herstel-meldingen als "database system was not properly shut down" en kans op corruptie, omdat de postmaster.pid-bescherming in containers niet werkt (elke container is proces 1). Daarom: database op 1 replica met strategy Recreate.

7. **`kubectl delete -f k8s/` en data**
   De PVC `db-data` staat als bestand in `k8s/`, dus `delete -f k8s/` verwijdert ook de claim en daarmee het volume met de data. Meldingen zijn dan weg na opnieuw applyen. Wil je data behouden over een delete heen, dan moet de claim buiten die map staan of moet je hem apart bewaren. Een Pod verwijderen (`kubectl delete pod`) raakt de claim niet: dan blijven de meldingen staan, en dat is het bewijs van stap 8.

## Bewijs-stappen op je laptop
1. Zonder PVC (oude situatie): twee storingen melden, db-Pod verwijderen, verversen: meldingen weg.
2. Met PVC: `kubectl apply -f k8s/`, `kubectl get pvc` (Bound), twee storingen melden, db-Pod verwijderen, verversen: meldingen staan er nog.
3. Screenshots van voor en na in mapje bewijs voor opdracht 3.
4. Controle: `kubectl exec deployment/storingsmelder -- env | sort` toont APP_TITEL, DB_HOST en DATABASE_URL uit ConfigMap/Secret.

## Uitgevoerd bewijs (12 december 2026, Docker Desktop kubeadm, 1 node, Kubernetes v1.36.1)
- `kubectl apply -f k8s/`: ConfigMap, db-Deployment, PVC, db-Service, Storingsmelder-Deployment, Secret en Storingsmelder-Service aangemaakt.
- Pods: 2x Storingsmelder en 1x db Running. Korte CrashLoopBackOff van de app in het begin omdat de database nog niet klaar was, daarna zelf hersteld.
- Endpoints: storingsmelder 2 IP's op 8000, db 10.1.0.7:5432.
- PVC db-data: Bound, 1Gi, RWO, storageclass hostpath.
- `curl http://localhost:8000/health`: {"opslag":"PostgreSQL","status":"ok"}.
- Twee meldingen aangemaakt, db-Pod verwijderd, nieuwe db-Pod Running, browser ververst: beide meldingen stonden er nog. Data overleeft dus het verwijderen van de database-Pod dankzij de PVC.
