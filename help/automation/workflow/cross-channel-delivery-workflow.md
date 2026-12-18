---
product: campaign
title: Workflow für einen kanalübergreifenden Versand
description: Weitere Informationen zu Workflows für einen kanalübergreifenden Versand.
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: fb498233-4df8-4c9e-a082-3e657c6756c9
TQID: 'https://experienceleague.adobe.com/pZMIH1ybEjeTJjrkSWK9Rch79y9MDFqK0Tjzl3g7hnQ'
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
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '921'
ht-degree: 72%
---
# Workflow für einen kanalübergreifenden Versand{#cross-channel-delivery-workflow}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Audience erstellen, eine E-Mail mit einem Angebot erstellen und Empfänger nach Verhalten segmentieren, damit Sie eine E-Mail an eine Gruppe und eine SMS-Nachricht an eine andere Gruppe senden können.

>[!ENDSHADEBOX]

In diesem Anwendungsfall wird ein Beispiel eines Workflows eines Cross-Channel-Versands beschrieben. Das allgemeine Konzept von Cross-Channel-Sendungen wird in [diesem Abschnitt](cross-channel-deliveries.md) erläutert.

Das Ziel besteht darin, aus den Empfängern der Datenbank eine Zielgruppe auszuwählen und diese in gesonderte Gruppen zu unterteilen, um der einen Gruppe eine E-Mail und der anderen Gruppe eine SMS zukommen zu lassen.

Die Umsetzung des Anwendungsbeispiels gliedert sich in folgende Schritte:

1. Erstellen der Aktivität **[!UICONTROL Abfrage]**, um eine Zielgruppe auszuwählen.
1. Erstellen der Aktivität **[!UICONTROL E-Mail-Versand]**, wobei die Nachricht einen Link zu einem Angebot enthalten soll.
1. Verwenden der Aktivität **[!UICONTROL Aufspaltung]**, um:

   * Den Empfängern, die die erste E-Mail nicht geöffnet haben, eine weitere zu senden.
   * Den Empfängern, die die E-Mail geöffnet, aber nicht auf den Link zum Angebot geklickt haben, eine SMS zu senden.
   * Die Empfänger, die die E-Mail geöffnet und den Link angeklickt haben, zur Datenbank hinzuzufügen.

![Workflow aus einer Gold-Mitgliederabfrage und E-Mail über Warten und Aufspaltung, um E-Mail, SMS und Listen-Update zu erinnern](assets/wkf_cross-channel_7.png)

## Schritt 1: Aufbauen einer Zielgruppe {#step-1--build-the-audience}

Um Ihre Zielgruppe zu bestimmen, erstellen Sie eine Abfrage zur Identifizierung der Empfänger.

1. Kampagne erstellen. Weitere Informationen finden Sie unter [Erstellen von Marketing-Kampagnen](../campaigns/marketing-campaign-create.md).
1. Fügen Sie auf der Registerkarte **[!UICONTROL Zielgruppenbestimmungen und Workflows]** Ihrer Kampagne eine **Abfrage-** Aktivität zu Ihrem Workflow hinzu. Weiterführende Informationen zur Verwendung dieser Aktivität finden Sie in [diesem Abschnitt](query.md).
1. Definieren Sie die Empfängerinnen und Empfänger, die Ihre Sendungen erhalten sollen. Wählen Sie beispielsweise „Gold“-Mitglieder als Zieldimension aus.
1. Fügen Sie Ihrer Abfrage Filterbedingungen hinzu. Wählen Sie in diesem Beispiel Empfängerinnen und Empfänger aus, die über eine E-Mail-Adresse und eine Mobiltelefonnummer verfügen.

   ![Filterfenster für Mitglieder der Gold-Liste mit den Bedingungen E-Mail ist nicht leer und Mobile ist nicht leer](assets/wkf_cross-channel_3.png)

1. Speichern Sie Ihre Änderungen.

## Schritt 2: Erstellen einer E-Mail mit einem Angebot {#step-2--create-an-email-including-an-offer}

1. Erstellen Sie einen E-Mail-Versand.
1. Gestalten Sie die Nachricht und fügen Sie einen Link einschließlich eines Angebots in den Inhalt ein.

   ![Fenster zur Angebotsverwaltung mit den Optionen für die Angebotsauswahl, dem Feld für die Platzierung und zum Ausschluss nicht infrage kommender Empfänger](assets/wkf_cross-channel_1.png)

   Weiterführende Informationen zum Einfügen eines Angebots in den Nachrichtentext finden Sie unter [Senden von E-Mails mit Adobe Campaign](../../v8/send/email.md).

1. Speichern Sie Ihre Änderungen.
1. Klicken Sie mit der rechten Maustaste auf die Aktivität **[!UICONTROL E-Mail-Versand]**, um sie zu öffnen.
1. Wählen Sie die Option **[!UICONTROL Ausgehende Transition erzeugen]** aus, um die Population und die Trackinglogs abzurufen.

   ![E-Mail-Versandaktivität mit ausgewählter Option „Ausgehende Transition erzeugen“](assets/wkf_cross-channel_2.png)

   Mit diesen Informationen können Sie abhängig vom Verhalten des Empfängers beim Erhalt der ersten E-Mail eine weitere Nachricht senden.

1. Fügen Sie eine **[!UICONTROL Warten]**-Aktivität hinzu, um dem Empfänger einige Tage Zeit zu geben, die E-Mail zu öffnen.

   ![Warteaktivität mit dem Feld „Dauer“ auf 3d gesetzt](assets/wkf_cross-channel_4.png)

