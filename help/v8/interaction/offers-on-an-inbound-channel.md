---
product: campaign
title: Angebot auf einem Inbound-Kanal
description: Angebot auf einem Inbound-Kanal
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
audience: interaction
content-type: reference
topic-tags: case-study
exl-id: 90afced3-465d-4370-8a33-51a7e4356135
TQID: 'https://experienceleague.adobe.com/HkXtRV9hn2hZSZyxx86o2muGafhdhWuLp-uYBe4xTaU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b6fcaf36-3bc4-4604-94f3-81b5d3f41ecf
    internal-label: Offer Management
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '3098'
ht-degree: 64%
---
# Angebot auf einem Inbound-Kanal{#offers-on-an-inbound-channel}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie einem anonymen Besucher ein Angebot unterbreiten und für nicht identifizierte Kontakte in eine anonyme Umgebung wechseln können, damit Sie anonymen Browsern allgemeine Angebote und Kunden personalisierte Angebote anzeigen können, sobald sie sich anmelden.

>[!ENDSHADEBOX]

## Anonymen Besuchern Angebote unterbreiten {#presenting-an-offer-to-an-anonymous-visitor}

Das Unternehmen Neobank möchte auf seiner Website Besuchern, die sich nicht mit ihren Kundendaten angemeldet haben, ein Angebot anzeigen.

Folgende Etappen sind zur Umsetzung dieser Interaktion zu durchlaufen:

