---
title: Harbor verwenden
---

Harbor ist ein OCI-Artefakt-Registry (Container-Images, Helm-Charts, SBOM, Signaturen usw.) mit feingranularer Projektverwaltung, Zugriffskontrolle, Vulnerability-Scans, Retention-Policies und Signaturverwaltung. Dieser Guide erklärt, wie Sie Harbor mit Cloud Temple Managed Kubernetes verwenden – von der Registry-Anmeldung bis zur Integration in Ihre Kubernetes-Deployments und CI/CD-Pipelines.

:::info[Variablen]

Ersetzen Sie in diesem Guide die folgenden Variablen durch Ihre Werte:

- `<IDENTIFIANT>`: Code Ihres Clusters (z. B. `ctodev`)
- `<HARBOR_URL>`: Öffentliche Harbor-URL, aufgebaut wie folgt: `harbor.external-secured.<IDENTIFIANT>.mk.ms-cloud-temple.com` (z. B. `harbor.external-secured.ctodev.mk.ms-cloud-temple.com`)
- `<PROJET>`: Name Ihres Harbor-Projekts
- `<NAMESPACE>`: Ziel-Kubernetes-Namespace
- `<ROBOT_USERNAME>` / `<ROBOT_TOKEN>`: Anmeldeinformationen eines Harbor-Robot-Accounts

:::


## Voraussetzungen

- Ein Managed-Kubernetes-Cluster und der Zugriff auf dessen Harbor-Interface (`<HARBOR_URL>`)
- Ein bestehendes Harbor-Projekt (oder Berechtigungen zum Erstellen eines neuen)
- Lokal installierte Tools:
  - Docker oder Podman
  - kubectl (auf Ihren Cluster konfiguriert)
  - Helm v3.8+ (OCI-Unterstützung)
  - Optional: `cosign` für Image-Signaturen
- Ausgehender Netzwerkzugriff auf `<HARBOR_URL>` über HTTPS (443)
- Keine zusätzlichen Zertifikate erforderlich: Das TLS-Zertifikat von Harbor ist öffentlich und anerkannt

## Wesentliche Konzepte

- Projekt: Logischer Bereich (öffentlich oder privat), der Repositories enthält.
- Repository: Sammlung von Tags für ein bestimmtes Image (`<PROJET>/app-web:1.0.0`).
- Robot-Accounts: Technische Identitäten mit eingeschränkten Berechtigungen, vorgesehen für CI/CD.
- Vulnerability-Scans: Automatische Analyse (z. B. Trivy) beim Upload und auf Anfrage.
- Policies: Tag-Immutabilität, Retention, Sicherheitsregeln.
- OCI-Artefakte: Images, Helm-Charts (OCI), SBOM, Signaturen.

## Anmeldung am Registry (Docker / Podman)

Verwenden Sie für CI/CD-Operationen bevorzugt einen **Robot-Account**, der dem Projekt zugeordnet ist.

```bash
# Docker
docker login <HARBOR_URL>

# Podman
podman login <HARBOR_URL>
```

- Benutzer: `<ROBOT_USERNAME>` (z. B. `robot$monprojet+pusher`)
- Passwort: `<ROBOT_TOKEN>`

:::info[Zertifikate]

Die von Cloud Temple verwaltete Harbor-Instanz verfügt über ein öffentliches, anerkanntes Zertifikat. Eine zusätzliche CA-Konfiguration in Docker oder Podman ist in der Regel nicht erforderlich.

:::


## Projekt erstellen

Über die Harbor-UI:

- Projects > New Project
- Name: `<PROJET>`, Sichtbarkeit: Private (empfohlen)
- Optionen: Tag-Immutabilität aktivieren, Auto-Scan on Push aktivieren usw.

:::info[Best Practices]

- Ein Projekt pro Anwendung oder pro funktionalem Bereich.
- Rollen einschränken (maintainer, developer, guest).
- Auto-Scan und Retention-Policies aktivieren.

:::


## Image pushen

Beispiel mit Docker:

