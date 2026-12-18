---
title: Campaign und Adobe Target verwenden
description: Erfahren Sie, wie Sie Campaign und Adobe Target gemeinsam nutzen können
feature: Target Integration
role: Admin, User
level: Beginner, Intermediate
exl-id: 891a9a87-f3a4-405a-87ed-a7703be90a67
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/d5k2eJVXkyK0buudvJfqokZ5q9dPJhcDyiNcKImz-KE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1340'
ht-degree: 73%
---
# Campaign und Adobe Target verwenden

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie ein dynamisches Bild aus Adobe Target einfügen, Umleitungsangebote und Audiences erstellen und eine Experience Targeting-Aktivität erstellen, damit Sie eine dynamische Inhaltsversion anzeigen können, wenn ein Empfänger eine E-Mail öffnet.

>[!ENDSHADEBOX]

Verbinden Sie Campaign und Target, um ein Angebot aus Adobe Target in einen Adobe Campaign-E-Mail-Versand aufzunehmen.

Diese Integration hilft Ihnen wie folgt beim Implementieren von Anwendungsfällen: Wenn ein Empfänger eine per Adobe Campaign gesendete E-Mail öffnet, können Sie mit einem Aufruf an Adobe Target eine dynamische Inhaltsversion anzeigen. Diese dynamische Version wird anhand von bei der E-Mail-Erstellung definierten Regeln berechnet.

