---
title: Häufig gestellte Fragen zur Adobe Commerce Cloud-Infrastruktur
description: Hier finden Sie Antworten auf häufig gestellte Fragen zu Adobe Commerce in Bezug auf die Cloud-Infrastruktur, einschließlich Service-Upgrades, Wartung, Backups, Skalierung und Support.
feature: Support, Roles/Permissions, Tools and External Services, Admin Workspace, Iaas, Marketing Tools
feature-set: Commerce
solution: Commerce
TQID: 'https://experienceleague.adobe.com/VIaRuZRC8RszH4aBY7aa9zuS6JfdP-NwG859kUOcEGM'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: 1e0ea71a-a210-5748-9b0f-c02c2ef6a746
    internal-label: Workflows
  - id: 498495a2-cf39-51d9-b3fa-0013e205931b
    internal-label: Marketing
  - id: 68e23950-998e-54c9-b633-64f802aa0fea
    internal-label: Migration
  - id: c9e8aacc-3520-5f37-83f1-3025bd0e798b
    internal-label: Database
  - id: fdbb8fc9-ffa3-4b86-88fe-aa4c5a3e1bc6
    internal-label: Administration
subfeature_v2:
  - id: b75843fa-0a67-4a44-a6b1-cc627b0481dc
    internal-label: Support
  - id: f1299f18-ec4b-4531-b2a2-df3b94ff9a68
    internal-label: User management
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: dd7253dcf6809b75380f20a86c8ef5a279f77944
workflow-type: tm+mt
source-wordcount: '4507'
ht-degree: 1%
---

## Häufig gestellte Fragen zur Adobe Commerce Cloud-Infrastruktur

Hier finden Sie Antworten auf häufig gestellte Fragen zu Service-Upgrades, Wartung, Kapazität und Konnektivität für Adobe Commerce in der Cloud-Infrastruktur. Anforderungen und potenzielle Ausfallzeiten variieren je nach Projekt, Umgebung und angeforderten Änderungen. Bestätigen Sie alle erforderlichen Wartungsfenster und die nächsten Schritte mit dem Adobe Commerce-Support, bevor Sie Änderungen vornehmen.

### &#x200B;1. Änderungen anfordern und planen

#### Wie fordere ich eine Service-Installation oder ein Upgrade an?

Senden Sie für Pro Staging und Produktion ein Adobe Commerce Support-Ticket bei:

- Ihr Projekt und Ihre Umgebung.
- Der zu ändernde Service, z. B. MariaDB, Redis/Valley, OpenSearch oder RabbitMQ, und die angeforderte Version.
- Die aktualisierten Projektkonfigurationsdateien.
- Für die Produktion das bevorzugte Wartungsfenster in UTC.

Adobe übernimmt die infrastrukturseitigen Änderungen. Ihr Team muss `.magento/services.yaml` und `.magento.app.yaml` nach Bedarf aktualisieren und dann die Projektkonfiguration bereitstellen, damit die Änderung wirksam wird.

Siehe [Dienste konfigurieren](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/configure/service/services-yaml).

#### Kann ich einen Wechsel des Pro Staging Service im Voraus planen?

Nein. Pro-Staging-Änderungen werden nach Bedarf verarbeitet und nicht wie bei der Produktion im Voraus geplant.

#### Wie viel Vorankündigung ist für ein Pro-Produktions-Service-Upgrade erforderlich?

Adobe Infrastructure muss mindestens 48 Geschäftsstunden im Voraus angekündigt werden.

- Anfordern des gewünschten Wartungsfensters in UTC.
- Warten Sie auf die endgültige Bestätigung durch den Adobe-Support, bevor Sie die Änderung planen.
- Adobe empfiehlt während des Wechsels den Wartungsmodus.

