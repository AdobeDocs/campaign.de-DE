---
product: campaign
title: Verwenden von Aggregaten
description: Machen Sie sich mit der Verwendung von Aggregaten vertraut
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 7522f449-341e-4aef-8c1e-c49e13809c08
TQID: 'https://experienceleague.adobe.com/9ho0yPBr-YfejB9MfSSLcSFlbbUhw8vOhEKev3-NAxg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '774'
ht-degree: 86%
---
# Verwenden von Aggregaten{#using-aggregates}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie das letzte bekannte Erstellungsdatum mit einem Aggregat berechnen, es mit jedem Empfänger verknüpfen und mit einer Aufspaltungsaktivität filtern können, damit Sie automatisch die letzten zur Datenbank hinzugefügten Empfänger identifizieren können.

>[!ENDSHADEBOX]

Ziel des folgenden Anwendungsbeispiels ist es, die zuletzt zur Datenbank hinzugefügten Empfänger zu identifizieren.

Unter Verwendung des folgenden Prozesses wird das Erstellungsdatum von Empfangenden in der Datenbank mithilfe eines Aggregats mit dem letzten bekannten Datum verglichen, an dem eine Empfängerin bzw. ein Empfänger erstellt wurde. Alle am selben Tag erstellten Empfangenden werden ebenfalls ausgewählt.

Die Konfiguration eines Empfängerfilters vom Typ **Erstellungsdatum = max (Erstellungsdatum)** ist mithilfe des folgenden Workflows möglich:

1. Abrufen von Datenbankempfängern mithilfe einer einfachen Abfrage. Weitere Informationen zu diesem Schritt finden Sie unter [Abfragen erstellen](query.md#creating-a-query).
1. Berechnung des letzten bekannten Empfängererstellungs-Datums mit der Aggregatfunktion **max (Erstellungsdatum)**.
1. Zuordnung der Empfänger zum Ergebnis des Aggregats im selben Schema.
1. Filterung der Empfänger mithilfe des Aggregats im bearbeiteten Schema.

![Workflow: Bei Empfänger- und DateMax-Abfragen wird zuerst eine Schemaaktivität bearbeiten und dann eine Aufspaltungsaktivität und ein Ende eingegeben.](assets/datamanagement_usecase_1.png)

## &#x200B;1. Schritt: Berechnung des Aggregats {#step-1--calculating-the-aggregate-result}

1. Erstellen Sie eine Abfrage. Hier ist das Ziel die Berechnung des letzten bekannten Erstellungsdatums aller Empfangenden in der Datenbank. Die Abfrage enthält daher keinen Filter.
1. Klicken Sie auf den Link **[!UICONTROL Daten hinzufügen...]**.
1. Wählen Sie in den aufeinanderfolgenden Fenstern die Optionen **[!UICONTROL Daten in Relation mit der Filterdimension]** und **[!UICONTROL Daten der Filterdimension]**.
1. Definieren Sie im Fenster **[!UICONTROL Hinzuzufügende Daten]** eine neue Spalte zur Berechnung des maximalen Werts im Feld **Erstellungsdatum** der Empfängertabelle. Verwenden Sie hierzu den Ausdruckseditor oder geben Sie direkt **max(@created)** in der **[!UICONTROL Ausdruck]**-Spalte ein. Klicken Sie dann auf **[!UICONTROL Beenden]**.

   ![Daten zum Hinzufügen eines Fensters mit der Ausgabespalte Max(Erstellungsdatum) in der Spalte Ausdruck und der Schaltfläche Beenden.](assets/datamanagement_usecase_2.png)

1. Klicken Sie auf **[!UICONTROL Zusätzliche Daten bearbeiten]** und dann auf **[!UICONTROL Erweiterte Parameter…]**. Aktivieren Sie die Option **[!UICONTROL Automatisches Hinzufügen der Primärschlüssel der Zielgruppendimension deaktivieren]**.

   Diese Option stellt sicher, dass nicht alle Empfangenden als Ergebnis angezeigt werden und dass explizit hinzugefügte Daten nicht beibehalten werden. Dies bezieht sich hier auf das letzte Datum, an dem eine Empfängerin bzw. ein Empfänger erstellt wurde.

   Lassen Sie die Option **[!UICONTROL Duplikate löschen (DISTINCT)]** angekreuzt.

## &#x200B;2. Schritt: Verknüpfung von Empfängern und Aggregat {#step-2--linking-the-recipients-and-the-aggregation-function-result}

Verwenden Sie die Schema-Bearbeitung, um die auf Empfänger bezogene Abfrage mit der zur Berechnung eines Aggregats dienenden Abfrage zu verknüpfen.

1. Wählen Sie als Hauptmenge die Abfrage bezüglich der Empfänger aus.
1. Fügen Sie im **[!UICONTROL Relationen]**-Tab eine neue Relation hinzu und konfigurieren Sie sie wie folgt:

   * Wählen Sie das temporäre Schema des Aggregats aus. Die Daten dieses Schemas werden zu den Mitgliedern der Hauptmenge hinzugefügt.
   * Aktivieren Sie die Option **[!UICONTROL Einfachen Join verwenden]**, um das Ergebnis des Aggregats zu jedem Empfänger der Hauptmenge zuzuordnen.
   * Geben Sie schließlich an, dass es sich bei der Relation um eine **[!UICONTROL 1:1-Relation]** handelt.

   ![Relationsdefinition mit temporärem Schema DateMax, Verwendung eines einfachen Joins und Typ 11 des ausgewählten einfachen Links.](assets/datamanagement_usecase_3.png)

Auf diese Weise wird das Ergebnis des Aggregats mit jedem einzelnen der Empfänger verknüpft.

## &#x200B;3. Schritt: Filterung der Empfänger mithilfe des Aggregats {#step-3--filtering-recipients-using-the-aggregate-}

Sobald die Relation hergestellt wurde, bilden das Aggregatergebnis und die Empfangenden einen Teil desselben temporären Schemas. Dadurch ist es möglich, einen Filter zum Vergleichen des Erstellungsdatums der Empfangenden und des letzten bekannten Erstellungsdatums (dargestellt durch die Aggregatsfunktion) auf das Schema anzuwenden. Dieser Filter wird mithilfe einer Aufspaltungsaktivität angewendet.

1. Wählen Sie im **[!UICONTROL Allgemein]**-Tab **Empfänger** als Zielgruppendimension und **Schema-Bearbeitung** als Filterdimension aus (um das Schema der eingehenden Transition zu filtern).
1. Gehen Sie in den **[!UICONTROL Teilmengen]**-Tab, kreuzen Sie die Option **[!UICONTROL Filterbedingung für die Eingangspopulation hinzufügen]** an und klicken Sie auf **[!UICONTROL Bearbeiten...]**.
1. Setzen Sie im Ausdruckseditor das Erstellungsdatum der Empfänger mit dem vom Aggregat berechneten Datum gleich.

   Die Datumsfelder in der Datenbank werden in der Regel auf die Millisekunde genau gespeichert. Die Datumsangaben müssen daher auf den ganzen Tag ausgedehnt werden, um nicht nur die Empfangenden abzurufen, die in derselben Millisekunde erstellt wurden.

   Im Ausdruckseditor steht hierzu die Funktion **ToDate** zur Verfügung, die Datumsangaben mit Uhrzeit in einfache Daten konvertiert.

   Folgende Ausdrücke sind also für die Bedingung erforderlich:

   * **[!UICONTROL Ausdruck]**: `toDate([target/@created])`.
   * **[!UICONTROL Wert`toDate([datemax/expr####])`]**, wobei expr#### dem in der Aggregatabfrage definierten Aggregat entspricht.

   ![Filter des Zielelements: ToDate-Ziel/@created ist gleich DateOnly(Max.(Erstellungsdatum).](assets/datamanagement_usecase_4.png)

Das Ergebnis der Aufspaltung entspricht somit den am selben Tag wie die letzte bekannte Erstellung erstellten Empfängern.

Sie haben die Möglichkeit, im Anschluss weitere Aktivitäten wie beispielsweise ein Listen-Update oder einen Versand im Workflow-Diagramm zu platzieren.
