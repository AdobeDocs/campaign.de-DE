---
product: campaign
title: Personalisierte Gutscheine
description: Erfahren Sie, wie Sie personalisierte Gutscheine erstellen und einfügen
feature: Personalization
role: User
version: Campaign v8, Campaign Classic v7
exl-id: d5af1f98-42e8-4909-b2e6-be65c50c9874
TQID: 'https://experienceleague.adobe.com/RTn-nTK3YjtekmBU9BcSIK05n0eJX2EImRsJlHAUG48'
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
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1276'
ht-degree: 72%
---
# Personalisierte Gutscheine{#personalized-coupons}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie anonyme und individuelle Gutscheine erstellen, einen Gutschein in einen E-Mail-Versand einfügen und unzureichende Gutscheine verwalten können, damit Sie Ihren Empfängern einen größeren Wert für Produkte und Services bieten können.

>[!ENDSHADEBOX]

Indem Sie Coupons zu Ihren Sendungen hinzufügen, können Ihre Empfängerinnen und Empfänger einen größeren Wert aus Ihren Produkten und Services erzielen. Mit dem Campaign-Coupon-Modul können Sie eine Reihe von Coupons erstellen, die Sie künftigen Marketing-Angeboten hinzufügen möchten. Wenn Sie bereit zum Erstellen eines Versands sind, weisen Sie die entsprechenden Coupons zu. Da Coupons für einen bestimmten Zeitraum gültig sind, ist ein zugewiesener Coupon eindeutig mit der Versandnachricht verknüpft. Außerdem bestätigt Campaign vor Durchführen des Versands, dass ausreichend Coupons für die Anzahl der Nachrichten vorhanden sind.

>[!AVAILABILITY]
>
>Die Couponverwaltung ist in Campaign v8 nicht im Kontext einer Enterprise-Bereitstellung (FFDA) verfügbar. Weitere Informationen finden Sie in der [Dokumentation zu Campaign v8](../architecture/enterprise-deployment.md).

Die Couponverwaltung basiert auf einem Kit, das installiert werden muss. Um festzustellen, ob Sie dieses Kit zur Couponverwaltung installiert haben, gehen Sie zu **[!UICONTROL Administration > Konfiguration > Kit-Verwaltung > Installierte Kits.]**

Coupondaten können im CSV- und XML-Format importiert und exportiert werden. [Weitere Informationen](../start/import.md).

## Erstellen eines Coupons {#creating-a-coupon}

Für die Erstellung von Coupons bietet Ihnen das Couponverwaltungsmodul zwei Möglichkeiten:

* **Anonym**: ein Standardgutschein für ausgewählte Empfänger oder Empfängerlisten
* **Individuell**: ein personalisierter Gutschein für ausgewählte Empfänger

Bevor Sie die folgenden Schritte ausführen, entscheiden Sie sich für einen Gutscheintyp:

1. Wählen Sie im Campaign-Navigationsbaum **[!UICONTROL Ressourcen > Kampagnenverwaltung > Coupons]**.

   ![Kampagnenstruktur mit Ressourcen, erweiterte Kampagnenverwaltung und ausgewähltem Couponknoten](assets/deliv_coup_01.png)

1. Klicken Sie auf die Schaltfläche **[!UICONTROL Neu]**.
1. Geben Sie den Namen des Coupons im Feld **[!UICONTROL Bezeichnung]** ein. In das Feld **[!UICONTROL Couponcode]** wurde automatisch ein eindeutiger Code eingefügt. Sie können den Code beibehalten oder einen neuen eingeben.

   ![Couponliste und Registerkarte „Allgemein“ eines Coupons mit den Feldern „Bezeichnung“, „Couponcode“, „Coupontyp“, „Startdatum“ und „Enddatum“](assets/deliv_coup_02.png)

