---
title: Datenreplikation
description: Technische Workflows und Datenreplikation
feature: Workflows, FFDA
role: Developer
level: Intermediate
exl-id: 7b145193-d4ae-47d0-b694-398c1e35eee4
TQID: 'https://experienceleague.adobe.com/2twe2j5Hff6hTUPBos45bAKXOYP2YSVFGWyTJlvFuvI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: 702a1f63-4da5-5981-83b3-4d5b14e90420
    internal-label: FFDA
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '911'
ht-degree: 90%
---
# Datenreplikation {#wf-data-replication}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Replikationsmodi, Richtlinien und technische Workflows dazu beitragen, die lokale Campaign-Datenbank und die Cloud-Datenbank in einer Enterprise (FFDA)-Bereitstellung synchronisiert zu halten, wie Sie die Datenreplikation in Ihren Workflows erzwingen und wie Replikationswarteschlangen Leistungsprobleme reduzieren.

>[!ENDSHADEBOX]

## Funktionsprinzip

Im Kontext einer [Enterprise-Bereitstellung (FFDA)](enterprise-deployment.md) stellt die Datenreplikation sicher, dass die beiden Datenbanken, die lokale Campaign-Datenbank (PostgreSQL) und die Cloud-Datenbank ([!DNL Snowflake]), parallel betrieben werden und in Echtzeit synchronisiert bleiben.

Die Cloud-Datenbank ([!DNL Snowflake]) ist für die Verarbeitung großer Daten-Batches optimiert, z. B. für die Aktualisierung von 1 Million Adressen. Währenddessen ist die lokale Campaign-Datenbank (PostgreSQL) besser für Einzelvorgänge oder Vorgänge mit geringem Volumen geeignet, z. B. die Aktualisierung einer einzelnen Testadresse. Die Synchronisierung erfolgt automatisch und transparent im Hintergrund, sodass Daten in der lokalen Campaign-Datenbank (PostgreSQL) in Echtzeit in die Cloud-Datenbank ([!DNL Snowflake]) dupliziert werden, sodass beide Datenbanken synchronisiert bleiben. Die Datensynchronisation umfasst Schemata und Tabellen sowie Daten.

