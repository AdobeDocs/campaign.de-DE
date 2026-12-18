---
title: Senden von E-Mails mit Adobe Campaign
description: Erste Schritte mit E-Mails in Adobe Campaign. Senden Sie personalisierte E-Mails an eine Zielguppenpopulation.
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 97dcd0e0-db5b-45a4-96af-817e49f6cb64
TQID: 'https://experienceleague.adobe.com/4G6e5TId0jxkIt2p6uFpMVBNpz3WnIQSptcnvAarpDQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '753'
ht-degree: 69%
---
# Entwerfen und Senden von E-Mails

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie einen E-Mail-Versand mit personalisierten Daten, einem getrackten Link und einer Mirrorseite erstellen und dann testen und validieren, sodass Sie personalisierte E-Mails an die Zielpopulation senden können.

>[!ENDSHADEBOX]

Mit Adobe Campaign können Sie E-Mail-Sendungen erstellen, um personalisierte E-Mails an die Zielpopulation zu senden. [Weitere Informationen](../send/send.md)

>[!NOTE]
>
>Navigieren Sie zum Erstellen fesselnder und individuell zugeschnittener E-Mails zur [Web-Benutzeroberfläche](../start/campaign-ui.md#ac-web-ui). Adobe Campaign verfügt über den E-Mail-Designer, eine intuitive Drag-and-Drop-Oberfläche, mit der Sie alle Inhalte für jede E-Mail entwerfen und verfeinern können.


Wichtige Schritte zum Erstellen und Konfigurieren eines Versands finden Sie unter [Erstellen des ersten Versands](../start/create-message.md).

## Erstellen eines E-Mail-Versands

Erstellen Sie personalisierte und kontextuelle E-Mails, die mit dem übrigen Kundenerlebnis konsistent sind.

![E-Mail-Versand-Editor mit Betreff, HTML-Inhalt und der Liste der getrackten URLs, die unten angezeigt wird](assets/new-email-content.png)


Im folgenden Beispiel erfahren Sie, wie Sie einen E-Mail-Versand in Adobe Campaign erstellen, der personalisierte Daten, Links zu einer externen URL und einen Link zur Mirrorseite enthält.

1. **Erstellen eines Versands**

   Um einen neuen Versand zu erstellen, gehen Sie zur Registerkarte **Kampagnen**, klicken Sie auf **Sendungen** und anschließend auf die Schaltfläche **Erstellen** oberhalb der Liste der vorhandenen Sendungen.

   ![Liste der Sendungen auf der Registerkarte „Kampagnen“, wobei der Knoten Sendungen und die Schaltfläche Erstellen hervorgehoben sind](assets/delivery_step_1.png)

1. **Auswählen der Vorlage**

   Wählen Sie eine Versandvorlage aus und benennen Sie Ihren Versand. Dieser Name ist nur für Benutzende der Adobe Campaign-Konsole sichtbar, nicht aber für die Empfangenden. Die Bezeichnung wird aber in der Liste der Sendungen angezeigt. Bestätigen Sie die Angaben mit der Schaltfläche **[!UICONTROL Fortfahren]**.

   ![Dialogfeld „Neuer Versand“ mit ausgewählter E-Mail-Versandvorlage und eingegebener Bezeichnung und anschließend Fortfahren](assets/dce_delivery_model.png)

1. **Importieren von Content**

   Klicken Sie auf die Registerkarte **Quelle**, um Ihren HTML-Inhalt einzufügen.

   ![E-Mail-Versand-Editor mit geöffneter Source-Registerkarte, auf der der einzufügende HTML-Code angezeigt wird](assets/paste-content.png)

   >[!NOTE]
   >
   >Um Performance-Probleme zu vermeiden, dürfen die in den E-Mails enthaltenen Bilder nicht größer als 100 KB sein.

1. **Personalisieren Ihrer Nachricht**

   * Hinzufügen der Vor- und Nachnamen der Empfänger

     Um den Vor- und Nachnamen der Zielgruppenprofile in den Nachrichteninhalt einzufügen, platzieren Sie den Cursor an der gewünschten Stelle, klicken Sie auf das letzte Symbol in der Symbolleiste, klicken Sie dann auf **[!UICONTROL Einfügen]** und wählen Sie **[!UICONTROL Grußformeln]** aus.

     ![Personalization-Menü mit aktiviertem „Einfügen“ und dann „Grußformeln“ im E-Mail-Inhalt von HTML](assets/include-greetings.png)

     Navigieren Sie zur Registerkarte „Vorschau“, um die Personalisierung durch die Auswahl einer Empfängerin oder eines Empfängers zu überprüfen.

     ![Registerkarte „Vorschau“ mit ausgewähltem Empfänger und hervorgehobener personalisierter Begrüßung im E-Mail-Text](assets/perso-check.png)

     Weitere Informationen zu Personalisierungsoptionen finden Sie unter [Erste Schritte mit der Personalisierung](personalize.md).

   * Einfügen eines getrackten Links

     Um Versandempfänger über ein Bild oder einen Text zu einer externen Adresse weiterzuleiten, wählen Sie diese aus und klicken Sie in der Symbolleiste auf das Symbol **[!UICONTROL Link hinzufügen]**.

     Geben Sie die URL für den Link im Feld **URL** im Format **https://www.myURL.com** ein und bestätigen Sie dann Ihre Eingabe.

     ![Dialogfeld für Hypertext-Link hinzufügen mit eingegebener URL und der Schaltfläche Hinzufügen über dem ausgewählten Text](assets/add-a-link.png)

   * Mirrorseite hinzufügen

     Um Empfangenden zu ermöglichen, Ihren Versandinhalt in einem Webbrowser zu sehen, können Sie einen Link zu einer [Mirrorseite](mirror-page.md) Ihrer Nachricht einfügen.

     Platzieren Sie den Cursor an der gewünschten Stelle, klicken Sie auf das letzte Symbol in der Symbolleiste, klicken Sie auf **[!UICONTROL Einfügen]** und wählen Sie **[!UICONTROL Mirrorseiten-Link]** aus.

     Erfahren Sie mehr über die Verwaltung der Mirrorseite in [Fügen Sie einen Link zur Mirrorseite hinzu](mirror-page.md#link-to-mirror-page).

1. Sie können zusätzliche Parameter für Ihre E-Mail definieren, z. B. das Senden einer Kopie Ihrer Nachrichten an eine BCC-Adresse, das Ändern des Nachrichtenformats, das Festlegen einer bestimmten Codierung usw. Weitere Informationen finden Sie unter [E-Mail-Parameter in Adobe Campaign](email-parameters.md).

1. Wenn der Inhalt fertig ist, klicken Sie auf **Speichern**: Er wird nun in Ihrer Versandliste auf der Registerkarte **[!UICONTROL Kampagnen > Sendungen]** angezeigt.

Ihr erster E-Mail-Versand ist fertig. Definieren Sie nun die Zielgruppe, validieren Sie den Versand und führen Sie ihn aus.

In diesem [Anwendungsfall](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/deliveries/load-delivery-content.html?lang=de){target="_blank"} erfahren Sie, wie Sie einen Workflow zum Importieren von E-Mail-Inhalten erstellen.

>[!MORELIKETHIS]
>
>* [Erstellen eines Versands](../start/create-message.md)
>* [Erstellen und Verwenden von E-Mail-Vorlagen](create-templates.md)
>* [Auswählen der Zielgruppe für Ihre E-Mail](../audiences/gs-audiences.md)
>* [Validieren eines Versands und Durchführen von Testsendungen](preview-and-proof.md)
>* [Konfigurieren und Durchführen des Versands](configure-and-send.md)
>* [Best Practices beim Versand](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/delivery-best-practices.html?lang=de){target="_blank"}

## Testen und Validieren von E-Mails

Campaign bietet mehrere Möglichkeiten, E-Mails zu testen und zu validieren, bevor Sie sie an Ihre Zielgruppen senden. Erfahren Sie in [Vorschau und Test Ihrer E-Mail](../send/preview-and-proof.md), wie Sie den Inhalt Ihrer E-Mail in der Vorschau anzeigen und testen können.

Sie haben folgende Möglichkeiten:

* [Durchführen eines Testversands](preview-and-proof.md)
* [Hinzufügen von Testadressen](../audiences/test-profiles.md)
* [Versand-Analyse-Protokolle überprüfen](delivery-analysis.md)