```bash
# Construire localement
docker build -t app-web:1.0.0 .

# Tag vers Harbor
docker tag app-web:1.0.0 <HARBOR_URL>/<PROJET>/app-web:1.0.0

# Pousser
docker push <HARBOR_URL>/<PROJET>/app-web:1.0.0
```

Empfohlene Organisation:

- `<PROJET>/<service>:<version>` (z. B. `payments/api:2.3.4`)
- Tag-Immutabilität, um Überschreibungen zu vermeiden
- Semantische Tags: `1.2.3`, `1.2`, `latest` (`latest` mit Vorsicht verwenden)

## Image pullen

```bash
docker pull <HARBOR_URL>/<PROJET>/app-web:1.0.0
```

Prüfen Sie die Scan-Ergebnisse und die Signatur (falls aktiviert), bevor Sie in die Produktion promovieren.

## Images in Kubernetes verwenden

### 1) Pull-Secret erstellen

```bash
kubectl create secret docker-registry harbor-pull-secret \
  --docker-server=<HARBOR_URL> \
  --docker-username='<ROBOT_USERNAME>' \
  --docker-password='<ROBOT_TOKEN>' \
  -n <NAMESPACE>
```

:::info

Der Parameter --docker-email ist in aktuellen kubectl-Versionen nicht mehr erforderlich (und kann ignoriert werden).

:::


### 2) Secret in Workloads referenzieren

- Über den ServiceAccount:

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: default
  namespace: <NAMESPACE>
imagePullSecrets:
  - name: harbor-pull-secret
```

- Oder direkt im Pod/Deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-web
  namespace: <NAMESPACE>
spec:
  replicas: 2
  selector:
    matchLabels:
      app: app-web
  template:
    metadata:
      labels:
        app: app-web
    spec:
      imagePullSecrets:
        - name: harbor-pull-secret
      containers:
        - name: app-web
          image: <HARBOR_URL>/<PROJET>/app-web:1.0.0
          ports:
            - containerPort: 8080
```

### 3) Pull aus dem Cluster testen (optional)

Prüfen Sie schnell, ob der Node Ihr Image mit dem Secret ziehen kann:

```bash
kubectl run pull-check --rm -it --image=<HARBOR_URL>/<PROJET>/app-web:1.0.0 \
  --overrides='{"spec":{"imagePullSecrets":[{"name":"harbor-pull-secret"}]}}' \
  -n <NAMESPACE> --command -- sh -c 'echo OK'
```

Für eine Promotion in die Produktion ist die Verwendung eines Digests empfehlenswert:

```yaml
image: <HARBOR_URL>/<PROJET>/app-web@sha256:<DIGEST>
```

## Robot-Accounts und Berechtigungen

- Projects > `<PROJET>` > Robot Accounts > New Robot
- Scopes: Auf die erforderlichen Aktionen beschränken (`pull` für Runtime, `push` für CI)
- Ablaufdatum: Eine Dauer und einen Rotationsprozess festlegen
- Token als Secret speichern (Kubernetes/CI)

:::warning[Least Privilege]

Verwenden Sie keine persönlichen Accounts für Ihre Pipelines. Bevorzugen Sie einen Robot pro Projekt, idealerweise pro Umgebung.

:::


## Vulnerability-Scans

- „Scan on Push" auf Projektebene aktivieren
- Auf Anfrage über die UI oder die API auslösen
- Policies konfigurieren: Pull blockieren, wenn Schweregrad >= `High` (je nach Governance)

Sie können die Berichte (JSON) exportieren oder die betroffenen CVEs und Layer anzeigen.

## Retention und Immutabilität

- Retention: Z. B. die letzten `N` Tags, die einem Pattern entsprechen (z. B. `release-*`), beibehalten
- Immutabilität: Überschreiben bestehender Tags verhindern
- Garbage Collection: Von der Harbor-Administration geplant (entfernt verwaiste Blobs)

Diese Mechanismen reduzieren die Speicherkosten und stärken die Nachverfolgbarkeit.

## Helm-Charts (OCI)

