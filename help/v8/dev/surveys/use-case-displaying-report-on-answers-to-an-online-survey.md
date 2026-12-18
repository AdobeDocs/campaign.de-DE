---
product: campaign
title: 'Anwendungsbeispiel: Bericht zu Antworten auf eine Online-Umfrage erstellen'
description: 'Anwendungsbeispiel: Bericht zu Antworten auf eine Online-Umfrage erstellen'
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: 6be12518-86d1-4a13-bbc2-b2ec5141b505
TQID: 'https://experienceleague.adobe.com/8JCloZIvg2WQsoFoEq6zYnDcrUOSBXCXlrkF2hY0xhc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: e739ee2b-6228-412e-878f-45de0791417d
    internal-label: Use cases
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '717'
ht-degree: 63%
---
# Anwendungsfall: Bericht zu Antworten auf eine Online-Umfrage anzeigen{#use-case-displaying-report-on-answers-to-an-online-survey}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie einen Workflow erstellen, der Umfrageantworten in einer Liste erfasst, einen Cube aus der Liste erstellen und einen Bericht mit einer Pivot-Tabelle erstellen, damit Sie die Aufschlüsselung der Antworten anzeigen können.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Für [Campaign FFDA-Bereitstellungen](../../architecture/enterprise-deployment.md) sind keine Umfragen verfügbar.



Die Antworten auf Adobe Campaign-Fragebögen können abgerufen und in dedizierten Berichten analysiert werden.

Im folgenden Beispiel möchten wir Antworten auf eine Online-Umfrage erfassen und in einer Pivot-Tabelle anzeigen.

Gehen Sie wie folgt vor:

1. Erstellung eines Workflows zum Abruf der Umfrage-Antworten und ihrer Speicherung in einer Liste.
1. Erstellung eines Cubes, der die Daten der Liste verwendet.
1. Erstellung eines Berichts mit einer Pivot-Tabelle und Anzeige der Antwortenaufschlüsselung.

Voraussetzung für die Durchführung dieses Anwendungsbeispiels sind ein Fragebogen und zu analysierende Antworten auf diesen.

>[!NOTE]
>
>Dieses Anwendungsbeispiel kann nur implementiert werden, wenn Sie die Option **Survey Manager** erworben haben. Prüfen Sie diesbezüglich Ihren Lizenzvertrag.

## Schritt 1: Erstellung des Workflows für Datenabruf und -speicherung {#step-1---creating-the-data-collection-and-storage-workflow}

Gehen Sie wie folgt vor, um die Antworten der Umfrage abzurufen:

1. Erstellen Sie einen Workflow mit der Aktivität **[!UICONTROL Umfrageantworten]**. Weitere Informationen zur Verwendung dieser Aktivität finden Sie unter [Verwenden der erfassten Daten](publish-track-and-use-collected-data.md#using-the-collected-data).
1. Öffnen Sie die Aktivität und wählen Sie die Umfrage aus, deren Antworten analysiert werden sollen.
1. Aktivieren Sie die Option **[!UICONTROL Alle Antwortdaten auswählen]**, um alle verfügbaren Informationen abzurufen.

   ![Aktivität „Umfrageantworten“ im Online-Umfrage-Workflow mit ausgewählter Umfrage und aktivierter Select-Funktion für alle Antwortdaten.](assets/reporting_usecase_1_01.png)

1. Zu extrahierende Spalten in Select (in diesem Fall alle archivierten Felder auswählen). Dies sind die Felder, die die Antworten enthalten.

   ![Dialogfeld für zusätzliche Select-Spalten zur Auswahl der archivierten Felder, die den Ausgabespalten hinzugefügt werden sollen.](assets/reporting_usecase_1_02.png)

1. Fügen Sie nach der Konfiguration des Antwortenabrufs eine Aktivität vom Typ **[!UICONTROL Listen-Update]** hinzu, um die abgerufenen Daten zu speichern.

   ![Workflow mit einer Aktivität vom Typ „Umfrageantworten“, die durch eine Ergebnisübergabe mit einer Aktivität vom Typ „Listen-Update“ verknüpft ist.](assets/reporting_usecase_1_04.png)

   Geben Sie in dieser Aktivität die zu aktualisierende Liste an und deaktivieren Sie die Option **[!UICONTROL Wenn sie existiert, Liste leeren und erneut verwenden (nicht vervollständigen)]**: Die Antworten werden so der vorhandenen Tabelle hinzugefügt. Mit dieser Option können Sie auf die Liste in einem Cube verweisen. Das mit der Liste verknüpfte Schema wird nicht bei jeder Aktualisierung neu generiert. Dadurch wird die Integrität des Cubes garantiert, der diese Liste verwendet.

   ![Dialogfeld „Listen-Update“ mit der Option „Löschen“ und „Wenn vorhanden, Liste erneut verwenden“ deaktiviert, sodass Antworten zur Liste hinzugefügt werden.](assets/reporting_usecase_1_03.png)

1. Speichern und starten Sie den Workflow, um die Konfiguration zu beenden.

   ![Workflow-Diagramm der Online-Umfrage mit mit mit der Listen-Aktualisierung verbundenen Umfrageantworten, startbereit.](assets/reporting_usecase_1_05.png)

   Die angegebene Liste wird daraufhin erstellt und mit dem Schema der Umfrageantworten ergänzt.

1. Fügen Sie eine Planung hinzu, um einen täglichen Abruf der Antworten und die Aktualisierung der Liste zu konfigurieren.

   Die Aktivitäten **[!UICONTROL Listen-Update]** und **[!UICONTROL Planung]** werden erläutert in .

## Schritt 2: Erstellung des Cubes und seiner Kennzahlen {#step-2---creating-the-cube--its-measures-and-its-indicators}

Erstellen Sie anschließend den Cube und konfigurieren Sie seine Kennzahlen: Sie werden bei der Erstellung der Indikatoren verwendet. Die Indikatoren werden später im Bericht angezeigt. Weitere Informationen zum Erstellen und Konfigurieren von Cubes finden Sie unter [Erste Schritte mit Cubes](../../reporting/gs-cubes.md).

Im vorliegenden Beispiel basiert der Cube auf den Daten der Liste, die im zuvor erstellten Workflow angereichert wird.

![Cube-Dialog Antwortet auf eine Online-Umfrage mit ausgewählter Liste „Verwenden“ und der Liste „WEB-Vertreter“ als Faktenliste.](assets/reporting_usecase_2_01.png)

Definieren Sie die im Bericht anzuzeigenden Dimensionen und Kennzahlen. Im Beispiel werden das Vertragsdatum und das Land des Antwortenden angezeigt.

![Registerkarte „Cube-Dimensionen“ mit Land und Abteilung und Registerkarte „Kennzahlen“ mit Antwort, Vertrag von 2016 und Vertrag von 2017.](assets/reporting_usecase_2_02.png)

Im **[!UICONTROL Vorschau]**-Tab können Sie die Anzeige des Berichts überprüfen.

## Schritt 3: Berichterstellung und Konfiguration der Datenanzeige in der Tabelle {#step-3---creating-the-report-and-configuring-the-data-layout-within-the-table}

Erstellen Sie anschließend einen auf dem Cube basierenden Bericht, um dessen Informationen zu nutzen.

![Erstellen einer neuen Berichtsseite mit ausgewählter Vorlage „Antworten auf Online-Umfrage-Cube“ und der Schaltfläche „Erstellen“.](assets/reporting_usecase_3_01.png)

Passen Sie die anzuzeigenden Informationen entsprechend Ihren Bedürfnissen an.

![Tabelle der Online-Umfrageberichte der Vertragszahlen von 2016 und 2017 nach Land, mit der Dimension „Land“ in den Zeilen.](assets/reporting_usecase_3_02.png)
