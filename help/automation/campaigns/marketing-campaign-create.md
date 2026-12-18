---
product: campaign
title: Erstellen von Marketing-Kampagnen
description: Erfahren Sie, wie Sie Marketing-Kampagnen erstellen und ausführen.
feature: Campaigns, Cross Channel Orchestration, Programs
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 90dd2dad-1380-490e-b958-4a28a7d930ed
TQID: 'https://experienceleague.adobe.com/MWKNwVM6bS0V5jpaXEXZMuhgEHOWwBelpRBKyAnkY1I'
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
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1579'
ht-degree: 74%
---
# Erstellen von Programmen und Kampagnen{#create-programs-and-campaigns}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die Plan- und Programmhierarchie erstellen, eine Kampagne erstellen und das Kampagnen-Dashboard verwenden, damit Sie Marketing-Aktionen verwalten und koordinieren können.

>[!ENDSHADEBOX]

Komponenten für die Kampagnenorchestrierung finden Sie auf der Registerkarte **[!UICONTROL Kampagnen]**. Hier können Sie einen Überblick über die Marketing-Programme und -Kampagnen und die damit verbundenen Elemente erhalten.

Ein Marketing-Programm besteht aus Kampagnen, die aus Sendungen, Ressourcen usw. bestehen. In der Kampagne werden alle Informationen zu Sendungen, Budgets, Validierungsverantwortlichen und verknüpften Dokumenten zusammengefasst.

![Startseite von Kampagnen mit der Liste Marketing-Kampagnen, der Schaltfläche Erstellen und dem Menü Kampagnenkalender](assets/campaigns-create-from-home.png)

