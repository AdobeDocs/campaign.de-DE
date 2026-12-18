---
product: campaign
title: Erstellen wiederkehrender und periodischer Kampagnen
description: Erfahren Sie, wie Sie wiederkehrende und periodische Kampagnen erstellen und ausführen
feature: Campaigns, Cross Channel Orchestration, Programs
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 68c5b903-5043-4e74-b3f6-90a7f2fb3b9a
TQID: 'https://experienceleague.adobe.com/KvqJgnEmIVPmL4K5bSC2t02SQoZ1xskNzrgTTeESnVA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: 6641bfdc-d19c-56e4-9045-0f6d06e8a43b
    internal-label: Programs
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '969'
ht-degree: 82%
---
# Wiederkehrende und periodische Kampagnen {#recurring-and-periodic-campaigns}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Vorlage für wiederkehrende Kampagnen erstellen, die wiederkehrende Kampagne erstellen und eine periodische Kampagne erstellen, damit Workflows und Kampagneninstanzen automatisch auf Basis eines Zeitplans erstellt werden können.

>[!ENDSHADEBOX]

Eine **wiederkehrende Kampagne** ist eine auf einer bestimmten Vorlage basierende Kampagne, deren Workflows so konfiguriert sind, dass sie entsprechend einem verknüpften Zeitplan ausgeführt werden. Die Zielgruppenbestimmung wird bei jeder Ausführung dupliziert und die verschiedenen Prozesse und Zielpopulationen werden nachverfolgt.  Nach der Konfiguration erstellen wiederkehrende Kampagnen automatisch einen neuen Workflow (durch Duplizieren der Workflow-Vorlage) und führen ihn aus. Wenn Sie beispielsweise monatliche Erinnerungen an ein Zielgruppen-Segment senden möchten, konfigurieren Sie eine wiederkehrende Kampagne so, dass zu Beginn jedes Jahres zwölf Workflows erstellt werden, einer pro Monat. [Weitere Informationen](#create-a-recurring-campaign)

Eine **periodische Kampagne** ist eine auf einer bestimmten Vorlage basierende Kampagne, mit der Sie Kampagneninstanzen auf der Grundlage einer Ausführungsplanung erstellen können. Kampagneninstanzen werden automatisch basierend auf einer Vorlage für periodische Kampagnen und abhängig von der in der Vorlagenplanung definierten Häufigkeit erstellt. [Weitere Informationen](#create-a-periodic-campaign)

## Erstellen einer wiederkehrenden Kampagne {#create-a-recurring-campaign}

Wiederkehrende Kampagnen werden anhand einer bestimmten Vorlage erstellt, die die auszuführende Workflow-Vorlage und die Ausführungsplanung definiert.

### Erstellen einer Vorlage für wiederkehrende Kampagnen {#create-the-campaign-template}

Gehen Sie wie folgt vor, um eine Vorlage für wiederkehrende Kampagnen zu erstellen:

1. Öffnen Sie den Campaign-Explorer und navigieren Sie zu **[!UICONTROL Ressourcen > Vorlagen > Kampagnenvorlagen]**.
1. Duplizieren Sie die integrierte Vorlage **[!UICONTROL Wiederkehrende Kampagne]**.
   ![Liste der Kampagnenvorlagen mit dem Befehl Duplizieren , der im Kontextmenü der Vorlage Wiederkehrende Kampagne ausgewählt wurde.](assets/recurring-campaign-duplicate.png)
1. Geben Sie den Titel der Vorlage sowie die Dauer der Kampagne an.
1. Legen Sie im für diesen Kampagnentyp vorgesehenen Tab **[!UICONTROL Planung]** die Zeitpunkte der wiederholten Ausführungen fest. Definieren Sie auf dieser Registerkarte die Ausführungszeitpunkte der auf dieser Vorlage basierenden Kampagnen.
   ![Registerkarte „Planung“ einer Kampagnenvorlage mit der Liste „Ausführungsplanung“ und einer Kalenderauswahl zum Festlegen eines Startdatums.](assets/recurring-campaign-schedule.png)

   Der Konfigurationsmodus der Ausführungsplanung entspricht dem Objekt **[!UICONTROL Planung]** des Workflows. [Weitere Informationen](../workflow/scheduler.md).

   >[!CAUTION]
   >
   >Die Konfiguration der Ausführungsplanung muss sorgfältig durchgeführt werden. Wiederkehrende Kampagnen duplizieren die Workflows ihrer Vorlage entsprechend dem festgelegten Zeitplan. Dieser Vorgang kann Ihre Datenbank überlasten.

1. Geben Sie u. U. einen Wert im Feld **[!UICONTROL Im Voraus erstellen für]** an, um die entsprechenden Workflows für den angegebenen Zeitraum zu erstellen.
1. Entwerfen Sie auf der Registerkarte **[!UICONTROL Zielgruppenbestimmungen und Workflows]** die Workflow-Vorlage, die in den auf dieser Vorlage basierenden Kampagnen verwendet werden soll. Dieser Workflow enthält in der Regel die Zielgruppenbestimmungsparameter sowie mindestens einen Versand.

   >[!NOTE]
   >
   >Dieser Workflow muss als Vorlage für einen wiederkehrenden Workflow gespeichert werden. Öffnen Sie hierzu die Eigenschaften des Workflows und wählen Sie die Option **[!UICONTROL Vorlage für einen wiederkehrenden Workflow]** im Tab **[!UICONTROL Ausführung]** aus.

   ![Workflow-Eigenschaften, Registerkarte „Ausführung“, mit ausgewählter Option „Vorlage für wiederkehrenden Workflow“.](assets/recurring-campaign-wf-properties.png)

### Erstellen einer wiederkehrenden Kampagne {#create-the-recurring-campaign}

Um eine wiederkehrende Kampagne zu erstellen und ihre Workflows der festgelegten Planung entsprechend auszuführen, gehen Sie wie folgt vor:

1. Erstellen Sie eine neue Kampagne basierend auf Ihrer Vorlage für eine wiederkehrende Kampagne.
1. Füllen Sie die Ausführungsplanung für den Workflow auf der Registerkarte **[!UICONTROL Zeitplan]** aus. Die Kampagnenplanung ermöglicht es, jeweils ein Datum anzugeben, an dem der Workflow automatisch erstellt oder gestartet wird.

   Für jede Zeile können die folgenden ergänzenden Optionen hinzugefügt werden:

   * Aktivieren Sie die Option **[!UICONTROL Zu validieren]**, um die Validierungsanfragen für den Versand im Workflow zu erzwingen.
   * Aktivieren Sie die Option **[!UICONTROL Zu starten]**, damit der Workflow gestartet wird, wenn das Startdatum erreicht ist.

   Das Feld **[!UICONTROL Im Voraus erstellen für]** ermöglicht es, alle Workflows für den angegebenen Zeitraum zu erstellen.

   Bei Ausführung des Workflows **[!UICONTROL Kampagnenaufträge]** werden die dedizierten Workflows entsprechend der zuvor festgelegten Kampagnenplanung erstellt. Somit wird für jedes Ausführungsdatum ein Workflow erstellt.

1. Wiederkehrende Workflows werden automatisch über die Workflow-Vorlage in der Kampagne erstellt. Sie werden im Tab **[!UICONTROL Zielbestimmungen und Workflows]** der Kampagne angezeigt.

   Registerkarte ![Zielgruppenbestimmungen und Workflows mit einer Liste des Standard-Workflows und seiner wiederkehrenden Instanzen, nummeriert #1 und #2.](assets/recurring-wf-created.png)

   Der Titel der Instanz eines wiederkehrenden Workflows setzt sich aus dem Titel seiner Vorlage sowie der Workflow-Nummer zusammen, getrennt durch eine Raute.

   Die basierend auf der Planung erstellten Workflows werden dieser automatisch in der Spalte **[!UICONTROL Workflow]** des Tabs **[!UICONTROL Planung]** zugeordnet.

   ![Registerkarte „Planung“ mit der Workflow-Spalte, die die erstellten Workflows mit den Zeitplanken verknüpft. Im Voraus erstellt für ist 15d.](assets/recurring-wf-schedule-executed.png)

   Jeder Workflow kann von diesem Tab aus bearbeitet werden.

   >[!NOTE]
   >
   >Das Startdatum der dem Workflow zugeordneten Planungszeile ist über eine Variable des Workflows mit der folgenden Syntax verfügbar:\
   >`$date(instance/vars/@startPlanningDate)`

## Erstellen einer periodischen Kampagne {#create-a-periodic-campaign}

Eine periodische Kampagne ist eine auf einer bestimmten Vorlage basierende Kampagne, mit der Sie Kampagneninstanzen basierend auf einer Ausführungsplanung erstellen können. Kampagneninstanzen werden automatisch basierend auf einer Vorlage für periodische Kampagnen und abhängig von der in der Vorlagenplanung definierten Häufigkeit erstellt.

### Erstellen der Kampagnenvorlage {#create-the-campaign-template-1}

1. Öffnen Sie den Campaign-Explorer und navigieren Sie zu **[!UICONTROL Ressourcen > Vorlagen > Kampagnenvorlagen]**.
1. Duplizieren Sie die integrierte Vorlage **[!UICONTROL Periodische Kampagne]**.
1. Konfigurieren Sie die Vorlage.

   >[!NOTE]
   >
   >Die Person, der die Vorlage zugewiesen wird, muss über die notwendigen Berechtigungen zur Erstellung von Kampagnen im ausgewählten Programm verfügen.

1. Erstellen Sie den mit dieser Vorlage verknüpften Workflow. Dieser Workflow wird in jeder periodischen Kampagne dupliziert, die von der Vorlage erstellt wird.

   >[!NOTE]
   >
   >Dieser Workflow ist eine Workflow-Vorlage. Sie kann nicht über die Kampagnenvorlage ausgeführt werden.

1. Gehen Sie zur Eingabe der Ausführungsplanung wie in der Vorlage für wiederkehrende Kampagnen vor: Klicken Sie auf die Schaltfläche **[!UICONTROL Hinzufügen]** und bestimmen Sie Start- und Enddatum oder ergänzen Sie die Ausführungsplanung über den entsprechenden Link.

   >[!CAUTION]
   >
   >Vorlagen für periodische Kampagnen erstellen neue Kampagnen gemäß dem oben definierten Zeitplan. Dieser muss daher sorgfältig konfiguriert werden, um eine Überlastung der Adobe Campaign-Datenbank zu verhindern.

1. Am Startdatum der Ausführung wird die entsprechende Kampagne automatisch erstellt. Es werden alle Eigenschaften der Vorlage übernommen.

   Jede Kampagne kann über die Ausführungsplanung in der Vorlage bearbeitet werden.

   Jede periodische Kampagne enthält dieselben Elemente. Nach der Erstellung wird sie als Standardkampagne verwaltet.