## Schritt 3: Segmentieren der resultierenden Zielgruppe {#step-3--segment-the-resulting-audience}

Sobald Ihre Zielgruppe feststeht und Ihr erster Versand bereit ist, müssen Sie die Zielgruppe mithilfe von Filterbedingungen in unterschiedliche Populationen unterteilen.

1. Fügen Sie zum Workflow die Aktivität **Aufspaltung** hinzu und öffnen Sie sie. Weiterführende Informationen zur Verwendung dieser Aktivität finden Sie in [diesem Abschnitt](split.md).
1. Erstellen Sie aus der zuvor in der Abfrage berechneten Population drei Segmente.

   Registerkarte ![Aktivitätsuntergruppen aufteilen mit drei Untergruppen: E-Mail wurde nicht geöffnet, geöffnet, aber nicht auf den Link geklickt, geklickt](assets/wkf_cross-channel_6.png)

1. Wählen Sie für die erste Teilmenge die Option **[!UICONTROL Filterbedingung für die Eingangspopulation hinzufügen]** aus und danach **[!UICONTROL Bearbeiten]**.

   Die Teilmenge ![Aufspaltung hat die E-Mail nicht mit der Option Filterbedingung für eingehende Population hinzufügen und Link bearbeiten geöffnet](assets/wkf_cross-channel_8.png)

1. Wählen Sie **[!UICONTROL Versandempfänger]** als den Einschränkungsfilter und danach **[!UICONTROL Weiter]** aus.

   ![Fenster der Zielgruppenbestimmungs- und Filterdimension mit den Empfängern eines Versands in der Liste der Einschränkungsfilter ausgewählt](assets/wkf_cross-channel_9.png)

1. Wählen Sie in den Filterparametern in der Dropdown-Liste **[!UICONTROL Verhalten]** die Option **[!UICONTROL Empfänger, die weder geöffnet noch geklickt haben (E-Mail)]** aus. Wählen Sie danach die zu sendende E-Mail mit dem Angebot aus der Versandliste aus. Klicken Sie auf **[!UICONTROL Beenden]**.

   ![Fenster des Zielelements mit einem auf Empfänger, die nicht geöffnet oder geklickt haben (E-Mail), festgelegten Verhalten und ausgewähltem Versand](assets/wkf_cross-channel_10.png)

1. Gehen Sie für die zweite Teilmenge analog vor, wählen Sie aber aus der Dropdown-Liste **[!UICONTROL Verhalten]** die Option **[!UICONTROL Empfänger, die nicht geklickt haben (E-Mail)]** aus.

   ![Verhaltensliste mit ausgewählten Empfängern, die nicht geklickt haben (E-Mail), geöffnet](assets/wkf_cross-channel_11.png)

1. Wählen Sie für die dritte Teilmenge zuerst **[!UICONTROL Filterbedingung für die Eingangspopulation hinzufügen]** und **[!UICONTROL Bearbeiten]** aus und danach die Option **[!UICONTROL Spezifische Filterdimension verwenden]**.
1. Wählen Sie aus der Dropdown-Liste **[!UICONTROL Filterdimension]** die Option **[!UICONTROL Trackinglogs der Empfänger]** aus und selektieren Sie in der **[!UICONTROL Liste der Einschränkungsfilter]** die Option **[!UICONTROL Filterbedingungen]** und wählen Sie **[!UICONTROL Weiter]** aus.

   ![Verwenden Sie eine bestimmte Filterdimension, die ausgewählt wurde und bei der die Filterdimension auf das Empfänger-Trackinglog gesetzt wurde](assets/wkf_cross-channel_12.png).

1. Wählen Sie die Filterbedingungen folgendermaßen aus:

   ![Filterbedingungen: Geben Sie E-Mail-Klick, Versandbezeichnung gleich E-Mail mit Winterangebot und Winterangebot ein](assets/wkf_cross-channel_13.png)

1. Klicken Sie auf **[!UICONTROL Beenden]**, um Ihre Änderungen zu speichern.

## Schritt 4: Fertigstellen des Workflows {#step-4--finalize-the-workflow}

1. Fügen Sie im Anschluss an die drei Teilmengen aus der Aktivität **[!UICONTROL Aufspaltung]** die jeweiligen Aktivitäten zu Ihrem Workflow hinzu:

   * Fügen Sie die Aktivität **[!UICONTROL E-Mail-Versand]** hinzu, um eine Erinnerungsmail an die erste Teilmenge zu senden.
   * Fügen Sie die Aktivität **[!UICONTROL Mobiltelefon-Versand]** hinzu, um eine SMS an die zweite Teilmenge zu senden.
   * Fügen Sie die Aktivität **[!UICONTROL Listen-Update]** hinzu, um die entsprechenden Empfänger zur Datenbank hinzuzufügen.

1. Doppelklicken Sie auf die Versandaktivitäten in Ihrem Workflow, um sie zu bearbeiten.
1. Doppelklicken Sie auf die Aktivität **[!UICONTROL Listen-Update]** und wählen Sie die Option **[!UICONTROL Ausgehende Transition erzeugen]** aus.
1. Verwenden Sie die Schaltfläche **Starten** in der Aktionsleiste, um den Workflow auszuführen.

Die von der Aktivität **Abfrage** ausgewählte Population wird segmentiert und erhält je nach Empfängerverhalten eine E-Mail oder eine SMS. Die restliche Population wird mit der Aktivität **[!UICONTROL Listen-Update]** zur Datenbank hinzugefügt.
