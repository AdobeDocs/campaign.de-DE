---
title: Zielgruppenauswahl für SMS
description: Erfahren Sie, wie Sie die Zielgruppe für einen SMS-Versand einrichten.
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: e0603a4d-cde1-4199-a164-bf0c992ba937
TQID: 'https://experienceleague.adobe.com/4cHoMu9X1jYoyfbhCdwp5ecssubi-WDpzjXUzfyIq3I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '637'
ht-degree: 65%
---
# Auswählen der Zielgruppe für den SMS-Versand {#sms-audience}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Zielgruppe aus der Adobe Campaign-Datenbank auswählen und Einschränkungsfilter hinzufügen oder eine externe Datei verwenden, damit Sie einen Versand an eine Zielgruppe senden können, die sich nicht in ihrer Datenbank befindet.

>[!ENDSHADEBOX]

Bevor Sie Ihre Zielgruppe auswählen, können Sie [hier](../../audiences/gs-audiences.md) mehr über Zielgruppen erfahren.

In den meisten Fällen wird die Hauptzielgruppe eines Versands aus der Adobe Campaign-Datenbank extrahiert (Standardmodus). Die Zielgruppe kann aber auch in einer externen Datei gespeichert sein. [Weitere Informationen finden Sie in diesem Abschnitt](#external-audience).

## Zielgruppe in Adobe Campaign

Gehen Sie wie folgt vor, um die Zielgruppe für Ihren Versand auszuwählen:

1. Klicken Sie im Versand-Editor auf den Link **[!UICONTROL An]**. Daraufhin wird das Fenster **[!UICONTROL Auswahl der Zielgruppe]** geöffnet:

1. Da die Zielgruppe in der Adobe Campaign-Datenbank gespeichert ist, wählen Sie auf der Registerkarte **[!UICONTROL Hauptzielgruppe]** die Option **[!UICONTROL In der Datenbank definiert]** aus.

   ![Dialogfeld &quot;Select-Ziel“ mit ausgewählter Option „In der Datenbank definiert“, geöffnet über den Link An](assets/audience_to.png){zoomable="yes"}

1. Wählen Sie in der Dropdown-Liste die Option **[!UICONTROL Zielgruppen-Mapping]** aus. Das standardmäßige Zielgruppen-Mapping in Adobe Campaign ist „Empfänger“ und basiert auf dem Schema **[!UICONTROL nms:recipient]**.

   Es sind weitere Zielgruppen-Zuordnungen verfügbar, von denen sich einige auf Ihre spezifische Konfiguration beziehen können. Weitere Informationen zu Zielgruppen-Mappings finden Sie unter [Arbeiten mit Zielgruppen-Mappings](../../audiences/target-mappings.md).

1. Wählen Sie zur Konfiguration von Einschränkungsfiltern die Schaltfläche **[!UICONTROL Hinzufügen]** aus.

   Sie haben die Wahl zwischen verschiedenen Filtertypen:

   ![Dialogfeld &quot;Select-Zielelement“ mit einer Liste der Zieltypen und Benutzerfilter zur Auswahl](assets/audience_filters.png){zoomable="yes"}

   Wählen Sie den gewünschten Zieltyp aus und klicken Sie auf die Schaltfläche **[!UICONTROL Weiter]**.

   Folgende Zieltypen werden standardmäßig vorgeschlagen:

   * **[!UICONTROL Filterbedingungen]**: Ermöglicht die Definition einer Abfrage und Anzeige des Ergebnisses.
   * **[!UICONTROL Empfängerliste]**: Ermöglicht die Auswahl einer Liste, die Sie vorbereitet haben und die Ihre Zielgruppe enthält.
   * **[!UICONTROL Empfänger]**: Ermöglicht die direkte Auswahl einer Empfängerin oder eines Empfängers in der Tabelle.
   * **[!UICONTROL Empfänger aus einem Ordner]**: Ermöglicht die Auswahl eines Ordners im Explorer-Navigationsbaum.
   * **[!UICONTROL Versandempfänger]**: Ermöglicht die Auswahl der Zielgruppe eines früheren Versands.
   * **[!UICONTROL Empfänger von Sendungen eines bestimmten Ordners]**: Ermöglicht die Auswahl der Zielgruppe aller Sendungen in einem bestimmten Ordner.
   * **[!UICONTROL Abonnenten eines Informationsdienstes]**: Angabe des Newsletters, den die Empfängerinnen und Empfänger abonniert haben müssen, um in die Zielgruppe des Versands aufgenommen zu werden.
   * **[!UICONTROL Benutzerdefinierte Filter]**: Ermöglicht die Nutzung vordefinierter Filter.

   Mit der Option **[!UICONTROL Empfänger von diesem Segment ausschließen]** können Sie Empfängerinnen und Empfänger als Zielgruppe auswählen, die nicht den definierten Zielkriterien entsprechen. Um diese Option zu verwenden, aktivieren Sie das entsprechende Kontrollkästchen und wenden Sie dann die Zielgruppenbestimmung an (wie zuvor definiert), um die resultierenden Profile auszuschließen.

1. Geben Sie den Namen Ihrer Audience im Feld Titel ein und klicken Sie auf die Schaltfläche **[!UICONTROL Beenden]**, um Ihre Audience zu validieren.

   ![Definition des Zielelements mit der Bezeichnung „Mobile“ ist nicht leer, ein Filter für Mobile und „Beenden“ sind hervorgehoben](assets/audience_finish.png){zoomable="yes"}

   Sie können beliebig viele Zielpopulationen hinzufügen, indem Sie erneut auf die Schaltfläche **[!UICONTROL Hinzufügen]** klicken. Sie können auch welche löschen, indem Sie auf das X nach dem Titel klicken.

## Zielgruppe in einer externen Datei {#external-audience}

Sie können Adobe Campaign verwenden, um einen Versand an eine Zielgruppe zu senden, die sich nicht in der Datenbank, sondern in einer externen Datei befindet.

Gehen Sie dazu wie folgt vor:

1. Klicken Sie im Versandeditor auf den Link **[!UICONTROL An]**. Daraufhin wird das Fenster **[!UICONTROL Auswahl der Zielgruppe]** geöffnet:

1. Wählen Sie die Option **[!UICONTROL In einer externen Datei definiert]** aus.

   ![Select-Zieldialogfeld mit ausgewählter Option „In einer externen Datei definiert“ und Link zur Dateiformatdefinition](assets/audience_externalfile.png){zoomable="yes"}

1. Standardmäßig werden Empfängerinnen und Empfänger in die Datenbank importiert. In diesem Fall müssen Sie die Option **[!UICONTROL Zielgruppen-Mapping]** auswählen. Weitere Informationen zu Zielgruppen-Mappings finden Sie unter [Arbeiten mit Zielgruppen-Mappings](../../audiences/target-mappings.md).

   Andernfalls können Sie auch **[!UICONTROL Empfänger nicht in die Datenbank importieren]** auswählen.

1. Wählen Sie beim Import der Datei den Link **[!UICONTROL Dateiformat definieren]** aus, um die externe Datei auszuwählen und zu konfigurieren.

1. Klicken Sie auf die Schaltfläche **[!UICONTROL Beenden]**, um die Zielgruppe zu validieren.
