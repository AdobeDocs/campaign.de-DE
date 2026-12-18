---
title: Arbeiten mit Campaign und externen Datenbanken (FDA)
description: Erfahren Sie, wie Sie mit Campaign und externen Datenbanken arbeiten
feature: Federated Data Access
role: Admin
level: Beginner
exl-id: 0259b3bd-9dc2-44f9-a426-c4af46b00a4e
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/lM7a0NhOPSZsHW4X60S3-TTlnnuTMb1Ip30uRpBctEQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: ee3dfd63-9a21-4961-9f24-ea3385284a21
    internal-label: Federated Data Access
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 84%
---
# Federated Data Access (FDA){#gs-fda}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Campaign mit externen Datenbanken mit dem FDA-Connector verbinden, Best Practices und Einschränkungen anwenden und externe Daten in Workflows verwenden, ohne die Daten in Ihrer Campaign Cloud-Datenbank zu beeinflussen.

>[!ENDSHADEBOX]

Verwenden Sie den FDA-Connector (Federated Data Access), um Campaign mit einer oder mehreren **externen Datenbanken** zu verbinden und darin gespeicherte Informationen zu verarbeiten, ohne die Daten in Ihrer Campaign Cloud-Datenbank zu beeinflussen. Sie können dann auf externe Daten zugreifen, ohne die Struktur der Adobe Campaign-Daten zu verändern.