>[!NOTE]
>* Im Rahmen der Integration werden nur statische Bilder unterstützt. Die anderen Inhaltstypen können nicht personalisiert werden.
>
>* Wenn Sie Managed Cloud Services verwenden, [kontaktieren Sie Adobe](../start/campaign-faq-comprehensive.md#support), um Experience Cloud Triggers in Campaign zu implementieren.

Mit Adobe Target können folgende Datentypen zum Einsatz kommen:

* Daten aus der Adobe Campaign-Datenbank
* Mit der Besucher-ID in Adobe Target gruppierte Segmente, wenn die verwendeten Daten keinen rechtlichen Beschränkungen unterliegen
* Daten aus Adobe Target (Benutzeragent, IP-Adresse, Daten bezüglich der Geolokalisierung).

## Dynamischen Inhalt einfügen

Im folgenden Beispiel erfahren Sie, wie Sie **ein dynamisches Angebot** aus Adobe Target in eine Adobe Campaign-E-Mail integrieren können.

Wir möchten eine Nachricht erstellen, die ein Bild enthält, das sich je nach Land des Empfängers dynamisch ändert. Die Daten werden bei jeder mbox-Abfrage gesendet und sind abhängig von der IP-Adresse des Besuchers.

Wir möchten, dass eines der Bilder in dieser E-Mail entsprechend den folgenden Benutzererlebnissen dynamisch angepasst wird:

* Die E-Mail wird in Frankreich geöffnet.
* Die E-Mail wird in den USA geöffnet.
* Wenn keine dieser Bedingungen zutrifft, wird ein Standardbild angezeigt.

![E-Mail-Varianten nach Zielgruppe: Standardmäßig werden ein Flugzeug, der französische Eiffelturm und die amerikanische Freiheitsstatue angezeigt](assets/target_4.png)

In Adobe Campaign und Adobe Target müssen folgende Schritte durchgeführt werden:

1. [Einfügen eines dynamischen Angebots in eine E-Mail](#inserting-dynamic-offer)
1. [Erstellen von Umleitungsangeboten](#create-redirect-offers)
1. [Zielgruppen erstellen](#audiences-target)
1. [Experience Targeting-Aktivität erstellen](#creating-targeting-activity)
1. [Vorschau anzeigen und Nachricht senden](#preview-send-email)

### Einfügen eines dynamischen Angebots in eine E-Mail {#inserting-dynamic-offer}

Definieren Sie in Adobe Campaign die Zielgruppe und den Inhalt Ihrer E-Mail. Sie können ein dynamisches Bild aus Adobe Target einfügen.

Geben Sie dazu die URL des Standardbilds an, den Speicherort und die Felder, die an Adobe Target übermittelt werden sollen.

In Adobe Campaign gibt es zwei Möglichkeiten, ein dynamisches Bild von Target in eine E-Mail einzufügen:

* Wenn Sie den Digital Content Editor verwenden, wählen Sie ein vorhandenes Bild und dann aus der Symbolleiste **[!UICONTROL Einfügen]** > **[!UICONTROL Dynamisches Bild von Adobe Target]**.

  ![Digital Content Editor mit Auswahl von „Dynamisches Bild von Adobe Target&quot; im Menü der Bildsymbolleiste](assets/target_5.png)

* Wenn Sie den Standardeditor verwenden, platzieren Sie den Cursor an die Stelle, an der das Bild eingefügt werden soll, und wählen Sie aus dem Dropdown-Menü &quot;Personalisierung&quot; **[!UICONTROL Einfügen]** > **[!UICONTROL Dynamisches Bild von Adobe Target...]**.

  ![Standardeditor, bei dem im Personalisierungsmenü die Option „Von Adobe Target bereitgestellte dynamische Bilder einschließen“ ausgewählt wurde](assets/target_12.png)

Anschließend können Sie die Bildparameter definieren:

* Die URL des **[!UICONTROL Standardbilds]** ist das Bild, das angezeigt wird, wenn keine der Bedingungen erfüllt ist. Sie können auch ein Bild aus Ihrer Assets-Bibliothek verwenden.
* Der **[!UICONTROL Zielspeicherort]** ist der Name des Speicherorts Ihres dynamischen Angebots. Sie müssen diesen Speicherort später in Ihrer Adobe Target-Aktivität auswählen.
* Mit der **[!UICONTROL Landingpage]** können Sie das Standardbild zu einer standardmäßigen Landingpage umleiten. Diese URL gilt nur, wenn in der letzten E-Mail das Standardbild angezeigt wird. Das ist optional.
* Die **[!UICONTROL zusätzlichen Entscheidungsparameter]** definieren die Zuordnung zwischen den in den Adobe Target-Segmenten definierten Feldern und den Feldern in Adobe Campaign. Die in Adobe Campaign verwendeten Felder müssen zuvor in der Rawbox angegeben werden. In unserem Beispiel haben wir das Feld &quot;Country&quot; (Land) hinzugefügt.

Wenn Sie in Ihren Einstellungen in Adobe Target Berechtigungen auf Unternehmensebene verwenden, fügen Sie in diesem Feld die entsprechende Eigenschaft hinzu. Weitere Informationen zu Target Enterprise-Berechtigungen finden Sie in der [Dokumentation zu Adobe Target](https://experienceleague.adobe.com/de/docs/target/using/administer/manage-users/enterprise/properties-overview#administer){target="_blank"}.

![Fügen Sie ein vom Adobe Target-Dialogfeld bereitgestelltes Bild mit Standardbild, Zielspeicherort, Landingpage und Entscheidungsparametern ein](assets/target_13.png)

### Erstellen von Umleitungsangeboten {#create-redirect-offers}

In Adobe Target können Sie für ein Angebot unterschiedliche Versionen erstellen. Für jedes Benutzererlebnis können Sie ein spezifisches Umleitungsangebot definieren und ein anderes Bild wählen.

In unserem Fall benötigen wir zwei Umleitungsangebote. Das dritte (das Standardangebot) wird in Adobe Campaign definiert.

1. Um in Target Standard ein neues Umleitungsangebot zu erstellen, klicken Sie auf dem Tab **[!UICONTROL Inhalt]** auf **[!UICONTROL Code-Angebote]**.

1. Klicken Sie auf **[!UICONTROL Erstellen]** und dann auf **[!UICONTROL Umleitungsangebot]**.

   ![Registerkarte &quot;Adobe Target-Angebote“, Code-Angebote, mit hervorgehobener Option „Angebot erstellen“ und „Umleitungsangebot“](assets/target_9.png)

1. Geben Sie einen Namen für das Angebot und die URL Ihres Bildes ein.

   ![Adobe Target erstellt ein Umleitungsangebotsformular, wobei das Feld „Name“ auf „Französische Zielgruppe“ und das Feld „Umleitungs-URL“ eingestellt ist](assets/target_6.png)

1. Führen Sie dieselben Schritte für das andere Umleitungsangebot durch. Weitere Informationen hierzu finden Sie in dieser [Dokumentation zu Adobe Target](https://experienceleague.adobe.com/docs/target/using/experiences/offers/offer-redirect.html?lang=de#experiences){target="_blank"}.

### Zielgruppen erstellen {#audiences-target}

Erstellen Sie in Adobe Target die zwei Zielgruppen, in die die Besucher Ihres Angebots unterteilt werden und denen die unterschiedlichen Inhalte präsentiert werden. Fügen Sie für jede Zielgruppe eine Regel hinzu, um festzulegen, wer das Angebot sehen kann.

1. Um in Target eine neue Audience zu erstellen, klicken Sie auf dem Tab **[!UICONTROL Zielgruppen]** auf **[!UICONTROL Zielgruppe erstellen]**.

   Registerkarte ![Adobe Target-Zielgruppen mit hervorgehobener Schaltfläche „Zielgruppe erstellen“](assets/audiences_1.png)

1. Fügen Sie Ihrer Zielgruppe einen Namen hinzu.

   ![Dialogfeld „Neue Adobe Target-Zielgruppe“ mit dem Feld „Zielgruppenname“ und der Schaltfläche „Regel hinzufügen“](assets/audiences_2.png)

1. Klicken Sie auf **[!UICONTROL Regel hinzufügen]** und wählen Sie eine Kategorie aus. Die Regel verwendet bestimmte Kriterien, um die Besuchenden anzusprechen. Sie können die Regeln verfeinern, indem Sie Bedingungen hinzufügen oder neue Regeln in anderen Kategorien erstellen.

1. Führen Sie dieselben Schritte für die anderen Zielgruppen durch.

### Experience Targeting-Aktivität erstellen {#creating-targeting-activity}

Wir müssen in Adobe Target eine Experience Targeting-Aktivität erstellen, die diversen Erlebnisse definieren und sie mit den entsprechenden Angeboten verknüpfen.

Zuerst müssen Sie die Zielgruppe definieren:

1. Um eine Experience Targeting-Aktivität zu erstellen, klicken Sie auf dem Tab **[!UICONTROL Aktivitäten]** auf **[!UICONTROL Aktivität erstellen]** und dann auf **[!UICONTROL Experience Targeting]**.

   ![Registerkarte &quot;Adobe Target-Aktivitäten“ mit hervorgehobenem Menü „Aktivität erstellen“ und hervorgehobenem Erlebnis-Targeting](assets/target_10.png)

1. Wählen Sie **[!UICONTROL Formular]** als **[!UICONTROL Experience Composer]**.

1. Wählen Sie eine Audience aus, indem Sie auf die Schaltfläche **[!UICONTROL Zielgruppe ändern]** klicken.

   ![Schritt „Neue Aktivitätserlebnisse“ mit ausgewählter Option „Zielgruppe ändern“ im Menü „Alle Besucher“](assets/target_10_2.png)

1. Wählen Sie die Zielgruppe aus, die in den vorherigen Schritten erstellt wurde.

   ![Dialogfeld „Zielgruppe auswählen“, in dem die Zielgruppenbibliothek mit allen Besuchern und anderen Zielgruppen aufgelistet ist](assets/target_10_3.png)

1. Erstellen Sie ein weiteres Erlebnis durch Klicken auf **[!UICONTROL Experience Targeting hinzufügen]**.

Fügen Sie dann Inhalt für jede Audience hinzu:

1. Wählen Sie den Namen des Speicherorts, den Sie beim Einfügen des dynamischen Angebots in Adobe Campaign festgelegt haben.

   ![Erlebnis-Targeting-Aktivität mit ausgewähltem v_rawbox-Speicherort in der Liste Select-Speicherort](assets/target_15.png)

1. Klicken Sie auf die Dropdown-Schaltfläche und wählen Sie **[!UICONTROL Umleitungsangebot ändern]** aus.

   ![Inhaltsmenü der Aktivität mit hervorgehobenem Umleitungsangebot für Änderungen](assets/target_content.png)

1. Wählen Sie das zuvor erstellte Umleitungsangebot aus.

   ![Dialogfeld für Select-Umleitungsangebote mit ausgewähltem französischem Zielgruppenangebot und der Schaltfläche Speichern](assets/target_content_2.png)

1. Führen Sie dieselben Schritte für das zweite Erlebnis aus.

Im Fenster **[!UICONTROL Ziel]** finden Sie einen Überblick über Ihre Aktivität. Bei Bedarf können Sie weitere Erlebnisse hinzufügen.

![Target-Schritt mit der Auflistung der französischen Zielgruppe als Erlebnis A und der amerikanischen Zielgruppe als Erlebnis B mit Erlebnis hinzufügen](assets/target_experience.png)

Im Fenster **[!UICONTROL Ziele und Einstellungen]** können Sie Ihre Aktivität personalisieren, indem Sie eine Priorität, ein Ziel oder eine Dauer festlegen.

Im Abschnitt **[!UICONTROL Einstellungen für die Berichterstellung]** können Sie eine Aktion auswählen und die Parameter bearbeiten, anhand derer bestimmt wird, wann die Zielvorgabe erreicht ist.

Schritt mit ![Ziel und Einstellungen, wobei die Zielmetrik auf „Konversion“ gesetzt und eine Mbox für v6_rawbox angezeigt wurde](assets/target_experience_2.png)

## Vorschau anzeigen und Nachricht senden {#preview-send-email}

Sie können nun in Adobe Campaign Ihre E-Mail in der Vorschau ansehen und ihre Darstellung bei verschiedenen Empfängern testen.

Sie werden bemerken, dass sich das Bild entsprechend den unterschiedlichen Erlebnissen ändert.

Jetzt können Sie Ihre E-Mail einschließlich eines dynamischen Angebots von Target versenden.

![E-Mail-Vorschau für Marie Dupont mit dem Eiffelturmbild von Adobe Target für die französische Zielgruppe](assets/target_20.png)
