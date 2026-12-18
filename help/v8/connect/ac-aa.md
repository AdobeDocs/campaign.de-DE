---
title: Arbeiten mit Campaign und Adobe Analytics
description: Erfahren Sie, wie Sie Campaign und Analytics integrieren.
feature: Analytics Integration, Reporting
role: Admin, User
level: Beginner
exl-id: 11370fb6-e192-4626-944e-b80a7496e50d
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/AdMAot4jNWYNIbQVxEYvvodsffQ-kc405Dk8D5FwHFk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2114'
ht-degree: 66%
---
# Arbeiten mit Campaign und Adobe Analytics {#ac-aa}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Report Suite, Konversionsvariablen, Erfolgsereignisse und einen Klassifizierungssatz in Adobe Analytics erstellen und dann Ihr externes Campaign-Konto konfigurieren, damit Sie Indikatoren und Attribute für E-Mail-Kampagnen an Adobe Analytics senden können.

>[!ENDSHADEBOX]

Sie können Adobe Analytics konfigurieren, um Campaign und Analytics zu integrieren.

Durch diese Integration können Adobe Campaign und Adobe Analytics über das Add-on **Web Analytics Connectors** interagieren. Diese Integration sendet Indikatoren und Attribute von E-Mail-Kampagnen, die von Adobe Campaign bereitgestellt werden, an Adobe Analytics