>[!NOTE]
>
>* Kompatible Datenbanken für Federated Data Access sind in der [Kompatibilitätsmatrix](../start/compatibility-matrix.md) aufgeführt.
>
>* Im Kontext einer [Enterprise (FFDA)-Bereitstellung](../../v8/architecture/enterprise-deployment.md) ist ein spezielles externes Konto verfügbar, über das die Kommunikation zwischen der lokalen Campaign-Datenbank und der Snowflake-Cloud-Datenbank verwaltet werden kann. Dieses externe Konto wird von Adobe für Sie eingerichtet und **darf nicht** geändert werden.
>
>* Benutzende von Managed Cloud Services können [Adobe kontaktieren](../start/campaign-faq-comprehensive.md#support), um ihre externe(n) Datenbank(en) mit Campaign zu verbinden.


## Best Practices und Einschränkungen

Die FDA-Option unterliegt den Einschränkungen des von Ihnen verwendeten Drittanbieter-Datenbanksystems.

Beachten Sie außerdem die folgenden Einschränkungen und Best Practices:

* Die FDA-Option wird zur Bearbeitung der Daten in externen Datenbanken im Batch-Modus in Workflows verwendet. Um Performance-Probleme zu vermeiden, wird nicht empfohlen, das FDA-Modul im Kontext von Einzeloperationen zu verwenden, etwa Personalisierung, Interaktion oder Echtzeit-Messaging.

* Vermeiden Sie die Vorgänge, die sowohl die Adobe Campaign als auch die externe Datenbank verwenden müssen, so weit wie möglich. Dazu haben Sie folgende Möglichkeiten:

  * Exportieren Sie die Adobe Campaign-Datenbank in die externe Datenbank und führen Sie die Aktionen nur in der externen Datenbank aus. Importieren Sie danach die Ergebnisse wieder in Adobe Campaign.

  * Rufen Sie die Daten aus der externen Adobe Campaign-Datenbank ab und führen Sie die Aktionen lokal durch.

  Wenn Sie Ihre Sendungen mithilfe von Daten aus der externen Datenbank personalisieren möchten, sammeln Sie die Daten zur Verwendung in einem Workflow, um sie in einer temporären Tabelle zur Verfügung zu stellen. Verwenden Sie dann die Daten aus der temporären Tabelle, um Ihren Versand zu personalisieren. Bereiten Sie die Personalisierung von Nachrichten in einem speziellen Workflow vor, indem Sie die Option **[!UICONTROL Personalisierungsdaten mit einem Workflow vorbereiten]** verwenden, die auf der Registerkarte **[!UICONTROL Analyse]** der Versandeigenschaften verfügbar ist. Diese Option ermöglicht es, im Zuge der Versandanalyse automatisch einen Workflow zu erstellen und auszuführen, welcher alle auf eine Zielgruppe bezogenen Daten in einer temporären Tabelle speichert (insbesondere Daten aus verknüpften Tabellen einer externen Datenbank).

  >[!CAUTION]
  >
  >Diese Option verbessert die Leistung beim Ausführen des Personalisierungsschritts erheblich.


## Verwenden von externen Daten in einem Workflow

Campaign verfügt über mehrere Workflow-Aktivitäten, die Sie für die Interaktion mit Daten in Ihrer/Ihren externen Datenbank(en) verwenden können:

* **Filter für externe Daten** – Verwenden Sie die Aktivität **[!UICONTROL Abfrage]**, um externe Daten hinzuzufügen und sie in den definierten Filterkonfigurationen zu verwenden.

* **Erstellen von Teilmengen** - Verwenden Sie die Aktivität **[!UICONTROL Aufspaltung]**, um Teilmengen zu erstellen. Sie können externe Daten verwenden, um die zu verwendenden Filterkriterien zu definieren.

* **Externe Datenbank laden** – Verwenden Sie die externen Daten in der Aktivität **[!UICONTROL Laden (DBMS)]**.

* **Informationen und Links hinzufügen** – Verwenden Sie die Aktivität **[!UICONTROL Anreicherung]**, um der Arbeitstabelle des Workflows zusätzliche Daten und einer externen Tabelle Links hinzuzufügen. In diesem Kontext können Daten aus einer externen Datenbank verwendet werden.

Sie können aus allen oben aufgeführten Workflow-Aktivitäten auch direkt eine Verbindung zu einer externen Datenbank für eine temporäre Verwendung definieren. In diesem Fall handelt es sich um eine lokale externe Datenbank, die nur innerhalb des aktuellen Workflows verwendet werden kann.

>[!CAUTION]
>
>Diese Art der Konfiguration darf nur vorübergehend verwendet werden, um Daten zu erfassen. Die Konfiguration externer Konten sollte für jede andere Verwendung bevorzugt werden.

Beispielsweise können Sie in der Aktivität **[!UICONTROL Abfrage]** eine temporäre Verbindung zu einer externen Datenbank wie folgt definieren:

1. Öffnen Sie die Aktivität und klicken Sie auf **[!UICONTROL Daten hinzufügen...]**
1. Wählen Sie die Option **[!UICONTROL Externe Daten]** aus.
1. Wählen Sie die Option **[!UICONTROL Datenquelle lokal definieren]**
1. Select : Die Zieldatenbank-Engine in der Dropdown-Liste. Geben Sie den Namen des Servers und die Authentifizierungsparameter an. Geben Sie auch den Namen der externen Datenbank an.
1. Wählen Sie die Tabelle aus, in der die Daten gespeichert sind. Sie können den Namen der Tabelle direkt in das entsprechende Feld eingeben oder auf das Bearbeiten-Symbol klicken, um eine Liste mit Datenbanktabellen zu öffnen.
1. Klicken Sie auf die Schaltfläche **[!UICONTROL Hinzufügen]**, um ein oder mehrere Abstimmungsfelder zwischen den Daten der externen Datenbank und den Daten in der Adobe Campaign-Datenbank zu definieren. Über die Symbole **[!UICONTROL Ausdruck bearbeiten]** der Option **[!UICONTROL Remote-Feld]** und **[!UICONTROL Lokales Feld]** erhalten Sie Zugriff auf die Liste mit den Feldern einer jeden Tabelle.
1. Spezifizieren Sie nötigenfalls eine Filterbedingung und den Datensortierungsmodus.
1. Wählen Sie zusätzlich in der externen Datenbank zu sammelnden Daten aus. Doppelklicken Sie dazu auf die Felder, die Sie hinzufügen möchten, um sie in den **[!UICONTROL Ausgabespalten]** anzuzeigen.
1. Klicken Sie zur Bestätigung der Konfiguration auf **[!UICONTROL Beenden]**.
