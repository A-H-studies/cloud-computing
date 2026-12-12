# Notities LW4 en LW5 — Cloud computing

## LW4: Je eerste Deployment

1. **Pod verwijderd, nieuwe kwam terug. Wie deed dat?**
   De Deployment-controller (via de ReplicaSet). De gewenste toestand is `replicas: 3` (whoami) of 2 (Storingsmelder). De controller vergelijkt voortdurend gewenst met werkelijk en maakt een nieuwe Pod als er een ontbreekt. Dat is desired state.

2. **`kubectl get pods` vs `kubectl get pods -A`**
   Zonder `-A` zie je alleen Pods in de huidige namespace (standaard `default`). Met `-A` (`--all-namespaces`) zie je alle namespaces, dus ook `kube-system` met de systeempods van de cluster zelf. Een namespace is een logische map waarin objecten zitten; namen moeten uniek zijn binnen een namespace.

3. **Hetzelfde label twee keer**
   Onder `template.metadata.labels` krijgt elke nieuwe Pod het label `app: storingsmelder`. Onder `selector.matchLabels` zegt de Deployment welke Pods bij hem horen. Verander je er één, dan matchen ze niet meer: de Deployment telt dan nul Pods en blijft nieuwe maken, of Kubernetes weigert het manifest omdat selector en template niet overeenkomen.

4. **`kubectl create deployment` vs `kubectl apply -f`**
   `create` is snel om te proberen, maar er blijft niets van over dat je kan committen. `apply -f` gebruikt een manifest in je repo: herhaalbaar, versiebeheer, en dezelfde bestanden werken op een lege cluster. Voor echt werk dus altijd `apply`.

5. **Versienummer in plaats van `latest`**
   Met een vast versienummer weet je exact welke image draait en kan je terugrollen. Met `latest` verandert de inhoud zonder dat het manifest verandert; `kubectl apply` ziet dan geen wijziging en rolt niets uit, terwijl er ondertussen wel een andere image kan klaarstaan. Ook weet niemand achteraf welke versie er draaide.

6. **Tijdens rollout meer Pods dan replicas**
   Dat is de rolling update: eerst start een nieuwe Pod, en pas als die draait verdwijnt een oude. Zo is de applicatie nooit helemaal weg. Even staan oud en nieuw dus naast elkaar.

7. **Waarom port-forward niet voor echte gebruikers is**
   Het is een tijdelijke tunnel vanaf je eigen laptop naar één Pod: valt die Pod weg of sluit je het commando, dan is de verbinding weg. Er is geen load balancing over replicas, geen vast adres, en het schaalt niet naar meerdere gebruikers. Het is een debug-hulpmiddel.

## LW5: Services

1. **Waarom nooit een Pod-IP in je configuratie**
   Een Pod is wegwerpbaar: sterft hij, dan komt er een nieuwe met een ander IP. Bij een rollout veranderen alle adressen. En bij meerdere replicas weet je niet welk IP je moet kiezen. Een Service geeft een vaste naam en een vast IP dat niet verandert.

2. **`port` vs `targetPort`**
   `port` is de poort waarop de Service luistert, die kies je zelf. `targetPort` is de poort waarop de container luistert, die ligt vast door de applicatie. Bij Storingsmelder: `port: 80`, `targetPort: 8000`, omdat de Flask-app op 8000 luistert en ik de Service op de standaard webpoort 80 wil aanspreken (`kubectl port-forward service/storingsmelder 8000:80`). Bij de database zijn ze gelijk: 5432 en 5432, de standaard PostgreSQL-poort. Bij whoami ook gelijk: 80 en 80.

3. **Service zonder endpoints**
   Oorzaak: de selector matchte geen enkele Pod, bijvoorbeeld door een typefout in het label (`app: whoamii`). Geen foutmelding omdat een Service zonder Pods voor Kubernetes geen fout is; hij weet alleen niet waar het verkeer naartoe moet, dus verbindingen blijven hangen tot een timeout. Daarom is `kubectl get endpoints <naam>` altijd de eerste controle: staat er `<none>`, dan klopt de selector niet.

4. **Drie vormen van dezelfde DNS-naam**
   `db`, `db.default` en `db.default.svc.cluster.local`. De korte vorm werkt alleen vanuit dezelfde namespace. Vanuit een andere namespace heb je minstens `db.<namespace>` nodig; de volledige vorm werkt altijd.

5. **Database-Service ClusterIP, geen NodePort**
   De database mag niet van buiten de cluster bereikbaar zijn. ClusterIP is alleen binnen de cluster bereikbaar, precies wat de applicatie nodig heeft. NodePort zou een poort op elke node openzetten naar buiten, onnodig en onveilig voor een database.

6. **Compose (week 3) vs manifests (week 5)**
   De connection string is letterlijk dezelfde gebleven: `postgresql://gebruiker:wachtwoord@db:5432/databasenaam`. In compose was `db` de servicenaam en deed Docker de DNS; in Kubernetes is `db` de naam van de db-Service en doet CoreDNS de DNS. Alleen wat eronder zit is anders.

7. **Applicatie 2 replicas, database 1 replica**
   De applicatie is stateless: elke replica doet hetzelfde en deelt de database, dus meer replicas geeft beschikbaarheid en verdeling. Drie databases die elk naar hun eigen opslag schrijven geven drie verschillende databases. Een database opschalen vraagt replicatie en is een verhaal apart, daarom 1 replica.

## Commando's om te controleren (op je laptop, Docker Desktop cluster)

```powershell
kubectl config use-context docker-desktop
kubectl apply -f k8s/
kubectl get pods
kubectl get services
kubectl get endpoints whoami
kubectl get endpoints storingsmelder
kubectl get endpoints db
kubectl logs deployment/db
kubectl rollout status deployment/storingsmelder
kubectl port-forward service/storingsmelder 8000:80
# browser: http://localhost:8000 en http://localhost:8000/health (moet PostgreSQL tonen)
```

Verkeer verdelen zien, vanuit een testpod:

```powershell
kubectl run test --rm -it --image=busybox:1.36 --restart=Never -- sh
nslookup whoami
for i in 1 2 3 4 5 6; do wget -qO- whoami | grep Hostname; done
exit
```

Opruimen en opnieuw vanaf leeg testen:

```powershell
kubectl delete deployment whoami
kubectl delete service whoami
kubectl delete -f k8s/
kubectl apply -f k8s/
kubectl get pods
```