Helm v3.8+ unterstützt OCI nativ.

```bash
# Connexion
helm registry login <HARBOR_URL> \
  --username '<ROBOT_USERNAME>' \
  --password '<ROBOT_TOKEN>'

# Packaging du chart
helm package charts/myapp

# Push du chart
helm push myapp-0.1.0.tgz oci://<HARBOR_URL>/<PROJET>/charts

# Pull / Install
helm pull oci://<HARBOR_URL>/<PROJET>/charts/myapp --version 0.1.0
helm install myapp oci://<HARBOR_URL>/<PROJET>/charts/myapp --version 0.1.0 -n <NAMESPACE>
```

## Signaturen und SBOM (Supply Chain)

Mit `cosign`:

```bash
# Login (si nécessaire pour fetch public key dans Harbor)
cosign login <HARBOR_URL>

# Signer une image (clé locale ou KMS)
cosign sign <HARBOR_URL>/<PROJET>/app-web:1.0.0

# Vérifier la signature
cosign verify <HARBOR_URL>/<PROJET>/app-web:1.0.0
```

:::info

Bei älteren cosign-Versionen kann es erforderlich sein, COSIGN_EXPERIMENTAL=1 zu setzen.

:::


Harbor kann Attestationen (Signaturen, SBOM) anzeigen und Signatur-Policies durchsetzen.

## CI/CD-Integration

### Beispiel GitLab CI

```yaml
stages: [build, push]

variables:
  HARBOR_URL: "<HARBOR_URL>"
  HARBOR_PROJECT: "<PROJET>"

build:
  stage: build
  image: docker:24
  services: [docker:24-dind]
  before_script:
    - echo "${ROBOT_TOKEN}" | docker login -u "${ROBOT_USERNAME}" --password-stdin "${HARBOR_URL}"
  script:
    - docker build -t app-web:${CI_COMMIT_SHORT_SHA} .
    - docker tag app-web:${CI_COMMIT_SHORT_SHA} ${HARBOR_URL}/${HARBOR_PROJECT}/app-web:${CI_COMMIT_SHORT_SHA}
    - docker push ${HARBOR_URL}/${HARBOR_PROJECT}/app-web:${CI_COMMIT_SHORT_SHA}
```

### Beispiel GitHub Actions

```yaml
name: Build and Push
on: [push]

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: "<HARBOR_URL>"
          username: ${{ secrets.ROBOT_USERNAME }}
          password: ${{ secrets.ROBOT_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            <HARBOR_URL>/<PROJET>/app-web:${{ github.sha }}
```

## Fehlerbehebung

- `denied: requested access to the resource is denied`
  - Berechtigungen des Robot-Accounts auf dem Projekt und/oder den Repository-Namen prüfen
- `name unknown` / `manifest unknown`
  - Projekt existiert nicht, Repository falsch geschrieben, Tag existiert nicht
- `x509: certificate signed by unknown authority`
  - Zertifikatspeicher des Runners aktualisieren (ca-certificates), prüfen, ob kein TLS-Proxy abfängt; CA des Proxys hinzufügen, falls erforderlich, und/oder die Systemuhr synchronisieren
- 401/403 beim Pull in Kubernetes
  - Secret `imagePullSecrets` fehlt oder Anmeldeinformationen abgelaufen
- `413 Request Entity Too Large`
  - Image-Größe zu groß im Verhältnis zur Ingress/Registry-Konfiguration; Image optimieren oder Konfiguration anpassen (über Cloud Temple Support)

## Best Practices

- Private Projekte als Standard, Trennung dev/preprod/prod
- Dedizierte Robot-Accounts, regelmäßige Token-Rotation
- Tag-Immutabilität und Promotion per Digest
- Scan-Policy: Schweregrad-Schwelle und dokumentierte Remediation
- Strikte Retention, geplante Löschung veralteter Artefakte
- Protokollierung/Audit: Zugriffs-/Aktivitätslogs exportieren und aufbewahren
- SBOM-Integration und Signaturen für die Lieferkette
