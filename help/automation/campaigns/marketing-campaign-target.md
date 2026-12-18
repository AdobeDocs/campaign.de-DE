---
product: campaign
title: Ziel-Zielgruppe der Marketing-Kampagne
description: Erfahren Sie, wie Sie die Zielgruppe Ihrer Marketing-Kampagnen definieren.
feature: Campaigns, Audiences
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 70a63632-f66d-40f2-806d-bde89303936a
TQID: 'https://experienceleague.adobe.com/vSbY229FQjQL7M44gjs3WgYbYwMkcts98tuVVhS1LEw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1985'
ht-degree: 78%
---
# Auswählen der Zielgruppe für Ihre Kampagnen {#marketing-campaign-deliveries}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Sendungen an eine Gruppe durchführen, die Audience in einem Kampagnen-Workflow erstellen und eine Kontrollgruppe hinzufügen, damit Sie das Empfängerverhalten nach dem Nachrichtenversand überwachen können.

>[!ENDSHADEBOX]

In einer Marketing-Kampagne können Sie für jeden Versand Folgendes definieren:

* Die Zielgruppe. Sie können Nachrichten an eine [Empfängerliste](#send-to-a-group) senden oder eine [Zielgruppe in einem Workflow](#build-the-main-target-in-a-workflow) erstellen.
* Eine Kontrollgruppe. Sie können eine [Kontrollgruppe hinzufügen](#add-a-control-group), um das Empfängerverhalten nach dem Nachrichtenversand zu überwachen.
* Testadressen: Weitere Informationen finden Sie unter [Erstellen von Testprofilen in Campaign](../../v8/audiences/test-profiles.md).

Einige dieser Informationen werden von der [Kampagnenvorlage](marketing-campaign-templates.md#campaign-templates) übernommen.

<!--
To build the delivery target, you can define filtering criteria for the recipients in the database. This recipient selection mode is presented in [this section](../../delivery/using/steps-defining-the-target-population.md).
-->

## Versand an eine Gruppe{#send-to-a-group}

Sie haben die Möglichkeit, eine Population in eine Liste zu importieren und diese Liste als Zielgruppe eines Versands zu verwenden. Gehen Sie dazu wie folgt vor:

1. Bearbeiten Sie hierzu den betreffenden Versand und klicken Sie auf den Link **[!UICONTROL An]**, um die Zielpopulation zu ändern.
1. Markieren Sie im Tab **[!UICONTROL Hauptzielgruppe]** die Option **[!UICONTROL Von der Datenbank ausgehend bestimmt]** und klicken Sie auf **[!UICONTROL Hinzufügen]**, um Empfänger auszuwählen.

   ![Select-Zieldialogfeld, Registerkarte „Hauptzielgruppe“, mit ausgewählter Option „In der Datenbank definiert“ und Link hinzufügen für die Zielpopulation](assets/select-main-target.png)

1. Wählen Sie **[!UICONTROL Empfängerliste]**.

   ![Dialogfeld &quot;Select-Zielelement“, Zieltypschritt, mit einer Empfängerliste, die in der Liste der Einschränkungsfilter ausgewählt ist](assets/target-a-list.png)


1. Klicken Sie auf **[!UICONTROL Weiter]**, um die Liste auszuwählen.

   ![Dialogfeld &quot;Select-Zielelement“, Schritt „Zielelement“, mit einer im Listenordner ausgewählten Liste](assets/select-the-list.png)

   Sie können die Zielgruppe einschränken, indem Sie neue Filterkriterien hinzufügen.

1. Klicken Sie auf **[!UICONTROL Beenden]**, wenn alle Kriterien definiert sind, und speichern Sie die Hauptzielgruppe.

## Erstellen der Zielgruppe in einem Campaign-Workflow {#build-the-main-target-in-a-workflow}

Die Hauptzielgruppe eines Versands kann auch über einen Campaign-Workflow definiert werden: Die grafische Umgebung ermöglicht die Erstellung einer Zielgruppe mithilfe von Abfragen, Tests und Operatoren wie Vereinigungen, Deduplizierungen, Aufspaltungen usw.

>[!IMPORTANT]
>
>Sie können einer Kampagne nicht mehr als 28 Workflows hinzufügen. Jenseits dieses Grenzwerts werden keine zusätzlichen Workflows mehr in der Benutzeroberfläche angezeigt und können Fehler hervorrufen.

### Erstellen eines Workflows {#create-a-targeting-workflow}

Die Zielgruppenbestimmung kann über eine Kombination von Filterbedingungen in einer grafischen Sequenz in einem Workflow erfolgen. Sie können Populationen und Unterpopulationen erstellen, die entsprechend Ihren Anforderungen angesprochen werden. Um den Workflow-Editor anzuzeigen, klicken Sie im Campaign-Dashboard auf die Registerkarte **[!UICONTROL Zielgruppenbestimmung und Workflows]**.

![Kampagnen-Dashboard mit hervorgehobener Registerkarte „Zielgruppenbestimmungen und Workflows“ neben dem Dashboard und den Registerkarten „Bearbeiten“](assets/targeting-and-wf-tab.png)

Die Zielpopulation wird über eine oder mehrere in einem Workflow platzierte Abfragen aus der Adobe Campaign-Datenbank extrahiert. Informationen zum Erstellen einer Abfrage finden Sie in [diesem Abschnitt](../workflow/query.md).

Sie können Abfragen starten und die resultierenden Populationen über Aktivitäten wie Vereinigung, Schnittmenge, Aufspaltung, Ausschluss weiter einschränken oder vergrößern.

Wählen Sie die gewünschten Aktivitäten aus den links vom Arbeitsbereich liegenden Menüs aus und reihen Sie diese aneinander, um die Zielgruppe zu erstellen.

![Registerkarte „Zielgruppenbestimmungen und Workflows“ mit einem Diagramm: Abfrage A und B, Vereinigung, Deduplizierung, Anreicherung, Aufspaltung, Sendungen](assets/campaign-wf.png)

Verbinden Sie die für die Zielgruppenerstellung erforderlichen Zielgruppenbestimmungs- und Planungsabfragen im Diagramm miteinander. Sie können die Zielgruppenbestimmung bereits während der Erstellung ausführen, um die aus der Datenbank extrahierte Population zu überprüfen.

>[!NOTE]
>
>Beispiele und Anleitungen zum Definieren von Abfragen finden Sie in [diesem Abschnitt](../workflow/query.md).

Im linken Bereich des Editors befindet sich eine Bibliothek grafischer Objekte, die Aktivitäten repräsentieren. Die erste Registerkarte enthält Aktivitäten zur Zielgruppenbestimmung und die zweite Registerkarte enthält Aktivitäten zur Flusskontrolle, die gelegentlich zur Koordinierung von Aktivitäten zur Zielgruppenbestimmung verwendet werden.

Über die Symbolleiste des Workflow-Editors besteht Zugriff auf Funktionen zur Formatierung und Ausführung des Zielgruppen-Workflows.

![Symbolleiste „Workflow-Diagramm“ mit einem Pfeil, der auf die Schaltfläche „Horizontale Ausrichtung“ oberhalb des Zielgruppendiagramms zeigt](assets/wf-diagram.png)

>[!NOTE]
>
>Die für die Erstellung des Diagramms verfügbaren Aktivitäten sowie alle Anzeige- und Layout-Funktionen werden in [diesem Abschnitt](../workflow/about-workflows.md) ausführlich beschrieben.

Sie können mehrere Zielgruppenbestimmungs-Workflows für eine einzige Kampagne erstellen. So fügen Sie einen Workflow hinzu:

1. Positionieren Sie den Mauszeiger im linken oberen Abschnitt des Workflow-Editors, machen Sie einen Rechtsklick und wählen Sie **[!UICONTROL Hinzufügen]** aus. Sie können auch die Schaltfläche **[!UICONTROL Neu]** oberhalb dieses Bereichs nutzen.

   ![Rechtsklick auf das Menü des Standard-Workflows auf der Registerkarte Zielgruppenbestimmungen und Workflows, wobei die Option Hinzufügen hervorgehoben ist](assets/add-a-wf.png)

1. Wählen Sie die Workflow-Vorlage **[!UICONTROL Neuer Workflow]** aus und benennen Sie den Workflow.
1. Klicken Sie auf **[!UICONTROL OK]**, um die Workflow-Erstellung zu bestätigen, und entwerfen Sie das Diagramm des Workflows.

### Ausführen eines Workflows {#execute-a-workflow}

Benutzer mit entsprechenden Berechtigungen können Zielgruppen-Workflows manuell über die Schaltfläche **[!UICONTROL Starten]** in der Symbolleiste ausführen.

Die Zielgruppenbestimmung kann so konfiguriert werden, dass sie entsprechend einer Planungsaktivität (Planungsassistent) oder abhängig von einem Ereignis (externes Signal, Dateiimport usw.) automatisch ausgeführt wird.

Bei Aktionen im Zusammenhang mit der Ausführung des Zielgruppenbestimmungs-Workflows (Start, Stopp, Pause usw.) handelt es sich um **asynchrone** Prozesse, d. h. der jeweilige Befehl wird gespeichert und erst dann ausgeführt, wenn ein Server verfügbar ist.

Über die Symbolleiste hingegen kann die Ausführung des Zielgruppen-Workflows unmittelbar gesteuert werden.

* Starten oder neu starten

  * Über das Symbol **[!UICONTROL Start]** können Sie den Zielgruppenbestimmungs-Workflow starten. Bei Klick auf das Symbol werden alle Aktivitäten des Zielgruppen-Workflows aktiviert, die über keine eingehende Verbindung verfügen (außer Sprünge zum Endpunkt).

    ![Workflow-Symbolleiste mit hervorgehobenem Startsymbol und angezeigter QuickInfo zu „Start“](assets/start.png)

    Der Server berücksichtigt die Anfrage, wie durch seinen Status dargestellt: **[!UICONTROL Schnellstmöglicher Start]**.

  * Sie können den Zielgruppen-Workflow über das entsprechende Symbol der Menüleiste neu starten. Dieser Befehl kann besonders dann nützlich sein, wenn das Symbol **[!UICONTROL Starten]** nicht verfügbar ist, beispielsweise wenn der Workflow gerade angehalten wird. Klicken Sie in diesem Fall auf das Symbol **[!UICONTROL Neu starten]**, um den Neustart vorzuziehen. Diese Anfrage wird daraufhin vom Server erfasst, wie am Ausführungsstatus zu erkennen ist: **[!UICONTROL Soll neu gestartet werden]**.

* Anhalten oder aussetzen

  * Über die Symbolleiste kann die Ausführung des Zielgruppen-Workflows angehalten oder ausgesetzt werden.

    Bei Klick auf das Symbol **[!UICONTROL Aussetzen]** werden laufende Prozesse **[!UICONTROL nicht]** abgebrochen, es wird jedoch bis zum Neustart keine andere Aktivität gestartet.

    ![Workflow-Symbolleiste mit hervorgehobenem Pausensymbol und angezeigter Pause-QuickInfo](assets/pause.png)

    Der Server berücksichtigt den Befehl, wie sein Status darstellt: **[!UICONTROL Soll ausgesetzt werden]**.

    Ein Zielgruppen-Workflow kann auch automatisch ausgesetzt werden, wenn die Ausführung eine bestimmte Aktivität erreicht: Klicken Sie dazu mit der rechten Maustaste auf die Aktivität, ab der der Zielgruppen-Workflow ausgesetzt werden soll, und wählen Sie **[!UICONTROL Aktivieren, aber nicht ausführen]**.

    ![Kontextmenü der Aktivität mit hervorgehobener Option „Aktivieren, aber nicht ausführen“](assets/donotexecute.png)

    Die Konfiguration wird von einem spezifischen Symbol in der Grafik repräsentiert.

    ![Workflow-Diagramm, in dem die Aktivität Deduplizierung nach der Aktivierung ein Pausensymbol anzeigt, aber nicht ausgeführt wird](assets/pause_activity.png)

    >[!NOTE]
    >
    >Diese Option erweist sich insbesondere in Entwurfs- und Testphasen einer Zielgruppenbestimmung als nützlich.

    Klicken Sie auf **[!UICONTROL Starten]**, um die Ausführung wieder aufzunehmen.

  * Klicken Sie auf das Symbol **[!UICONTROL Anhalten]**, um die Ausführung zu stoppen.

    ![Workflow-Symbolleiste mit hervorgehobenem Stopp-Symbol und angezeigter Stopp-QuickInfo](assets/stop.png)

    Der Server berücksichtigt den Befehl, wie sein Status darstellt: **[!UICONTROL Wartet auf Stopp]**.

  Ein Zielgruppen-Workflow kann auch automatisch angehalten werden, wenn die Ausführung eine bestimmte Aktivität erreicht: Klicken Sie dazu mit der rechten Maustaste auf die Aktivität, von der aus der Zielgruppen-Workflow gestoppt werden soll, und wählen Sie **[!UICONTROL Nicht aktivieren]**.

  ![Kontextmenü der Aktivität mit hervorgehobener Option „Nicht aktivieren“](assets/donotactivate.png)

  Die Konfiguration wird von einem spezifischen Symbol in der Grafik repräsentiert.

  ![Workflow-Diagramm, in dem die Aktivität „Deduplizierung“ ein rotes Verbotenes Symbol nach „Nicht aktivieren“ anzeigt](assets/unactivation.png)


  >[!NOTE]
  >
  >Diese Option erweist sich insbesondere in Entwurfs- und Testphasen einer Zielgruppenbestimmung als nützlich.

* Unbedingter Stopp

  Wählen Sie im Explorer **[!UICONTROL Administration > Betreibung > Automatisch erstellte Objekte > Kampagnen-Workflows]** aus, um auf einen beliebigen Campaign-Workflow zuzugreifen und diesen zu steuern.

  Sie können Ihren Workflow bedingungslos stoppen, indem Sie auf das Symbol **[!UICONTROL Aktionen]** und danach auf **[!UICONTROL Unbedingter Stopp]** klicken. Mit dieser Aktion wird Ihr Kampagnen-Workflow beendet.

  Menü mit ![Workflow-Aktionen mit hervorgehobener Option „Unbedingter Stopp“](assets/stop_unconditional.png)

  >[!CAUTION]
  >
  >„Unbedingter Stopp“ steht nur Admins zur Verfügung.

## Hinzufügen einer Kontrollgruppe {#add-a-control-group}

Bei der Kontrollgruppe handelt es sich um eine Population, die den Versand nicht erhält. Sie erlaubt es, Verhaltensunterschiede im Vergleich zu den Empfängern der Zielgruppe, die den Versand erhält, und somit die Auswirkungen einer Kampagne zu messen.

Die Kontrollgruppe kann aus der Hauptzielgruppe extrahiert werden und/oder aus einer speziellen Abfrage hervorgehen.

>[!CAUTION]
>
>Sie können keine Kontrollgruppen verwenden, wenn Sie die Zielgruppen-Population aus einer externen Datei laden.

### Aktivieren der Kontrollgruppe für eine Kampagne {#activate-the-control-group-for-a-campaign}

Sie können eine Kontrollgruppe auf Kampagnenebene erstellen: In letzterem Fall wird die erstellte Kontrollgruppe für alle Sendungen der betreffenden Kampagne angewandt.

1. Bearbeiten Sie die betreffende Kampagne; klicken Sie dazu auf den Tab **[!UICONTROL Bearbeiten]**.
1. Klicken Sie auf **[!UICONTROL Erweiterte Kampagnenparameter...]**.

   ![Erweiterte Einstellungen, Registerkarte „Kontrollpopulation“, mit aktivierter und bearbeiteter Kontrollgruppenkonfiguration und Link bearbeiten](assets/enable-control-group.png)

1. Wählen Sie die Option **[!UICONTROL Kontrollgruppe aktivieren und konfigurieren]**.
1. Klicken Sie auf **[!UICONTROL Bearbeiten...]**, um die Kontrollgruppe zu konfigurieren.

   ![Dialogfeld „Population kontrollieren“, Art des Limitschritts, mit ausgewählter Zufallsauswahl und der Liste der Kontrollgruppen für zusätzliche Population](assets/edit-control-group.png)

Das vollständige Verfahren wird im Abschnitt [Extrahieren der Kontrollgruppe aus der Hauptzielgruppe](#extract-the-control-group-from-the-main-target) beschrieben. Erfahren Sie mehr über Kontrollgruppen in [Verwenden Sie eine neue Population als Kontrollgruppe](#add-a-population).

### Aktivieren der Kontrollgruppe für einen Versand {#activate-the-control-group-for-a-delivery}

Sie können eine Kontrollgruppe auf Versandebene erstellen: In letzterem Fall wird die erstellte Kontrollgruppe für alle Sendungen der betreffenden Kampagne angewandt.

Die in einer Kampagne vorgenommene Konfiguration einer Kontrollgruppe gilt standardmäßig für jeden Versand dieser Kampagne. Sie können die Kontrollgruppe jedoch für einen einzelnen Versand anpassen.

>[!NOTE]
>
>Wenn Sie eine Kontrollgruppe für eine Kampagne bestimmt haben und eine andere für einen Versand dieser Kampagne konfigurieren, so wird nur die für den Versand bestimmte Kontrollgruppe angewandt.

1. Bearbeiten Sie den betreffenden Versand und klicken Sie auf den Link **[!UICONTROL An]**.
1. Klicken Sie auf die Registerkarte **[!UICONTROL Kontrollgruppe]** und wählen Sie dann **[!UICONTROL Kontrollgruppe aktivieren und konfigurieren]**.

   ![Dialogfeld &quot;Select-Ziel“, Registerkarte „Kontrollgruppe“, mit ausgewählter Option „Konfiguration der Kontrollgruppe aktivieren und bearbeiten“ und Link bearbeiten](assets/enable-control-group-for-a-delivery.png)

1. Klicken Sie auf **[!UICONTROL Bearbeiten...]**, um die Kontrollgruppe zu konfigurieren.

Das vollständige Verfahren wird im Abschnitt [Extrahieren der Kontrollgruppe aus der Hauptzielgruppe](#extract-the-control-group-from-the-main-target) beschrieben.

### Verwenden einer neuen Population als Kontrollgruppe {#add-a-population}

Sie können eine bestimmte Population für die Kontrollgruppe verwenden. Wählen Sie in diesem Fall die Liste aus, die als Kontrollgruppe im entsprechenden Feld verwendet werden soll.

Diese Population kann aus einer Empfängerliste stammen oder über eine spezifische Abfrage definiert werden.

![Dialogfeld „Kontrollpopulation“ mit hervorgehobenem Abschnitt „Zusätzliche Population“: Kontrollgruppenliste und dynamische Bedingung](assets/new-population-as-control-group.png)

>[!NOTE]
>
>Der Abfrage-Editor von Adobe Campaign wird in [Arbeiten mit dem Abfrage-Editor](../../v8/start/query-editor.md) beschrieben.

### Extrahieren der Kontrollgruppe aus der Hauptzielgruppe {#extract-the-control-group-from-the-main-target}

Sie können auch Empfangende aus der Hauptzielgruppe des Versands extrahieren. In diesem Fall werden die Empfangenden aus der Zielgruppe der von dieser Konfiguration betroffenen Versandaktionen übernommen. Diese Extraktion kann zufällig oder durch Sortieren der Empfangenden erfolgen.

![Dialogfeld „Population kontrollieren“ mit Nur die ersten Datensätze nach dem Sortieren beibehalten, ausgewählt im Abschnitt „Zielgruppenextraktion“](assets/extract-control-group-from-target.png)

Um eine Kontrollgruppe zu extrahieren, aktivieren Sie diese auf Kampagnen- oder Versandniveau und wählen Sie eine der folgenden Optionen: **[!UICONTROL Zufallsauswahl aktivieren]** oder **[!UICONTROL Die ersten, aus einer Sortierung hervorgehenden Elemente beibehalten]**.

* Verwenden Sie die Option **[!UICONTROL Zufallsauswahl aktivieren]**, um eine Zufallsauswahl auf die Empfangenden in der Hauptpopulation anzuwenden. Wenn Sie dann den Schwellenwert auf 100 setzen, besteht die Kontrollgruppe aus 100 zufällig aus der Zielpopulation ausgewählten Empfangenden. Die Auswahl der Stichprobe hängt von der Datenbank-Engine ab.
* Verwenden Sie die Option **[!UICONTROL Nur die ersten Datensätze nach dem Sortieren beibehalten]**, um eine Einschränkung auf der Grundlage einer oder mehrerer Sortierreihenfolgen zu definieren. Wenn Sie das Feld **[!UICONTROL Alter]** als Sortierkriterium wählen und dann 100 als Schwellenwert definieren, setzt sich die Kontrollgruppe aus den 100 jüngsten Empfangenden zusammen. Es könnte zum Beispiel interessant sein, eine Kontrollgruppe zu definieren, die nur Empfangende umfasst, die wenige bzw. häufige Käufe tätigen, und ihr Verhalten mit dem der kontaktierten Empfangenden zu vergleichen.

Klicken Sie auf **[!UICONTROL Weiter]**, um (bei Bedarf) die Sortierreihenfolge festzulegen und die Empfängerbegrenzung zu bestimmen.

![Schritt „Populationsbeschränkungen kontrollieren“ mit einer Größe als Prozentwert von 5,00 plus Optionen für „Feste Größe“ und „Nach Datengruppierung“](assets/limit-control-group.png)

Diese Konfiguration entspricht der Aktivität **[!UICONTROL Aufspaltung]** im Workflow, mit der Sie die Zielgruppe in Teilmengen aufteilen können. Die Kontrollgruppe ist eine dieser Teilmengen.


### Anleitungsvideo {#create-email-video}

In diesem Video wird beschrieben, wie Sie einer Kampagne eine Kontrollgruppe hinzufügen.

>[!VIDEO](https://video.tv.adobe.com/v/3446927?captions=ger&quality=12)

Weitere Anleitungsvideos zu Campaign finden Sie [hier](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=de){target="_blank"}.