1. Wählen Sie das **[!UICONTROL Startdatum]** und das **[!UICONTROL Enddatum]**, um den Gültigkeitszeitraum des Gutscheins festzulegen.
1. Wählen Sie in **[!UICONTROL Coupontyp]** zwischen einem anonymen und einem individuellen Gutschein.

   **[!UICONTROL Anonyme Gutscheine]**: Anonyme Gutscheine sind für alle Empfänger gleich. Bestätigen Sie im Menü **Coupontyp** Ihre Auswahl eines anonymen Gutscheins und wählen Sie danach **Speichern**, um den Gutschein zu erstellen.

   **[!UICONTROL Individueller Coupon]**: Ein individueller Coupon kann mit zusätzlichen Coupon-Codes weiter personalisiert werden. Nehmen wir beispielsweise an, ein individueller Coupon wird für einen Abverkauf in einem Sportgeschäft erstellt. Die Liste der Empfängerinnen und Empfänger ist jedoch lang und sie teilen nicht alle dasselbe Interesse für eine bestimmte Sportart. Sie können den individuellen Coupons Code-Namen basierend auf der Sportart (z. B. Fußball, American Football, Baseball usw.) hinzufügen und jeden Code an die entsprechenden Empfängerinnen und Empfänger schicken.

   1. Bei der Auswahl individueller Gutscheine erscheint links unten ein neuer Coupons-Tab. Wählen Sie in diesem **[!UICONTROL Coupons]**-Tab **[!UICONTROL Hinzufügen]** aus.
   1. Geben Sie für den individuellen Gutschein einen eindeutigen Code ein, wenn Sie vom Pop-up dazu aufgefordert werden.
   1. Klicken Sie auf **[!UICONTROL Speichern]**, um den Gutschein zu erstellen.

   Weitere Informationen zum Tab „Gutscheine“ finden Sie unter [Konfigurieren von individuellen Gutscheinen](#configuring-individual-coupons).

   >[!NOTE]
   >
   >Individuelle Gutscheine können gesammelt importiert werden. Weitere Informationen zum Importieren und Exportieren finden Sie unter [Erste Schritte mit Profilen](../start/import.md).

### Konfigurieren von individuellen Gutscheinen {#configuring-individual-coupons}

![Registerkarte „Gutscheine“ eines Gutscheins, auf der einzelne Gutscheincodes mit jeweils einem Status „Verfügbar“ aufgelistet sind](assets/deliv_coup_03.png)

Die Registerkarte „Coupons“ ist nur für individuelle Coupons verfügbar. Nachdem ein Coupon mit einem Versand verknüpft wurde, werden in der Registerkarte „Coupons“ folgende Details angezeigt:

* **[!UICONTROL Status]**: Verfügbarkeit des Gutscheins
* **[!UICONTROL Eingelöst am]**: das Datum, an dem der Gutschein eingelöst wurde
* **[!UICONTROL Kanal]**: der für den Versand des Gutscheins verwendete Kanal
* **[!UICONTROL Adresse]**: die E-Mail-Adresse der Empfänger

Die Werte für **[!UICONTROL Status]**, **[!UICONTROL Kanal]** und **[!UICONTROL Adresse]** werden automatisch ausgefüllt. Nur die Werte für **[!UICONTROL Eingelöst am]** werden nicht von Campaign abgerufen. Sie können aber durch den Import einer Datei eingefügt werden, in der die Details für die Gutscheineinlösung enthalten sind.

## Einfügen eines Gutscheins in einen E-Mail-Versand {#inserting-a-coupon-into-an-email-delivery}

Im folgenden Beispiel wird von der Startseite aus ein Versand erstellt. Detaillierte Anweisungen zum Erstellen eines Versands finden Sie unter [Senden von E-Mails mit Adobe Campaign](email.md).
1. Gehen Sie zu **[!UICONTROL Kampagnen]** und wählen Sie **[!UICONTROL Sendungen]** aus.
1. Wählen Sie **[!UICONTROL Erstellen]** aus.

   ![Versandliste auf der Registerkarte „Kampagnen“ mit hervorgehobener Schaltfläche „Erstellen“](assets/deliv_coup_04.png)

1. Geben Sie im **[!UICONTROL Titelfeld]** einen Namen ein und wählen Sie **[!UICONTROL Fortfahren]** aus.
1. Wählen Sie **[!UICONTROL An]** aus, um Empfänger hinzuzufügen.
1. Wählen Sie **[!UICONTROL Hinzufügen]** aus, um Empfänger für den Versand auszuwählen. Wählen Sie nach der Auswahl der Empfänger **[!UICONTROL OK]**, um zum Versand zurückzukehren.

   ![Dialogfeld &quot;Select-Ziel“ auf der Registerkarte „Hauptzielgruppe“ mit hervorgehobener Schaltfläche „Hinzufügen“](assets/deliv_coup_05.png)

1. Geben Sie einen Betreff ein und fügen Sie der Nachricht einen Inhalt hinzu.

   ![Versand-Editor mit Betreff und HTML-Inhalt für die Gutschein-E-Mail](assets/deliv_coup_06.png)

1. Wählen Sie in der Symbolleiste **[!UICONTROL Eigenschaften]** und danach den Tab **[!UICONTROL Erweitert]** aus.
1. Wählen Sie das Ordnersymbol für **[!UICONTROL Couponverwaltung]** aus.

   ![Registerkarte „Erweitert“ der Versandeigenschaften mit dem Ordnersymbol neben dem Couponfeld in der Couponverwaltung](assets/deliv_coup_07.png).

1. Wählen Sie den Gutschein und danach **[!UICONTROL OK]** aus. Wählen Sie erneut **[!UICONTROL OK]** aus.

   ![Dialogfeld zur Couponauswahl mit der Liste der Coupondokumente mit ausgewählten Fußballcoupons](assets/deliv_coup_08.png)

1. Klicken Sie auf die Nachricht, um zu kennzeichnen, wo Sie den Gutschein platzieren möchten.

   ![HTML-Inhaltseditor mit platziertem Cursor an der Stelle, an der der Couponcode eingefügt werden soll](assets/deliv_coup_09.png)

1. Wählen Sie das Personalisierungssymbol aus, um je nach Gutscheintyp die folgende Auswahl zu treffen:

   * Anonymer Gutschein: **[!UICONTROL Coupon > Couponcode]**

     ![Personalization-Menü mit Coupon und anschließend Couponcode für einen anonymen Coupon](assets/deliv_coup_10.png)

   * Individueller Gutschein: **[!UICONTROL Couponwert > Couponcode]**

     ![Personalization-Menü mit Couponwert und ausgewähltem Couponcode für einen individuellen Gutschein](assets/deliv_coup_11.png)

     Der Coupon wird nicht über den von Ihnen zugewiesenen Namen in die Nachricht eingefügt, sondern in Form von Code. Der Code wird im vorkonfigurierten Datenmodell von Campaign verwendet.

   ![E-Mail-Inhalt mit dem eingefügten Coupon-Code-Skript, couponValue.couponCode, hervorgehoben](assets/deliv_coup_12.png)

1. Führen Sie einen Test durch, um den von Ihnen dem Gutschein zugewiesenen Namen zu überprüfen. Klicken Sie dazu auf der Registerkarte **[!UICONTROL Vorschau]** auf **[!UICONTROL Personalisierung testen]**. Wählen Sie eine Empfängerin bzw. einen Empfänger für den Test aus.

   ![Registerkarte „Vorschau“ mit geöffnetem Personalisierungsmenü „Test“ und hervorgehobener Empfängeroption](assets/deliv_coup_13.png)

   Nach dem Test sollte auf dem Gutschein der zugewiesene Name anstatt des Codes angezeigt werden.

   ![Vorschau der E-Mail mit dem Couponcode Trynow im Nachrichtentext angezeigt](assets/deliv_coup_14.png)

1. Klicken Sie in der Symbolleiste links oben auf **[!UICONTROL Senden]** und wählen Sie aus, wie Sie die Nachricht senden möchten.

   ![Senden Sie mit der Option So bald wie möglich versenden und der Schaltfläche Analysieren an das Hauptzieldialogfeld des Versands](assets/deliv_coup_15.png)

1. Klicken Sie auf **[!UICONTROL Analysieren]**. Wenn im Analyseprotokoll bestätigt wird, dass für alle Empfänger genügend Gutscheine vorhanden sind, versenden Sie die Nachrichten durch die Auswahl von **[!UICONTROL Absendung bestätigen]**.

   ![Versandanalyseprotokoll mit 2 wiederverwerteten Coupons und der Schaltfläche „Versand bestätigen“ verfügbar](assets/deliv_coup_16.png)

>[!NOTE]
>
>Anweisungen zum Verwalten unzureichender Coupons für einen Versand finden Sie unter [Verwalten unzureichender Coupons](#managing-insufficient-coupons).

So prüfen Sie, ob der Versand erfolgreich war:

1. Gehen Sie zu **[!UICONTROL Explorer > Ressourcen > Kampagnenverwaltung > Coupons]**.
1. Wählen Sie den Tab **[!UICONTROL Sendungen]**.

   ![Registerkarte „Sendungen“ eines Coupons, auf der die Sendungen aufgelistet sind, die ihn verwenden, einschließlich Status und Nachrichtenanzahl](assets/deliv_coup_17.png)

   Eine erfolgreiche Sendung ist im Status als **[!UICONTROL Abgeschlossen]** gekennzeichnet.

>[!NOTE]
>
>Standardmäßig verwendet das Modul zur Couponverwaltung eine **nms:recipient**-Tabelle. [Weitere Informationen](../dev/datamodel.md#ootb-profiles).
>
>[Auf dieser Seite](../dev/custom-recipient.md) erfahren Sie, wie Sie eine benutzerdefinierte Empfängertabelle verwenden.

## Verwalten bei unzureichender Anzahl von Gutscheinen {#managing-insufficient-coupons}

Die Versandanalyse wird angehalten, wenn weniger Coupons als Nachrichten vorhanden sind. In diesem Fall können Sie weitere Coupons importieren oder die Anzahl der Nachrichten einschränken. Folgen Sie den nachfolgenden Anweisungen, wenn Sie die Anzahl der Nachrichten begrenzen möchten.

1. Gehen Sie zum E-Mail-Versand-Fenster.
1. Wählen Sie **[!UICONTROL An]**.
1. Gehen Sie unter **[!UICONTROL Auswahl der Zielgruppe]** zum Tab **[!UICONTROL Ausschlüsse]**.

   ![Dialogfeld &quot;Select-Ziel“ mit hervorgehobener Registerkarte „Ausschlüsse“ und hervorgehobener Schaltfläche „Link für Ausschlusseinstellungen bearbeiten“](assets/deliv_coup_18.png)

1. Wählen Sie im Bereich für die Einstellungen der Ausschlüsse **[!UICONTROL Bearbeiten]** aus.
1. Geben Sie die Anzahl der zu sendenden Nachrichten in **[!UICONTROL Versand begrenzen auf … Nachrichten]** ein und klicken Sie auf **[!UICONTROL OK]**. Sie können den Versand jetzt durchführen.

   ![Dialogfeld mit den Ausschlusseinstellungen, wobei das Feld Versand auf 20 Nachrichten beschränken hervorgehoben wurde](assets/deliv_coup_19.png)

>[!NOTE]
>
>Bei der Verwaltung einer beschränkten Anzahl von Coupons können Sie Ihren Versand durch einen Versand-Workflow gemäß Ihren Kriterien aufspalten. Diese Vorgehensweise ist empfehlenswert, wenn Sie Coupons an eine ausgewählte Population senden möchten, ohne die Zielgruppe einzuschränken.
