---
title: ArgoCD für Ihre GitOps-Deployments verwenden
---

import argocdguestbook from '@site/docs/managed_kubernetes/tutorials/images/argocdguestbook.png'

## Ziele

Dieses Tutorial erklärt Ihnen, wie Sie **ArgoCD**, das in Ihrem **Managed Kubernetes**-Cluster integrierte GitOps-Deployment-Tool, verwenden. Am Ende dieses Guides wissen Sie:

- Was der GitOps-Ansatz ist.
- Wie Sie auf die ArgoCD-Oberfläche zugreifen.
- Wie Sie eine Anwendung mit ArgoCD deployen, um ein Git-Repository zu synchronisieren.

## Das GitOps-Prinzip mit ArgoCD

**GitOps** ist eine Praxis, bei der ein Git-Repository als einzige Quelle der Wahrheit verwendet wird, um den gewünschten Zustand Ihrer Infrastruktur und Ihrer Anwendungen deklarativ festzulegen.

**ArgoCD** ist das Tool, das dieses Prinzip umsetzt. Es überwacht kontinuierlich ein Git-Repository und vergleicht den dort definierten Zustand (über Kubernetes-Manifeste) mit dem tatsächlichen Zustand Ihres Clusters. Wenn es eine Abweichung feststellt, wendet es automatisch die Änderungen an, damit der Cluster dem in Git deklarierten Zustand entspricht.

Die Vorteile sind zahlreich:

- **Zuverlässige und reproduzierbare Deployments.**
- **Vollständige Nachverfolgbarkeit** aller Änderungen über die Git-Historie.
- **Schnelle Wiederherstellung** nach einem Vorfall durch Zurücksetzen auf ein vorheriges Commit.
- **Verbesserte Sicherheit** durch Einschränkung des direkten Cluster-Zugriffs.

## Zugriff auf die ArgoCD-Oberfläche

Die Web-Oberfläche von ArgoCD wird über eine interne URL Ihres Clusters bereitgestellt. Um darauf zuzugreifen, müssen Sie mit dem internen Netzwerk des Clusters verbunden sein (z. B. über einen Bastion-Host oder ein VPN).

Die zu verwendende URL lautet wie folgt, wobei Sie `<votre-identifiant-de-cluster>` ersetzen:

`http://argocd.internal.<votre-identifiant-de-cluster>.mk.ms-cloud-temple.com`

Sie können die interne IP-Adresse des ArgoCD-Ingress mit dem folgenden Befehl abrufen:

```bash
kubectl get ingress argocd-server -n argocd
```

:::info

Das Passwort für das Konto `admin` wird Ihnen von den Cloud Temple-Teams bei der Lieferung Ihres Clusters bereitgestellt.

:::


## Eine Anwendung mit ArgoCD deployen

Wir werden nun eine Testanwendung mit dem GitOps-Ansatz deployen.

### 1. Das Git-Repository

ArgoCD benötigt ein Git-Repository, das die Kubernetes-Manifeste der zu deployenden Anwendung enthält. Für dieses Tutorial verwenden wir das ArgoCD-Beispiel-Repository: `https://github.com/argoproj/argocd-example-apps`. Wir werden die Anwendung `guestbook` deployen, die sich in diesem Repository befindet.

### 2. Den Ziel-Namespace vorbereiten

Damit die Anwendung in einem von Capsule verwalteten Namespace deployed werden kann, müssen wir zunächst diesen Namespace erstellen und das entsprechende Tenant-Label anwenden.

Führen Sie die folgenden Befehle aus:

```bash
# Crée le namespace
kubectl create namespace guestbook

# Applique le label pour l'associer au tenant "default" de Capsule (si besoin, car le namespace a sûrement déjà été associé avec votre tenant lors de sa création)
kubectl label namespace guestbook capsule.clastix.io/tenant=default
```

### 3. Die Anwendung in ArgoCD erstellen

Jetzt, da der Namespace bereit ist, können wir die Anwendung bei ArgoCD deklarieren.

1. Erstellen Sie eine Datei mit dem Namen `app-guestbook.yaml` mit dem folgenden Inhalt:

    ```yaml
    apiVersion: argoproj.io/v1alpha1
    kind: Application
    metadata:
      name: guestbook
      namespace: argocd
    spec:
      project: default
      source:
        repoURL: https://github.com/argoproj/argocd-example-apps.git
        targetRevision: HEAD
        path: guestbook
      destination:
        server: https://kubernetes.default.svc
        namespace: guestbook
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
    ```

    Dieses Manifest weist ArgoCD an:
    - Eine Anwendung namens `guestbook` zu erstellen.
    - Das Repository `argocd-example-apps` zu überwachen.
    - Sich auf den Ordner `guestbook` in diesem Repository zu konzentrieren.
    - Die gefundenen Manifeste im Namespace `guestbook` des lokalen Clusters zu deployen.
    - Die Synchronisation automatisch aufrechtzuerhalten (`automated`).

