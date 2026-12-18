---
title: Campaign Interaction-Angebot
description: Erfahren Sie, wie Sie ein Angebot erstellen
feature: Interaction, Offers
role: User, Admin
level: Beginner
exl-id: 4dc2008d-681c-4a79-8fc8-c270c9224ab9
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/RcdMeKFZIeitseKyZb72sz6O1y7lhtwajxwAr5V9vLo'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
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
source-wordcount: '1183'
ht-degree: 68%
---
# Angebot erstellen

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie ein Angebot erstellen, seinen Eignungszeitraum und seine Filter festlegen, dem Modul Gewichtungen zuweisen, damit es zwischen mehreren Angeboten wählen, seinen Inhalt definieren und eine Vorschau anzeigen kann.

>[!ENDSHADEBOX]

Um ein Angebot zu erstellen, gehen Sie wie folgt vor:

1. Klicken Sie auf der Registerkarte **[!UICONTROL Kampagnen]** auf den Link **[!UICONTROL Angebote]**.

1. Wählen Sie die **[!UICONTROL Erstellen]**-Schaltfläche aus.

1. Benennen Sie das Angebot und wählen Sie die Kategorie aus, zu der es gehören soll.

1. Klicken Sie auf **[!UICONTROL Speichern]**, um die Erstellung abzuschließen.

   Das Angebot ist nun in der Plattform verfügbar und kann konfiguriert werden.

## Eignungseinstellungen

Sie können jetzt die Registerkarte **[!UICONTROL Eignung]** verwenden, um Folgendes zu definieren:

