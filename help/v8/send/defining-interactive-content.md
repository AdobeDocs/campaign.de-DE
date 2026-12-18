---
product: campaign
title: Definieren von interaktiven Inhalten in Adobe Campaign
description: Hier erfahren Sie, wie Sie mit AMP in Adobe Campaign interaktive und dynamische E-Mail-Inhalte definieren können.
feature: Email Design
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 2a8b900b-ce0a-41b1-b4e4-b024ca93052e
TQID: 'https://experienceleague.adobe.com/R-P0T4JskiBJcyqG-Mq9AilPcnHP-SglGbew0JGqJ-0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
subfeature_v2:
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1600'
ht-degree: 83%
---
# Definieren interaktiver Inhalte{#defining-interactive-content}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie AMP für E-Mail-Inhalte erstellen, die Versandanforderungen erfüllen und eine AMP-E-Mail anvisieren und senden, damit Sie das E-Mail-Erlebnis mit komplexen und verwertbaren Inhalten verbessern können.

>[!ENDSHADEBOX]

Mit Adobe Campaign können Sie das interaktive Format [AMP für E-Mail](https://amp.dev/de/about/email/) verwenden, mit dem Sie unter bestimmten Bedingungen dynamische E-Mails senden können.

Mit AMP für E-Mail können Sie Folgendes tun:
* Testen Sie den Versand von AMP-E-Mails nur an bestimmte, entsprechend konfigurierte Adressen.
* Senden Sie AMP-E-Mails an Adressen von Gmail oder Mail.ru, nachdem Sie sich bei den entsprechenden Anbietern registriert haben.

Weitere Informationen zum Testen und Senden von AMP-E-Mails finden Sie unter [Targeting einer AMP-E-Mail](#targeting-amp-email).

Diese Funktion ist über ein dediziertes Package in Adobe Campaign verfügbar. Je nach Ihren Berechtigungen und Ihrem Bereitstellungsmodell können Sie dieses Paket installieren oder sich an Adobe wenden, um es für Sie zu installieren.

## Informationen zu AMP für E-Mail {#about-amp-for-email}

Verwenden Sie das neue Format von **AMP für E-Mail**, um AMP-Komponenten in Ihre Nachrichten einzuschließen und das E-Mail-Erlebnis mit komplexen und verwertbaren Inhalten zu verbessern. Über moderne App-Funktionen, die direkt in E-Mails verfügbar sind, können Empfänger dynamisch mit Inhalten in der Nachricht selbst interagieren.

Beispiel:
* Mit AMP geschriebene E-Mails können interaktive Elemente wie Bilderkarussells enthalten.
* Der Inhalt in der Nachricht bleibt auf dem neuesten Stand.
* Empfänger können auf ein Formular antworten, ohne ihren Posteingang verlassen zu müssen.

AMP for Email ist mit vorhandenen E-Mails kompatibel. Die AMP-Version der Nachricht wird als neuer MIME-Teil in die E-Mail eingebettet, zusätzlich zu HTML und/oder Nur-Text, sodass die Kompatibilität bei allen E-Mail-Clients gewährleistet ist.

Weitere Informationen zum AMP for Email-Format, Spezifikationen und Anforderungen finden Sie in der [AMP-Entwicklerdokumentation](https://amp.dev/documentation/guides-and-tutorials/learn/email-spec/amp-email-format/?format=email).

![Wiedergabesymbol für AMP für E-Mail-Video](assets/do-not-localize/how-to-video.png) [Funktion im Video entdecken](#amp-email-video)

## Wichtige Schritte bei der Verwendung von AMP for Email mit Adobe Campaign {#key-steps-to-use-amp}

Gehen Sie wie folgt vor, um mit Adobe Campaign erfolgreich eine AMP-E-Mail zu testen und zu senden:
1. Erstellen Sie eine E-Mail und erzeugen Sie Ihren AMP-Inhalt in Adobe Campaign. Siehe [Erstellen von AMP-E-Mail-Inhalten mit Adobe Campaign](#build-amp-email-content).
1. Vergewissern Sie sich, dass Sie alle Versandanforderungen der E-Mail-Anbieter, die das AMP-Format unterstützen, befolgen. Siehe [AMP for Email-Versandanforderungen](#amp-for-email-delivery-requirements).
1. Stellen Sie beim Definieren Ihrer Zielgruppe sicher, dass Sie Empfänger auswählen, die das AMP-Format anzeigen können. Siehe [Zielgruppenbestimmung für eine AMP-E-Mail](#targeting-amp-email).

   >[!NOTE]
   >
   >Derzeit können Sie AMP-E-Mails nur an [bestimmte E-Mail-Adressen](#testing-amp-delivery-for-selected-addresses) (zu Testzwecken) oder nach [Registrierung](#delivering-amp-emails-by-registering) mit den unterstützten E-Mail-Clients senden.

1. Senden Sie Ihre E-Mail wie gewohnt. Siehe [Senden einer AMP-E-Mail](#sending-amp-email).

## Erstellen von AMP-E-Mail-Inhalten in Adobe Campaign {#build-amp-email-content}

Gehen Sie wie unten beschrieben vor, um eine E-Mail im AMP-Format zu erstellen.

>[!IMPORTANT]
>
>Achten Sie darauf, dass Sie die in der [AMP-Entwicklerdokumentation](https://amp.dev/documentation/guides-and-tutorials/learn/email_fundamentals/?format=email) beschriebenen AMP-Anforderungen und -Spezifikationen befolgen. Sie können auch die [AMP for Email-Best Practices](https://amp.dev/documentation/guides-and-tutorials/develop/amp_email_best_practices/?format=email) konsultieren.

1. Wählen Sie beim Erstellen Ihres E-Mail-Versands eine beliebige Vorlage aus.

   >[!NOTE]
   >
   >Eine bestimmte AMP-Vorlage enthält ein Beispiel für die Hauptfunktionen, die Sie verwenden können: Produktliste, Karussell, doppelte Anmeldung, Umfrage und erweiterte Server-Anfrage.

1. Klicken Sie auf den Tab **[!UICONTROL AMP-Inhalt]**.

   ![E-Mail-Versand mit hervorgehobener Registerkarte „AMP-Inhalt“ und angezeigtem AMP-Quellcode](assets/amp_tab.png)

1. Bearbeiten Sie den AMP-Inhalt entsprechend Ihren Anforderungen.

   >[!NOTE]
   >
   >Weitere Informationen zum Erstellen Ihrer ersten AMP-E-Mail finden Sie in der [AMP-Entwicklerdokumentation](https://amp.dev/documentation/guides-and-tutorials/start/create_email/?format=email).

   Beispielsweise können Sie die Produktlistenkomponente aus der AMP-Vorlage verwenden und eine Liste der Produkte aus einem Drittanbietersystem oder auch innerhalb von Adobe Campaign verwalten. Wenn Sie einen Preis oder ein anderes Element anpassen, wird die Änderung automatisch angezeigt, wenn Empfänger die E-Mail über ihr Postfach öffnen.

1. Personalisieren Sie Ihren AMP-Inhalt nach Bedarf, wie Sie es normalerweise mit dem HTML-Format in Adobe Campaign tun würden, mithilfe von Personalisierungsfeldern und Gestaltungsbausteinen.

   ![AMP-Inhaltseditor mit einem hervorgehobenen Personalisierungsfeld für den Vornamen des Empfängers im Code](assets/amp_tab_perso.png)

1. Nachdem Sie die Bearbeitung abgeschlossen haben, wählen Sie den gesamten AMP-Inhalt aus und kopieren Sie ihn in den Web-basierten [AMP-Validator](https://validator.ampproject.org) oder eine ähnliche Website.

   >[!NOTE]
   >
   >Wählen Sie **AMP4 EMAIL** aus der Dropdown-Liste oben im Bildschirm.

   ![AMP-Validator mit ausgewähltem AMP4EMAIL-Format und fehlgeschlagener Validierung mit Liste der nicht zulässigen relativen URLs](assets/amp_validator.png)

   Fehler werden inline markiert.

   >[!NOTE]
   >
   >Der AMP-Editor von Adobe Campaign ist nicht für die Inhaltsvalidierung vorgesehen. Verwenden Sie eine externe Website, z. B. den [Web-basierten AMP-Validator](https://validator.ampproject.org), um zu prüfen, ob Ihre Inhalte korrekt sind.

1. Nehmen Sie die erforderlichen Änderungen vor, bis der AMP-Inhalt die Validierung besteht.

   ![AMP-Validator mit ausgewähltem AMP4EMAIL-Format und hervorgehobenem Validierungsstatus: BESTANDEN](assets/amp_validator_pass.png)

1. Um eine Vorschau Ihres Inhalts anzuzeigen, kopieren Sie den validierten Inhalt in [AMP-Playground](https://playground.amp.dev) oder eine ähnliche Website.

   >[!NOTE]
   >
   >Stellen Sie sicher, dass Sie in der Dropdown-Liste oben im Bildschirm **AMP for Email** auswählen.

   ![AMP Playground mit AMP für E-Mail ausgewählt und rechts eine gerenderte Vorschau der E-Mail](assets/amp_playground.png)

   >[!NOTE]
   >
   >Sie können die Vorschau Ihrer AMP-Inhalte nicht direkt in Adobe Campaign anzeigen. Verwenden Sie eine externe Website wie [AMP Playground](https://playground.amp.dev).

1. Gehen Sie zurück zu Adobe Campaign und kopieren Sie den validierten Inhalt in den Tab **[!UICONTROL AMP-Inhalt]**.

1. Wechseln Sie zum Tab **[!UICONTROL HTML-Inhalt]** oder **[!UICONTROL Textinhalt]** und definieren Sie Inhalte für mindestens eines dieser beiden Formate.

   >[!IMPORTANT]
   >
   >Wenn Ihre E-Mail neben dem AMP-Inhalt keine HTML- oder Nur-Text-Version enthält, kann sie nicht gesendet werden.

## AMP for Email-Versandanforderungen {#amp-for-email-delivery-requirements}

Beim Erstellen Ihres AMP-Inhalts in Adobe Campaign müssen Sie die Bedingungen für den Versand einer dynamischen E-Mail erfüllen, die je nach E-Mail-Anbieter Ihrer Empfänger gelten.

Derzeit unterstützen zwei E-Mail-Anbieter Tests in diesem Format: Gmail und Mail.ru.

Alle Schritte und Spezifikationen, die zum Testen des Versands mit dem AMP-Format in Gmail-Konten erforderlich sind, werden in der entsprechenden Entwicklerdokumentation von [Gmail](https://developers.google.com/gmail/ampemail?) und [Mail.ru](https://postmaster.mail.ru/amp) beschrieben.

Insbesondere müssen folgende Anforderungen erfüllt sein:
* Befolgen Sie die jeweiligen AMP-Sicherheitsanforderungen für [Gmail](https://developers.google.com/gmail/ampemail/security-requirements) und [Mail.ru](https://postmaster.mail.ru/amp/#howto).
* Der AMP-MIME-Teil muss ein [gültiges AMP-Dokument](https://amp.dev/documentation/guides-and-tutorials/learn/validation-workflow/validate_emails/?format=email) enthalten.
* Der AMP-MIME-Teil muss kleiner als 100 KB sein.

Sie können auch die Dokumentation [Tipps und bekannte Einschränkungen für GMail](https://developers.google.com/gmail/ampemail/tips) einsehen.

## Zielgruppenbestimmung für eine AMP-E-Mail {#targeting-amp-email}

Derzeit können Sie das Senden einer AMP-E-Mail in zwei Schritten testen:

1. Mit Adobe Campaign können Sie den Versand einer dynamischen AMP-E-Mail an ausgewählte E-Mail-Adressen, die entsprechend konfiguriert wurden, testen, um deren Inhalt und Verhalten zu überprüfen. Siehe [Testen des AMP-E-Mail-Versands für ausgewählte Adressen](#testing-amp-delivery-for-selected-addresses).

1. Nach dem Test können Sie einen Versand oder eine Kampagne als Teil des Programms &quot;AMP for Email&quot; senden, indem Sie sich bei den entsprechenden E-Mail-Anbietern registrieren und Ihre Absender-Domain auf die Zulassungsliste setzen lassen. Siehe [Senden von AMP-E-Mails durch Registrierung bei einem E-Mail-Anbieter](#delivering-amp-emails-by-registering).

### Testen des AMP-E-Mail-Versands für ausgewählte Adressen {#testing-amp-delivery-for-selected-addresses}

Sie können das Senden dynamischer Nachrichten von Adobe Campaign an ausgewählte E-Mail-Adressen testen.

>[!NOTE]
>
>Zurzeit unterstützen nur Gmail und Mail.ru ein Testen des AMP-Formats.

Für Gmail müssen Sie zunächst die verwendete(n) Absenderadresse(n) auf die Zulassungsliste setzen, um den Versand aus Adobe Campaign für die anvisierten Gmail-Konten zu ermöglichen.

Gehen Sie dazu wie folgt vor:
1. Stellen Sie sicher, dass die Option zum Aktivieren dynamischer E-Mail bei den entsprechenden E-Mail-Anbietern aktiviert ist.
1. Kopieren Sie die im Feld **[!UICONTROL Von]** des Versands angezeigte Absenderadresse und fügen Sie sie in den entsprechenden Bereich der Kontoeinstellungen Ihres E-Mail-Anbieters ein.

Weitere Informationen finden Sie in der Entwicklerdokumentation zu [Gmail](https://developers.google.com/gmail/ampemail/testing-dynamic-email).

![E-Mail-Parameter mit hervorgehobenem Feld „Von“ auf der Registerkarte „AMP-Inhalt“](assets/amp_from_field.png)

Gehen Sie zum Testen des Versands einer AMP-E-Mail an eine Mail.ru-Adresse vor, wie in der [Entwicklerdokumentation zu Mail.ru](https://postmaster.mail.ru/amp/#howto) beschrieben (Abschnitt **Wenn Sie ein Benutzer sind**).

### Versand von AMP-E-Mails durch Registrierung bei einem E-Mail-Anbieter {#delivering-amp-emails-by-registering}

Sie können mit dem Versand dynamischer E-Mails experimentieren, indem Sie sich bei den unterstützten E-Mail-Anbietern registrieren, um Ihre Absender-Domain der Zulassungsliste hinzufügen zu lassen.

>[!NOTE]
>
>Zurzeit unterstützen nur Gmail und Mail.ru das AMP-Format.

Nach einem Test mit wenigen Adressen können Sie AMP-E-Mails an beliebige Gmail-Adressen senden. Dazu müssen Sie sich bei Google registrieren und auf Antwort warten. Befolgen Sie die Schritte, die in der Entwicklerdokumentation zu [Gmail](https://developers.google.com/gmail/ampemail/register) beschrieben werden. Nach erfolgreicher Registrierung werden Sie autorisierter Absender.

Um AMP-E-Mails an Mail.ru-Adressen zu senden, befolgen Sie die in der [Mail.ru-Entwicklerdokumentation](https://postmaster.mail.ru/amp/#howto) aufgelisteten Anforderungen und Schritte (Abschnitt **Wenn Sie ein E-Mail-Absender sind**).

## Senden einer AMP-E-Mail {#sending-amp-email}

Sobald Ihr AMP-Inhalt und Fallback fertig sind und Sie eine kompatible Zielgruppe definiert haben, können Sie die E-Mail wie gewohnt senden.

Derzeit unterstützen nur Gmail und Mail.ru das AMP-Format (unter bestimmten Bedingungen). Sie können Adressen von anderen E-Mail-Anbietern als Ziele auswählen; sie werden jedoch die HTML- oder Textversion Ihrer E-Mail erhalten.

>[!IMPORTANT]
>
>Wenn Ihre E-Mail neben dem AMP-Inhalt keine HTML- oder Nur-Text-Version enthält, kann sie nicht gesendet werden.

Bei passenden Empfängern wird die AMP-Version der E-Mail in ihrem Postfach angezeigt.

Wenn Sie beispielsweise eine Produktliste in Ihrer E-Mail eingefügt haben und die Preise in einem Drittanbietersystem bearbeiten, werden die Preise automatisch angepasst, sobald diese Empfänger die E-Mail in ihrem Postfach erneut öffnen.

>[!NOTE]
>
>Standardmäßig ist die Option **[!UICONTROL AMP-Einbindung]** auf **[!UICONTROL Nein]** gesetzt.

## Anleitungsvideo {#amp-email-video}

Im folgenden Video wird erläutert, wie Sie AMP in Adobe Campaign aktivieren und nutzen können.

>[!VIDEO](https://video.tv.adobe.com/v/32952?captions=ger&quality=12&learn=on)