2. Sie haben zwei Optionen, um die Anwendung in ArgoCD zu erstellen:

    **Option A: Über `kubectl` (GitOps-Ansatz)**

    Wenden Sie dieses Manifest direkt auf Ihren Cluster an. Dies ist die empfohlene Methode, da sie dem GitOps-Prinzip der deklarativen Verwaltung folgt.

    ```bash
    kubectl apply -f app-guestbook.yaml
    ```

    **Option B: Über die Web-Oberfläche von ArgoCD**

    Sie können die Anwendung auch direkt über die grafische Oberfläche erstellen:
    - Klicken Sie in der ArgoCD-UI auf **"+ NEW APP"**.
    - Klicken Sie oben rechts auf dem Erstellungsbildschirm auf **"EDIT AS YAML"**.
    - Fügen Sie den Inhalt Ihrer Datei `app-guestbook.yaml` in den Editor ein.
    - Klicken Sie auf **"CREATE"**.

### 4. Die Synchronisation überprüfen

Sobald Sie das Manifest anwenden, erkennt ArgoCD diese neue `Application`-Ressource und beginnt seine Arbeit.

1. **Über die Web-Oberfläche:**
    - Melden Sie sich bei der ArgoCD-Oberfläche an.
    - Sie sollten eine neue Karte für die Anwendung `guestbook` sehen.
    - Nach einigen Augenblicken sollte ihr Status auf `Healthy` und `Synced` wechseln.
    - Durch Klicken auf die Karte können Sie alle erstellten Kubernetes-Ressourcen (Deployment, Service usw.) visualisieren.

<img src={argocdguestbook} />

1. **Über die Befehlszeile:**
    - Prüfen Sie, ob der Namespace `guestbook` erstellt wurde:

      ```bash
      kubectl get ns guestbook
      ```

    - Prüfen Sie, ob die Ressourcen der Anwendung in diesem Namespace deployed wurden:

      ```bash
      kubectl get all -n guestbook
      NAME                                READY   STATUS    RESTARTS   AGE
      pod/guestbook-ui-85db984648-br6r2   1/1     Running   0          19m

      NAME                   TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
      service/guestbook-ui   ClusterIP   10.111.160.90   <none>        80/TCP    19m

      NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
      deployment.apps/guestbook-ui   1/1     1            1           19m

      NAME                                      DESIRED   CURRENT   READY   AGE
      replicaset.apps/guestbook-ui-85db984648   1         1         1       19m
      ```

### 5. Der GitOps-Zyklus

Wenn Sie nun ein Manifest im Git-Repository ändern, erkennt ArgoCD die Änderung und aktualisiert die Anwendung im Cluster automatisch. Das ist die Magie von GitOps!

## Bereinigung

Um die Anwendung und alle zugehörigen Ressourcen zu löschen, können Sie einfach die `Application`-Ressource von ArgoCD löschen.

1. **Über die Web-Oberfläche:**
    - Finden Sie in der ArgoCD-UI die Anwendung `guestbook`.
    - Klicken Sie auf die drei Punkte (...), um das Menü zu öffnen, und wählen Sie **"Delete"**.
    - Aktivieren Sie die Option **"Foreground"**, um sicherzustellen, dass alle verwalteten Ressourcen (Pods, Services usw.) ebenfalls kaskadierend gelöscht werden.
2. **Über `kubectl`:**
    - Löschen Sie die Datei `app-guestbook.yaml`, die Sie erstellt haben:

      ```bash
      kubectl delete -f app-guestbook.yaml
      ```

ArgoCD wird nun alle Komponenten der Anwendung `guestbook` löschen. Sobald die Löschsynchronisation abgeschlossen ist, wird der Namespace `guestbook` leer sein. Sie können ihn dann mit dem folgenden Befehl löschen:

```bash
kubectl delete namespace guestbook
```

:::info[Weitere Informationen: Secret-Verwaltung]

Dieses Tutorial verwendet ein öffentliches Repository ohne sensible Daten. Für Ihre Produktionsanwendungen ist es entscheidend, niemals Secrets (Passwörter, API-Keys) im Klartext in Ihrem Git-Repository zu speichern. Lösungen wie **Sealed Secrets** oder **External Secrets Operator** lassen sich mit ArgoCD integrieren, um Ihre Secrets sicher zu verwalten.

:::


## Fazit

Sie haben Ihre erste Anwendung mit ArgoCD deployed und dabei die GitOps-Prinzipien befolgt. Dieser leistungsstarke Ansatz ermöglicht es Ihnen, Ihre Deployments deklarativer, zuverlässig und sicher zu verwalten. Wir ermutigen Sie, ihn für alle Ihre Anwendungen auf Managed Kubernetes zu übernehmen.