![Wiedergabesymbol für das Video über Programme und Kampagnen](assets/do-not-localize/how-to-video.png) [Entdecken Sie Programme und Kampagnen im Video](#video)

## Arbeiten mit Programmen und Plänen{#work-with-plan-and-program}

### Erstellen der Plan- und Programmhierarchie {#create-plan-and-program}

Jede Kampagne gehört zu einem Programm, das wiederum zu einem Plan gehört. Der Zugriff auf Pläne, Programme und Kampagnen erfolgt über das Menü **[!UICONTROL Kampagnenkalender]** im Tab **Kampagnen**.

Bevor Sie mit der Erstellung Ihrer Kampagnen und Sendungen beginnen, konfigurieren Sie Ihre Ordnerhierarchie für Marketing-Pläne und -Programme.

1. Klicken Sie auf das **Explorer-** Symbol auf der Startseite.
1. Klicken Sie mit der rechten Maustaste auf den Ordner, in dem Sie Ihren Plan erstellen möchten.
1. Wählen Sie **Ordner hinzufügen > Kampagnenverwaltung > Plan** aus.

   ![Menü „Neuen Ordner hinzufügen“ im Explorer, mit ausgewähltem Kampagnenverwaltung > Plan](assets/create-new-plan-folder.png)

1. Benennen Sie den Plan.
1. Klicken Sie mit der rechten Maustaste auf den neu erstellen Plan und wählen Sie **Eigenschaften...**.
1. Passen Sie im Tab **Allgemein** die Option **Interner Name** an, um bei Package-Exporten Duplikate zu vermeiden.

   ![Dialogfeld „Ordnereigenschaften“, Registerkarte „Allgemein“, mit den Feldern „Bezeichnung“ und „Interner Name“ sowie der Schaltfläche „Speichern“](assets/plan-properties.png)

1. Klicken Sie auf **Speichern**.
1. Klicken Sie mit der rechten Maustaste auf den neu erstellen Plan und wählen Sie **Programm-Ordner hinzufügen**.

   ![Rechtsklick auf das Menü im Planungsordner mit ausgewähltem „Neuen Programmordner erstellen“](assets/program-folder.png)

1. Wiederholen Sie die obigen Schritte, um Ihren neuen Programmordner und seinen internen Namen umzubenennen.


### Konfigurieren eines Programms {#edit-a-program}

Zur Konfiguration und Bearbeitung eines Programms stehen die folgenden Registerkarten zur Verfügung:

* In der Registerkarte **Planung** können Sie den Programmkalender nach Monat, Woche oder Tag anzeigen lassen, indem Sie auf den jeweiligen Tab klicken. Auf dieser Seite können Sie eine Kampagne, ein Programm oder eine Aufgabe erstellen. [Weitere Informationen](#campaign-calendar)

* Über die Registerkarte **Bearbeiten** kann das Programm konfiguriert und verändert werden (Name, Start- und Enddatum, Budget, verknüpfte Dokumente usw.).

  ![Registerkarte „Programmbearbeitung“ mit Titel, internem Namen, Zeitplandaten, zugehörigem Budget und Zielen](assets/new-program-edit-tab.png)

## Arbeiten mit Kampagnen{#work-with-campaigns}

### Erstellen einer Kampagne {#create-a-campaign}

Sie können eine Kampagne über die Kampagnenliste erstellen. Um diese Ansicht anzuzeigen, wählen Sie das Menü **[!UICONTROL Kampagnen]** im **[!UICONTROL Kampagnen]**-Dashboard und klicken Sie auf **[!UICONTROL Erstellen]**.

Im Feld **[!UICONTROL Programm]** können Sie das Programm auswählen, dem die Kampagne zugeordnet werden soll. Diese Informationen sind obligatorisch.

![Dialogfeld für neue Marketing-Kampagne mit den Feldern „Vorlage“, „Titel“ und „Programm“ sowie der Schaltfläche „OK“](assets/new-campaign-settings.png)

Kampagnen können auch über den Kampagnen- oder Programmkalender erstellt werden. [Weitere Informationen](#campaign-calendar)

Wählen Sie im Fenster zur Kampagnenerstellung die Kampagnenvorlage aus und fügen Sie einen Namen und eine Beschreibung der Kampagne hinzu. Sie können auch das Anfangs- und Enddatum der Kampagne angeben.

Klicken Sie auf **[!UICONTROL OK]**, um die Kampagne zu erstellen. Sie wird zum Programmkalender und zur Kampagnenliste hinzugefügt.

Sie können anschließend die soeben erstellte Kampagne bearbeiten und ihre Parameter festlegen. Um diese Kampagne zu öffnen und zu konfigurieren, haben Sie folgende Möglichkeiten:

1. Über den Kampagnenkalender können Sie die gewünschte Kampagne auswählen und auf den Link **[!UICONTROL Öffnen]** klicken.
1. Durchsuchen Sie die Registerkarte **[!UICONTROL Zeitplan]** des Programms, wählen Sie die Kampagne aus und öffnen Sie sie.
1. Durchsuchen Sie die Kampagnenliste und klicken Sie auf den Namen der zu bearbeitenden Kampagne.

Mit all diesen Aktionen gelangen Sie jeweils zum Kampagnen-Dashboard.

![Kampagnen-Dashboard mit dem Menü „Validierung“ für einen Versand, der die Validierung von Inhalten und die Validierung der Zielgruppe anbietet](assets/campaigns-dashboard-approve.png)

In den folgenden Abschnitten erfahren Sie, wie Sie Ihre Kampagne konfigurieren:

* [Hinzufügen von Sendungen](marketing-campaign-deliveries.md)
* [Verwalten von Assets und Dokumenten](marketing-campaign-assets.md)
* [Erstellen der Zielgruppe](marketing-campaign-target.md)
* [Einrichten des Validierungsprozesses](marketing-campaign-approval.md)
* [Verwalten von Lagern und Budgets](providers-stocks-and-budgets.md)


### Bearbeiten von Kampagneneinstellungen {#campaign-settings}

Kampagnen werden über Kampagnenvorlagen erstellt. Sie können wiederverwendbare Vorlagen verwenden, in denen einige Optionen ausgewählt werden können und andere Einstellungen bereits gespeichert sind.

Für jede Kampagne stehen folgende Funktionen zur Verfügung:

* Referenzdokumente und -ressourcen: Sie können die Kampagne mit Dokumenten verknüpfen (Kurzbeschreibung, Bericht, Bilder etc.). Alle Dokumentenformate werden unterstützt. [Weitere Informationen](marketing-campaign-deliveries.md).
* Kosten definieren: Adobe Campaign ermöglicht es, für jede Kampagne Kosteneinträge und Kostenberechnungsstrukturen zu definieren, die bei der Erstellung der Marketing-Kampagne verwendet werden können. Beispiel: Druckkosten, Inanspruchnahme eines externen Dienstleisters, Raummiete usw. [Weitere Informationen](providers-stocks-and-budgets.md#define-cost-categories).
* Definieren von Zielen: Sie können quantifizierbare Ziele für eine Kampagne definieren, z. B. die Anzahl der Abonnenten, das Geschäftsvolumen usw. Diese Informationen werden später in Kampagnenberichten verwendet.
* Verwalten Sie Testadressen und Kontrollgruppen. [Weitere Informationen](marketing-campaign-deliveries.md).
* Validierungsverwaltung: Sie können die zu validierenden Abwandlungen sowie bei Bedarf validierungsverantwortliche Benutzer oder Benutzergruppen auswählen. [Weitere Informationen](marketing-campaign-approval.md#review-and-approve-deliveries).

>[!NOTE]
>
>Um auf die Kampagneneinstellungen zuzugreifen und sie zu aktualisieren, navigieren Sie auf der Registerkarte **[!UICONTROL Bearbeiten]** zu **[!UICONTROL Erweiterte Kampagnenparameter...]**.

### Überwachen einer Kampagne {#monitor-a-campaign}

Für jede Kampagne werden Aufträge, Ressourcen und Sendungen in einem Dashboard zusammengefasst dargestellt. Auf dieser Benutzeroberfläche können Sie Marketing-Aktionen verwalten und koordinieren.

Mit Adobe Campaign können Sie partizipative Prozesse für die Erstellung und Validierung der unterschiedlichen Etappen Ihrer Kampagnen einrichten: Budget-, Zielgruppen- und Inhaltsvalidierung usw. Diese Orchestrierung wird unter [Einrichten und Verwalten des Genehmigungsprozesses](marketing-campaign-approval.md) beschrieben.

![Versandfenster des Kampagnen-Dashboards mit dem Menü „Validierung“, Inhalt und Zielgruppenbestimmungsstatus](assets/campaigns-dashboard-approval-tab.png)

>[!NOTE]
>
>Welche Komponenten in einer Kampagne verfügbar sind, hängt von ihrer Vorlage ab. Die Konfiguration von Kampagnenvorlagen wird unter [Erstellen und Konfigurieren von Kampagnenvorlagen](marketing-campaign-templates.md#campaign-templates) beschrieben.

Sobald die Kampagne abgeschlossen ist, können Sie über den Link **[!UICONTROL Berichte]** auf die Kampagnenberichte zugreifen.

![Registerkarte „Berichte“ im Kampagnen-Dashboard mit Kampagnenberichten wie Kampagnenausgaben und Versandzusammenfassung](assets/campaigns-reports-dashboard.png)

## Kampagnenkalender {#campaign-calendar}

Der Kampagnenkalender zeigt alle Programme, Pläne, Kampagnen und Sendungen an.

Um einen Plan, ein Programm, eine Kampagne oder einen Versand zu bearbeiten, navigieren Sie im Kalender zu dem entsprechenden Namen und verwenden Sie dann den Link **[!UICONTROL Öffnen]**. Es öffnet sich eine neue Registerkarte, die folgendermaßen aussieht:

![Kampagnenkalender mit Popup für eine Kampagne mit Link, Zeitplan und Status „Offen“](assets/campaign-calendar.png)

Sie können die im Kampagnenkalender angezeigten Informationen filtern. Klicken Sie hierzu auf den Link **[!UICONTROL Filter]** und wählen Sie die Filterkriterien aus.

![Link zum Kampagnenkalender-Filter, der die Filteroptionen für Kampagnen, Sendungen, Aufgaben und Programme erweitert](assets/campaign_planning_filter.png)

>[!NOTE]
>
>Wenn Sie nach einem Datum filtern, werden alle Kampagnen angezeigt, deren Startdatum nach dem angegebenen Datum liegt und/oder deren Enddatum vor dem angegebenen Datum liegt. Datumsangaben werden in den Kalendern rechts von jedem Feld ausgewählt.

Sie können zur Filterung der angezeigten Elemente auch das Feld **[!UICONTROL Suchen]** verwenden.

Die den Elementen zugeordneten Symbole geben Auskunft über ihren jeweiligen Status: Abgeschlossen, In Gang, In Bearbeitung usw.

Um nur bestimmte Kampagnen anzuzeigen, klicken Sie auf **[!UICONTROL Filtern]** und wählen Sie den Status der gesuchten Kampagnen aus.

![Kampagnenkalender-Filter mit der Dropdown-Liste „Aufgaben“, in der Status wie „In Bearbeitung“, „Gestartet“ und „Abgeschlossen“ aufgeführt sind](assets/calendar-filter-options.png)

Beim Durchsuchen des Kalenders können Sie auch ein Programm oder eine Kampagne erstellen.

![Registerkarte „Programmplan“ mit dem Menüangebot „Hinzufügen“, „Programm hinzufügen“ und „Kampagne hinzufügen“](assets/campaign-create-from-calendar.png)

Wenn Sie eine Kampagne über die Registerkarte **[!UICONTROL Planung]** eines Programms erstellen, wird die Kampagne dem jeweiligen Programm automatisch hinzugefügt. Das Feld **[!UICONTROL Programm]** wird in diesem Fall ausgeblendet.


## Verwenden der Web-Schnittstelle {#use-the-web-interface-}

Sie können über einen Internet-Browser auf die Bildschirme der Adobe Campaign-Client-Konsole zugreifen, um alle Kampagnen und Sendungen sowie Berichte und Informationen zu den Profilen in Ihrer Datenbank anzuzeigen. Dieser Zugriff ermöglicht keine Erstellung von Einträgen. Abhängig von den Benutzerrechten können Sie die Daten in der Datenbank anzeigen und/oder bearbeiten. Sie können beispielsweise Kampagneninhalte und Zielgruppenbestimmungen genehmigen, einen Versand neu starten oder stoppen, usw.

1. Melden Sie sich wie gewohnt über https://`<your instance>:<port>/view/home` an.
1. Über die unterschiedlichen Rubriken besteht Zugriff auf Listen und weitere Navigationselemente.

   ![Liste der Marketing-Kampagnen in der Web-Benutzeroberfläche mit dem Kampagnenstatus und dem Aktionsmenü](assets/web-access-campaigns.png)

Neben dem Navigieren durch und Ansehen von Kampagnen können Sie auch die folgenden Aufgaben ausführen:

* Überwachen von Aktivitäten in einer Instanz
* Teilnahme an Validierungsprozessen, beispielsweise an der Validierung von Versandinhalten
* Durchführen anderer Schnellaktionen, z. B. Pausieren eines Workflows
* Zugriff auf alle Reporting-Funktionen
* Teilnahme an Forumsdiskussionen

Diese Tabelle fasst die Aktionen zusammen, die Sie über einen Browser für Kampagnen durchführen können:

| Seite  | Aktion |
| --- | --- |
| Liste der Kampagnen, Sendungen, Angebote usw. | Löschen von Listenelementen |
| Kampagne | Abbrechen einer Kampagne |
| Versand | Inhalt und Zielgruppe des Versands validieren<br/>Versandinhalt übermitteln<br/>Versand bestätigen<br/>Versand anhalten und stoppen |
| Web-Programm | Web-Programm erstellen<br/>Bearbeiten des Programminhalts und der Eigenschaften<br/>Programminhalt als Vorlage speichern<br/>Programm veröffentlichen |
| Angebot | Inhalt und Eignung des Angebots validieren<br/>Online-Angebot deaktivieren |
| Aufgabe | Aufgabe abschließen<br/>Aufgabe abbrechen |
| Marketing-Ressourcen | Ressource validieren<br/>Ressource sperren und entsperren |
| Kampagnenkit | Kit zur Genehmigung einreichen<br/>Kit genehmigen oder ablehnen<br/>Kit abbrechen |
| Kampagnenbestellung | Erstellen einer Bestellung<br/>Annehmen oder Ablehnen einer Bestellung |
| Lager | Lagerposition löschen |
| Angebotssimulation | Simulation starten und stoppen |
| Zielgruppenbestimmungs-Workflow | Workflow starten, pausieren und stoppen |
| Bericht | Aktuelle Daten im Berichtsverlauf speichern |
| Forum | Diskussion hinzufügen<br/>Eine Nachricht in einer Diskussion beantworten<br/>Einer Diskussion folgen und das Abonnement beenden |

### Verwalten von Validierungen

Validierungen einer Zielgruppe oder des Inhalts eines Versands können über den Web-Zugriff erfolgen.

![Aktion im Versanddialogfeld in der Web-Benutzeroberfläche mit den Optionen „Akzeptieren“ und „Ablehnen“ und einem Kommentarfeld](assets/web-access-approval.png)

Sie können auch den in den Benachrichtigungsinhalten enthaltenen Link verwenden. Weitere Informationen hierzu finden Sie unter [Sendungen überprüfen und genehmigen](marketing-campaign-approval.md#review-and-approve-deliveries).


## Anleitungsvideo {#video}

In diesem Video wird erklärt, wie man einen Marketing-Plan, Programme und Kampagnen erstellt.

>[!VIDEO](https://video.tv.adobe.com/v/3426473?captions=ger&quality=12)
