---
title: Konfigurieren von E-Mail-Parametern in Adobe Campaign
description: Erfahren Sie mehr zu den Optionen und Einstellungen, die spezifisch für den E-Mail-Versand in Adobe Campaign sind.
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: ad75f01e-2c6c-4607-b15a-8870d399002a
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1131'
ht-degree: 53%
---
# E-Mail-Parameter {#email-parameters}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Nachrichtenformate auswählen, die Zeichenkodierung festlegen und die Abmeldung mit einem Klick aktivieren können, damit Sonderzeichen ordnungsgemäß angezeigt werden und die Beschwerderate gesenkt wird, während Sie gleichzeitig Ihren Ruf schützen.

>[!ENDSHADEBOX]

In diesem Abschnitt werden die in den Versandeigenschaften verfügbaren Optionen und Parameter beschrieben, die für den E-Mail-Versand spezifisch sind.

## Verwenden von E-Mail BCC {#email-bcc}

Sie können Adobe Campaign so konfigurieren, dass eine Kopie der von der Plattform gesendeten E-Mails beibehalten wird. Diese Option wird unter [Senden einer Kopie Ihrer Nachrichten an eine BCC-Adresse](email-bcc.md) beschrieben.

## Auswählen von Nachrichtenformaten {#selecting-message-formats}

Sie können das Format der gesendeten E-Mail-Nachrichten ändern. Bearbeiten Sie hierzu die Versandeigenschaften und klicken Sie auf die Registerkarte **[!UICONTROL Versand]**.

![Registerkarte „Versand“ in den Versandeigenschaften mit hervorgehobenem Abschnitt „E-Mail-Formate“ und drei Formatoptionen](assets/email-message-format.png)

Im unteren Bereich des Fensters haben Sie die Wahl zwischen:

* **[!UICONTROL Empfängerangaben berücksichtigen]** (Standardmodus)

  Das Nachrichtenformat wird auf der Grundlage der im Empfängerprofil gespeicherten Daten definiert und standardmäßig im Feld **[!UICONTROL E-Mail-Format]** (@emailFormat) gespeichert. Falls ein Empfänger Nachrichten in einem bestimmten Format erhalten möchte, werden sie in diesem Format gesendet. Ohne Angabe in diesem Feld wird eine Nachricht des Typs „multipart-alternative“ gesendet, wie im Anschluss erläutert.

* **[!UICONTROL E-Mail-Programm des Empfängers das beste Format wählen lassen]**

  Die Nachricht enthält beide Formate: Text und HTML. Welches Format beim Empfang angezeigt wird, hängt von der Konfiguration des E-Mail-Programms der Empfängerin bzw. des Empfängers ab (Multipart-Alternative).

  >[!IMPORTANT]
  >
  >Diese Option umfasst beide Versionen der Nachricht. Dadurch verringert sich der Versanddurchsatz, da die Nachricht größer ist.

* **[!UICONTROL Alle Nachrichten im Textformat senden]**

  Die Nachricht wird im Textformat gesendet. Das HTML-Format wird nicht gesendet, sondern lediglich für die Mirrorseite verwendet, wenn die Empfängerin bzw. der Empfänger auf die Nachricht klickt.

<!--
>[!NOTE]
>
>For more on defining the email content, see [this section]().
-->

## Festlegen der Zeichencodierung {#character-encoding}

Auf dem Tab **[!UICONTROL SMTP]** der Versandparameter können Sie im Abschnitt **[!UICONTROL Zeichenkodierung]** eine bestimmte Kodierung festlegen.

Die Standardkodierung ist UTF-8. Wenn einige E-Mail-Anbieter Ihrer Empfänger keine UTF-8-Standardkodierung unterstützen, sollten Sie eine bestimmte Kodierung einrichten, sodass Sonderzeichen den Empfängern Ihrer E-Mails korrekt angezeigt werden.

