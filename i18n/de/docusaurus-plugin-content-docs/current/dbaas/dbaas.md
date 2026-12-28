---
title: DBaaS im Überblick
description: Erstellen und verwalten Sie PostgreSQL-Instanzen der Angebote Solo und Duo in der Cloud Temple-Console.
---

import Link from '@docusaurus/Link';

# DBaaS

Mit **DBaaS** (*Database as a Service*) erstellen und verwalten Sie Datenbankinstanzen in der Cloud Temple-Console. Cloud Temple betreibt die Server, wartet die Datenbanksoftware und führt die Sicherungen durch. Sie verwalten Ihre Datenbanken, Ihre Daten und die Zugriffe Ihrer Anwendungen.

Als Datenbanksystem wird **PostgreSQL** angeboten. Sie erstellen Ihre Instanzen unter **Datenbanken → Instanzen** mit einem der beiden Angebote:

- **Solo**: ein Server, der bei einem Ausfall aus den Sicherungen wieder in Betrieb genommen wird;
- **Duo**: zwei Server in zwei Verfügbarkeitszonen, mit Umschaltung auf den zweiten Server bei Verlust des ersten.

[Solo und Duo vergleichen](./concepts.md#offres).

Wenn Sie PostgreSQL auf Kubernetes betreiben, lesen Sie die Dokumentation zu <Link to="/managed_postgresql">Managed PostgreSQL</Link>.

## Umfang einer Instanz festlegen

Eine PostgreSQL-Instanz kann mehrere Datenbanken enthalten. Diese teilen sich Rechenressourcen, Speicher und zugelassene Netzwerkquellen. Sie können für jede Datenbank eigene SQL-Rechte vergeben.

**Die Wiederherstellung umfasst alle Datenbanken der Instanz.** Wenn zwei Anwendungen unterschiedliche Anforderungen an Wiederherstellung oder Netzwerkzugriff haben, planen Sie getrennte Instanzen ein.

## Verbrauch verfolgen

Das Erstellungsformular zeigt eine Kostenschätzung für die gewählte Konfiguration. Eine Wiederherstellung erzeugt eine zweite, separat abgerechnete Instanz. Die Preise finden Sie auf der [Produktseite DBaaS PostgreSQL](https://www.cloud-temple.com/produits/database-as-a-service-postgresql/).

---

<div class="card-grid">
  <div class="card">
    <h3>Konzepte</h3>
    <p>Erkunden Sie die Grundlagen und wesentlichen Prinzipien, um unsere Infrastruktur zu verstehen und zu beherrschen.</p>
    <a href="./dbaas/concepts" class="card-link">Konzepte erkunden &rarr;</a>
  </div>
  <div class="card">
    <h3>Erste Schritte</h3>
    <p>Starten Sie schnell mit unseren Ressourcen, indem Sie klaren und einfachen Anweisungen folgen.</p>
    <a href="./dbaas/quickstart" class="card-link">Erste Schritte öffnen &rarr;</a>
  </div>
  <div class="card">
    <h3>Tutorials</h3>
    <p>Lernen Sie Schritt für Schritt die Konfiguration und Nutzung unserer Dienste mit detaillierten Anleitungen.</p>
    <a href="./dbaas/tutorials" class="card-link">Tutorials entdecken &rarr;</a>
  </div>
  <div class="card">
    <h3>Häufig gestellte Fragen</h3>
    <p>Finden Sie Antworten auf die häufigsten Fragen zu diesem Produkt.</p>
    <a href="./dbaas/faq" class="card-link">Zu den FAQ &rarr;</a>
  </div>
</div>