Siehe [Best Practices für Services aktualisieren](https://experienceleague.adobe.com/de/docs/commerce-operations/implementation-playbook/best-practices/maintenance/update-services).

### &#x200B;2. Service-Upgrades und Zuständigkeiten

#### Was aktualisiert Adobe und was aktualisiert mein Team?

Adobe aktualisiert Infrastrukturdienste wie MariaDB, Valkey/Redis, OpenSearch und RabbitMQ in Pro Staging und Produktion. Aktualisieren Sie bei Service-Versions-Upgrades auch `.magento/services.yaml` mit den Zielversionen. In Pro Staging und Produktion wird durch Ändern dieser Datei allein die Änderung der Service-Version nicht angewendet. Siehe das Beispiel [.magento/services.yaml](https://github.com/magento/magento-cloud/blob/master/.magento/services.yaml). Ihr Team verwaltet die PHP-Version über `.magento.app.yaml` und die Composer-Abhängigkeiten über `composer.json` und `composer.lock`, einschließlich Abhängigkeitsaktualisierungen. Ihr Team ist auch für die Aktualisierung der Commerce-Anwendung und -Erweiterungen sowie die Bereitstellung der erforderlichen Anwendungs- und Projektkonfigurationsänderungen verantwortlich.

Testen Sie das Upgrade in einer Nicht-Produktionsumgebung, z. B. Pro Staging, bevor Sie einen Service in der Produktion upgraden.

#### Können mehrere Services gleichzeitig aktualisiert werden?

Ja. Mehrere Dienste, wie MariaDB, Redis/Valley, OpenSearch und RabbitMQ, können in einem einzigen Wartungsfenster aktualisiert werden.

- Die Reihenfolge hängt von der Versionskompatibilität ab.
- Einige Datenbank-Upgrades erfordern zunächst ein Betriebssystem-Upgrade.
- Testen Sie die kombinierte Änderung in Pro Staging und bestätigen Sie dann den Produktionsplan und das Wartungsfenster mit dem Adobe-Support.

Siehe [Commerce-Version aktualisieren](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version).

#### Kann ich die Services in Pro Integration selbst aktualisieren?

Ja. Service-Upgrades in Pro Integration sind Self-Service.

1. Service-Versionen in `.magento/services.yaml` aktualisieren.
1. Nehmen Sie die erforderlichen Änderungen an `.magento.app.yaml` vor.
1. Übergeben Sie die Änderungen und stellen Sie sie in dieser Integrationsumgebung bereit.

Verwenden Sie Service-Versionen, die mit Ihrer Adobe Commerce-Version kompatibel sind.

#### Wird bei einem RabbitMQ-Upgrade Nachrichten in der Warteschlange beibehalten?

Nein. Ausstehende Nachrichten überleben ein RabbitMQ-Upgrade nicht garantiert. Möglicherweise müssen die Warteschlangen selbst neu erstellt werden. Lassen Sie die Verbraucher vor dem Upgrade die Verarbeitung abschließen, damit die Warteschlangen leer sind, aktivieren Sie dann den Wartungsmodus und stoppen Sie Cron, damit keine neuen Nachrichten hinzugefügt werden. Stellen Sie nach dem Upgrade die Umgebung erneut bereit, um die Warteschlangen neu zu erstellen, und bestätigen Sie dann, dass Ihre Verbraucher aktiv sind und die Nachrichten erneut verarbeiten.

#### Werden bei einem OpenSearch-Upgrade Suchdaten beibehalten?

Ihre Produkt- und Katalogdaten sind sicher, da sie in der Commerce-Datenbank und nicht in OpenSearch gespeichert werden. Die Suchindizes werden jedoch nicht zuverlässig übertragen und müssen nach dem Upgrade mit einer vollständigen Neuindizierung neu erstellt werden. Bis zum Abschluss der Neuindizierung fehlen Produkte möglicherweise in den Such- und Kategorieergebnissen. Planen Sie daher das Upgrade und die Neuindizierung außerhalb der Spitzenzeiten. Die Neuindizierungszeit hängt von der Kataloggröße ab, von Minuten für kleine Kataloge bis zu ein paar Stunden für große Kataloge.

Siehe [Einrichten des OpenSearch-Service](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/configure/service/opensearch).

#### Werden meine Sitzungen und mein Cache beim Wechsel von Redis nach Valley beibehalten?

Nein. Den Schalter so behandeln, als würde er einen neuen Cache erstellen. Vorhandene Cache- und Sitzungsdaten werden nicht garantiert beibehalten, und Benutzer werden nach der Migration abgemeldet. Planen Sie die Änderung für ein Fenster mit geringem Traffic.

Siehe [Einrichten des Valkey-Service](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/configure/service/valkey).

### &#x200B;3. Ausfallzeiten und Upgrade-Vorbereitung

#### Ist null Ausfallzeit garantiert?

Nein. Adobe garantiert keine Ausfallzeiten bei Service-Upgrades. Planen Sie ein Wartungsfenster, in dem Zeit für die Änderung, Bereitstellung, erforderliche Neuindizierung und Validierung bleibt.

#### Wer muss während eines Produktions-Upgrades verfügbar sein?

Ein Techniker Ihres Teams oder Implementierungspartners muss während des geplanten Produktions-Upgrades online und verfügbar bleiben, um sich mit dem Adobe Support abzustimmen, den Wartungsmodus zu aktivieren und nach Bedarf bereitzustellen sowie kritische Anwendungs- und Business-Workflows zu validieren. Diese Anforderung wird durch die Planung während einer verkehrsarmen Zeit oder durch die Aktivierung des Wartungsmodus nicht ersetzt.

Siehe [Kundenverfügbarkeit während Upgrades](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version#customer-availability-during-upgrades).

#### Sind die Storefront und der Admin weiterhin verfügbar?

Aktivieren Sie für geplante Service-Änderungen den Wartungsmodus vor Beginn der Arbeit, wie mit dem Adobe-Support abgestimmt. Während der Wartungsmodus aktiviert ist, können Kunden nicht auf die Storefront zugreifen. Der Administratorzugriff kann auch durch Service-Neustarts oder Bereitstellungen beeinträchtigt werden. Bestätigen Sie die erwartete Auswirkung mit dem Adobe-Support. Überprüfen Sie nach der Änderung die Storefront, den Admin und die kritischen Workflows, bevor Sie den Wartungsmodus deaktivieren.

#### Wie lange dauert ein Service-Upgrade?

Es gibt keine garantierte Upgrade-Dauer. Die folgenden Schätzungen können Ihnen bei der Planung helfen:

- **Datenbanksicherung:** Je nach Datenbankgröße etwa 30 Minuten bis 1,5 Stunden.
- **Ein Produktions-Service-Upgrade, z. B. MariaDB:**, ca. 1 bis 1,5 Stunden im Wartungsmodus.
- **Eine Service-Änderung in Kombination mit MariaDB, Redis/Valkey, OpenSearch und RabbitMQ:** kann in einem Wartungsfenster mehrere Stunden dauern. Ihr Team verwaltet alle PHP-Versionsänderungen, Composer-Abhängigkeitsaktualisierungen, Commerce-Anwendungs- und Erweiterungs-Upgrades sowie erforderliche Projektkonfigurationsänderungen und koordiniert die Bereitstellung mit der Service-Änderung.
- **Bei Bedarf ein Betriebssystem-Upgrade durchführen:** ca. 1 Stunde pro Knoten. Der Wartungsmodus muss möglicherweise 2 bis 3 Stunden früher gestartet werden.

Das sind Schätzungen, keine Garantien. Verwenden Sie den Zeitpunkt Ihres Staging-Upgrades, um die Produktion zu planen. Produktions-Service-Upgrades müssen vorab angekündigt werden. Siehe [Planungsanforderungen](#how-much-notice-is-needed-for-a-pro-production-service-upgrade) oben.

#### Was muss ich nach einem Service-Upgrade tun?

Stellen Sie sicher, dass `.magento/services.yaml` die aktualisierten Dienstversionen widerspiegelt und `.magento.app.yaml` alle erforderlichen Änderungen an der Beziehung oder Anwendungskonfiguration enthält. Wenn Sie diese Dateien bereits für die Aktualisierungsanfrage aktualisiert haben, überprüfen Sie, ob sie mit der abgeschlossenen Änderung übereinstimmen.

Stellen Sie die Umgebung bereit, nachdem Adobe die Service-Änderung abgeschlossen hat, selbst wenn sich die Commerce-Anwendungsversion nicht geändert hat. Für OpenSearch planen Sie eine vollständige Neuindizierung. Stellen Sie für RabbitMQ erneut bereit, um die Nachrichtenwarteschlangen neu zu initialisieren. Anschließend sollte Ihr Team die Storefront, den Admin und kritische Anwendungs-Workflows testen, bevor das Upgrade abgeschlossen ist.

Siehe [Commerce-Version aktualisieren](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version).

### &#x200B;4. Betriebssystemwartung

In diesem Abschnitt wird der standardmäßige Wartungsvorgang für das Betriebssystem der Cloud-Infrastruktur beschrieben. AMS-Kunden folgen einem anderen Prozess, der seit Mai 2026 in Kraft ist. Einige Ultimate-Projekte können dem AMS-Prozess ausnahmsweise folgen. Dies ist projektspezifisch und sollte nicht angenommen werden. Bestätigen Sie den entsprechenden Prozess-, Zeitplan- und Benachrichtigungs-Zeitplan für Ihr Projekt mit dem Adobe Commerce-Support.

#### Wie werden Betriebssystem-Upgrades gehandhabt?

Im Rahmen des Standardprozesses führt Adobe routinemäßige Betriebssystem-, Betriebssystem-abhängige Paket-, kleinere Service- und Sicherheitsaktualisierungen durch. Der Zeitplan und die Vorankündigung hängen vom jeweiligen Prozess und der Umgebung ab. Der Adobe Support bestätigt das Wartungsfenster für Ihr Projekt.

- Staging- und Produktions-Upgrades sind separat geplant.
- Die Upgrade-Dauer hängt von dem jeweiligen Prozess, der Projektkonfiguration und der Cluster-Größe ab. Der Adobe-Support bestätigt die Schätzung für Ihr Projekt.
- Die Gesamtdauer hängt von der Größe Ihres Clusters ab.

#### Werde ich über ein Betriebssystem-Upgrade benachrichtigt?

Der Inhaber des Cloud-Kontos erhält eine E-Mail-Benachrichtigung im Voraus. Die jeweilige Vorlaufzeit für Benachrichtigungen hängt vom Angebot und der Umgebung ab. Bestätigen Sie die erwarteten Mitteilungen über den Abschluss und die Benachrichtigung an den Adobe-Support.

#### Kann ich ein Betriebssystem-Upgrade überspringen oder neu planen?

Eine routinemäßige Wartung ist erforderlich. Wenn das vorgeschlagene Datum einen Konflikt verursacht, wenden Sie sich an den Adobe-Support, um zu besprechen, ob ein anderer Zeitplan verfügbar ist. Die Optionen hängen vom jeweiligen Prozess ab und sind nicht garantiert.

#### Welche Pakete werden aktualisiert?

Aus Sicherheitsgründen gibt Adobe die spezifischen Paketdetails nicht weiter. Alle Aktualisierungen werden anhand der Adobe Commerce-Systemanforderungen validiert.

Siehe [Systemanforderungen](https://experienceleague.adobe.com/de/docs/commerce-operations/installation-guide/system-requirements).

### &#x200B;5. Sicherungen und Wiederherstellung

#### Kann ein Service-Upgrade bei Bedarf zurückgesetzt werden?

Ein Downgrade oder Rollback ist nicht standardmäßig und gilt als letztes Mittel. Adobe prüft nach der Bewertung der Risiken und des Wiederherstellungsplans, ob dies technisch machbar und angemessen ist. Senden Sie ein Support-Ticket, um die Optionen zu besprechen. Ein heruntergestufter Datenbank-Service beginnt leer, sodass Ihr Team die Daten aus einem vom Kunden erstellten Datenbank-Backup oder Dump wiederherstellen muss. Erstellen und validieren Sie Ihre Datenbank- und Code-Backups vor dem Upgrade und aktivieren Sie den Wartungsmodus in Abstimmung mit dem Adobe-Support.

Siehe [Sicherung (Momentaufnahme) in Cloud: FAQ](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/faq/backup-snapshot-on-cloud-faq#preparing-for-an-upgrade).

#### Wie erstelle ich eine manuelle Sicherung?

Erstellen Sie für die Starter- und Pro-Integration ein manuelles Backup über die Cloud-Konsole oder einen Snapshot über die Cloud-CLI. Sie müssen über eine [Administratorrolle](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/project/user-access) für die Umgebung verfügen. Eine manuelle Sicherung kann innerhalb von sieben Tagen wiederhergestellt werden.

Erstellen Sie für Pro Staging und Produktion einen Datenbank-Dump, wenn Sie ein separates manuelles Datenbank-Backup benötigen. Ihr Team ist für die Erstellung und Wiederherstellung von Datenbank-Dumps verantwortlich. Adobe/Platform führt diese vom Kunden verwalteten Dump-/Wiederherstellungsvorgänge nicht durch. Siehe [Datenbank sichern](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/storage/database-dump).

Sie können Code auch direkt auf Pro Staging- und Produktions-Clustern sichern. Der folgende Befehl erstellt ein komprimiertes Archiv unter `var/support` aus den aufgelisteten Anwendungs- und Projektpfaden, wobei `pub/media` ausgeschlossen wird. Es wird kein Backup der Datenbank erstellt, sondern bei Bedarf ein separater Datenbank-Dump. Überprüfen Sie die enthaltenen Pfade und Ausschlüsse für Ihr Projekt, bevor Sie das Archiv verwenden. Führen Sie den Befehl im Terminal aus und passen Sie ihn für Ordner oder Pfade an, die Sie ein- oder ausschließen möchten:

```bash
mkdir -p var/support
/usr/bin/nice -n 15 /bin/tar -czhf var/support/code-$(date +"%Y%m%d%H%M%p").tar.gz app bin composer.* dev lib pub/*.php pub/errors setup vendor --exclude='pub/media'
```

Siehe [Sicherungsverwaltung](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/storage/snapshots).

#### Wie kann ich die Wiederherstellung aus einer automatischen Sicherung anfordern?

Wenn ein Notfall-Wiederherstellungs-Backup für Pro Staging oder Produktion verfügbar ist, öffnen Sie einen Adobe Commerce Support-Fall, um eine Wiederherstellung anzufordern. Geben Sie Ihre Projekt-ID, Ihre Umgebung, das angeforderte Datum und die angeforderte Uhrzeit für die Sicherung in UTC sowie den Grund für die Wiederherstellung an. Der Adobe-Support prüft die Anfrage, bestätigt die verfügbaren Backup-Details und koordiniert den Abruf. Diese Notfall-Wiederherstellungs-Backups sind kein Ersatz für Ihre eigenen validierten Backups vor einem Upgrade.

#### Wie lange dauert eine Datenbanksicherung oder -wiederherstellung?

Der Zeitaufwand für einen Datenbank-Dump hängt von der Datenbankgröße und der Umgebung ab. Planen Sie Produktions-Dumps außerhalb der Spitzenzeiten und gewähren Sie ausreichend Zeit für den Abschluss. Während eines Dump wird die Anwendung in den Wartungsmodus versetzt, Warteschlangenverbraucher werden angehalten und Cron-Aufträge sind deaktiviert. Planen Sie, dass diese Funktionen angehalten bleiben, bis der Dump abgeschlossen ist.

Für geeignete manuelle Snapshot-Wiederherstellungen gibt Experience League Beispiele von etwa einer Stunde für eine 60-GB-Datenbank bis zu fünf Stunden für eine Datenbank mit mehr als 200 GB. Dabei handelt es sich um Wiederherstellungsschätzungen, nicht um Garantien, und die manuelle Snapshot-Wiederherstellung ist für Pro Staging oder Produktion nicht verfügbar.

Siehe [Datenbank sichern](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/storage/database-dump).

### &#x200B;6. Kapazität, Speicher und automatische Skalierung

#### Meine Integrationsumgebung ist langsam. Kann ich die Kapazität erhöhen?

Wenn Sie eine Pro-Integrationsumgebung in Standardgröße verwenden, können Sie über den Adobe Commerce-Support ein Upgrade auf Enhanced Integration anfordern.

Die erweiterte Integration bietet mehr Ressourcen, löst jedoch möglicherweise nicht alle Leistungsprobleme. Der Nutzen hängt von den Ressourcenanforderungen Ihres Programms ab. Informationen zu Leistungspraktiken für die Integrationsumgebung finden Sie unter [Anleitung zur Integrationsumgebung](https://experienceleague.adobe.com/de/docs/commerce-cloud-service/user-guide/architecture/starter-architecture?lang=en#integration-environment).

Siehe Anfrage zur Verbesserung der [Integrationsumgebung](https://experienceleague.adobe.com/de/docs/experience-cloud-kcs/kbarticles/ka-27242).

#### Was ist ein Upsize für Pro Staging und Produktion?

Der hier beschriebene Upsizer-Prozess gilt für die Pro-Staging- und Produktions-Cluster-Kapazität. Verwenden Sie für die Pro-Integration die oben beschriebene Anfrage zur erweiterten Integration. Eine Vergrößerung erhöht die vCPU und Größe eines vorhandenen Clusters; es werden keine Knoten hinzugefügt. Größere Upsires benötigen zusätzliche Genehmigung, bevor Adobe die Änderung vornehmen kann. Dadurch kann Zeit gewonnen werden. Senden Sie die Anfrage daher so früh wie möglich.

#### Wie fordere ich eine temporäre vCPU-Erhöhung an?

Senden Sie ein Support-Ticket mit:

- Die Umgebung.
- Die Zielgröße, falls bekannt.
- Start- und Enddatum sowie -zeit in UTC.

Adobe plant sowohl die Erhöhung als auch die Rückkehr zur Originalgröße und bittet Sie, dies zu bestätigen.

#### Wie bereite ich mich auf eine Urlaubs- oder saisonale Verkehrsspitze vor?

Fordern Sie zusätzliche Kapazität lange vor dem Ereignis an. Senden Sie ein Support-Ticket mit der angeforderten Zielkapazität in vCPU- oder Cluster-Größe, der Umgebung sowie den angeforderten Start- und Enddaten und -zeiten in UTC. Geben Sie die erwarteten Traffic- und Ereignisdetails an, damit Adobe die Anfrage bewerten kann. Adobe koordiniert und wendet die temporäre Erhöhung an und plant dann die Rückkehr zur ursprünglichen Kapazität. Die Erhöhung nutzt Ihre lizenzierte Überkapazität.

Eine geplante Kapazitätserweiterung wird als P2-Anfrage und nicht als P1-Anfrage behandelt. Wenn Sie die Erhöhung verlängern müssen, fordern Sie ein späteres Enddatum an, bevor das vorhandene Enddatum erreicht ist.

#### Wie aktiviere ich die automatische Skalierung?

Die Verfügbarkeit hängt von Ihrer Architektur ab:

- **Horizontale automatische Skalierung** fügt Web-Knoten hinzu oder entfernt sie. Dies erfordert eine skalierte Architektur, die für Pro 48-Cluster oder höher verfügbar ist.
- **Vertikale automatische Skalierung** ändert die Größe vorhandener Knoten. Es ist auf Standard Pro und Scaled Architecture verfügbar.

Um die Aktivierung anzufordern, reichen Sie ein Support-Ticket mit dem Kontaktgrund ein **Änderungsanforderung für die Infrastruktur**. Adobe ermöglicht die automatische Skalierung beim Staging, zunächst für Belastungstests, dann bei der Produktion zu einem vereinbarten Zeitpunkt.

Sobald die automatische Skalierung aktiviert ist, wird der ausgehende Traffic von den IPs der Service-Knoten geleitet. Aktualisieren Sie die Drittanbieterseiten entsprechend. Fordern Sie weiterhin Kapazitäten an, bevor Sie geplante Veranstaltungen mit hohem Traffic planen.

Siehe [Skalierte Architektur](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/architecture/scaled-architecture) und [Automatische Skalierung](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/architecture/autoscaling).

#### Wie lange dauert die Aktivierung der horizontalen automatischen Skalierung und welche Trigger dauert die Skalierung?

Horizontale automatische Skalierung erfordert eine skalierte Architektur, die für Pro 48-Cluster oder höher verfügbar ist. Aktivierungsanfragen über den Adobe Commerce-Support.

Die Aktivierung dauert in der Regel 1 bis 2 Werktage. Adobe aktiviert es zunächst für Belastungstests im Staging und koordiniert dann die Produktionsaktivierung mit Ihnen.

Nach der Aktivierung:

- **Hinzugefügte Knoten:** CPUs/Kerne aller aktiven Web-Knoten haben eine Minute lang eine Kapazität von 75 %, und der Traffic steigt in 5 aufeinander folgenden Minuten um 20 %.
- **Knoten entfernt:** CPUs/Kerne aller aktiven Web-Knoten werden 20 Minuten lang bei 60 % geladen. Knoten werden in der Reihenfolge entfernt, in der sie hinzugefügt wurden.

Neue Knoten sind nicht sofort nach dem Auslösen eines Skalierungsereignisses verfügbar. Fordern Sie bei geplanten Traffic-Spitzen die Kapazität bereits im Vorfeld des Ereignisses an, anstatt sich bei der Reaktion auf eine automatische Skalierung zu verlassen.

#### Wie kann ich den Festplatten- oder Datenbankspeicher erhöhen?

Der Anfrageprozess hängt von der Umgebung ab:

- **Pro Staging und Produktion:** Senden Sie ein Support-Ticket für die Umgebung, den Service (z. B. MySQL) und den erforderlichen zusätzlichen Speicher.
- **Integration und Starter:** Die Datenträgerzuordnung wird in Ihrer Projektkonfiguration verwaltet.

Überprüfen Sie zunächst Ihre vertraglich vereinbarte Lagerhaltung:

- **Im Rahmen Ihrer vertraglichen Zuordnung:** ist keine weitere Genehmigung erforderlich.
- **Über die vertraglich vereinbarte Zuweisung hinaus fallen** zusätzliche Kosten an, und Ihr Konto-Team muss die Erhöhung genehmigen.

Aufeinander folgende Datenträgererhöhungen können einer Abklingzeit von AWS unterliegen. Bestätigen Sie den Zeitpunkt mit dem Adobe-Support, bevor Sie eine weitere Erhöhung anfordern.

Siehe [Speicherplatz verwalten](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/storage/manage-disk-space).

### &#x200B;7. Domains und Zertifikate

#### Wie füge ich eine Domain hinzu?

Senden Sie ein Support-Ticket mit Ihren Domain-Namen und Ihrer Umgebung. Legen Sie für die Produktion Datum, Uhrzeit und Zeitzone fest und geben Sie an, ob die alte Domain für das Rollback aktiv bleiben soll.

Nachdem Adobe die Domain hinzugefügt hat, konfigurieren Sie DNS mit dem für jeden Hostnamen erforderlichen Eintragstyp. Sie benötigen nicht beide Datensatztypen für denselben Host-Namen:

- **Subdomain, z. B. `www.example.com`:**, verwendet einen CNAME-Eintrag, der auf `prod.magentocloud.map.fastly.net` verweist.
- **Apex- oder Root-Domain, z. B. `example.com`:**, verwendet A-Einträge, die auf `151.101.1.124`, `151.101.65.124`, `151.101.129.124` und `151.101.193.124` verweisen.

Wenn Sie sowohl die Apex-Domain als auch eine Subdomain konfigurieren, konfigurieren Sie für jede Domain den entsprechenden Eintrag. Wenn Ihre DNS-Zone über eine restriktive CAA-Richtlinie verfügt, muss sie es Let&#39;s Encrypt erlauben, das Zertifikat auszustellen.

Siehe [Checkliste starten](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/launch/checklist).

#### Wie lange dauert die Bereitstellung von SSL-Zertifikaten?

Adobe bietet ein von der Domain validiertes Let&#39;s Encrypt-Zertifikat für Pro Staging-, Pro Production- und Starter-Produktionsumgebungen. Die Domain-Validierung und Zertifikatbereitstellung können bis zu 12 Stunden dauern, nachdem die erforderlichen DNS-Einträge vorhanden sind. Adobe empfiehlt, DNS-Aktualisierungen einige Tage vor dem Start abzuschließen.

Für eine Produktions-Domain, die noch nicht live ist, fordern Sie CNAME-Einträge von ACME Challenge vom Adobe Support an und fügen Sie sie vorab zum DNS hinzu. Auf diese Weise kann Adobe den Domain-Besitz überprüfen und das Zertifikat vorbereiten, bevor Sie Live-Traffic an die Produktions-Domain weiterleiten. Koordinieren Sie die endgültige DNS-Änderung und den Startzeitpunkt mit dem Support und bestätigen Sie die Zertifikatbereitschaft, bevor Sie den Produktions-Traffic steuern.

Wenn die Zertifikatsüberprüfung fehlschlägt, überprüfen Sie, ob die DNS-Einträge mit den von Adobe bereitgestellten Werten übereinstimmen. Wenn Ihre DNS-Zone über eine restriktive CAA-Richtlinie verfügt, stellen Sie sicher, dass sie „Let&#39;s Encrypt“ zulässt.

Siehe Häufig gestellte Fragen zu [SSL-Zertifikaten (TLS)](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/how-to/ssl-tls-certificates-for-magento-commerce-cloud-faq).

#### Kann ich mein eigenes SSL-Zertifikat verwenden?

Ja. Beziehen Sie das Zertifikat von Ihrem SSL-Anbieter mithilfe einer CSR für Ihre Domain.

Laden Sie die Zertifikatdateien per SFTP in einen Server-Ordner hoch, auf den nicht über das Web zugegriffen werden kann, z. B. `var/ssl`, und geben Sie den Dateipfad in einem Support-Ticket an.

Hängen Sie keine Zertifikatsdateien an das Ticket an. Dateien, die an ein Ticket angehängt sind, werden als kompromittiert betrachtet.

- **Installation:** normalerweise innerhalb eines Arbeitstages, ohne geplante Ausfallzeiten.
- **Verlängerung:** Mehr als 30 Tage vor Ablauf verlängern. Andernfalls ersetzt die Automatisierung von Adobe das benutzerdefinierte Zertifikat durch ein „Let&#39;s Encrypt“-Zertifikat.
- **Platzhalterzertifikate:** werden nur als benutzerdefinierte Zertifikate unterstützt.

Siehe [Informationen zur Gültigkeit benutzerdefinierter SSL-Zertifikate](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/custom-ssl-certificate-expiration-information).

### &#x200B;8. Zugriff und Konnektivität

#### Kann ich einen schreibgeschützten Datenbankbenutzer erhalten?

Ja, für Pro Staging und Produktion. Senden Sie ein Support-Ticket für die Umgebung und den vorgesehenen Zweck.

#### Wo finde ich meine ausgehenden IP-Adressen für eine Drittanbieter-Zulassungsliste?

Das hängt von der Umgebung ab. Verwenden Sie für die Integration die veröffentlichten regionalen IP-Adressen für [regionale IP-Adressen](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/project/regional-ip-addresses). Für Pro-Staging und Produktion kann ausgehender Traffic je nach Projektarchitektur Knotenadressen oder NAT-basierte Ausgänge über Kern- oder Service-Knoten verwenden. Bitten Sie den Adobe-Support, die für Ihre Umgebung geltenden ausgehenden IP-Adressen zu bestätigen, bevor Sie die Zulassungslisten von Drittanbietern aktualisieren. Wenn die automatische Skalierung aktiviert ist, überprüfen Sie, ob auch Service-Knoten-IPs erforderlich sind. Wenn Sie Hilfe benötigen, öffnen Sie einen Support-Fall.

#### Warum erhalte ich 403-Fehler in der Admin-Liste?

Eine „403 Forbidden“-Antwort bedeutet, dass die Anfrage verstanden wurde, der Zugriff jedoch verweigert wurde. Der Status allein gibt nicht an, welche Ebene die Anfrage abgelehnt hat. Mögliche Quellen sind u. a. die Anwendungs-, Authentifizierungs- oder Autorisierungssteuerelemente, CDN-/WAF-Regeln oder eine andere Plattformebene. Behandeln Sie den Status nicht allein als Beleg für ein Fastly-ACL-Problem. Wenn die Ursache unklar ist, reichen Sie einen Support-Fall mit der Umgebung, der betroffenen URL, dem Zeitpunkt der Anfrage und jeder Anfrage- oder Korrelations-ID ein.

#### Wie richte ich AWS PrivateLink ein?

Senden Sie ein Support-Ticket mit Ihrer Projekt-ID, AWS-Konto-ID, dem Endpunkt-Service-Namen und den benötigten Ports (z. B. 3306 für MySQL). Adobe und Ihr Team schließen jeweils eine Seite der Verbindung ab, dann akzeptieren Sie die ausstehende Verbindung. Die Einrichtung dauert in der Regel einige Werktage. Informationen zu Voraussetzungen und Setup-Details finden Sie unter [PrivateLink-Service](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/privatelink-service).

#### Wie erhalte ich Zugriff auf New Relic?

Der New Relic-Kontoinhaber Ihres Projekts gewährt Zugriff. Durch Hinzufügen zum Cloud-Projekt wird nicht automatisch Zugriff auf New Relic gewährt.

Bitten Sie den Kontoinhaber, Sie unter **Administration** > **Benutzerverwaltung** in New Relic hinzuzufügen.

- **Mehrere Konten:** Verwenden Sie den Kontoumschalter, um das richtige Konto auszuwählen. Siehe [Mehrere Konten gefunden bei der Anmeldung](https://knowledge.newrelic.com/s/article/Multiple-Accounts-Found-when-logging-in).
- **Nerdlet nicht gefunden:** Die App ist möglicherweise nicht aktiviert oder Ihr Benutzer hat nur Basiszugriff.
- **Projekt nicht konfiguriert oder Kontoinhaber kann nicht darauf zugreifen:** Wenden Sie sich an Ihren Adobe-Kundenbetreuer (CTA) oder senden Sie ein Support-Ticket zur Konfigurationsunterstützung.

Siehe [Kein Zugriff auf New Relic im Adobe Commerce Cloud-Projekt](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/cannot-access-new-relic-for-adobe-commerce-cloud-account).

#### Kann ich sudo- oder root-Zugriff oder die Server-Passwörter erhalten?

Nein. Cloud-Umgebungen sind verwaltete Infrastrukturen. Der Zugriff ist auf die Berechtigungen der Projektbenutzenden beschränkt. Wenn für eine Aufgabe ein erweiterter Zugriff erforderlich zu sein scheint, reichen Sie ein Support-Ticket ein, in dem sie beschrieben wird, und Adobe wird Sie über den unterstützten Ansatz beraten.

#### Kann ein Drittanbieter ohne Projektbenutzer SSH-Zugriff erhalten?

Nein. Der SSH-Zugriff erfordert einen Projektbenutzer mit einer Rolle in der Umgebung. Wenn ein Anbieter nur Dateien übertragen muss, verwenden Sie sFTP.

Siehe [Sichere Verbindungen](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/develop/secure-connections).

#### Warum kann ich keine Verbindung über SSH herstellen?

Vergewissern Sie sich, dass der/die Benutzende dem Projekt mit der Rolle in dieser Umgebung hinzugefügt wird und dass die Multi-Faktor-Authentifizierung eingerichtet ist. Wenn Sie gerade den SSH-Schlüssel oder -Benutzer hinzugefügt haben, stellen Sie die Umgebung erneut bereit.

Siehe [SSH-Zugriff verweigert, nachdem Benutzer oder SSH-Schlüssel hinzugefügt wurde](https://experienceleague.adobe.com/de/docs/experience-cloud-kcs/kbarticles/ka-34043).

### &#x200B;9. E-Mail (SendGrid)

#### Wie richte ich den E-Mail-Versand für meine Domain ein?

Senden Sie ein Support-Ticket mit der sendenden Domain und der „Von“-Adresse. Für Pro Staging und Produktion stellt Adobe DNS-Einträge (DKIM und SPF) zum Hinzufügen bereit. Jede Umgebung benötigt eigene Datensätze.

#### E-Mails kommen nicht an. Was soll ich überprüfen?

Für die Integration und das Starter-Staging verwenden Sie die Einstellung **Ausgehende E-Mails aktivieren** der Cloud-Konsole: Öffnen Sie Ihr Projekt, wechseln Sie zu **Umgebungen**, wählen Sie die Umgebung aus, öffnen Sie **Umgebung konfigurieren** und aktivieren Sie den Umschalter. Diese Einstellung steuert nicht die Pro-Staging- oder Produktionsumgebung, in der ausgehende E-Mails standardmäßig aktiviert sind. Die Cloud-Konsole spiegelt möglicherweise nicht den tatsächlichen Status wider. Wenn der Pro-Status bestätigt werden muss, wenden Sie sich an den Adobe Commerce-Support. Siehe [Ausgehende E-Mails konfigurieren](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/project/outgoing-emails). Vergewissern Sie sich, dass die Absenderadresse eine Domain verwendet, deren Inhaber Sie sind, und dass die DNS-Einträge der Absenderdomäne korrekt konfiguriert sind. Überprüfen Sie für Pro Staging und Produktion, ob alle vom Support bereitgestellten SendGrid-Authentifizierungseinträge im DNS veröffentlicht werden.

Senden Sie in der -Umgebung eine kontrollierte Testnachricht an eine Adresse, die Sie überprüfen können, und überprüfen Sie dann den Posteingang und den Spam-Ordner:

```bash
php -r 'mail("your-address@example.com", "Test message", "This is a test email.", "From: noreply@your-domain.com");'
```

Untersuchen Sie in Pro-Umgebungen `/var/log/mail.log` auf Versandfehler, einschließlich Nachrichten, in denen explizit angegeben wird, dass die maximalen SendGrid-Guthaben überschritten wurden. Ein erfolgreicher Versand über die Anwendung bestätigt den Versand per Posteingang nicht.

Wenn das Problem weiterhin besteht, reichen Sie ein Support-Ticket mit der Umgebung, der betroffenen Empfängeradresse, dem Betreff der Nachricht und der ungefähren Versandzeit ein. Der Support kann die SendGrid-Aktivitätsprotokolle für die letzten 30 Tage überprüfen.

Siehe [SendGrid-E-Mail-Dienst](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/project/sendgrid) und [Ausgehende E-Mails konfigurieren](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/project/outgoing-emails).

#### Kann ich E-Mail-Protokolle für die letzten 30 Tage erhalten?

Ja. Senden Sie ein Support-Ticket mit der Umgebung und dem Datumsbereich. Der Adobe-Support extrahiert die E-Mail-Protokolle und gibt sie für Sie frei.

#### Können meine SendGrid-Credits zurückgesetzt oder erhöht werden?

**Integration und Staging**

Der monatliche Schwellenwert für die Veröffentlichung beträgt 12.000 E-Mails für die Integration und Staging-Verzweigungen. Die Gutschriften verlängern sich automatisch am ersten Tag jedes Monats. Staging-Guthaben kann nicht erhöht werden.

**Produktion**

Die Produktion hat keine feste monatliche Obergrenze, während die Reputation des Absenders bei 95 % oder höher bleibt. Die standardmäßige tägliche Zuordnung beträgt 12.000 E-Mails und kann je nach Versandvolumen des letzten Versands ansteigen. Wenn Produktions-E-Mails abgelehnt werden, weil die Credits überschritten wurden, reichen Sie ein Support-Ticket mit dem Fehler `/var/log/mail.log` ein und fordern Sie eine Erhöhung an. Die Validierung hängt von der Reputation des Absenders und der Behebung der Ursache der Kreditdeckung ab.

**Nachrichtengröße:** Nachrichten sind auf insgesamt 30 MB beschränkt. Beilagen unter 10 MB aufbewahren.

Siehe [E-Mails, die nicht gesendet werden, wenn die SendGrid-Guthaben überschritten wurden](https://experienceleague.adobe.com/de/docs/experience-cloud-kcs/kbarticles/ka-25701), [Dateibeschränkung für SendGrid](https://experienceleague.adobe.com/de/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/sendgrid-file-limitation) und [E-Mails, die an Spam gesendet werden](https://experienceleague.adobe.com/de/docs/experience-cloud-kcs/kbarticles/ka-27596).

### &#x200B;10. Anmeldedaten und Bereitstellungen

#### Wie rotiere ich ein Datenbankkennwort oder Fastly-API-Token?

**Geplante Rotation**

Fordern Sie die Änderung mindestens 48 Stunden im Voraus an und geben Sie eine bevorzugte Zeit in UTC an. Zum vereinbarten Zeitpunkt bereitet Ihr Team die Umgebung für die Wartung vor und bestätigt die Bereitschaft für den Fall. Nachdem Adobe die Berechtigung rotiert hat, schließen Sie die erforderliche Bereitstellung und Fastly-Admin-Konfigurationsaktualisierungen ab.

**Verdächtiger Kompromiss**

Benachrichtigen Sie den Adobe-Support sofort und markieren Sie den Fall dringlich. Adobe wird die Berechtigung so bald wie möglich ohne die geplante 48-Stunden-Ankündigung rotieren.

#### Meine Bereitstellung ist blockiert oder die Site befindet sich im Wartungsmodus. Was soll ich tun?

Eine noch laufende Bereitstellung kann eine neue Bereitstellung blockieren, und möglicherweise wird „Warten auf den Abschluss anderer Aktivitäten“ angezeigt. Überprüfen Sie das Bereitstellungsprotokoll und die aktuelle Aktivität in der Cloud-Konsole. Wenn die Aktivität nicht über die Cloud-Konsole abgebrochen werden kann, senden Sie ein Support-Ticket mit der Aktivitäts-ID und den entsprechenden Fehlerdetails. Wenn die Bereitstellung hängen bleibt oder die Umgebung eine geplante Wartung meldet, wenden Sie sich an den Support, um Anleitung zu erhalten. Da eine Bereitstellung aufgrund verschiedener Probleme möglicherweise zum Stillstand kommt, sollten Sie zur Diagnose das Bereitstellungsprotokoll und die Aktivitätsdetails verwenden, anstatt einen bestimmten Modul- oder Wartungsstatus anzunehmen.

#### Wie kann ich Cron-Aufträge deaktivieren?

Führen Sie vor Wartungsarbeiten wie der Neuindizierung Folgendes aus:

```bash
vendor/bin/ece-tools cron:disable
```

Wenn Sie fertig sind, führen Sie Folgendes aus:

```bash
vendor/bin/ece-tools cron:enable
```

Siehe [Crons-Eigenschaft](https://experienceleague.adobe.com/de/docs/commerce-on-cloud/user-guide/configure/app/properties/crons-property).

### &#x200B;11. Erhalten von Unterstützung

#### Wie kann ich einen abgeschlossenen Fall erneut öffnen?

Erwiderung innerhalb von 14 Tagen nach Abschluss der Untersuchung.

#### Wann kann ein Fall abgeschlossen werden?

Der Support kann einen Fall nach weiteren Versuchen schließen, wenn Sie nicht innerhalb der kommunizierten Frist antworten. Der Zeitpunkt hängt vom Fallkontext und den mit Ihnen vereinbarten nächsten Schritten ab. Dies ist vom automatischen Fall-Schließungsprozess getrennt. Der Zeitplan hängt vom jeweiligen Fall-Prozess ab. Gehen Sie daher nicht von einem universellen 3-Werktage-Schließungszeitgeber aus.

#### Wie erhalte ich eine Benachrichtigung über geplante Wartungsarbeiten?

Abonnieren Sie proaktive Benachrichtigungen unter [status.adobe.com](https://status.adobe.com/de-de/help/proactivesubscriptions) und wählen Sie Adobe Commerce.