Gehen wir davon aus, dass Sie eine E-Mail mit japanischen Zeichen versenden möchten. Um sicherzustellen, dass Ihren Empfängern in Japan alle Zeichen korrekt dargestellt werden, sollten Sie eine Kodierung verwenden, die anstelle der standardmäßigen UTF-8-Kodierung japanische Zeichen unterstützt.

Wählen Sie dazu die Option **[!UICONTROL Nachrichtenkodierung erzwingen (Codepage)]** im Abschnitt **[!UICONTROL Zeichenkodierung]** und wählen Sie eine Kodierung aus der angezeigten Dropdown-Liste.

![Registerkarte „SMTP“ mit der Option „Kodierung erzwingen“ für ausgewählte Nachrichten und geöffneter Dropdown-Liste „Kodierung“](assets/email-smtp-encoding.png)

## Verwalten von Bounce Messages {#managing-bounce-emails}

Auf der Registerkarte **[!UICONTROL SMTP]** der Versandeigenschaften lässt sich der Umgang mit Bounce Messages konfigurieren.

* **[!UICONTROL Fehler-an-Adresse]**: Standardmäßig gehen Bounce Messages im Standard-Fehlerpostfach der Plattform ein. Es besteht jedoch die Möglichkeit, für einen Versand durch Abwählen der Standardoption eine spezifische Fehleradresse anzugeben.

* **[!UICONTROL Bounce-Adresse]**: Sie können auch eine andere Adresse definieren, an die die nicht verarbeiteten Bounce Messages weitergeleitet werden. Mit dieser Adresse können Sie die Gründe für das Bounce-Verhalten untersuchen, wenn E-Mails von der Anwendung nicht automatisch qualifiziert werden konnten.

Jedes dieser Felder kann mithilfe des dedizierten Symbols personalisiert werden. Weitere Informationen zu Personalisierungsfeldern finden Sie unter [Personalisierungsfelder hinzufügen](personalization-fields.md).

![Registerkarte „SMTP“ mit hervorgehobenem Bounce-E-Mail-Abschnitt: Felder für Fehler-an-Adresse und Bounce-Adresse](assets/email-smtp-bounce.png)

