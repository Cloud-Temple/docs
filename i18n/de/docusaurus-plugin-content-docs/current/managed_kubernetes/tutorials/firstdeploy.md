---
title: Tutorial - Ihre erste Anwendung deployen
---

## Ziele

Dieses Tutorial führt Sie Schritt für Schritt durch Ihr erstes Deployment auf einem **Managed Kubernetes**-Cluster. Am Ende dieses Guides haben Sie:

- Eine einfache Web-App deployt.
- Diese Anwendung innerhalb des Clusters über einen Service exponiert.
- Die Anwendung über einen Ingress aus dem Internet erreichbar gemacht.

## Voraussetzungen

- Sie haben den Zugriff auf den Cluster wie im [Quickstart-Guide](../quickstart.md) beschrieben konfiguriert.
- Sie verfügen über einen Namespace, für den Sie Deployment-Rechte besitzen. In diesem Tutorial werden wir einen Namespace namens `hello-world` verwenden.

## Schritt 1: Einen Namespace erstellen

Falls noch nicht geschehen, erstellen Sie einen Namespace, um Ihre Anwendung zu isolieren.

```bash
kubectl create namespace hello-world
```

## Schritt 2: Eine "Hello World"-Anwendung deployen

Wir werden eine Demo-Anwendung deployen, die eine einfache Webseite anzeigt.

1. Erstellen Sie eine Datei namens `deployment.yaml` mit dem folgenden Inhalt:

    ```yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: hello-world-deployment
      namespace: hello-world
      labels:
        app: hello-world
    spec:
      replicas: 2
      selector:
        matchLabels:
          app: hello-world
      template:
        metadata:
          labels:
            app: hello-world
        spec:
          containers:
          - name: hello-world
            image: nginxdemos/hello:plain-text
            ports:
            - containerPort: 80
    ```

2. Wenden Sie dieses Manifest auf Ihren Cluster an:

    ```bash
    kubectl apply -f deployment.yaml
    ```

3. Prüfen Sie, ob das Deployment erstellt wurde und die Pods laufen:

    ```bash
    kubectl get deployment -n hello-world
    # Vous devriez voir votre déploiement avec 2/2 replicas prêts.
    NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
    hello-world-deployment   2/2     2            2           102s

    kubectl get pods -n hello-world
    # Vous devriez voir deux pods avec le statut "Running".
    NAME                                      READY   STATUS    RESTARTS   AGE
    hello-world-deployment-669dfbd799-294zz   1/1     Running   0          2m21s
    hello-world-deployment-669dfbd799-plcbg   1/1     Running   0          2m21s
    ```

## Schritt 3: Die Anwendung im Cluster exponieren (Service)

Um es den verschiedenen Komponenten des Clusters zu ermöglichen, mit unserer Anwendung zu kommunizieren, müssen wir einen **Service** erstellen.

1. Erstellen Sie eine Datei namens `service.yaml`:

    ```yaml
    apiVersion: v1
    kind: Service
    metadata:
      name: hello-world-service
      namespace: hello-world
    spec:
      selector:
        app: hello-world
      ports:
        - protocol: TCP
          port: 80
          targetPort: 80
      type: ClusterIP
    ```

2. Wenden Sie das Manifest an:

    ```bash
    kubectl apply -f service.yaml
    ```

    Ihre Anwendung ist jetzt über den Namen `hello-world-service.hello-world` von jedem anderen Pod im Cluster erreichbar.

## Schritt 4: Die Anwendung aus dem Internet erreichbar machen (Ingress)

Um unseren Service im Internet zu exponieren, verwenden wir eine **Ingress**-Ressource. Das Managed Kubernetes-Angebot stellt mehrere vorkonfigurierte `ingressClassName`-Werte bereit. Wir werden `nginx-external` für eine öffentliche Exposition verwenden.

1. Erstellen Sie eine Datei `ingress.yaml`. **Ersetzen Sie `votre-cluster-id`** durch die Kennung Ihres Clusters (z. B. `ctodev`).

    ```yaml
    apiVersion: networking.k8s.io/v1
    kind: Ingress
    metadata:
      name: hello-world-ingress
      namespace: hello-world
    spec:
      ingressClassName: nginx-external
      rules:
      - host: "hello-world.external.votre-cluster-id.mk.ms-cloud-temple.com" # changez moi
        http:
          paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: hello-world-service
                port:
                  number: 80
    ```

2. Wenden Sie das Manifest an:

    ```bash
    kubectl apply -f ingress.yaml
    ```

## Schritt 5: Den Zugriff überprüfen

Ein DNS-Eintrag "*" leitet bereits alle URLs, die auf ".external.votre-cluster-id.mk.ms-cloud-temple.com" enden, an die IP des "external"-Ingress weiter.
Die auf diesem DNS-Suffix veröffentlichten Anwendungen sind daher direkt erreichbar.

```bash
curl http://hello-world.external.votre-cluster-id.mk.ms-cloud-temple.com
```

Sie sollten eine Antwort vom NGINX-Demo-Server erhalten.

```bash
StatusCode        : 200
StatusDescription : OK
Content           : Server address: 10.241.1.223:80
                    Server name: hello-world-deployment-669dfbd799-plcbg
                    Date: 29/Oct/2025:15:40:04 +0000
                    URI: /
                    Request ID: 2df985e0630c3a123b5cde23b687a033

RawContent        : HTTP/1.1 200 OK
                    Connection: keep-alive
                    Content-Length: 170
                    Cache-Control: no-cache
                    Content-Type: text/plain
                    Date: Wed, 29 Oct 2025 15:40:04 GMT
                    Expires: Wed, 29 Oct 2025 15:40:03 GMT
                    Server: ng...
```

:::warning[Weitere Schritte: Sicherheit in der Produktion]

Dieses Tutorial hat Ihnen die Grundlagen des Deployments gezeigt. Für eine Produktionsumgebung ist es entscheidend, zusätzliche Sicherheitsmaßnahmen umzusetzen:

- **Verwenden Sie sichere Images**: Bevorzugen Sie Images aus Ihrem sicheren Unternehmens-Registry wie **Harbor** statt öffentlicher Images.
- **Steuern Sie Netzwerkflüsse**: Richten Sie `NetworkPolicies` ein, um die Kommunikation auf die erforderlichen Flüsse zwischen Ihren Anwendungen zu beschränken.
- **Wenden Sie Governance-Richtlinien an**: Verwenden Sie Tools wie **Kyverno**, um Sicherheitsregeln durchzusetzen (z. B. "root"-Container verbieten, `requests` und `limits` für Ressourcen verlangen usw.).
- **Wenden Sie Pod Disruption Budgets an**: Ein PDB stellt sicher, dass Ihre Anwendungen während Wartungsoperationen an den Nodes verfügbar bleiben.

:::


## Bereinigung

Um alle Ressourcen zu löschen, die Sie während dieses Tutorials erstellt haben, können Sie einfach den Namespace löschen:

```bash
kubectl delete namespace hello-world
```

Glückwunsch, Sie haben Ihre erste Anwendung auf Managed Kubernetes deployt und exponiert!