* Gültigkeitsdauer des Angebots [Weitere Informationen](#eligibility-period)
* Filter für die Ziel-Population des Angebots [Weitere Informationen](#filters-on-the-target)
* Angebotsgewichtung [Weitere Informationen](#offer-weight)

### Eignungszeitraum des Angebots{#eligibility-period}

Definieren Sie auf der Registerkarte **[!UICONTROL Eignung]** des Angebots die Gültigkeitsdauer des Angebots. Wählen Sie mithilfe der Dropdown-Listen im Kalender ein Start- und ein Enddatum aus.

![Registerkarte „Eignung“ mit dem Dropdown-Kalender für das Start- und Enddatum für den Eignungszeitraum des Angebots.](assets/offer_eligibility_create_002.png)

Außerhalb dieses Zeitraums wird das Angebot nicht ausgewählt. Falls Sie auch für die Angebotskategorie einen Eignungszeitraum definiert haben, gilt der restriktivste Zeitraum.

### Hinzufügen von Zielgruppenfiltern {#filters-on-the-target}

Wenden Sie auf der Registerkarte **[!UICONTROL Eignung]** des Angebots Filter auf die Angebotszielgruppe an.

Klicken Sie hierzu auf den Link **[!UICONTROL Abfrage bearbeiten]** und definieren Sie den anzuwendenden Filter.

![Assistent für Filterbedingungen für Select-Targeting, geöffnet über den Link Abfrage bearbeiten auf der Registerkarte Eignung.](assets/offer_eligibility_create_003.png)

Wenn bereits vordefinierte Filter erstellt wurden, können Sie diese in der Liste der benutzerdefinierten Filter auswählen. [Weitere Informationen](interaction-predefined-filters.md)

![Benutzerfilterliste im Targeting-Assistenten, auf die der ausgewählte Filter angewendet wurde und eine Vorschau der übereinstimmenden Empfänger.](assets/offer_eligibility_create_004.png)

### Festlegen der Angebotsgewichtung {#offer-weight}

Damit das Modul zwischen mehreren Angeboten wählen kann, für die die Zielgruppe geeignet ist, müssen Sie dem Angebot eine oder mehrere Gewichtungen zuweisen. Sie können bei Bedarf auch Filter auf die Zielgruppe anwenden oder die Platzierung einschränken, auf die die Gewichtung angewendet werden soll. Ein Angebot mit einer höheren Gewichtung wird gegenüber einem Angebot mit niedrigerer Gewichtung bevorzugt.

Sie können mehrere Gewichtungen für dasselbe Angebot konfigurieren, z. B. um Unterperioden, bestimmte Zielgruppen oder sogar eine Platzierung zu unterscheiden.

Ein Angebot kann beispielsweise für Kontakte im Alter von 18 bis 25 Jahren die Gewichtung „A“ aufweisen und für Kontakte über 25 Jahren die Gewichtung „B“. Einem Angebot, dessen Verwendungszeitraum auf die Sommermonate beschränkt ist, kann im Juli die Gewichtung „A“ und im August die Gewichtung „B“ zugewiesen werden.

>[!NOTE]
>
>Die zugewiesene Gewichtung kann vorübergehend entsprechend den Parametern der Kategorie geändert werden, zu der das Angebot gehört. [Weitere Informationen](interaction-offer-catalog.md#creating-offer-categories)

Gehen Sie wie folgt vor, um eine Gewichtung zu konfigurieren:

1. Klicken Sie auf der Registerkarte **[!UICONTROL Eignung]** des Angebots auf **[!UICONTROL Hinzufügen]**.

   ![Registerkarte „Eignung“ mit der Schaltfläche „Hinzufügen“, die das Dialogfeld „Gewichtung“ öffnet, um eine Angebotsgewichtung zu erstellen.](assets/offer_weight_create_001.png)

1. Ändern Sie die Bezeichnung und weisen Sie eine Gewichtung zu. Der Standardwert ist 1.

   ![Dialogfeld „Gewichtung“ mit dem Feld „Bezeichnung“ und dem Wert „Gewichtung“ im Abschnitt „Schlichtung“.](assets/offer_weight_create_006.png)

   >[!CAUTION]
   >
   >Bei Angabe von 0 wird das Angebot als für die Zielgruppe nicht infrage kommend angesehen.

1. Geben Sie gegebenenfalls ein Start- und ein Enddatum ein.

   ![Dialogfeld „Gewichtung“ mit im Abschnitt „Eignungsdaten“ festgelegtem Start- und Enddatum.](assets/offer_weight_create_002.png)

1. Beschränken Sie bei Bedarf die Anwendung der Gewichtung auf eine bestimmte Platzierung.

   ![Dialogfeld „Gewichtung“ mit der Dropdown-Liste „Platzierung“, in der die Platzierungen aufgeführt sind, auf die die Gewichtung beschränkt werden kann.](assets/offer_weight_create_003.png)

1. Konfigurieren Sie einen Zielgruppenfilter.

   ![Dialogfeld „Gewichtung“ mit hervorgehobenem Link „Abfrage bearbeiten“ in „Zielgruppenfilter“.](assets/offer_weight_create_004.png)

1. Klicken Sie zum Abschluss auf **[!UICONTROL OK]**.

   ![Tabelle mit der Gewichtung der Registerkarte „Eignung“, in der die neue Premium-Gewichtung mit ihren Daten und ihrem Filter aufgeführt ist.](assets/offer_weight_create_005.png)

   >[!NOTE]
   >
   >Wenn ein Kontakt bei einem ausgewählten Angebot für verschiedene Gewichtungen infrage kommt, wählt das Angebotsmodul die höchste Gewichtung aus. Beim Aufruf des Angebotsmoduls wird maximal einmal pro Kontakt ein Angebot ausgewählt.

### Übersicht der für ein Angebot konfigurierten Eignungsregeln {#a-summary-of-offer-eligibility-rules}

Im Dashboard des Angebots können Sie auf eine Zusammenfassung der Eignungsregeln zugreifen.

Klicken Sie hierfür auf den Link **[!UICONTROL Planung und Eignungsregeln des Angebots]**.

![Angebots-Dashboard mit hervorgehobenem Link zu Zeitplan und Eignungsregeln.](assets/offer_eligibility_create_005.png)

## Erstellen von Angebotsinhalten {#creating-the-offer-content}

Definieren Sie auf der Registerkarte **[!UICONTROL Inhalt]** den Angebotsinhalt.

![Registerkarte „Inhalt“ des Angebots mit den Feldern „Titel“, „Ziel-URL“, „Bild-URL“ und dem HTML-Inhaltseditor.](assets/offer_content_create_001.png)

1. Legen Sie die verschiedenen Parameter für den Angebotsinhalt fest:

   * **[!UICONTROL Titel]**: Geben Sie den Titel an, der in Ihrem Angebot angezeigt werden soll. Warnung: Hierbei handelt es sich nicht um den Titel des Angebots, der in der Registerkarte **[!UICONTROL Allgemein]** definiert ist.
   * **[!UICONTROL Ziel-URL]**: Geben Sie die URL Ihres Angebots an. Sie muss mit „http://“ oder „https://“ beginnen.
   * **[!UICONTROL Bild-URL]**: Geben Sie die URL oder einen Zugangspfad für das Bild Ihres Angebots an.
   * **[!UICONTROL HTML-Inhalt]**/**[!UICONTROL Textinhalt]**: Geben Sie den Textkörper Ihres Angebots auf der Registerkarte Ihrer Wahl ein. Um Tracking zu generieren, muss der **[!UICONTROL HTML-Inhalt]** aus HTML-Elementen bestehen, die in ein `<div>`-Typelement eingeschlossen werden können. Beispielsweise lautet das Ergebnis eines `<table>`-Elements auf der HTML-Seite wie folgt:

   ```xml
      <div> 
       <table>
        <tr>
         <th>Month</th>
         <th>Savings</th>   
        </tr>   
        <tr>    
         <td>January</td>
         <td>$100</td>   
        </tr> 
       </table> 
      </div>
   ```

   Erfahren Sie, wie Sie die Annahme-URL im [Angebotsstatus definieren, wenn der Vorschlag akzeptiert wird](interaction-offer-spaces.md#configuring-the-status-when-the-proposition-is-accepted).

   ![Registerkarte „Inhalt“ ausgefüllt mit einem Titel, einer Ziel-URL und einer Bild-URL sowie dem Link für Inhaltsdefinitionen.](assets/offer_content_create_002.png)

   Durch Klick auf den Link **[!UICONTROL Inhaltsdefinition]** können Sie prüfen, welche Felder in der Platzierungskonfiguration als Pflichtfelder definiert wurden. [Weitere Informationen](interaction-offer-spaces.md)

   ![Dialogfeld für Inhaltsdefinitionen, in dem für jede Platzierung die erforderlichen Inhaltsfelder aufgelistet sind.](assets/offer_content_create_003.png)

   In unserem Beispiel muss das Angebot mindestens einen Titel, ein Bild, einen HTML-Inhalt und eine Ziel-URL aufweisen.

## Erstellen einer Vorschau des Angebots {#previewing-the-offer}

Sobald der Angebotsinhalt konfiguriert ist, können Sie das Angebot so anzeigen, wie es für den Empfänger erscheinen wird.

Gehen Sie dazu wie folgt vor:

1. Klicken Sie auf den **[!UICONTROL Vorschau]**-Tab.

   ![Registerkarte „Vorschau“ des Angebots mit den für jede Platzierung in der Vorschau anzuzeigenden Darstellungen.](assets/offer_preview_create_001.png)

1. Wählen Sie die Darstellung aus, die Sie prüfen möchten.

   ![Registerkarte „Vorschau“ mit erweiterter Darstellung „E-Mail/Clients“, um den gerenderten Angebotsinhalt anzuzeigen.](assets/offer_preview_create_002.png)

1. Wenn Sie den Inhalt des Angebots personalisiert haben, ist die Auswahl eines Empfängers erforderlich, um die Personalisierung prüfen zu können.

<!--
## Create a hypothesis on an offer {#creating-a-hypothesis-on-an-offer}

You can create hypotheses on your offer propositions. This lets you determine the impact of your offers on purchases carried out for the product concerned.

>[!NOTE]
>
>These hypotheses are carried out via Response Manager. Please check your license agreement.

Hypotheses carried out on an offer proposition are referenced in their **[!UICONTROL Measure]** tab.

Creating hypotheses is detailed in [this page](../../automation/response/about-response-manager.md).
-->

## Angebot genehmigen und aktivieren{#approve-offers}

Nun können Sie das Angebot genehmigen und aktivieren, um es in der **Live**-Umgebung bereitzustellen.

Weitere Informationen hierzu finden Sie unter [Angebotsinhalte genehmigen](approving-and-activating-an-offer.md#approving-offer-content).

## Angebotsunterbreitung verwalten{#offer-presentation}

Campaign ermöglicht die Steuerung des Flusses der Angebotsvorschläge anhand von Unterbreitungsregeln. Diese Regeln, die speziell für Campaign Interaction gelten, heißen **Typologieregeln**. Sie ermöglichen den Ausschluss von Angeboten, die auf dem Verlauf der einem bestimmten Empfänger zuvor unterbreiteten Vorschläge basieren. Diese werden in der Umgebung referenziert.

Weitere Informationen hierzu finden Sie unter [Verwalten der Angebotsunterbreitung](managing-offer-presentation.md).

## Angebotssimulation

Mithilfe von **Simulationen** können Sie die Verteilung der Angebote einer Kategorie oder einer Umgebung evaluieren, bevor Sie den Vorschlag den Empfängern unterbreiten.

Bei der Simulation werden die Kontexte und Eignungsregeln berücksichtigt, die bisher für Angebote und deren Unterbreitungsregeln galten. Auf diese Weise können Sie verschiedene Versionen Ihres Angebotsvorschlags testen und verfeinern, ohne tatsächlich ein Angebot zu verwenden oder eine Zielgruppe zu häufig oder zu wenig anzusprechen, da die Simulation keine Auswirkungen auf die Zielgruppenempfänger hat.

Weitere Informationen zur Angebotssimulation finden Sie unter [Informationen zur Angebotssimulation](about-offers-simulation.md).