1. [Anonyme Umgebung erstellen](#creating-an-anonymous-environment)
1. [Anonyme Platzierungen erstellen](#creating-anonymous-offer-spaces)
1. [Angebotskategorie und Thema erstellen](#creating-an-offer-category-and-a-theme)
1. [Anonyme Angebote erstellen](#creating-anonymous-offers)
1. [Angebotsplatzierungen auf der Website konfigurieren](#configure-the-web-offer-space-on-the-website)

### Erstellung einer anonymen Umgebung {#creating-an-anonymous-environment}

Folgen Sie dem in [Erstellen einer Angebotsumgebung](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/offers/interaction-settings/interaction-env#create-an-offer-environment){target="_blank"} (Dokumentation zu Campaign v8) beschriebenen Verfahren, um Ihre anonyme, auf der **Besucher**-Dimension basierende Umgebung zu erstellen.

Das Ergebnis ist eine Navigationsstruktur, welche Ihre neue Umgebung enthält:

![Angebotsentwurfsbaum und Umgebung - Besuchereigenschaften, eine Umgebung für eingehende anonyme Interaktionen](assets/offer_env_anonymous_003.png)

### Erstellung von anonymen Platzierungen {#creating-anonymous-offer-spaces}

1. Markieren Sie im Navigationszweig Ihrer anonymen Umgebung (**Besucher**) den Knoten **[!UICONTROL Administration]** > **[!UICONTROL Platzierungen]**.
1. Klicken Sie auf **[!UICONTROL Neu]**, um eine Platzierung zu erstellen.

   ![Schaltfläche „Neu“ in der Liste der Platzierungen, über die das Dialogfeld „Neue Platzierung“ mit der Registerkarte „Eigenschaften“ geöffnet wird](assets/offer_inbound_anonymous_example_010.png)

   >[!NOTE]
   >
   >Die Platzierung wird automatisch der anonymen Umgebung zugeordnet.

1. Benennen Sie die Platzierung und wählen Sie den Kanal **[!UICONTROL Web (eingehend)]**. Aktivieren Sie darüber hinaus auch die Option **[!UICONTROL Einzelmodus zulassen]**.

   ![Dialogfeld „Platzierung“ mit dem Titel „Anonymes Web Premium-Angebot“ und ausgewähltem Kanal „Eingehender Web“](assets/offer_inbound_anonymous_example_006.png)

1. Wählen Sie die für den Angebotsinhalt in dieser Platzierung verwendeten Felder aus und kennzeichnen Sie sie als Pflichtfelder.

   Auf diese Weise werden Angebote, bei denen eins der folgenden Elemente fehlt, für diese Platzierung ausgeschlossen:

   * Title
   * HTML-Inhalt,
   * Bild-URL,
   * Ziel-URL

   ![Select bietet ein Ausdrucksdialogfeld mit dem Feld „Titel“, das als Inhaltsfeld der Platzierung ausgewählt wurde](assets/offer_inbound_anonymous_example_030.png)

1. Geben Sie die HTML-Rendering-Funktion an. Sie kann beispielsweise folgende Form annehmen:

   ```javascript
   function (imageUrl, targetUrl, shortContent, htmlSource){
         var html = "<p><b>" + shortContent + "</b></p>";
         html += "<p>" + htmlSource + "</p>";
         html += "<a _urlType='11' href='" + targetUrl + "'><img src='" + encodeURI(imageUrl) + "'/></a>";
         return html;
       }   
   ```

   >[!IMPORTANT]
   >
   >Damit die Angebote korrekt angezeigt werden, muss die Rendering-Funktion die in der Platzierung verwendeten Felder in der gleichen Reihenfolge aufrufen, in der sie zuvor ausgewählt wurden.

   Link zur Funktionsbearbeitung ![Öffnen der Registerkarte &quot;HTML-Rendering“ der Platzierung, um die Rendering-Funktion zu überschreiben](assets/offer_inbound_anonymous_example_031.png)

1. Speichern Sie die Platzierung.

### Erstellung einer Angebotskategorie und eines Themas {#creating-an-offer-category-and-a-theme}

1. Markieren Sie in der zuvor erstellten Umgebung den Knoten **[!UICONTROL Angebotskatalog]**.
1. Klicken Sie mit der rechten Maustaste und wählen Sie im Kontextmenü die Option **[!UICONTROL Angebotskategorie-Ordner hinzufügen]**&#x200B;**[!UICONTROL aus]**.

   Nennen Sie die neue Kategorie, beispielsweise **Finanzprodukte**.

1. Geben Sie im Tab **[!UICONTROL Eignung]** der Kategorie das Thema **Finanzierungen** ein und speichern Sie die Änderungen ab.

   ![Registerkarte „Angebotskategorie-Eignung“ mit dem Feld „Designs“ auf „Finanzierung“](assets/offer_inbound_anonymous_example_023.png)

### Erstellung anonymer Angebote {#creating-anonymous-offers}

1. Markieren Sie die soeben erstellte Kategorie.
1. Klicken Sie auf **[!UICONTROL Neu]**.

   ![Schaltfläche „Neu“ in der Liste der Angebote der Kategorie „Finanzprodukte“, über die das Dialogfeld „Neues Angebot“ geöffnet wird](assets/offer_inbound_anonymous_example_013.png)

1. Wählen Sie die native Vorlage für anonyme Angebote oder eine zuvor von Ihnen konfigurierte Vorlage aus.

   ![Liste der Angebotsvorlagen mit neuem anonymen Angebot (emptyAnonOffer) und neuem Angebot (emptyOfferVisitor)](assets/offer_inbound_anonymous_example_014.png)

1. Benennen und speichern Sie das Angebot.

   ![Dialogfeld „Neues anonymes Angebot“ mit dem Titel „Anonymes Premium-Angebot“ #1 vor dem Speichern](assets/offer_inbound_anonymous_example_015.png)

1. Definieren Sie im Tab **[!UICONTROL Eignung]** die Gewichtung des Angebots in Abhängigkeit von den diversen Anwendungskontexten.

   Im vorliegenden Beispiel soll das Angebot bis zum Jahresende auf der Startseite der Webpräsenz mit Priorität erscheinen.

   ![Registerkarte „Angebotseignung“ mit Angebotsgewichten und einem auf die anonyme Platzierung beschränkten Dialogfeld „Gewichtung“](assets/offer_inbound_anonymous_example_016.png)

1. Konfigurieren Sie nun den Angebotsinhalt im entsprechenden Tab.**&#x200B;**

   >[!NOTE]
   >
   >Um die für eine Web-Platzierung erforderlichen Elemente anzuzeigen, können Sie auf **[!UICONTROL Inhaltsdefinition]** klicken.

   ![Registerkarte mit Angebotsinhalten mit Titel, Ziel-URL, Bild-URL und HTML-Inhalt für das erste anonyme Angebot](assets/offer_inbound_anonymous_example_017.png)

1. Erstellen Sie ein zweites Angebot.

   ![Registerkarte „Inhalt“ des zweiten anonymen Angebots mit Titel, Ziel-URL und HTML-Inhalt](assets/offer_inbound_anonymous_example_018.png)

1. Definieren Sie im Tab **[!UICONTROL Eignung]** die gleiche Gewichtung wie für das erste Angebot.
1. Lassen Sie beide Angebote den Validierungszyklus durchlaufen, um sie und ihre Platzierungen in der Live-Umgebung verfügbar zu machen.

### Konfiguration der Angebotsplatzierung auf der Website {#configure-the-web-offer-space-on-the-website}

Um die soeben konfigurierten Angebote auf der Website anzuzeigen, fügen Sie JavaScript-Code in die HTML-Seite Ihrer Website ein. Dieser Code ruft die Interaction-Engine auf. Weitere Informationen hierzu finden Sie im Abschnitt [Über eingehende Kanäle](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/offers/inbound/interaction-present-offers){target="_blank"} (Dokumentation zu Campaign v8).

1. Fügen Sie in der HTML-Seite ein @id-Attribut ein, dessen Wert dem internen Namen der zuvor erstellten anonymen Platzierung entspricht (siehe [Anonyme Platzierungen erstellen](#creating-anonymous-offer-spaces)), mit einem vorangestellten **i_**.

   ![HTML-Seitenquelle mit einem div, dessen ID i_SPC3 lautet, dem internen Namen der Platzierung, dem i_](assets/offer_inbound_anonymous_example_019.png) vorangestellt ist.

1. Fügen Sie die Abfrage-URL ein.

   ![HTML-Skriptaufruf an interaction.js mit hervorgehobenen Parametern „env=liveVisitor“ und „th=finance“](assets/offer_inbound_anonymous_example_020.png)

   Die blauen URL-Felder oben entsprechen dem Instanznamen, dem internen Namen der Umgebung und dem mit der Kategorie verknüpften Design. Weitere Informationen hierzu finden Sie unter [Erstellen einer anonymen Umgebung](#creating-an-anonymous-environment) und [Erstellen einer Angebotskategorie und eines Designs](#creating-an-offer-category-and-a-theme). Das Design ist optional.

Wenn ein Besucher auf die Startseite der Webpräsenz zugreift, werden die Angebote des Themas **Finanzierungen** wie zuvor konfiguriert angezeigt.

![Neobank-Startseite mit dem Block „Sonderangebote“ mit einem anonymen Angebot in der Seitenleiste](assets/offer_inbound_anonymous_example_022.png)

Besucht er wiederholt die Startseite, wird ihm alternativ das eine oder das andere Angebot der Kategorie angezeigt, da sie die gleiche Gewichtung aufweisen.

## In eine anonyme Umgebung wechseln, wenn ein Kontakt nicht identifiziert wurde {#switching-to-an-anonymous-environment-in-case-of-unidentified-contacts}

Das Unternehmen Neobank möchte Marketing-Angebote für zwei verschiedene Zielgruppen erstellen. Anonymen Website-Besuchenden sollen allgemeine Angebote angezeigt werden. Wenn sich eine der besuchenden Personen als registrierte Kundin bzw. registrierter Kunde erweist, sollen ihr personalisierte Angebote unterbreitet werden, sobald sie sich bei ihrem Konto anmeldet.

Es wird von folgendem Szenario ausgegangen:

1. Eine Person besucht die Neobank-Webseite, ohne sich anzumelden.

   ![Neobank-Startseite mit dem Anmeldebereich, der einem Besucher angezeigt wird, der nicht angemeldet ist](assets/offer_inbound_fallback_example_050.png)

   Drei anonyme Angebote werden angezeigt: zwei **Premium**-Angebote, die Neobank-Produkte bewerben, und ein Angebot eines Neobank-Partners.

   ![Neobank-Seite mit drei anonymen Angeboten: zwei Best-Offer-Angebote und ein Partner-Angebot](assets/offer_inbound_fallback_example_051.png)

1. Da es sich bei dem Besucher um einen Neobank-Kunden handelt, meldet er sich mit seinen Anmeldedaten an.

   ![Neobank-Anmeldebereich mit Anmeldedaten, die eingegeben wurden, bevor sich der Benutzer anmeldet](assets/offer_inbound_fallback_example_052.png)

   Nun werden drei für ihn personalisierte Angebote angezeigt.

   ![Neobank-Seite nach der Anmeldung mit drei personalisierten Angeboten, die im Block „Sonderangebote“ hervorgehoben sind](assets/offer_inbound_fallback_example_053.png)

Um diese Fallstudie zu implementieren, benötigen Sie zwei Angebotsumgebungen: eine für anonyme Interaktionen und eine mit speziell für identifizierte Kontakte konfigurierten Angeboten. Die Umgebung für identifizierte Kontakte wird dahingehend konfiguriert, dass sie automatisch zur Umgebung für anonyme Kontakte wechselt, wenn die besuchende Person sich nicht anmeldet, also nicht identifiziert werden kann.

Gehen Sie wie folgt vor:

* Erstellen Sie einen spezifischen Angebotskatalog für eingehende anonyme Interaktionen:

  1. [Erstellung einer Umgebung für anonyme Kontakte](#creating-an-environment-for-anonymous-contacts)
  1. [Konfiguration der Platzierungen für die anonyme Umgebung](#configuring-offer-spaces-for-the-anonymous-environment)
  1. [Erstellung der Angebotskategorien in der anonymen Umgebung](#creating-offer-categories-in-an-anonymous-environment)
  1. [Erstellung der Angebote für anonyme Besucher](#creating-offers-for-anonymous-visitors)

* Erstellen Sie einen spezifischen Angebotskatalog für eingehende identifizierte Interaktionen:

  1. [Konfiguration der Platzierungen für die identifizierte Umgebung](#configure-the-offer-spaces-in-the-identified-environment)
  1. [Erstellung der Angebotskategorien in der identifizierten Umgebung](#creating-offer-categories-in-an-identified-environment)
  1. [Erstellung personalisierter Angebote](#creating-personalized-offers)

* Konfigurieren Sie die Abfrage des Angebotsmoduls:

  1. [Konfiguration der Angebotsplatzierungen auf der Webseite](#configuring-offer-spaces-on-the-web-page)
  1. [Definition der erweiterten Parameter der identifizierten Umgebung](#specifying-the-advanced-settings-of-the-identified-offer-spaces)

### Erstellung einer Umgebung für anonyme Kontakte {#creating-an-environment-for-anonymous-contacts}

1. Erstellen Sie mit dem Versand-Zuordnungsassistenten (**Besucher**-Mapping) eine Angebotsumgebung für anonyme eingehende Interaktionen. Weitere Informationen dazu finden Sie unter [Erstellen einer Angebotsumgebung](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/offers/interaction-settings/interaction-env#create-an-offer-environment){target="_blank"} (Dokumentation zu Campaign v8).

   ![Angebotsentwurfsbaum und Umgebung - Besuchereigenschaften, eine Umgebung für eingehende anonyme Interaktionen](assets/offer_env_anonymous_003.png)

### Konfiguration der Platzierungen für die anonyme Umgebung {#configuring-offer-spaces-for-the-anonymous-environment}

Die auf der Website zu unterbreitenden Angebote stammen aus zwei verschiedenen Kategorien: **Bestes Angebot** und **Partner**. In diesem Beispiel wird für jede Kategorie eine eigene Angebotsplatzierung erstellt.

Gehen Sie wie folgt vor, um die Platzierung der Kategorie **Premium** zu erstellen:

1. Gehen Sie in die anonyme Design-Umgebung und fügen Sie eine Platzierung hinzu.

   ![Liste der Platzierungen in der Umgebung - Design-Umgebung der Besucher, mit hervorgehobener Schaltfläche „Neu“](assets/offer_inbound_fallback_example_023.png)

1. Wählen Sie den Kanal **[!UICONTROL Web (eingehend)]**.

   ![Dropdown-Liste für neuen Platzierungskanal mit ausgewähltem eingehendem Web](assets/offer_inbound_fallback_example_024.png)

1. Benennen Sie die Platzierung, z. B. **Premiumangebote - Web Anonym**.
1. Konfigurieren Sie die Inhaltsfelder und die Rendering-Funktionen.

   ![Platzierung Web Best Anonymous Offer mit eingehendem Web-Kanal, Inhaltsfeldern und HTML-Rendering-Funktion](assets/offer_inbound_fallback_example_025.png)

   >[!IMPORTANT]
   >
   >Damit die Angebote korrekt angezeigt werden, muss die Rendering-Funktion die in der Platzierung verwendeten Felder in der gleichen Reihenfolge aufrufen, in der sie zuvor ausgewählt wurden.

1. Erstellen Sie auf die gleiche Weise die Platzierung für die Angebote der Kategorie **Partner**.

   ![Webpartner der Platzierung anonym mit eingehenden Webkanälen, HTML-Inhalten und Bild-URL-Feldern](assets/offer_inbound_fallback_example_026.png)

### Erstellung der Angebotskategorien in der anonymen Umgebung {#creating-offer-categories-in-an-anonymous-environment}

Erstellen Sie zwei Angebotskategorien: **Bestes Angebot** und **Partner**. Jede Kategorie enthält zwei Angebote für anonyme Kontakte.

1. Markieren Sie hierfür in der anonymen Umgebung, die Sie zuvor erstellt haben, den Knoten **[!UICONTROL Angebotskatalog]**.
1. Klicken Sie mit der rechten Maustaste und wählen Sie im Kontextmenü die Option **[!UICONTROL Angebotskategorie-Ordner hinzufügen]** aus. Nennen Sie die Kategorie **Premium**.

   ![Ordner der Angebotskategorie mit der Bezeichnung „Bestes Angebot“ unter „Umgebung - Besucher“ im Designbaum](assets/offer_inbound_fallback_example_027.png)

1. Wiederholen Sie den Vorgang und nennen Sie die zweite Kategorie **Partner**.

   ![Partner der Angebotskategorie neben Bestes Angebot unter Umgebung erstellt - Besucher](assets/offer_inbound_fallback_example_028.png)

### Erstellung der Angebote für anonyme Besucher {#creating-offers-for-anonymous-visitors}

Erstellen Sie nun jeweils zwei Angebote in jeder der zuvor erstellten Kategorien.

1. Markieren Sie hierfür die Kategorie **Premium** und erstellen Sie ein erstes anonymes Angebot.

   ![Dialogfeld für neue anonyme Angebote in der Kategorie Best Offer mit der Bezeichnung Best Offer #1](assets/offer_inbound_fallback_example_029.png)

1. Definieren Sie im Tab **[!UICONTROL Eignung]** die Gewichtung des Angebots in Abhängigkeit von den diversen Anwendungskontexten.

   ![Registerkarte „Eignung“ des besten Angebots #1 anonymes Angebot mit Gewichtungen für die Startseite und die Speicherseite](assets/offer_inbound_fallback_example_030.png)

1. Konfigurieren Sie nun den Angebotsinhalt im entsprechenden Tab.**&#x200B;**

   ![Registerkarte „Inhalt“ eines anonymen besten Angebots mit dem Titel „Neobank-Bankkonto“ und HTML-Inhalt](assets/offer_inbound_fallback_example_032.png)

1. Wiederholen Sie den Vorgang für das zweite Angebot der Kategorie **Premium**.

   ![Registerkarte „Inhalt“ des zweitbesten Angebots mit dem Titel „Neobank Home Insurance“ und HTML-Inhalt](assets/offer_inbound_fallback_example_031.png)

1. Markieren Sie die Kategorie **Partner** und erstellen Sie das erste anonyme Angebot der Kategorie.
1. Konfigurieren Sie nun den Angebotsinhalt im entsprechenden Tab.**&#x200B;**

   ![Registerkarte „Inhalt“ des anonymen Partnerangebots mit dem Titel &quot;Neo Weekly“ und &quot;HTML Content“](assets/offer_inbound_fallback_example_033.png)

1. Definieren Sie im Tab **[!UICONTROL Eignung]** die Gewichtung des Angebots in Abhängigkeit von den diversen Anwendungskontexten.

   ![Registerkarte „Eignung“ des Angebots für anonyme Partnermedien mit einer Gewichtung von 3 für Homepage](assets/offer_inbound_fallback_example_034.png)

1. Erstellen Sie analog das zweite Angebot der Kategorie **Partner**.

   ![Registerkarte „Inhalt“ des zweiten anonymen Partnerangebots mit dem Titel „Exkursion“ und HTML-Inhalten](assets/offer_inbound_fallback_example_035.png)

1. Definieren Sie im Tab **[!UICONTROL Eignung]** die gleiche Gewichtung wie für das erste Angebot dieser Kategorie, damit die Angebote abwechselnd auf der Webseite angezeigt werden.

   ![Registerkarte „Eignung“ des zweiten Partnerangebots mit einer Gewichtung von 3 für die Homepage, identisch mit der ersten](assets/offer_inbound_fallback_example_036.png)

1. Lassen Sie alle Angebote den Validierungszyklus durchlaufen, um sie in der Live-Umgebung verfügbar zu machen. Stellen Sie sicher, dass im Zuge der Inhaltsvalidierung je nach Angebot entweder die Platzierung **Partner** oder die Platzierung **Premium** aktiviert wird.

### Konfiguration der Platzierungen für die identifizierte Umgebung {#configure-the-offer-spaces-in-the-identified-environment}

Die auf der Website zu unterbreitenden Angebote für identifizierte Kontakte stammen aus zwei verschiedenen Kategorien: **Bestes Angebot** und **Partner**. In diesem Beispiel möchten wir für jede Kategorie eine eigene Platzierung erstellen.

Erstellen Sie die beiden Platzierungen auf die gleiche Weise wie die anonymen Platzierungen. Siehe [Konfiguration der Platzierungen für die anonyme Umgebung](#configuring-offer-spaces-for-the-anonymous-environment).

1. Gehen Sie in die identifizierte Design-Umgebung und fügen Sie die Platzierungen **Premium** und **Partner** hinzu.
1. Wenden Sie das unter [Konfiguration der Platzierungen für die anonyme Umgebung](#configuring-offer-spaces-for-the-anonymous-environment) beschriebene Verfahren an.

   ![Liste der Platzierungen in der Umgebung: Entwerfen der Umgebung durch Empfänger, wobei die vom Webpartner identifizierte Platzierung offen ist](assets/offer_inbound_fallback_example_005.png)

1. Kreuzen Sie die Option **[!UICONTROL Zu einer anonymen Platzierung wechseln, wenn keine Zielperson identifiziert wurde]** an.

   ![Fallback auf eine anonyme Umgebung, wenn keine Einzelpersonen identifiziert wurden, Option in der Platzierung ausgewählt](assets/offer_inbound_fallback_example_006.png)

1. Wählen Sie mithilfe der Dropdown-Liste die zuvor erstellte anonyme Web-Platzierung aus (siehe [Konfiguration der Platzierungen für die anonyme Umgebung](#configuring-offer-spaces-for-the-anonymous-environment)).

   ![Dropdown-Liste der anonymen Platzierungen für die verknüpfte anonyme Platzierung, wobei der anonyme Webpartner ausgewählt wurde](assets/offer_inbound_fallback_example_007.png)

### Definition der erweiterten Parameter der identifizierten Umgebung {#specifying-the-advanced-settings-of-the-identified-offer-spaces}

Im vorliegenden Beispiel soll der Kontakt über seine E-Mail-Adresse in der Adobe Campaign-Datenbank identifiziert werden. Fügen Sie die Empfänger-E-Mail-Adresse wie folgt in die Platzierung ein:

1. Gehen Sie in der identifizierten Umgebung in den Platzierungsknoten.
1. Wählen Sie die Platzierung **Premium** aus und klicken Sie auf **[!UICONTROL Erweiterte Parameter...]**.

   ![Platzierung mit dem Link „Erweiterte Parameter“ auf der Registerkarte „Zielgruppenidentifizierung“ für das beste Webangebot](assets/offer_inbound_fallback_example_044.png)

1. Klicken Sie im Tab **[!UICONTROL Zielgruppenidentifizierung]** auf **[!UICONTROL Hinzufügen]**.

   ![Registerkarte für die Zielidentifizierung der erweiterten Parameter mit der Schaltfläche „Hinzufügen“ für einen Schlüsselpfad](assets/offer_inbound_fallback_example_046.png)

1. Klicken Sie auf **[!UICONTROL Ausdruck bearbeiten]** und wählen Sie das Feld **[!UICONTROL E-Mail]** aus der Empfängertabelle aus.

   ![Ausdrucksfeldauswahl in der Empfängertabelle bearbeiten, wobei das E-Mail-Feld ausgewählt ist](assets/offer_inbound_fallback_example_047.png)

1. Klicken Sie dann auf **[!UICONTROL OK]**, um das Fenster **[!UICONTROL Erweiterte Parameter]** zu verlassen und die Konfiguration der **Premium**-Platzierung abzuschließen.
1. Wiederholen Sie den Vorgang für die **Partner**-Platzierung.

   ![Vom Webpartner identifizierte Platzierung mit dem @email Schlüsselpfad, der auf der Registerkarte „Erweiterte Parameter - Zielidentifizierung“ festgelegt ist](assets/offer_inbound_fallback_example_048.png)

### Erstellung der Angebotskategorien in der identifizierten Umgebung {#creating-offer-categories-in-an-identified-environment}

Erstellen Sie zwei Angebotskategorien: **Premium** und **Partner**. Jede Kategorie soll zwei personalisierte Angebote enthalten.

1. Markieren Sie hierfür in der identifizierten Umgebung den Knoten **[!UICONTROL Angebotskatalog]**.
1. Fügen Sie wie in der anonymen Umgebung zwei **[!UICONTROL Angebotskategorie]**-Ordner mit **Best Offer** und **Partner** als Kennzeichnungen hinzu.

   ![Umgebung - Empfänger-Design-Baumstruktur mit den Kategorien „Best Offer“ und „Partner“, die die Besucherumgebung widerspiegelt](assets/offer_inbound_fallback_example_009.png)

### Erstellung personalisierter Angebote {#creating-personalized-offers}

Erstellen Sie nun in jeder Kategorie zwei Angebote, d. h. vier Angebote insgesamt. Gehen Sie wie folgt vor:

1. Markieren Sie die Kategorie **Premium** und erstellen Sie ein erstes personalisiertes Angebot.

   ![Dialogfeld „Neues Angebot“ in der identifizierten Kategorie „Best Offer“ unter Verwendung der Vorlage „Neues Angebot (emptyOffer)“, Bezeichnung „Best Offer“ #1](assets/offer_inbound_fallback_example_011.png)

1. Definieren Sie im Tab **[!UICONTROL Eignung]** die Gewichtung des Angebots in Abhängigkeit von den diversen Anwendungskontexten.

   ![Registerkarte „Eignung“ des ersten identifizierten besten Angebots mit Gewichtungen für die Neobank-Homepage und die Banking-Seite](assets/offer_inbound_fallback_example_012.png)

1. Konfigurieren Sie nun den Angebotsinhalt im entsprechenden Tab.**&#x200B;**

   ![Registerkarte „Inhalt“ des personalisierten besten Angebots mit dem Titel Neobank-Bankkonto und einem Angebot für Neobank-Kunden](assets/offer_inbound_fallback_example_013.png)

1. Wiederholen Sie den Vorgang für das zweite Angebot der Kategorie **Premium**.

   ![Registerkarte „Inhalt“ des zweiten personalisierten besten Angebots, Neobank Home Insurance, mit Rückerstattung für Bestandskunden](assets/offer_inbound_fallback_example_014.png)

1. Markieren Sie jetzt die Kategorie **Partner** und erstellen Sie auch hier ein erstes personalisiertes Angebot.

   ![Registerkarte „Inhalt“ des personalisierten Partnerangebots mit dem Titel „Ausflug“ und einem Rabatt von 20 % für Neobank-Kunden](assets/offer_inbound_fallback_example_015.png)

1. Definieren Sie im Tab **[!UICONTROL Eignung]** die Gewichtung des Angebots in Abhängigkeit von den diversen Anwendungskontexten.

   ![Registerkarte „Eignung“ des Partner-Reiseangebots mit einer Gewichtung von 5 für die Neobank-Homepage](assets/offer_inbound_fallback_example_016.png)

1. Erstellen Sie analog das zweite Angebot der Kategorie **Partner**.

   ![Registerkarte „Inhalt“ des zweiten Partnerangebots, Neo Weekly, mit einem Rabatt von 50 % für Neobank-Kunden](assets/offer_inbound_fallback_example_017.png)

1. Definieren Sie im Tab **[!UICONTROL Eignung]** die gleiche Gewichtung wie für das erste Angebot dieser Kategorie, damit die Angebote abwechselnd auf der Webseite angezeigt werden.
1. Lassen Sie alle Angebote den Validierungszyklus durchlaufen, um sie in der Live-Umgebung verfügbar zu machen. Stellen Sie sicher, dass im Zuge der Inhaltsvalidierung je nach Angebot entweder die Platzierung **Partner** oder die Platzierung **Premium** aktiviert wird.

### Konfiguration der Angebotsplatzierungen auf der Website {#configuring-offer-spaces-on-the-web-page}

Die Neobank-Webseite verfügt über drei Platzierungen zur Anzeige von Angeboten: zwei für Angebote der Kategorie **Premium** und eine für Angebote der Kategorie **Partner**.

![Neobank-Startseite für einen angemeldeten Benutzer mit zwei Best-Offer-Frames und einem Partner-Offer-Frame in Sonderangeboten](assets/offer_inbound_fallback_example_038.png)

Gehen Sie wie folgt vor, um die Platzierungen der Angebote in der HTML-Seite der Webpräsenz zu konfigurieren:

1. Fügen Sie im Inhalt der HTML-Seite drei

   Elemente mit einem @id-Attribut ein, dessen Wert es uns ermöglicht, die Angebote in den verschiedenen Platzierungen der Web-Seite aufzurufen.

   ![HTML-Seitenquelle mit den divs ContBO1, ContBO2 und ContPtn, die die drei Platzierungen definieren](assets/offer_inbound_fallback_example_039.png)

1. Im Anschluss daran ist das Script anzugeben, das die Attributwerte definiert.

   ![Script, das die interactionDivs für ContBO1, ContBO2 und ContPtn mit ihren Leerzeichen und Kategorien definiert](assets/offer_inbound_fallback_example_040.png)

   Im vorliegenden Beispiel nehmen **ContBO1** und **ContBO2** den Wert **SPC24** an, d. h. den internen Namen der zuvor in der identifizierten Umgebung erstellten **Premium**-Platzierung. Die Werte **CatBestOffer** bzw. **CatBestOfferAnonym** entsprechen den internen Namen der **Premium**-Kategorie der anonymen bzw. identifizierten Umgebung.

   ![Beste Platzierung OSWebBestOfferIdentified und die besten Angebotskategorien der identifizierten und anonymen Umgebungen](assets/offer_inbound_fallback_example_041.png)

   Des Weiteren nimmt **ContPtn** den Wert **OSWebPartnerIdentified** an, was dem internen Namen der in der identifizierten Umgebung erstellten **Partner**-Platzierung entspricht. **CatPartner** bzw. **CatPartnerAnonym** entsprechen den internen Namen der **Partner**-Kategorie der anonymen bzw. identifizierten Umgebung.

   ![Partnerbereich-OSWebPartnerIdentified und die Kategoriewerte „CatPartner“ und „CatPartnerAnonym“ im Skript](assets/offer_inbound_fallback_example_042.png)

1. Ordnen Sie der Variable **interactionTarget** die Informationen zu, die die Identifizierung des Besuchers ermöglichen, der sich auf der Neobank-Website anmeldet.

   ![InteractionTarget-Variable im Seitenskript auf die E-Mail-Adresse der Person festgelegt, die sich anmeldet](assets/offer_inbound_fallback_example_043.png)

   Die Identifizierung der Person kann anhand eines Browser-Cookies, eines Leseparameters in der URL, der E-Mail-Adresse oder der Kennung der Person erfolgen. Wenn Sie ein anderes Feld der Empfängertabelle als den Primärschlüssel verwenden, definieren Sie es in den erweiterten Parametern der Platzierung. Weitere Informationen hierzu finden Sie unter [Erweiterte Einstellungen der identifizierten Platzierungen angeben](#specifying-the-advanced-settings-of-the-identified-offer-spaces).

1. Fügen Sie die Abfrage-URL ein.

   ![Skript-Aufruf an interaction.js mit env=EnvNeobankIdnRecip, dem identifizierten internen Umgebungsnamen](assets/offer_inbound_fallback_example_049.png)

   Die URL enthält **EnvNeobankIdnRecip**, den internen Namen der identifizierten Umgebung.

Wenn Sie die Web-Seite öffnen, können Sie mit dem Skript die Interaction-Engine aufrufen, um den Inhalt von Angeboten in den relevanten Bereichen der Web-Seite anzuzeigen. Mit nur einer Abfrage des Adobe Campaign-Servers erkennt das Modul die auszuwählende Umgebung, Platzierung und Angebotskategorie.

In diesem Beispiel erkennt die Engine die identifizierte Umgebung (**EnvNeobankIdnRecip**). Für die erste und zweite Platzierung auf der Web-Seite werden die Platzierung (**OSWebBestOfferIdentified**) und die Kategorie **Best Angebot** (**CatBestOffer**) identifiziert. Für die dritte Platzierung werden die Platzierung (**OSWebPartnerIdentified**) und die Kategorie **Partner** (**CatPartner**) angegeben.

Wenn das Modul den Besucher nicht identifizieren kann, wechselt es zu den anonymen Platzierungen, die in den identifizierten Platzierungen referenziert wurden, und zu den anonymen Kategorien (**OC12** bzw. **OC13**), wie im Script angegeben.
