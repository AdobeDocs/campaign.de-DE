---
title: Konfigurieren getrackter Links
description: Erfahren Sie, wie Sie getrackte Links in Sendungen konfigurieren
feature: Monitoring
role: User, Developer
level: Beginner
exl-id: ed88e1d6-c0d5-4a85-9f3e-be670f4bcc10
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/VeDV3OsmWKOlAGNhUiDb5uDmjX0lXWa1RnA3KHm6F-w'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '676'
ht-degree: 44%
---
# Konfigurieren getrackter Links {#how-to-configure-tracked-links}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie URLs anzeigen, den Tracking-Modus und die Kategorie jedes Links festlegen und URLs in Trennzeichen einschließen, damit Sie das Empfängerverhalten verfolgen und fehlerhafte Links vermeiden können.

>[!ENDSHADEBOX]

Für jeden Versand können Sie den Empfang von Nachrichten und die Aktivierung der im Nachrichteninhalt eingefügten Links verfolgen. Auf diese Weise können Sie das Verhalten von Empfängern verfolgen, die den Aktionen folgen, auf die sie abzielten.

>[!NOTE]
>
>Die Links in E-Mail-Inhalten, die eine Personalisierung enthalten, benötigen eine bestimmte Syntax, um nachverfolgt zu werden. Erfahren Sie mehr darüber, wie Sie Links in E-Mails hinzufügen, die personalisiert werden können und das Tracking in [Personalisierte Links verfolgen](personalized-links.md) unterstützen.

Das Nachverfolgen von Nachrichten ist standardmäßig aktiviert. Gehen Sie wie folgt vor, um das Tracking von URLs zu personalisieren:

1. Wählen Sie die Option **[!UICONTROL URLs anzeigen]** im unteren Bereich des Versandassistenten unter dem Nachrichtentext aus.

   ![Versand von HTML-Inhalten mit der Option „URLs anzeigen“ unter dem Inhalt, noch nicht ausgewählt](assets/s_ncs_user_email_del_display_urls.png)

   Sobald Sie eine URL in der Liste der getrackten URLs markieren, wird sie im Versandinhalt optisch hervorgehoben. (Dies gilt nicht für den Mirrorseite-Link und den Abmelde-Link, die zum Standard-Package der Anwendung gehören.)

   ![Liste getrackter URLs mit einer ausgewählten URL und einem entsprechenden Link, der im Versandinhalt hervorgehoben ist](assets/s_ncs_user_email_del_show_urls.png)

1. Aktivieren oder deaktivieren Sie das Tracking für jede in der Nachricht enthaltene URL.

   >[!IMPORTANT]
   >
   >Wenn die URL des Links als Titel verwendet wird, empfiehlt es sich, das Tracking zu deaktivieren, damit die Nachricht nicht wegen des Verdachts auf Phishing zurückgewiesen wird.
   >
   >Wenn beispielsweise die URL www.adobe.com in die Nachricht eingefügt und das Tracking dafür aktiviert wird, wird der Inhalt des Hypertext-Links in https://nlt.adobe.net/r/?id=xxxxxx geändert. Dies bedeutet, dass es von Empfänger-Nachrichten-Clients als betrügerisch betrachtet werden kann.

1. Der Tracking-Titel kann angepasst werden. Doppelklicken Sie auf den zu ändernden Titel und geben Sie den neuen Titel ein.

   >[!NOTE]
   >
   >Die Kennzeichnungen der getrackten URLs und der Kennzeichnungen können geändert werden, um das Lesen von Informationen beim Verfolgen von Sendungen zu vereinfachen. Bei der Berechnung der Klickanzahl werden zwei URLs oder zwei Bezeichnungen mit demselben Namen hinzugefügt.

1. Sie können den gewünschten Tracking-Modus in der Spalte **[!UICONTROL Tracking]** ändern. Wählen Sie dazu einen neuen Modus wie unten dargestellt aus.

   ![Dropdown-Liste der Tracking-Spalten mit den Tracking-Modi für eine URL von Aktiviert bis Mirror-Seite](assets/s_ncs_user_select_tracking_mode.png)

   Für jede einzelne URL können Sie den Tracking-Modus auf einen dieser Werte festlegen.

   * **[!UICONTROL Aktiviert]**: Aktiviert das Tracking dieser URL.
   * **[!UICONTROL Nicht aktiviert]**: Deaktiviert das Tracking dieser URL.
   * **[!UICONTROL Immer aktiviert]**: Aktiviert das Tracking dieser URL immer. Diese Informationen werden gespeichert, sodass das Tracking der URL automatisch aktiviert wird, wenn sie das nächste Mal in einem zukünftigen Nachrichteninhalt erneut angezeigt wird.
   * **[!UICONTROL Nie verfolgt]**: Aktiviert das Tracking dieser URL nie. Diese Informationen werden gespeichert, sodass das Tracking der URL automatisch deaktiviert wird, wenn sie in einer zukünftigen Nachricht erneut angezeigt wird.
   * **[!UICONTROL Opt-out]**: Diese URL wird als Opt-out-URL behandelt.
   * **[!UICONTROL Mirrorseite]**: Diese URL wird als URL der Mirrorseite betrachtet.

1. Zusätzlich können Sie für jede getrackte URL in der Dropdown-Liste der Spalte **[!UICONTROL Kategorie]** eine Kategorie auswählen. Diese Kategorien können in Berichten angezeigt werden, wie beispielsweise im Bericht **[!UICONTROL URLs und Clickstreams]** (siehe [URLs und Clickstreams](../reporting/delivery-reports.md#urls-and-click-streams)). Kategorien werden in einer bestimmten Auflistung definiert: **[!UICONTROL urlCategory]**. Weitere Informationen zum Arbeiten mit Auflistungen finden Sie unter [Verwalten von Auflistungen](../config/enumerations.md).

## Best Practices für URL-Trennzeichen {#url-delimiters}

Es wird dringend empfohlen, URLs auf der Registerkarte **[!UICONTROL Textinhalt]** in Trennzeichen einzuschließen, bevor Sie die Tracking-Formel anwenden. Die URL-Trennzeichen, die Sie auf dieser Registerkarte eingeben, werden von Adobe Campaign verwendet, um URLs in Zeichenfolgen zu identifizieren. Sie können diese Trennzeichen-Paare verwenden:

* Runde Klammern ( )
* Eckige Klammern [ ]
* Geschweifte Klammern { }

In diesem Beispiel folgt auf die URL https://www.adobe.com/de ein Semikolon. Das Semikolon kann von E-Mail-Clients der Empfänger als Teil der URL interpretiert werden. Daher kann der Link beschädigt sein. Um dieses Problem zu vermeiden, können Sie die URL auf eine der folgenden Arten in Trennzeichen einschließen:

* (https://www.adobe.com/de);
* [https://www.adobe.com/de];
* {https://www.adobe.com/de};