➡️ [Im Video erfahren Sie, wie die Datenreplikation funktioniert](#video)

## Replikationsmodi {#modes}

Die Datenreplikation kann je nach Anwendungsfall in verschiedenen Modi erfolgen.

* **Replikation ohne Zwischenschritte** Ermöglicht die Verarbeitung von Fällen, in denen eine Duplizierung in Echtzeit erforderlich ist. Sie beruht auf bestimmten technischen Threads, um Daten sofort für Anwendungsfälle wie die Erstellung einer Diffusion oder die Aktualisierung einer Testadresse zu replizieren.
* **Geplante Replikation** wird verwendet, wenn keine sofortige Synchronisierung erforderlich ist. Die geplante Replikation verwendet spezifische [technische Workflows](#workflows), die stündlich zur Synchronisierung von Daten ausgeführt werden, z. B. Typologieregeln.

## Replikationsrichtlinien

Replikationsrichtlinien legen fest, wie viele Daten aus einer Tabelle der lokalen Campaign-Datenbank (PostgreSQL) repliziert werden. Diese Richtlinien hängen von der Größe der Tabelle und dem spezifischen Anwendungsfall ab. Einige Tabellen erhalten inkrementelle Aktualisierungen, während andere vollständig ersetzt werden. Es gibt drei Haupttypen von Replikationsrichtlinien:

* **XS**: Diese Richtlinie wird für Tabellen mit relativ kleinen Größen verwendet. Die gesamte Tabelle wird in einem einzigen Schritt repliziert. Durch die inkrementelle Replikation wird eine wiederholte Replikation derselben Daten vermieden, indem ein Zeitstempelzeiger verwendet wird, der nur die letzten Änderungen repliziert.
* **SingleRow**: Diese Richtlinie repliziert jeweils nur eine Zeile. Sie wird in der Regel für die spontane Replikation von aktuellen Campaign-Objekten und zugehörigen Objekten verwendet.
* **SomeRows**: Diese Richtlinie wurde zum Replizieren einer begrenzten Teilmenge von Daten mithilfe von Abfragedefinitionen oder Filtern entwickelt. Sie wird für größere Tabellen verwendet, bei denen eine selektive Replikation erforderlich ist.

## Replikations-Workflows {#workflows}

Campaign v8 setzt bei der Verwaltung geplanter Datenreplikationen auf bestimmte technische Workflows. Diese technischen Workflows sind im Knoten **[!UICONTROL Administration > Produktion > Technische Workflows > Vollständige FFDA-Replikation]** von Campaign Explorer verfügbar. **Sie dürfen nicht geändert werden.**

Technische Workflows führen Prozesse oder Aufträge aus und werden auf dem Server regelmäßig geplant. Die vollständige Liste der technischen Workflows ist auf [dieser Seite](https://experienceleague.adobe.com/docs/campaign/automation/workflows/introduction/wf-type/technical-workflows.html?lang=de){target="_blank"} aufgeführt.

Folgende technische Workflows stellen sicher, dass die Datenreplikation durchgeführt wird:

| Technischer Workflow | Beschreibung |
|------|-----------|
| **[!UICONTROL Referenztabellen replizieren]** (ffdaReplicateReferenceTables) | Sorgt für die automatische Replikation von integrierten Tabellen, die in der lokalen Campaign-Datenbank (PostgreSQL) und in der Cloud-Datenbank ([!DNL Snowflake]) vorhanden sein müssen. Sie ist so geplant, dass sie Tag für Tag einmal stündlich ausgeführt wird. Wenn das Feld **lastModified** vorhanden ist, erfolgt die Replikation inkrementell, ansonsten wird die gesamte Tabelle repliziert. |
| **[!UICONTROL Staging-Daten replizieren]** (ffdaReplicateStagingData) | Repliziert Staging-Daten für einheitliche Aufrufe. Sie ist so geplant, dass sie Tag für Tag einmal stündlich ausgeführt wird. |
| **[!UICONTROL FFDA sofort bereitstellen]** (ffdaDeploy) | Sorgt für eine sofortige Bereitstellung in der Cloud-Datenbank. |
| **[!UICONTROL FFDA-Daten sofort replizieren]** (ffdaReplicate) | Repliziert die XS-Daten für ein bestimmtes externes Konto. |

Bei Bedarf können Sie die Datensynchronisation manuell starten. Klicken Sie dazu mit der rechten Maustaste auf die Aktivität **Planung** und wählen Sie **Aufgabe(n) jetzt bearbeiten**.

Zusätzlich zum integrierten technischen Workflow **Referenztabellen replizieren** können Sie die Datenreplikation in Ihren Workflows mit einer der folgenden Methoden erzwingen:

+++So erzwingen Sie die Datenreplikation

* Fügen Sie eine bestimmte Aktivität vom Typ **JavaScript-Code** mit dem folgenden Code hinzu:

  ```javascript
  nms.replicationStrategy.StartReplicateStagingData("dem:sampleTable")
  ```

  ![JavaScript-Code-Aktivität mit dem Skript nms.replicationStrategy.StartReplicateStagingData für dem:sampleTable](assets/jscode.png)

* Fügen Sie eine bestimmte Aktivität vom Typ **nlmodule** mit dem folgenden Befehl hinzu:

  ```bash
  nlserver ffdaReplicateStaging -stagingSchema -instance:acc1
  ```

  Aktivität des ![nlserver-Moduls mit dem Parameter ffdaReplicateStaging -stagingSchema -instance:acc1](assets/nlmodule.png)

+++

<br/>

>[!NOTE]
>
>Die Replikation ohne Zwischenschritte wird von bestimmten technischen Threads anstatt von Workflows verarbeitet. Die Konfiguration für diesen Modus wird in der Datei „serverConf.xml“ verwaltet. Sie können die Datei „serverConf.xml“ so konfigurieren, dass sie spezifischen Anwendungsfällen entspricht, z. B. dass XS-Tabellen inkrementell anstatt vollständig repliziert werden. Weitere Informationen erhalten Sie beim Adobe-Support.

## APIs

APIs ermöglichen die Replikation von benutzerdefinierten und vorkonfigurierten Daten aus der lokalen Campaign-Datenbank (PostgreSQL) in die Cloud-Datenbank ([!DNL Snowflake]). Mit diesen APIs können Sie vordefinierte Workflows umgehen und die Replikation für bestimmte Anforderungen anpassen, z. B. für das Replizieren benutzerdefinierter Tabellen.

Beispiel:

```javascript
var dataSource = "nms:extAccount:ffda";
var xml = xtk.builder.CopyXxlData(
    <params dataSource={dataSource} policy="xs">
        <srcSchema name="cus:recipient"/>
    </params>
);
```

## Replikationswarteschlangen

Wenn gleichzeitig große Volumen an Replikationsanfragen auftreten, kann es in der Cloud-Datenbank ([!DNL Snowflake]) zu Leistungsproblemen kommen, die durch Sperrungen auf Tabellenebene während Zusammenführungsvorgängen verursacht werden. Um dies zu vermeiden, gruppieren zentralisierte Replikations-Workflows Anfragen in Warteschlangen.

Jede Warteschlange wird von einem technischen Workflow verarbeitet, der die Replikation für eine bestimmte Tabelle verwaltet und ausstehende Anfragen als einen einzigen Zusammenführungsvorgang (MERGE) ausführt. Diese Workflows werden alle 20 Sekunden ausgelöst, um neue Replikationsanfragen zu verarbeiten:

| Technischer Workflow | Beschreibung |
|------|-----------|
| **Warteschlange &quot;nmsDelivery&quot; replizieren** (ffdaReplicateQueueDelivery) | Warteschlange für die Tabelle `nms:delivery`. |
| **Warteschlange &quot;nmsDlvExclusion&quot;** replizieren (ffdaReplicateQueueDlvExclusion) | Warteschlange für die Tabelle `nms:dlvExclusion`. |
| **Warteschlange &quot;nmsDlvMidRemoteIdRel&quot; replizieren** (ffdaReplicateQueueDlvMidRemoteIdRel) | Warteschlange für die Tabelle `nms:dlvRemoteIdRel`. |
| **Warteschlange &quot;nmsTrackingUrl&quot; replizieren** (ffdaReplicateQueueTrackingUrl)<br/>**Warteschlange &quot;nmsTrackingUrl&quot; nebenläufig replizieren** (ffdaReplicateQueueTrackingUrl_2) | Nebenläufige Warteschlangen für die Tabelle `nms:trackingUrl`, wobei zwei Workflows verwendet werden, um die Effizienz durch die Verarbeitung von Anfragen basierend auf verschiedenen Prioritäten zu verbessern. |

## Anleitungsvideo {#video}

Dieses Video stellt die wichtigsten Konzepte dazu vor, welche Datenbanken Adobe Campaign v8 verwendet, warum Daten repliziert werden, welche Daten repliziert werden und wie der Replikationsprozess funktioniert.

>[!VIDEO](https://video.tv.adobe.com/v/334460?quality=12)

Weitere Tutorials zur Client-Konsole von Campaign v8 finden Sie [hier](https://experienceleague.adobe.com/de/docs/campaign-learn/tutorials/overview).