Weitere Informationen zur Bounce-Message-Verwaltung finden Sie unter [Bounce-Message-Qualifizierung](delivery-failures.md#bounce-mail-qualification).

## Abmelde-Liste mit einem Klick aktivieren {#one-click-list-unsubscribe}

Die Abmelde-URL mit einem Klick ist ein Link oder eine Schaltfläche neben den E-Mail-Absenderinformationen, über den bzw. die Empfänger Ihre Mailing-Listen sofort mit einem einzigen Klick abmelden können. <!--[Learn more](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations.html?lang=de#list-unsubscribe){target="_blank"}-->

Es wird als **Abmelde**-Link in den E-Mail-Schnittstellen der ISPs angezeigt. Beispiel:

![E-Mail-Client-Absenderzeile mit Abmelde-Link neben der Absenderadresse](assets/email-list-unsubscribe-example.png)

Das Hinzufügen eines SMTP-Headers namens List-Unsubscribe ist obligatorisch, um eine optimale Zustellbarkeitsverwaltung zu gewährleisten, und kann als Alternative zum Symbol „Als SPAM melden“ verwendet werden. Die Verwendung dieser Funktion senkt die Beschwerderate und trägt zum Schutz Ihrer Reputation bei.

>[!IMPORTANT]
>
>Um die Abmelde-URL mit einem Klick in der E-Mail-Kopfzeile anzuzeigen, muss der E-Mail-Client der Empfänger diese Funktion unterstützen.

Um diese Funktion zu aktivieren, wählen Sie die Option **[!UICONTROL Hinzufügen der Kopfzeile für die Ein-Klick-Liste]** auf der Registerkarte **[!UICONTROL SMTP]** der Versandeigenschaften.

>[!NOTE]
>
>Standardmäßig ist diese Option aktiviert.

![Registerkarte „SMTP“ mit dem Abschnitt „Abmelden von einer Liste mit einem Klick“ und der standardmäßig ausgewählten Kopfzeilenoption](assets/email-smtp-list-unsubscribe.png)

<!--
>[!WARNING]
>
>If you uncheck this option in the delivery template, it will still be enabled by default in the deliveries created from this template. You need to enable the option again at the delivery level.
-->

Je nach E-Mail-Client und der Methode, die er zum Opt-out verwendet, kann das Klicken auf den Link **Abmelden** in der E-Mail-Kopfzeile die folgenden Auswirkungen haben:

* Wenn der E-Mail-Client die Methode **1 mit einem Klick** zur Abmeldung von der Liste verwendet, wird der Empfänger direkt abgemeldet.

  >[!NOTE]
  >
  >Wichtige ISPs wie Google und Yahoo! Absender müssen **Abmelde-Liste mit einem Klick** einhalten.

* Wenn der E-Mail-Client ein Abmelden von einer Liste mit einem Klick nicht unterstützt, kann weiterhin die Methode **„mailto“** zum Abmelden von einer Liste verwendet werden, die eine vorausgefüllte E-Mail an die in der E-Mail-Kopfzeile angegebene Abmelde-Adresse sendet.

  Sie können die Adresse entweder explizit in der Kopfzeile angeben oder eine dynamische Adresse verwenden (z. B. mithilfe von &lt;%=errorAddress%> oder der Option &#39;NmsEmail_DefaultErrorAddr&#39;), die über den Bereitstellungsassistenten festgelegt werden kann.

>[!NOTE]
>
>Sie können auch die Methoden [Listen-Abmelden mit einem Klick](https://experienceleague.adobe.com/de/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations?lang=en#one-click-list-unsubscribe){target="_blank"} und [„mailto“ Listen-Abmelden](https://experienceleague.adobe.com/de/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations?lang=en#mailto-list-unsubscribe){target="_blank"} manuell festlegen. Die detaillierten Schritte werden im Experience Cloud-[Handbuch mit den Best Practices zur Zustellbarkeit](https://experienceleague.adobe.com/de/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/acc-technical-recommendations#list-unsubscribe){target="_blank"} beschrieben.


## Hinzufügen von SMTP-Headern {#adding-smtp-headers}

Sie können Ihren Sendungen auch SMTP-Header hinzufügen. Verwenden Sie dazu den entsprechenden Abschnitt der Registerkarte **[!UICONTROL SMTP]** im Versand.

Das in diesem Fenster eingegebene Skript muss pro Zeile einen Header im Format **Name:value** enthalten.

Werte werden bei Bedarf automatisch verschlüsselt.

>[!IMPORTANT]
>
>Das Hinzufügen eines Skripts zum Einfügen zusätzlicher SMTP-Header ist fortgeschrittenen Benutzern vorbehalten.
>
>Die Syntax des Scripts muss die Anforderungen für diesen Inhaltstyp (keine überflüssigen Leerzeichen, keine Leerzeilen usw.) erfüllen.

![Registerkarte „SMTP“ mit hervorgehobenem Skriptbereich „Zusätzliche SMTP-Kopfzeilen“ unter Verwendung des Namensformats:value](assets/email-smtp-headers.png)


## Generieren einer Mirrorseite {#generating-mirror-page}

Bei der Mirrorseite handelt es sich um eine HTML-Seite, auf die online über einen Webbrowser zugegriffen werden kann. Sie hat den gleichen Inhalt wie die E-Mail. Dies kann nützlich sein, wenn bei Ihren Empfängerinnen und Empfängern Rendering-Probleme oder fehlerhafte Bilder auftreten, wenn sie versuchen, Ihre E-Mail in ihrem Posteingang anzuzeigen.

Erfahren Sie, wie Sie in [einen Link zur Mirrorseite einfügen](mirror-page.md).
