---
title: Cilium Gateway API verwenden
---

import gapischema from '@site/docs/managed_kubernetes/tutorials/images/gapi.png'

## Einführung

Die Gateway API ist der neue Kubernetes-Standard für die Verwaltung des eingehenden Verkehrs. Sie ersetzt die traditionelle Ingress-Ressource und bietet mehr Flexibilität, Funktionen (erweitertes Routing, Lastverteilung usw.) sowie eine bessere Trennung der Verantwortlichkeiten.

In Ihrem Managed Kubernetes Cloud Temple Cluster wird **Cilium** als CNI verwendet und implementiert nativ die Unterstützung der Gateway API.

:::info[Unterstützte Versionen]

Diese Dokumentation gilt für Cluster, die **Cilium 1.20 oder höher** verwenden.
Die **CRD Gateway API** in Version 1.6.1 oder höher sind auf Ihrem Cluster vorinstalliert.

:::

## Ziele

Dieses Tutorial führt Sie durch folgende Schritte:

- Die grundlegenden Ressourcen der Gateway API (GatewayClass, Gateway, HTTPRoute) verstehen.
- Eine Testanwendung bereitstellen.
- Diese Anwendung über ein Cilium Gateway exponieren.
- Den Zugriff testen.

## Voraussetzungen

- Ein funktionsfähiger Managed Kubernetes Cloud Temple Cluster.
- Das Tool `kubectl`, konfiguriert für den Zugriff auf Ihren Cluster.
- Das Tool `cilium`.

## Wichtige Konzepte

Die Gateway API zerlegt die Netzwerkkonfiguration in drei Hauptressourcen:

1. **GatewayClass**: Definiert den Typ des Controllers (hier `io.cilium/gateway`).
2. **Gateway**: Instanziiert einen Netzwerk-Einstiegspunkt (Load Balancer).
3. **HTTPRoute**: Definiert die Routing-Regeln (Pfade, Header) zu den Kubernetes-Services.

<img src={gapischema} alt="Schema GAPI"/>

## Schritt 1: Version und GatewayClass überprüfen

Sie können mit folgenden Befehlen überprüfen, ob Ihr Cluster eine kompatible Cilium-Version (1.20 oder höher) verwendet:

```bash
cilium status
cilium config view | grep -w "enable-gateway-api"
```

Stellen Sie anschließend sicher, dass die `GatewayClass` von Cilium auf Ihrem Cluster verfügbar ist:

```bash
kubectl get gatewayclass
```

Sie sollten eine ähnliche Ausgabe sehen:

```text
NAME      CONTROLLER           ACCEPTED   AGE
cilium    io.cilium/gateway    True       2d
```

:::info

Falls keine GatewayClass aufgelistet ist, stellen Sie sicher, dass die Gateway API-Funktion in Ihrer Cilium-Installation aktiviert ist.

:::

## Schritt 2: Eine Demo-Anwendung bereitstellen

Wir werden eine einfache Anwendung bereitstellen, die Informationen zum Pod zurückgibt (echo-server).

Erstellen Sie eine Datei `apps.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: echo-server
  labels:
    app: echo-server
spec:
  replicas: 2
  selector:
    matchLabels:
      app: echo-server
  template:
    metadata:
      labels:
        app: echo-server
    spec:
      containers:
      - name: echo-server
        image: ealen/echo-server:latest
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: echo-service
  labels:
    app: echo-server
spec:
  selector:
    app: echo-server
  ports:
  - port: 80
    targetPort: 80
```

Wenden Sie die Konfiguration an:

```bash
kubectl apply -f apps.yaml
```

## Schritt 3: Das Gateway erstellen

Das Gateway wird die Erstellung eines LoadBalancers anfordern, um den Verkehr zu empfangen.

Erstellen Sie eine Datei `gateway.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: my-gateway
spec:
  gatewayClassName: cilium
  listeners:
  - protocol: HTTP
    port: 80
    name: web-gw
    allowedRoutes:
      namespaces:
        from: Same
```

Wenden Sie die Konfiguration an:

```bash
kubectl apply -f gateway.yaml
```

Überprüfen Sie, ob das Gateway eine IP-Adresse erhalten hat (dies kann einige Minuten dauern, bis der LoadBalancer durch die Cloud Temple Infrastruktur provisioniert wurde):

```bash
kubectl get gateway my-gateway
```

Warten Sie, bis das Feld `PROGRAMMED` den Wert `True` hat und `ADDRESS` eine IP anzeigt.

## Schritt 4: Eine HTTPRoute erstellen

Jetzt, da wir einen „Einstiegspunkt" (Gateway) haben, müssen wir den Verkehr zu unserem Service leiten.

Erstellen Sie eine Datei `httproute.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: echo-route
spec:
  parentRefs:
  - name: my-gateway
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: echo-service
      port: 80
```

Wenden Sie die Konfiguration an:

```bash
kubectl apply -f httproute.yaml
```

## Schritt 5: Den Zugriff testen

Rufen Sie die IP-Adresse Ihres Gateways ab:

```bash
kubectl get gateway my-gateway -o jsonpath='{.status.addresses[0].value}'
```

Senden Sie eine Anfrage an diese IP, um zu testen:

```bash
curl http://10.200.205.2
```

Sie sollten eine JSON-Antwort von der Anwendung `echo-server` erhalten, die die Details des Pods enthält, der geantwortet hat.

## Erweiterte Funktionen (Beispiel: Canary Release)

Die Gateway API erleichtert deutlich erweiterte Deployment-Szenarien, wie das Canary Release (gewichtete Verkehrsaufteilung).

Angenommen, wir haben eine v2 unserer Anwendung. Wir können den Verkehr zu 90 % auf v1 und zu 10 % auf v2 aufteilen, indem wir einfach die Gewichte in `backendRefs` anpassen:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: echo-route-canary
spec:
  parentRefs:
  - name: my-gateway
  rules:
  - backendRefs:
    - name: echo-service
      port: 80
      weight: 90
    - name: echo-service-v2
      port: 80
      weight: 10
```

## Fazit

Sie haben eine moderne Infrastruktur zur Service-Exposition mit der Cilium Gateway API eingerichtet. Dieser standardisierte Ansatz, der semantisch reicher ist als Ingress, wird empfohlen, um die erweiterten Netzwerkfähigkeiten von Kubernetes zu nutzen.
