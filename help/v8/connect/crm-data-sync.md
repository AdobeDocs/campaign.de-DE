---
title: Datensynchronisierung über CRM-Connectoren
description: Daten zwischen Campaign und Ihrem CRM verwalten
feature: Salesforce Integration, Microsoft CRM Integration
version: Campaign v8, Campaign Classic v7
role: Admin
level: Beginner
exl-id: 2a7ae88e-d47f-416b-84cd-986ab9be6aef
TQID: 'https://experienceleague.adobe.com/VhceB0hYF1J8cXouqmY3wgqYLkmVoBRFBVaIwa1VNr8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: f09afca2-2160-4624-bedb-639c4f4c236f
    internal-label: Salesforce integration
  - id: dd99420f-367d-4a14-bbc4-5140615992c2
    internal-label: Microsoft CRM integration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1663'
ht-degree: 83%
---
# Daten zwischen Campaign und Ihrem CRM-System synchronisieren {#data-synchronization}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie mit dem automatischen Index Objekte aus Ihrem CRM importieren, Daten stapelweise in Ihr CRM exportieren und Fehler verarbeiten können, damit Sie schnellere Exporte durchführen und den Prozess im Fehlerfall sicher starten können.

>[!ENDSHADEBOX]

Die Datensynchronisation zwischen Adobe Campaign und Ihrem CRM wird von der Workflow-Aktivität **CRM-Connector** verwaltet.

Erstellen Sie zum Importieren der Daten aus Microsoft Dynamics in Adobe Campaign beispielsweise folgenden Workflow:

![MS Dynamics-Workflow importieren: CRM-Connector, Anreicherung, Deduplizierung und Datenaktualisierungsaktivitäten in Sequenz](assets/ms-dyn-wf.png)

Dieser Workflow importiert die Kontakte über Microsoft Dynamics, synchronisiert sie mit den in Adobe Campaign vorhandenen Daten, löscht doppelte Kontakte und aktualisiert die Adobe Campaign-Datenbank.

Die Aktivität **[!UICONTROL CRM-Connector]** muss für die Synchronisation der Daten konfiguriert werden.

Die Aktivität ![CRM-Connector wurde auf den Import aus CRM mit Microsoft Dynamics CRM-, Kontaktobjekt- und Remote-Feldern eingestellt](assets/crm-connector-ms-dyn.png)

Mit dieser Aktivität können Sie:

