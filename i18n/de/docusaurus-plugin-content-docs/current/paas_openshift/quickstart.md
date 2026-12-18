---
title: OpenShift-Einführung
---
import oshiftMenu_001 from '@site/docs/console/images/console_navigation.jpg'
import oshiftSubMenu_001 from '@site/docs/paas_openshift/images/oshift_sub_menu_001.png'
import oshiftClusterDetail_001 from '@site/docs/paas_openshift/images/oshift_cluster_detail_001.png'
import oshiftMenu_002 from '@site/docs/paas_openshift/images/oshift_menu_002.png'
import oshiftMenu_003 from '@site/docs/paas_openshift/images/oshift_menu_003.png'
import oshiftOrder_001 from '@site/docs/paas_openshift/images/oshift_order_001.png'

# OpenShift-Einführung

Diese Seite führt Sie durch die ersten Schritte zur Nutzung des Produkts **OpenShift** über die Cloud Temple-Konsole. Befolgen Sie diese Anweisungen, um die verfügbaren Menüs und Funktionen kennenzulernen.

---

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Folgendes erfüllt ist:

1. **Aktivierte Abo** : Ihre Organisation muss das Produkt OpenShift abonniert haben.
2. **Benutzerberechtigungen** : Ihr Benutzerkonto muss über die erforderlichen Rechte verfügen, um auf OpenShift-Ressourcen zuzugreifen und diese zu verwalten.

---

## Erster Zugriff und Bestellung

Bei Ihrem ersten Zugriff auf das Produkt OpenShift, nach Aktivierung des Abos und Konfiguration der Berechtigungen, wird ein Willkommensbildschirm angezeigt:

<img src={oshiftOrder_001} />

Dieser Bildschirm zeigt an, dass Sie noch keine OpenShift SecNumCloud-Cluster bereitgestellt haben.

**Um Ihren ersten OpenShift SecNumCloud-Cluster zu bestellen, wenden Sie sich bitte an den Cloud Temple-Support.**

Sobald Ihre Bestellung vom Support bearbeitet und Ihr Cluster bereitgestellt wurde, können Sie auf das OpenShift-Menü zugreifen.

---

## Zugriff auf die OpenShift-Oberfläche

Sobald Ihr erster Cluster bereitgestellt wurde, erscheint ein neues Menü mit der Bezeichnung **OpenShift** in der Cloud Temple-Konsole. Dieses Menü enthält ein Hauptuntermenü: **Cluster**.

<img src={oshiftMenu_001} alt="Navigation de la Console contenant l'entrée OpenShift" style={{maxWidth: 270}} />

---

### 1. Cluster-Liste

Das Untermenü **Cluster** zeigt Ihnen eine Tabelle mit allen verfügbaren OpenShift-Clustern, die innerhalb Ihres Mandanten bereitgestellt wurden. Diese Tabelle enthält die wichtigsten Informationen zu jedem Cluster:

- **Clustername**
- **Zugriffs-URL**
- **API-URL**
- **Version**
- **Status**
- **Letzte Aktualisierung**

<img src={oshiftSubMenu_001} />

💡 **Um auf die vollständigen Details eines Clusters zuzugreifen, klicken Sie auf seinen Namen in der Tabelle.**

---

### 2. Cluster-Details

Wenn Sie auf den **Namen eines Clusters** in der Liste klicken, wird eine Detailseite mit den vollständigen Informationen zum Cluster angezeigt:

**Verbindungsinformationen:**

- **Zugriffs-URL** : Weboberfläche des Clusters
- **API-URL** : API-Einstiegspunkt für CLI-Operationen

**Allgemeine Informationen:**

- **Status** : Aktueller Zustand des Clusters
- **Letzte Aktualisierung** : Datum der letzten Änderung
- **Version** : Bereitgestellte OpenShift-Version

**Cluster-Knoten:**

Eine Tabelle listet jeden Knoten mit den folgenden Informationen auf:

- **Knotenname**
- **Typ**
- **AZ** (Availability Zone)
- **Status**
- **CPU**
- **RAM**

<img src={oshiftClusterDetail_001} />

---

## Zugriff auf die OpenShift-Verwaltungsoberfläche

Klicken Sie auf die **Zugriffs-URL** des Clusters, den Sie verwalten möchten. Sie gelangen in die Verwaltungsumgebung des Clusters:

<img src={oshiftMenu_002} />

Nach der Authentifizierung können Sie Ihren Cluster verwalten:

<img src={oshiftMenu_003} />

### Ressourcen Ihrer Umgebung

Hier finden Sie die Verbindungs- und Konfigurationsinformationen, die spezifisch für Ihre OpenShift-Umgebung sind.

#### Verbindungsdetails

Um auf die verschiedenen OpenShift-Komponenten zuzugreifen, stellen Sie sicher, dass Ihr Mandant in der Konsole auf der Whitelist eingetragen ist (siehe Dokumentation: [Cloud Temple Documentation](https://docs.cloud-temple.com/)).

- **Mandanten-Konsole-URL** :
  [https://**votre-id-locataire**.shiva.cloud-temple.com/](https://**votre-id-locataire**.shiva.cloud-temple.com/)

- **OpenShift UI** :
  [https://ui-ocp01-**votre-id**.paas.cloud-temple.com/](https://ui-ocp01-**votre-id**.paas.cloud-temple.com/)

- **Externe API** :
  [https://api-ocp01-**votre-id**.paas.cloud-temple.com](https://api-ocp01-**votre-id**.paas.cloud-temple.com)

- **GitOps (ARGOCD)** :
  [https://gitops-ocp01-**votre-id**.paas.cloud-temple.com/applications](https://gitops-ocp01-**votre-id**.paas.cloud-temple.com/applications)

#### Verbindung zum Cluster über CLI

Um sich über die Befehlszeile (CLI) zu verbinden, verwenden Sie den folgenden Befehl:

```bash
oc login https://api-ocp01-{votre-id}.paas.cloud-temple.com/ --web
```

#### Zugriff auf das Registry

Um auf das Registry zuzugreifen, melden Sie sich mit den folgenden Befehlen an:

```bash
oc login https://api-ocp01-{votre-id}.paas.cloud-temple.com --web
docker login -u {votre-utilisateur} -p $(oc whoami -t) registry-ocp01-{votre-id}.paas.cloud-temple.com
```

Testen Sie anschließend den Build und das Hochladen eines Docker-Images:

```bash
docker build -t <namespace>/temp:latest .
docker tag <namespace>/temp:latest registry-ocp01-{votre-id}.paas.cloud-temple.com/<namespace>/temp:latest
docker push registry-ocp01-{votre-id}.paas.cloud-temple.com/<namespace>/temp:latest
```

#### Konfiguration von Routern und Load Balancern

Die Plattform bietet flexible Optionen für das **Traffic-Routing** und das **Load Balancing**:

- Standardmäßig werden private Load Balancer für Routes und Ingresses verwendet.
- Domains:
  - `*.apps-priv-ocp01-{votre-id}.paas.cloud-temple.com`
  - `*.apps-ocp01-{votre-id}.paas.cloud-temple.com`

Stellen Sie sicher, dass Ihre Routes oder Ingresses mit den entsprechenden Labels oder Ingress-Klassen konfiguriert sind, um eine korrekte Routierung zu gewährleisten.

Beispiel:

```yaml
metadata:
  labels:
    ct-router-type: public
```

#### IaaS-Interkonnektion

Die Netzwerkkonfigurationen spielen eine entscheidende Rolle für die Absicherung der Kommunikation mit OpenShift.

- **Interkonnektionsnetzwerk** : 100.67.0.0/28
- **VIP des privaten Load Balancers** : 100.67.0.3

Stellen Sie sicher, dass Ihre Firewall über eine dedizierte Schnittstelle verfügt und den Verkehr zwischen den angegebenen Netzen zulässt.
