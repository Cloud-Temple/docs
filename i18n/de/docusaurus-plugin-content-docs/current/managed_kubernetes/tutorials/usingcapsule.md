---
title: Berechtigungen mit Capsule verwalten
---
## Ziele

Dieses Tutorial führt Sie durch die Verwendung von **Capsule**, dem in Ihrem **Managed Kubernetes**-Cluster integrierten Multi-Tenancy-Tool. Am Ende dieses Guides wissen Sie:

- Was ein **Capsule-Tenant** ist und wie er Ihre Berechtigungen organisiert.
- Wie Sie **Namespaces erstellen und verwalten** innerhalb Ihres Tenants.
- Wie **Sicherheitsrichtlinien und Quotas** auf Ihre Projekte angewendet werden.

## Was ist Capsule?

Capsule ist ein Kubernetes-Controller, der das Konzept des **Tenants** einführt, um mehrere Namespaces zu gruppieren. Im Managed Kubernetes-Produkt von Cloud Temple wird Capsule verwendet, um Ihnen die eigenständige Verwaltung Ihrer eigenen Namespaces zu delegieren, ohne dass die Intervention eines Cluster-Administrators erforderlich ist.

Bei der Lieferung Ihres Clusters haben die Teams von Cloud Temple einen ersten Tenant für Sie erstellt und Sie als **Eigentümer (Tenant Owner)** benannt.

:::info

Standardmäßig heißt Ihr erster Tenant `default` und der zugehörige Service-Account ist `defaultapp`.

:::

Weitere Informationen zum Projekt finden Sie auf der [offiziellen Website von Capsule](https://projectcapsule.dev/).

## Schritt 1: Den Namen Ihres Tenants ermitteln

Als `Tenant Owner` haben Sie nicht die Berechtigungen, die Ressource `Tenant` direkt aufzulisten. Der Name Ihres Tenants wird Ihnen von den Teams von Cloud Temple bei der Serviceübergabe mitgeteilt.

Falls Sie den Namen Ihres Tenants vergessen haben, können Sie ihn durch die Inspektion der Labels der Namespaces, auf die Sie Zugriff haben, wiederfinden. Der folgende Befehl listet alle Namespaces auf, die einem Capsule-Tenant zugeordnet sind, und zeigt deren Labels an:

```bash
kubectl get ns -l capsule.clastix.io/tenant --show-labels
```

Suchen Sie nach dem Label `capsule.clastix.io/tenant`. Der Wert dieses Labels ist der Name Ihres Tenants. Sie können diesen Namen anschließend verwenden, um zu filtern und nur die Namespaces Ihres Tenants anzuzeigen:

```bash
# Une fois que vous connaissez le nom de votre tenant, par exemple "my-tenant"
kubectl get ns -l capsule.clastix.io/tenant=my-tenant
```

## Schritt 2: Einen neuen Namespace erstellen

Ihr Hauptvorteil als `Tenant Owner` besteht darin, dass Sie Namespaces selbst erstellen können. Sie können dies direkt mit einem einzigen `kubectl`-Befehl tun.

Führen Sie den folgenden Befehl aus, um einen Namespace namens `mon-projet-dev` zu erstellen:

```bash
kubectl create namespace mon-projet-dev
```

Capsule wird diese Anfrage abfangen. Da Sie Eigentümer eines Tenants sind, wird er die Erstellung des Namespaces genehmigen und ihn automatisch Ihrem Tenant zuordnen.

## Schritt 3: Die Zuordnung des Namespaces überprüfen

Sobald der Namespace erstellt wurde, können Sie überprüfen, ob er Ihrem Tenant korrekt zugeordnet wurde.

```bash
kubectl get ns mon-projet-dev --show-labels
```

Sie werden feststellen, dass Capsule ein Label zu Ihrem Namespace hinzugefügt hat, das angibt, welchem Tenant er gehört. Dieser Mechanismus gewährleistet die Isolation zwischen den verschiedenen Tenants des Clusters.

```
NAME             STATUS   AGE   LABELS
mon-projet-dev   Active   1m    capsule.clastix.io/tenant=votre-tenant
```

## Schritt 4: Das Erbe der Richtlinien verstehen

Einer der größten Vorteile von Capsule besteht darin, dass alle Sicherheitsrichtlinien, Ressourcenquotas (`ResourceQuota`) und Ressourcenbereiche (`LimitRange`), die auf Tenant-Ebene von den Administratoren definiert wurden, von allen von Ihnen erstellten Namespaces **automatisch geerbt** werden.

Dies stellt sicher, dass Ihre Projekte die Verbrauchslimits (CPU, Speicher, Speicherplatz) und Sicherheitsregeln (wie Standard-Netzwerkrichtlinien) einhalten, die für Ihre Umgebung definiert wurden, ohne dass Sie diese für jeden Namespace neu konfigurieren müssen.

:::info

Spezifische Quotas wurden auf Ihrem Capsule-Tenant festgelegt, um die Nutzung des persistenten Speichers (`ceph-block` und `ceph-filesystem`) auf den im Cluster verfügbaren Gesamtspeicherplatz zu begrenzen. Falls Sie diese Quotas für ein bestimmtes Projekt ändern müssen, wenden Sie sich bitte an den Support von Cloud Temple.

:::

## Fazit

Dank Capsule verfügen Sie über eine vollständige Autonomie zur Verwaltung der Namespaces Ihrer Teams, während Sie gleichzeitig von einem sicheren und vordefinierten Rahmen profitieren, der von den Cluster-Administratoren konfiguriert wurde. Sie können Namespaces nach Belieben erstellen, ändern und löschen, in dem Wissen, dass die erforderlichen Schutzmaßnahmen automatisch angewendet werden.

Falls Sie einen neuen Tenant erstellen müssen, um eine andere Gruppe von Projekten oder Teams zu isolieren, können Sie dies beim Support von Cloud Temple beantragen.