>[!NOTE]
>
>Als Managed Cloud Services-Anwender [kontaktieren Sie Adobe](../start/campaign-faq-comprehensive.md#support), um Campaign mit [!DNL Adobe CX Enterprise] Services und Lösungen zu verbinden. Das Add-on „Web Analytics-Connector“ muss über das dedizierte Paket in Ihrer Umgebung installiert werden.

Mit Adobe Analytics Connector kann Adobe Campaign die Internet-Zielgruppe (Web Analytics) messen. Die Web-Analyse-Tools von Adobe Campaign ermöglichen die Weiterleitung von Indikatoren und Kampagnenattributen an Analytics.

Die Anwendungsbereiche der einzelnen Tools sind folgende:

* **Adobe Analytics** markiert die mit Adobe Campaign ausgeführten E-Mail-Kampagnen

* **Adobe Campaign** sendet die Indikatoren und Attribute der Kampagne an den Connector, der sie an das Web-Analyse-Tool übermittelt


>[!CAUTION]
>
>Der Adobe Analytics-Connector ist nicht kompatibel mit Transaktionsnachrichten (Message Center).

Um die Verbindung zwischen Campaign und Analytics einzurichten, müssen Sie die folgenden Schritte vornehmen:

1. [Report Suite in Adobe Analytics erstellen](#report-suite-analytics)
1. [Konfigurieren von Konversionsvariablen und Erfolgsereignissen](#configure-conversion-success)
1. [Erstellen eines Klassifizierungssatzes](#create-classification-set)
1. [Externes Konto in Adobe Campaign konfigurieren](#external-account-ac)

## Erstellen Ihrer Analytics-Report Suite {#report-suite-analytics}

Gehen Sie wie folgt vor, um Ihre **[!UICONTROL Report Suite]** in [!DNL Adobe Analytics] zu erstellen:

1. Wählen Sie in [!DNL Adobe Analytics] die Registerkarte **[!UICONTROL Admin]** und klicken Sie dann auf **[!UICONTROL Alle Admin]**.

   ![Adobe Analytics Admin-Menü mit hervorgehobener Option „Alle Administratoren“](assets/analytics_connnector_1.png)

1. Klicken Sie auf **[!UICONTROL Report Suites]**.

   ![Administratorseite in Adobe Analytics mit hervorgehobenem Link zu Report Suites](assets/analytics_connnector_2.png)

1. Klicken Sie auf der Seite **[!UICONTROL Report Suite-Manager]** auf **[!UICONTROL Neu erstellen]** und anschließend auf **[!UICONTROL Report Suite]**.

   Eine detaillierte Anleitung zur Erstellung von **[!UICONTROL Report Suites]** finden Sie in der [Dokumentation zu Adobe Analytics](https://experienceleague.adobe.com/en/docs/analytics/admin/admin-tools/manage-report-suites/c-new-report-suite/t-create-a-report-suite#prerequisites){target="_blank"}.

   ![Report Suite-Manager mit geöffnetem Menü „Neu erstellen“ und Report Suite-Option](assets/analytics_connnector_3.png)

1. Wählen Sie eine Vorlage aus.

1. Konfigurieren Sie Ihre neue Report Suite anhand folgender Informationen:

   * **[!UICONTROL Report Suite-ID]**
   * **[!UICONTROL Site-Titel]**
   * **[!UICONTROL Zeitzone]**
   * **[!UICONTROL Aufschaltdatum]**
   * **[!UICONTROL Geschätzte Seitenansichten pro Tag]**

   ![Konfigurieren Sie Ihr neues Report Suite-Formular mit ID, Site-Titel, Zeitzone, Aufschaltdatum und Seitenansichten](assets/analytics_connnector_4.png)

1. Klicken Sie nach Abschluss der Konfiguration auf **[!UICONTROL Report Suite erstellen]**.

## Konfigurieren von Konversionsvariablen und Erfolgsereignissen {#configure-conversion-success}

Im Anschluss an die Erstellung Ihrer **[!UICONTROL Report Suite]** müssen Sie **[!UICONTROL Konversionsvariablen]** und **[!UICONTROL Erfolgsereignisse]** konfigurieren. Gehen Sie dazu wie folgt vor:

1. Wählen Sie Ihre zuvor konfigurierte **[!UICONTROL Report Suite]** aus.

1. Klicken Sie auf die Schaltfläche **[!UICONTROL Einstellungen bearbeiten]** und wählen Sie **[!UICONTROL Konversion]** > **[!UICONTROL Konversionsvariablen]** aus.

   ![Menü „Einstellungen bearbeiten“ mit hervorgehobener Option „Konversion“ > „Konversionsvariablen“](assets/analytics_connnector_5.png)

1. Klicken Sie auf **[!UICONTROL Neu hinzufügen]**, um die für die Messung der Effektivität der E-Mail-Kampagne erforderlichen Kennungen zu erstellen, also den internen Kampagnennamen (cid) und die ID der iNmsBroadlog-Tabelle (bid).

   Weiterführende Informationen zur Bearbeitung von **[!UICONTROL Konversionsvariablen]** finden Sie in der [Dokumentation zu Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/conversion-variables/t-conversion-variables-admin.html?lang=de#admin-tools){target="_blank"}.

   ![Liste der Konversionsvariablen mit eVar 5 namens Campaign ID und eVar 6 namens Broadlog ID](assets/analytics_connnector_6.png)

1. Klicken Sie abschließend auf **[!UICONTROL Speichern]**.

1. Um **[!UICONTROL Erfolgsereignisse]** zu erstellen, wählen Sie **[!UICONTROL Konversion]** > **[!UICONTROL Erfolgsereignisse]** über die Schaltfläche **[!UICONTROL Einstellungen bearbeiten]** aus.

   ![Menü „Einstellungen bearbeiten“ mit hervorgehobener Option „Konversion“ > „Erfolgsereignisse“](assets/analytics_connnector_7.png)

1. Klicken Sie auf **[!UICONTROL Neu hinzufügen]**, um die folgenden **[!UICONTROL Erfolgsereignisse]** zu konfigurieren:

   * **[!UICONTROL Haben geklickt]**
   * **[!UICONTROL Haben geöffnet]**
   * **[!UICONTROL Personenklicks]**
   * **[!UICONTROL Verarbeitet]**
   * **[!UICONTROL Geplant]**
   * **[!UICONTROL Gesendet]**
   * **[!UICONTROL Bounces insgesamt]**
   * **[!UICONTROL Einzelklicks]**
   * **[!UICONTROL Einzelöffnungen]**
   * **[!UICONTROL Abgemeldet]**

   Weitere Informationen zum Konfigurieren von **[!UICONTROL Erfolgsereignissen]** finden Sie in der [Dokumentation zu Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/conversion-variables/success-event.html?lang=de)

   ![Benutzerdefinierte Liste der Erfolgsereignisse mit aktivierten Ereignissen 7 bis 16: angeklickt, geöffnet, gesendet, abgemeldet](assets/analytics_connnector_8.png)

1. Klicken Sie abschließend auf **[!UICONTROL Speichern]**.

## Erstellen eines Klassifizierungssatzes {#create-classification-set}

Seit der Migration zur Adobe Analytics 2.0-API müssen Sie auch einen **[!UICONTROL Klassifizierungssatz]** in Adobe Analytics erstellen, bevor Sie Ihr externes Konto in Campaign konfigurieren. Dieser Klassifizierungssatz verknüpft die soeben erstellte Konversionsvariable (Ihren internen Kampagnennamen) mit der Report Suite, sodass Campaign sie automatisch erkennen und verwenden kann, wenn Sie im nächsten Schritt das externe Konto konfigurieren.

So erstellen Sie einen Klassifizierungssatz:

1. Wählen Sie in der oberen Menüleiste von [!DNL Adobe Analytics] **[!UICONTROL Komponenten]** > **[!UICONTROL Klassifizierungssätze]** aus und klicken Sie dann auf **[!UICONTROL Neu]**.

   ![Menü &quot;Adobe Analytics-Komponenten“ mit hervorgehobenen Klassifizierungssätzen](assets/analytics_connnector_16.png)

1. Führen Sie im Dialogfeld **[!UICONTROL Neuen Klassifizierungssatz hinzufügen]** Folgendes aus:

   ![Dialogfeld „Neuen Klassifizierungssatz hinzufügen“ mit Namen, Primärem Typ, Benachrichtigungen und Report Suite-Abonnement](assets/analytics_connnector_17.png)

   * Geben Sie einen **[!UICONTROL Namen]** für den Klassifizierungssatz ein.
   * Legen Sie den **[!UICONTROL Typ]** auf **[!UICONTROL Primär]** fest.
   * Wählen Sie in **[!UICONTROL Auftragsbenachrichtigungen]** aus, wer über erfolgreiche oder fehlgeschlagene Ausführung der Klassifizierungssatzaufträge benachrichtigt werden soll, und geben Sie die entsprechenden E-Mail-Adressen an.
   * Wählen Sie in **[!UICONTROL Abonnements]** Ihre Report Suite und die Konversionsvariable aus, die Sie im vorherigen Schritt für den Namen der internen Kampagne erstellt haben.

1. Klicken Sie auf **[!UICONTROL Speichern]**.

Weitere Informationen zu Klassifizierungssätzen finden Sie in der [Adobe Analytics-Dokumentation](https://experienceleague.adobe.com/de/docs/analytics/components/classifications/sets/create-set){target="_blank"}.

Wenn Ihre Report Suite, Konversionsvariablen, Erfolgsereignisse und der Klassifizierungssatz konfiguriert sind, müssen Sie die **[!UICONTROL externen Konten]** in Adobe Campaign konfigurieren.

## Konfigurieren Ihres externen Campaign-Kontos {#external-account-ac}

Nun müssen Sie in Adobe Campaign ein externes **[!UICONTROL Web Analytics]**-Konto konfigurieren, um die Synchronisation zwischen den beiden Lösungen zu aktivieren.

Beachten Sie Folgendes: Wenn eine Ihrer **[!UICONTROL Report Suites]**, **[!UICONTROL Konversionsvariablen]** oder eines Ihrer **[!UICONTROL Erfolgsereignisse]** beim Konfigurieren Ihres externen Kontos nicht angezeigt wird, bedeutet dies, dass Sie im **[!UICONTROL Produktprofil]**, das dem Benutzer zugeordnet ist, über keine Berechtigung für diese neu erstellte Komponente verfügen.

Weiterführende Informationen hierzu finden Sie auf der Seite [Produktprofile für Adobe Analytics](https://experienceleague.adobe.com/docs/analytics/admin/admin-console/permissions/product-profile.html?lang=de#product-profile-admins){target="_blank"}.

1. Navigieren Sie im Navigationsbaum von Adobe Campaign zum Ordner **[!UICONTROL Administration]** > **[!UICONTROL Plattform]** > **[!UICONTROL Externe Konten]** und klicken Sie auf **[!UICONTROL Neu]**.

   ![Liste der externen Konten im Campaign-Explorer mit der angegebenen Schaltfläche „Neu“](assets/analytics_connnector_9.png)

1. Wählen Sie in der Dropdown-Liste &quot;Typ&quot; **[!UICONTROL Web Analytics]** und in der Dropdown-Liste **[!UICONTROL Integration]** **[!UICONTROL Adobe Analytics]** aus.

   ![Neues externes Konto mit Web Analytics-Typ und Adobe Analytics-Integration, Link konfigurieren](assets/analytics_connnector_10.png)

1. Klicken Sie auf den Link **[!UICONTROL Konfigurieren]**, der sich neben der Dropdown-Liste **[!UICONTROL Integration]** befindet.

1. Ordnen Sie das externe Konto Ihrer zuvor erstellten Report Suite zu, indem Sie im Fenster **[!UICONTROL Analytics-Integration konfigurieren]** die folgenden Informationen angeben:

   * **[!UICONTROL E-Mail]**
   * **[!UICONTROL IMS Org]**
   * **[!UICONTROL Analytics-Unternehmen]**
   * **[!UICONTROL Report Suite]**


1. Ordnen Sie unter der Kategorie **[!UICONTROL eVars]** die beiden **[!UICONTROL Konversionsvariablen]** zu, die in [!DNL Adobe Analytics] konfiguriert sind.

   >[!NOTE]
   >
   >Die Felder Kampagnen-ID und Broadlog-ID werden über JavaScript auf der Landingpage oder durch Verarbeitungsregeln erfasst. [Weitere Informationen zu Verarbeitungsregeln](https://experienceleague.adobe.com/de/docs/analytics/admin/admin-tools/manage-report-suites/edit-report-suite/report-suite-general/c-processing-rules/processing-rules)

   ![Integration mit Adobe Analytics konfigurieren, um Report Suite, eVars und Erfolgsereignisse zuzuordnen](assets/analytics_connnector_11.png)

1. Ordnen Sie unter der Kategorie **[!UICONTROL Ereignisse]** die zehn **[!UICONTROL Erfolgsereignisse]** zu, die in [!DNL Adobe Analytics] konfiguriert sind.

1. Klicken Sie abschließend auf **[!UICONTROL OK]**. Adobe Campaign erstellt in der in Analytics zugeordneten **[!UICONTROL Report Suite]** eine **[!UICONTROL Datenquelle]**, **[!UICONTROL berechnete Metriken]**, **[!UICONTROL Remarketing-Segmente]** und **[!UICONTROL Klassifizierungen]**.

   Nach Abschluss der Synchronisation zwischen [!DNL Adobe Analytics] und Adobe Campaign können Sie das Fenster schließen.

1. Die Einstellungen können im Tab **[!UICONTROL Dateneinstellungen]** im Fenster **[!UICONTROL Analytics-Integration konfigurieren]** eingesehen werden.

   Durch Klicken auf die Schaltfläche **[!UICONTROL Synchronisieren]** synchronisiert [!DNL Adobe Campaign] die Namensänderungen, die in [!DNL Adobe Analytics] vorgenommen wurden. Wenn die Komponente in [!DNL Adobe Analytics] gelöscht wird, wird die Komponente in [!DNL Adobe Campaign] durchgestrichen oder es wird für sie die Meldung **Nicht gefunden** angezeigt.

   Registerkarte ![Dateneinstellungen mit der Liste der Integrations-eVars, Ereignisse und Klassifizierungen, mit der Schaltfläche „Synchronisieren“](assets/analytics_connnector_12.png)

   >[!NOTE]
   >
   > In dieser Version von Campaign v8 können keine Segmente hinzugefügt oder entfernt werden.

1. Klicken Sie in Ihrem **[!UICONTROL externen Konto]** auf den Link **[!UICONTROL Formel anreichern]**. Damit können Sie die Formel zur URL-Berechnung ändern, anhand derer die Informationen zur Web Analytics-Tool-Integration (d. h. die Kampagnenkennungen) sowie die Domains der Websites spezifiziert werden, deren Aktivität getrackt werden soll.

   ![Externes Konto mit hervorgehobenem Link „Formel anreichern“](assets/analytics_connnector_13.png)

1. Geben Sie den oder die Namen der betroffenen Webseitendomains ein.

   ![Anreicherung der Berechnungsformel für das Dialogfeld „Getrackte URLs“ mit dem Feld „Domain(s)“](assets/analytics_connnector_14.png)

1. Klicken Sie auf **[!UICONTROL Weiter]** und stellen Sie sicher, dass die Domainnamen tatsächlich gespeichert wurden.

   ![Formeleditor mit der Option Formel überschreiben und Tracking-Script](assets/analytics_connnector_15.png)

1. Bei Bedarf können Sie die Berechnungsformel überschreiben. Aktivieren Sie dazu das Kontrollkästchen und bearbeiten Sie die Formel direkt im Fenster.

   >[!IMPORTANT]
   >
   >Diese Konfigurationsoption sollte erfahrenen Nutzern vorbehalten bleiben, da Fehler in der Formel dazu führen können, dass die Nachrichtensendungen gestoppt wird.

1. Auf der Registerkarte **[!UICONTROL Erweitert]** können Sie fortgeschrittene Parameter ändern.

   * **[!UICONTROL Lebensdauer]**: Hier können Sie die Verzögerung (in Tagen) angeben, nach der die Web-Ereignisse in Adobe Campaign durch technische Workflows wiederhergestellt werden. Standardmäßig sind das 180 Tage.
   * **[!UICONTROL Persistenz]**: Damit können Sie den Zeitraum angeben, über den alle Web-Ereignisse (z. B. eine Bestellung) einer Remarketing-Kampagne zugeordnet werden können. Standardwert: 7 Tage.

>[!NOTE]
>
>Wenn Sie mehrere Tools zur Messung von Audiences verwenden, können Sie beim Erstellen des externen Kontos **[!UICONTROL Sonstige]** in der Dropdown-Liste **[!UICONTROL Partner]** auswählen. In den Versandeigenschaften darf nur ein einziges externes Konto referenziert werden. Daher ist eine Anpassung der Formel für die getrackten URLs notwendig, indem die von Adobe und allen anderen verwendeten Mess-Tools erwarteten Parameter hinzugefügt werden.

## Technische Workflows der Web-Analyse-Prozesse {#technical-workflows-of-web-analytics-processes}

Der Datenaustausch zwischen Adobe Campaign und Adobe Analytics wird durch einen im Hintergrund ablaufenden technischen Workflow gesteuert.

Dieser Workflow ist im Campaign Explorer-Navigationsbaum im Ordner **[!UICONTROL Administration]** > **[!UICONTROL Produktion]** > **[!UICONTROL Technische Workflows]** > **[!UICONTROL Web-Analytics-Prozess]** verfügbar.

![Technischer Workflow des Web-Analytics-Prozesses mit Schritten zum Senden von Signalen, Delta-Berechnungen und Indikatoren](assets/webanalytics_workflows.png)

Der Workflow **[!UICONTROL Übermittlung der Kampagnen-Indikatoren und -Attribute]** sendet die Indikatoren der E-Mail-Kampagnen über Adobe Campaign mithilfe des Adobe Analytics-Connectors an [!DNL CX Enterprise]. Dieser Workflow wird jeden Tag um 4 Uhr ausgelöst. Es kann 24 Stunden dauern, bis die Daten an Analytics gesendet werden.

Bitte beachten Sie, dass dieser Workflow nicht neu gestartet werden sollte, da sonst alle vorherigen Daten erneut gesendet werden, was die Analyseergebnisse verfälschen könnte.

Folgende Indikatoren werden übermittelt:

* **[!UICONTROL Zu sendende Nachrichten]** (@toDeliver)
* **[!UICONTROL Verarbeitet]** (@processed)
* **[!UICONTROL Erfolg]** (@success)
* **[!UICONTROL Öffnungen insgesamt]** (@totalRecipientOpen)
* **[!UICONTROL Empfänger, die geöffnet haben]** (@recipientOpen)
* **[!UICONTROL Gesamtzahl der Empfänger, die geklickt haben]** (@totalRecipientClick)
* **[!UICONTROL Personen, die geklickt haben]** (@personClick)
* **[!UICONTROL Unique-Clicks-Anzahl]** (@recipientClick)
* **[!UICONTROL Abmeldung (Opt-out)]** (@optOut)
* **[!UICONTROL Fehler]** (@error)

>[!NOTE]
>
>Gesendete Daten sind das Delta, das auf der letzten Momentaufnahme basiert, was zu negativen Werten in den Metrikdaten führen kann.

Folgende Attribute werden übermittelt:

* **[!UICONTROL Interner Name]** (@internalName)
* **[!UICONTROL Titel]** (@label)
* **[!UICONTROL Titel]** (operation/@label): nur bei installiertem **Campaign**-Package
* **[!UICONTROL Art]** (operation/@nature): nur bei installiertem **Campaign**-Package
* **[!UICONTROL Tag 1]** (webAnalytics/@tag1)
* **[!UICONTROL Tag 2]** (webAnalytics/@tag2)
* **[!UICONTROL Tag 3]** (webAnalytics/@tag3)
* **[!UICONTROL Kontaktdatum]** (scheduling/@contactDate)

## Nachverfolgen von Sendungen {#tracking-deliveries-in-adobe-campaign}

Damit die [!DNL CX Enterprise] die Aktivitäten auf den Sites verfolgen kann, sobald der Versand von Adobe Campaign durchgeführt wurde, müssen Sie in den Versandeigenschaften auf den entsprechenden Connector verweisen. Gehen Sie hierzu wie folgt vor:

1. Öffnen Sie den Versand der zu verfolgenden Kampagne.

   ![E-Mail-Versand in einem Kampagnen-Workflow mit einem Pfeil auf die Schaltfläche Versandeigenschaften](assets/webanalytics_delivery_properties_003.png)

1. Öffnen Sie die Versandeigenschaften.
1. Wählen Sie im Tab **[!UICONTROL Web Analytics]** das zuvor erstellte externe Konto aus. Siehe [Konfigurieren Ihres externen Kontos in Adobe Campaign](#external-account-ac).

   ![Registerkarte „Web-Analyse“ der Versandeigenschaften mit der Liste des Web-Analytics-Kontos, das die Adobe Analytics-Integration anzeigt](assets/webanalytics_delivery_properties_002.png)

1. Sie können jetzt Ihren Versand durchführen und Ihren Bericht dazu in Adobe Analytics abrufen.


## Erstellen einer Remarketing-Kampagne {#create-a-re-marketing-campaign}

Um Ihre Remarketing-Kampagne vorzubereiten, erstellen Sie einfach Versandvorlagen, die für Kampagnen des Typs Remarketing verwendet werden. Konfigurieren Sie dann Ihre Remarketing-Kampagne und verknüpfen Sie sie mit einem Segment. Jedes Segment muss über eine andere Remarketing-Kampagne verfügen.

Remarketing-Kampagnen werden automatisch gestartet, sobald Adobe Campaign die Segmente wiederhergestellt hat, mit denen das Verhalten der Zielgruppe der ursprünglichen Kampagne analysiert wurde. Im Falle eines Warenkorbabbruchs oder eines Aufrufs eines Produkts ohne Kauf wird ein Versand an die betroffenen Empfängerinnen und Empfänger gesendet, damit sie ihren Einkauf auf der Website abschließen können.

Adobe Campaign bietet personalisierte Versandvorlagen, die Sie zur Kampagnenvorbereitung verwenden oder auf denen Sie basieren können.

1. Rufen Sie vom **[!UICONTROL Explorer]** aus den Ordner **[!UICONTROL Ressourcen]** > **[!UICONTROL Vorlagen]** > **[!UICONTROL Versandvorlagen]** im Navigationsbaum von Adobe Campaign auf.
1. Duplizieren Sie die Vorlage **[!UICONTROL E-Mail-Versand (Remarketing)]** oder die von Adobe Campaign vorgeschlagenen Remarketing-Vorlagenbeispiele.
1. Passen Sie die Vorlage Ihren Bedürfnissen an und speichern Sie sie.
1. Erstellen Sie eine neue Kampagne und wählen Sie aus der Dropdown-Liste die Vorlage **[!UICONTROL Remarketing-Kampagne]** aus;
1. Klicken Sie auf den Link **[!UICONTROL Konfigurieren...]**, um das Segment und die der Kampagne entsprechende Versandvorlage anzugeben;
1. Wählen Sie das [externe Analytics-Konto](#external-account-ac) und das betreffende Segment aus.
1. Wählen Sie die für diese Remarketing-Kampagne zu verwendende Versandvorlage aus und klicken Sie auf **[!UICONTROL Beenden]**, um das Konfigurationsfenster zu schließen.
1. Klicken Sie nun auf **[!UICONTROL OK]**, um das Kampagnenfenster zu schließen.

Der Zugriff auf den Bericht **[!UICONTROL Remarketing-Effizienz]** erfolgt über die Seite Globale Berichte . Sie zeigt die Anzahl der Kontakte, die konvertiert wurden (d. h., die etwas gekauft haben), im Verhältnis zur Anzahl der Warenkorbabbrüche nach der Remarketing-Kampagne von Adobe Campaign an. Die Konversionsrate wird über die letzten 7 oder 30 Tage bzw. ab der Synchronisation von Adobe Campaign und Adobe Analytics berechnet.

**Verwandte Themen**

* [Campaign – Integration von Experience Cloud Triggers](ac-triggers.md)