* Aus dem CRM-System importieren – [Weitere Informationen](#importing-from-the-crm)
* In das CRM-System exportieren – [Weitere Informationen](#exporting-to-the-crm)
* Objekte importieren, die im CRM gelöscht wurden – [Weitere Informationen](#importing-objects-deleted-in-the-crm)
* Objekte im CRM löschen – [Weitere Informationen](#deleting-objects-in-the-crm)

![CRM-Connector-Typ-Liste mit Import aus CRM, Export in CRM, Import von im CRM gelöschten Objekten und Löschung von Objekten](assets/crm-remote-op.png)

Wählen Sie zunächst das externe Konto aus, das dem CRM-System entspricht, mit dem Sie eine Synchronisation konfigurieren möchten, und anschließend das zu synchronisierende Objekt: Konto, Opportunities, Leads, Kontakte usw.

![CRM-Connector-Remote-Objektliste für Salesforce CRM mit ausgewähltem Kontakt](assets/crm-remote-obj.png)

Die Konfiguration dieser Aktivität hängt von dem auszuführenden Prozess ab. Die verschiedenen Konfigurationen werden nachfolgend beschrieben.

## Import aus dem CRM {#importing-from-the-crm}

Zum Import von CRM-Daten in Adobe Campaign ist ein Workflow nach folgendem Muster zu erstellen:

![Workflow mit einem Benutzer-CRM-Connector importieren, Select-Ordner, Benutzeraktualisierung und speichert die letzten Aktivitäten der Benutzeraktualisierung](assets/crm-wf-import.png)

1. Wählen Sie den Vorgang vom Typ **[!UICONTROL Import aus CRM]**.
1. Wählen Sie in der Dropdown-Liste **[!UICONTROL Remote-Objekt]** das zu importierende Objekt aus. Dieses Objekt entspricht einer der Tabellen, die bei der Connector-Konfiguration in Adobe Campaign erstellt wurden.
1. Geben Sie im Abschnitt **[!UICONTROL Remote-Felder]** die zu importierenden Felder an.

   Um ein Feld hinzuzufügen, klicken Sie auf die Schaltfläche **[!UICONTROL Hinzufügen]** in der Symbolleiste und anschließend auf **[!UICONTROL Ausdruck bearbeiten]**.

   Falls nötig, kann das Datenformat über die Dropdown-Liste der Spalte **[!UICONTROL Konvertierung]** geändert werden. Mögliche Konvertierungen werden im Abschnitt [Datenformat](#data-format) beschrieben.

   >[!CAUTION]
   >
   >Die Kennung des Eintrags in CRM ist notwendig für das Verknüpfen von Objekten in CRM und in Adobe Campaign. Sie wird automatisch hinzugefügt, wenn das Feld validiert wird.
   >
   >Außerdem ist das Datum der letzten CRM-seitigen Änderung erforderlich, um einen inkrementellen Datenimport zu ermöglichen.

1. Sie können die zu importierenden Daten nach Bedarf filtern. Klicken Sie dazu auf den Link **[!UICONTROL Filter bearbeiten...]**.

   Im folgenden Beispiel importiert Adobe Campaign nur Kontakte, die nach dem 1. November 2021 aktiv waren.

   ![Dialogfeld „Filter bearbeiten“ mit der Bedingung „Letzte Aktivität nach dem 12/01/2021“ für den CRM-Connector-Import](assets/crm-task-import-filter.png)

   >[!CAUTION]
   >
   >Einschränkungen in Bezug auf Datenfiltermodi werden unter [Daten filtern](#filtering-data) beschrieben.

1. Wählen Sie die Option **[!UICONTROL Automatischen Index verwenden...]** aus, um die inkrementelle Synchronisation der Objekte zwischen dem CRM-System und Adobe Campaign in Abhängigkeit vom letzten Änderungsdatum automatisch zu verwalten.

   Weitere Informationen hierzu finden Sie unter [Variablen verwalten](#variable-management).

### Variablen verwalten {#variable-management}

Aktivieren Sie die Option **[!UICONTROL Automatischer Index]**, um nur die seit dem letzten Import geänderten Objekte abzurufen.

![Dialogfeld für automatischen Index mit der Option „Automatischer Index“, Optionsname und Indexfeld „LastReferencesDate“ verwenden](assets/use-auto-index.png)

Das Datum der letzten Synchronisation wird in einer im Konfigurationsfenster angezeigten Option gespeichert. Standardmäßig ist dies: **LASTIMPORT_&lt;%=instance.internalName%>_&lt;%=activityName%>**.

>[!NOTE]
>
>Dieser Hinweis gilt nur für die generische Aktivität **[!UICONTROL CRM-Connector]**. Für andere CRM-Aktivitäten erfolgt der Prozess automatisch.
>
>Diese Option muss manuell unter **[!UICONTROL Administration]** > **[!UICONTROL Plattform]** > **[!UICONTROL Optionen]** erstellt und ausgefüllt werden. Es muss sich um eine Textoption handeln, deren Wert dem folgenden Format entspricht: **`yyyy/MM/dd hh:mm:ss`**.
> 
>Diese Option muss bei jedem weiteren Import manuell aktualisiert werden.

Sie können jedoch auch ein anderes CRM-Remote-Feld angeben, um die letzten Änderungen zu identifizieren.

Unten stehende Felder kommen (in der angegebenen Reihenfolge) zur Anwendung:

* Bei Microsoft Dynamics: **modifiedon**,
* Bei Salesforce.com: **LastModifiedDate**, **SystemModstamp**.

Durch die Aktivierung der Option **[!UICONTROL Automatischer Index]** werden drei Variablen generiert, die im Synchronisierungs-Workflow über eine Aktivität des Typs **[!UICONTROL JavaScript-Code]** verwendet werden können. Diese Aktivitäten sind:

* **vars.crmOptionName**: Name der Option, die das Datum des letzten Imports enthält.
* **vars.crmStartImport**: Startdatum (einschließlich) des letzten Datenimports.
* **vars.crmEndDate**: Enddatum (ausschließlich) des letzten Datenimports.

  >[!NOTE]
  >
  >Diese Daten werden im folgenden Format angezeigt: **`yyyy/MM/dd hh:mm:ss`**.

### Daten filtern {#filtering-data}

Um eine effiziente Funktionsweise mit den diversen CRM-Systemen sicherzustellen, sind bei der Filtererstellung folgende Regeln zu beachten:

* Jedes Filterniveau darf nur einen Operatortyp verwenden.
* Der AND-NOT-Operator wird nicht unterstützt.
* Vergleiche dürfen nur Null-Werte (des Typs „ist leer“/„ist nicht leer“) oder Zahlen betreffen. Das bedeutet, dass der Wert (rechte Spalte) bewertet wird und das Ergebnis dieser Bewertung eine Zahl sein muss. Vergleiche vom Typ „JOIN“ werden also nicht unterstützt.
* Der in der rechten Spalte angegebene Wert wird in JavaScript ausgewertet.
* Vergleiche vom Typ JOIN werden nicht unterstützt.
* Der Ausdruck in der linken Spalte muss ein Feld sein. Er darf keine Kombination aus mehreren Ausdrücken, eine Zahl usw. sein.

### Sortierreihenfolge {#order-by}

In Microsoft Dynamics und Salesforce.com haben Sie die Möglichkeit, die zu importierenden Remote-Felder auf- oder absteigend zu sortieren.

Klicken Sie hierfür auf **[!UICONTROL Sortierreihenfolge]** und fügen Sie die Spalten zur Liste hinzu.

Die Spaltenreihenfolge der Liste zeigt die Sortierreihenfolge an:

![Sortieren nach Dialog, sortiert nach Ebene__c in absteigender Reihenfolge und dann nach MailingCity](assets/crm-import-order.png)

### Datensatz-Identifizierung {#record-identification}

Statt im CRM-System enthaltene (und u. U. gefilterte) Elemente direkt zu importieren, können Sie eine zuvor im Workflow berechnete Population verwenden.

Kreuzen Sie hierfür die Option **[!UICONTROL Die zuvor berechnete Population verwenden]** an und geben Sie das die Remote-Kennung enthaltende Feld an.

Wählen Sie anschließend die aus der Eingangspopulation zu importierenden Felder wie in unten stehendem Beispiel aus:

![CRM-Connector mit Verwendet die zuvor berechnete Population und die ausgewählten Remote-Felder AccountId und Id](assets/use-population-calc-upstream.png)

## Export in das CRM {#exporting-to-the-crm}

Exportieren Sie Adobe Campaign-Daten in Ihr CRM-System, um die gesamten Inhalte in Ihre CRM-Datenbank zu kopieren.

Um Daten in Ihr CRM zu exportieren, erstellen Sie den folgenden Workflow-Typ:

![CRM-Export-Workflow: Planung, Abfrage zu zu exportierenden Leads, Export des Lead-MScrm-Connectors und Aktualisierung der Leads](assets/crm-export-diagram.png)

1. Wählen Sie den Vorgang vom Typ **[!UICONTROL Export in das CRM]**.
1. Gehen Sie zur Dropdown-Liste **[!UICONTROL Remote-Objekt]** und wählen Sie das zu exportierende Objekt aus. Dieses Objekt entspricht einer der Tabellen, die bei der Connector-Konfiguration in Adobe Campaign erstellt wurden.

   >[!CAUTION]
   >
   >Die Exportfunktion der Aktivität **[!UICONTROL CRM-Connector]** kann Felder auf der CRM-Seite einfügen oder aktualisieren. Um Feldaktualisierungen im CRM zu aktivieren, müssen Sie den Primärschlüssel der Remote-Tabelle angeben. Wenn der Schlüssel fehlt, werden Daten eingefügt, anstatt dass sie aktualisiert werden.

1. Wenn Sie schnellere Exporte durchführen müssen, markieren Sie die Option **[!UICONTROL In Batches exportieren]**.

   Der ![CRM-Connector wurde auf „In CRM exportieren“ gesetzt, wobei die Option „In Batches exportieren“ ausgewählt wurde](assets/crm-export-batch.png)

1. Klicken Sie im Abschnitt **[!UICONTROL Mapping]** auf **[!UICONTROL Neu]**, um die zu exportierenden Felder und ihre Zuordnung im CRM anzugeben.

   Um ein Feld hinzuzufügen, klicken Sie auf die Schaltfläche **[!UICONTROL Hinzufügen]** in der Symbolleiste und anschließend auf **[!UICONTROL Ausdruck bearbeiten]**.

   >[!NOTE]
   >
   >Wenn für ein Feld keine Übereinstimmung definiert ist, können die Werte nicht aktualisiert werden: sie werden direkt in das CRM-System eingefügt.

   Falls nötig, kann das Datenformat über die Dropdown-Liste der Spalte **[!UICONTROL Konvertierung]** geändert werden. Mögliche Konvertierungen werden im Abschnitt [Datenformat](#data-format) beschrieben.

   >[!NOTE]
   >
   >Die Liste der zu exportierenden Einträge und das Ergebnis des Exports werden in einer temporären Datei gespeichert, auf die zugegriffen werden kann, bis der Workflow abgeschlossen oder neu gestartet wurde. Auf diese Weise können Sie den Prozess sicher starten, sollte ein Fehler vorliegen.

## Ergänzende Konfigurationen {#additional-configurations}

### Datenformat {#data-format}

Es besteht die Möglichkeit, das Datenformat beim Import aus dem oder beim Export in das CRM-System direkt zu konvertieren.

Wählen Sie hierzu in der entsprechenden Spalte die anzuwendende Konvertierung aus.

![Remote-Feld CreatedDate mit der Konvertierungsliste: Standard, Nur Datum, Ohne Zeitversatz, Kopieren/Einfügen](assets/crm-task-import.png)

Im Modus **[!UICONTROL Standard]** wird eine automatische Datenkonvertierung durchgeführt, die in den meisten Fällen einem Kopieren und Einfügen der Daten entspricht. Die Zeitzonenverwaltung wird jedoch angewendet.

Darüber hinaus sind folgende Konvertierungen möglich:

* **[!UICONTROL Nur Datum]**: löscht Felder vom Typ Datum+Uhrzeit.
* **[!UICONTROL Ohne Zeitverschiebung]**: hebt die im Standardmodus angewendete Zeitzonenverwaltung auf.
* **[!UICONTROL Kopieren/Einfügen]**: verwendet die ursprünglichen Daten als Strings weiter (keine Konvertierung).

### Fehlerverarbeitung {#error-processing}

Im Rahmen von Datenimporten oder -exporten können Sie einen spezifischen Prozess auf Fehler und Zurückweisungen anwenden. Wählen Sie dazu die Optionen **[!UICONTROL Zurückweisungen in einer Datei speichern]** und **[!UICONTROL Fehler verarbeiten]** in der Registerkarte **[!UICONTROL Verhalten]** aus.

Registerkarte ![Verhalten des CRM-Connectors mit der Option Zurückweisungen in einer Datei speichern und Fehler verarbeiten](assets/crm-export-options.png)

Mit diesen Optionen werden die entsprechenden ausgehenden Transitionen hinzugefügt.

![CRM-Connector-Aktivität in einem Workflow mit den ausgehenden Transitionen Fehler, OK, Ablehnen und Fortsetzen](assets/crm-export-transitions.png)

Fügen Sie dann die relevanten Aktivitäten ein, um Daten zu verarbeiten. Fügen Sie beispielsweise die Aktivität **Warten** ein und erstellen Sie einen Zeitplan für weitere Versuche aufgrund von Fehlern.

Die ausgehende Transition **[!UICONTROL Zurückweisung]** verleiht Ihnen Zugang zum Ausgabeschema, welches die Spalten für Fehlermeldungen und -Codes und enthält. Bei Salesforce.com lautet die Spalte **errorSymbol** (Fehlersymbol, unterscheidet sich vom Fehler-Code), **errorMessage** (Beschreibung des Fehlerkontexts).

## Import der im CRM gelöschten Objekte {#importing-objects-deleted-in-the-crm}

Sie können im CRM-System gelöschte Objekte in Adobe Campaign importieren.

1. Wählen Sie den Vorgang vom Typ **[!UICONTROL Import der im CRM gelöschten Objekte]** aus.
1. Gehen Sie zur Dropdown-Liste **[!UICONTROL Remote-Objekt]** und wählen Sie das vom Prozess betroffene Objekt aus. Dieses Objekt entspricht einer der Tabellen, die bei der Connector-Konfiguration in Adobe Campaign erstellt wurden.
1. Geben Sie den zu berücksichtigenden Löschzeitraum in den Feldern **[!UICONTROL Startdatum]** und **[!UICONTROL Enddatum]** an (Datumsangaben sind enthalten).

   >[!CAUTION]
   >
   >Der Löschzeitraum muss mit den CRM-spezifischen Einschränkungen übereinstimmen. Bei Salesforce.com können beispielsweise Elemente, die vor mehr als 30 Tagen gelöscht wurden, nicht wiederhergestellt werden.

## Löschung von Objekten im CRM {#deleting-objects-in-the-crm}

Geben Sie zur Löschung von Objekten im CRM den Primärschlüssel der zu löschenden Remote-Elemente an.

Die Registerkarte **[!UICONTROL Verhalten]** ermöglicht es, die Verarbeitung von Zurückweisungen zu aktivieren. Diese Option erzeugt eine zweite ausgehende Transition für die Aktivität **[!UICONTROL CRM-Connector]**. Mehr dazu finden Sie unter [Fehlerverarbeitung](#error-processing).
