---
title: Überwachen von Sendungen in der Campaign-Benutzeroberfläche
description: Erfahren Sie, wie Sie auf die Liste der Sendungen zugreifen und das Versand-Dashboard verwenden können, um Ihre Sendungen zu überwachen
feature: Monitoring
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 254765d3-f664-4200-9a70-f8876f2b2933
TQID: 'https://experienceleague.adobe.com/pkDQp2NsMTR2iy9QsA3NjxJs-h-wud0pKdqOuE3foIs'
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
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1364'
ht-degree: 52%
---
# Überwachen von Sendungen in der Campaign-Benutzeroberfläche {#delivery-dashboard}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie auf die Versandliste zugreifen, die Registerkarten des Versand-Dashboards verwenden und Fehler bei langsamen Sendungen beheben können, damit Sie Ihre Sendungen und die beim Nachrichtenversand aufgetretenen Probleme überwachen können.

>[!ENDSHADEBOX]

Die Überwachung Ihrer Sendungen ist wichtig, um sicherzustellen, dass Ihre Kampagnen effizient sind und Ihre Kunden erreichen. Adobe Campaign bietet Tools, mit denen Sie auf Ihre Sendungen zugreifen und deren Leistung über die Versandliste und das Versand-Dashboard überwachen können.

## Auf die Versandliste zugreifen {#list-of-deliveries}

Auf die Liste aller Sendungen kann im Knoten **[!UICONTROL Kampagnenverwaltung > Sendungen]** zugegriffen werden.

![Versandliste unter Kampagnenverwaltung mit Status- und Nachrichtenanzahl und dem unten ausgewählten Versand-Dashboard](assets/deliveries-list.png)

Standardmäßig enthält die Liste der Sendungen die Namen und Status der Sendungen, die im ausgewählten Knoten erstellt wurden. Außerdem wird die Anzahl der zu sendenden, verarbeiteten und erfolgreich gesendeten Nachrichten angezeigt.

* Die Angabe **[!UICONTROL Zu sendende Nachrichten]** entspricht der Anzahl der Empfänger in der Zielgruppe, nach der Analyse aber vor Absendung.
* In der Spalte **[!UICONTROL Erfolg]** wird die Anzahl der erfolgreich zugestellten Nachrichten angezeigt.
* Die Spalte **[!UICONTROL Verarbeitet]** enthält die Summe der zugestellten und fehlerhaften Nachrichten.

>[!NOTE]
>
>Bei großen Sendungen können Sie diese Werte aktualisieren. Wählen Sie dazu den betreffenden Versand aus und klicken Sie mit der rechten Maustaste darauf. Wählen Sie **[!UICONTROL Aktion > Versand- und Berichtindikatoren neu berechnen]** aus und folgen Sie dem Assistenten, um diese Informationen zu aktualisieren.

## Versand-Dashboard - Übersicht {#delivery-dashboard-overview}

Im **Versand-Dashboard** können Sie Sendungen beobachten und etwaige Probleme beim Nachrichtenversand erkennen.

Sie können Informationen zu einem Versand abrufen und bei Bedarf bearbeiten. Beachten Sie, dass nach Abschluss des Versands der Inhalt der einzelnen Tabs nicht mehr verändert werden kann und nur zur Ansicht zur Verfügung steht.

Im Folgenden finden Sie die Informationen, die Sie über die verschiedenen Registerkarten im Dashboard überwachen können:

* [Versandzusammenfassung](#delivery-summary)
* [Versandberichte](#delivery-reports)
* [Versandlogs, Mirrorseiten, Ausschlüsse](#delivery-logs-and-history)
* [Versand-Trackinglogs und -Verlauf](#tracking-logs)
* [Versand-Rendering](#delivery-rendering)
* [Versandverfolgung](#delivery-audit-)

![Registerkarte mit der Zusammenfassung des Versand-Dashboards, auf der die Versand-, Verarbeitungs- und Erfolgszahlen, der Status und die E-Mail-Konfiguration aufgeführt sind](assets/s_ncs_user_del_details.png)

**Verwandte Themen:**

* [Ursachen für das Fehlschlagen von Sendungen](delivery-failures.md)
* [Quarantäneverwaltung](quarantines.md)
* [Best Practices für den Versand](../start/delivery-best-practices.md)
* [Verwalten der Zustellbarkeit](about-deliverability.md)

## Versandzusammenfassung {#delivery-summary}

Die Registerkarte **[!UICONTROL Zusammenfassung]** enthält die Merkmale des Versands: Versandstatus, verwendeter Kanal, Absenderinformationen, Betreff, Informationen zur Ausführung.

## Versandberichte {#delivery-reports}

Über den Link **[!UICONTROL Berichte]**, auf den Sie über den Tab **[!UICONTROL Zusammenfassung]** zugreifen können, können Sie eine Berichtserie zur Versandaktion anzeigen: allgemeiner Versandbericht, detaillierter Bericht, Versandbericht, Verteilung von fehlgeschlagenen Nachrichten, Öffnungsrate, Klicks und Transaktionen usw.

Der Inhalt dieses Tabs kann entsprechend Ihren Anforderungen konfiguriert werden. Weiterführende Informationen zu Versandberichten finden Sie unter [Integrierte Versandberichte in Adobe Campaign](../reporting/delivery-reports.md).

![Berichtsansicht der Registerkarte „Versandzusammenfassung“ mit den verfügbaren Versandberichten](assets/delivery-report.png)

## Versandlogs, -verlauf und -ausschlüsse {#delivery-logs-and-history}

Die Registerkarte **[!UICONTROL Versand]** enthält einen Verlauf der Vorfälle in diesem Versand. Sie enthält die Versandlogs, d. h. die Liste der gesendeten Nachrichten und deren Status sowie die zugehörigen Nachrichten.

Sie haben die Möglichkeit, beispielsweise nur fehlgeschlagene Zustellversuche anzuzeigen oder die Empfänger, die in Quarantäne gekommen sind. Klicken Sie hierfür auf die Schaltfläche **[!UICONTROL Filter]** und wählen Sie **[!UICONTROL Nach Status]**. Wählen Sie nun den gewünschten Status aus der Dropdown-Liste aus. Verschiedene Status werden auf der Seite [Versandstatus](delivery-statuses.md) aufgeführt.

>[!NOTE]
>
>Die Liste mit den Versandlogs kann wie jede andere Liste in Campaign angepasst werden. Sie können beispielsweise eine Spalte hinzufügen, um zu erfahren, welche IP-Adresse die einzelnen E-Mails in einem Versand gesendet hat. Weitere Informationen zum Konfigurieren der Listenanzeige finden Sie unter [Listen verwalten und anpassen](../config/ui-settings.md#customize-lists).

![Unterregisterkarte „Versandlogs“ mit der Dropdown-Liste „Statusfilter“, in der die Status der Versandlogs aufgeführt sind](assets/s_ncs_user_delivery_delivery_tab.png)

Mit dem Link **[!UICONTROL Mirrorseite für diese Nachricht anzeigen...]** können Sie die Mirrorseite für den Inhalt des aus der Liste ausgewählten Versands in einem neuen Fenster anzeigen.

Die Mirrorseite steht nur für Sendungen zur Verfügung, für die HTML-Inhalte definiert wurden. Weitere Informationen hierzu finden Sie unter [Link zur Mirrorseite](mirror-page.md).

![Liste der Versandlogs mit hervorgehobenem Link Mirrorseite für diese Nachricht anzeigen](assets/s_ncs_user_wizard_miror_page_link.png)

## Versand-Trackinglogs und -Verlauf {#tracking-logs}

Auf der Registerkarte **[!UICONTROL Tracking]** wird der Tracking-Verlauf für den vorliegenden Versand angezeigt. Auf dieser Registerkarte werden Tracking-Daten zu den gesendeten Nachrichten angezeigt, einschließlich aller URLs, die von Adobe Campaign getrackt werden. Die Tracking-Daten werden stündlich aktualisiert.

>[!NOTE]
>
>Wenn das Tracking für einen Versand nicht aktiviert ist, wird diese Registerkarte nicht angezeigt.

Die Tracking-Konfiguration erfolgt im entsprechenden Schritt im Versandassistenten. Siehe [Getrackte Links konfigurieren](tracking.md).

Interpretationen der **[!UICONTROL Trackingdaten]** finden Sie in den Versandberichten. Siehe [Integrierte Adobe Campaign-Versandberichte](../reporting/delivery-reports.md).

![Registerkarte „Trackinglogs“ mit Liste der verfolgten Öffnungen und Klicks mit Datum, Titel, Typ und Empfänger](assets/s_ncs_user_delivery_tracking_tab.png)

## Rendern des Posteingangs {#delivery-rendering}

Der Tab **[!UICONTROL Inbox Rendering]** ermöglicht es Ihnen, eine Vorschau der Nachricht in den verschiedenen Kontexten anzuzeigen, in denen sie empfangen werden kann, und die Kompatibilität mit gängigen Desktops und Anwendungen zu überprüfen.

So können Sie sicherstellen, dass Ihre Nachricht den Empfängern in unterschiedlichen Webclients, Webmails und Geräten optimal dargestellt wird.

Weitere Informationen zum Inbox Rendering finden Sie unter [Inbox Rendering in Campaign](inbox-rendering.md)


## Versandverfolgung {#delivery-audit-}

Der Tab **[!UICONTROL Audit]** enthält das Versandlog und alle Meldungen zu den Testsendungen.

Mit der Schaltfläche **[!UICONTROL Aktualisieren]** können Sie die Daten aktualisieren. Verwenden Sie die Schaltfläche **[!UICONTROL Filter]**, um einen Filter für die Daten zu definieren.

Eventuelle Fehler oder Warnmeldungen werden durch spezifische Symbole hervorgehoben. Siehe [Versandanalyse](delivery-analysis.md).

Eine Unter-Registerkarte listet die durchgeführten **[!UICONTROL Testsendungen]** auf.

![Registerkarte „Audit-Testsendungen“, auf der die für den Versand gesendeten Testsendungen mit zu sendenden, verarbeiteten und erfolgreichen Nachrichten aufgelistet sind](assets/s_ncs_user_delivery_log_tab.png)

Sie können die Anzeige in diesem Fenster (wie auch in den Registerkarten **[!UICONTROL Versand]** bzw. **[!UICONTROL Tracking]**) anpassen und die Spalten auswählen, die angezeigt werden sollen. Klicken Sie hierfür auf das Symbol **[!UICONTROL Liste konfigurieren]** in der rechten unteren Ecke des Bildschirms. Weitere Informationen zum Konfigurieren der Listenanzeige finden Sie unter [Listen verwalten und anpassen](../config/ui-settings.md#customize-lists).

## Synchronisation des Versand-Dashboards {#delivery-dashboard-synchronization}

Im Versand-Dashboard können Sie anhand der verarbeiteten Nachrichten und der Versandlogs überprüfen, ob Ihr Versand erfolgreich durchgeführt wurde.

Manche Indikatoren oder Status können falsch oder nicht aktuell sein. Gehen Sie zur Behebung dieses Problems wie folgt vor:

* Wenn Ihr Versandstatus falsch ist, stellen Sie sicher, dass alle erforderlichen Genehmigungen für diesen Versand durchgeführt wurden oder dass die technischen Workflows **[!UICONTROL operationMgt]** und **[!UICONTROL deliveryMgt]** fehlerfrei ausgeführt werden.

* Wenn Ihr Versandzähler nicht die Anzahl Ihrer Sendungen anzeigt, lassen Sie die Indikatoren neu berechnen, indem Sie mit der rechten Maustaste im Adobe Campaign-Explorer den entsprechenden Versand und danach **[!UICONTROL Aktionen]** > **[!UICONTROL Sende- und Berichtindikatoren neu berechnen...]** auswählen, um eine neue Synchronisation durchzuführen. Weiterführende Informationen zu Tracking-Indikatoren finden Sie in diesem [Abschnitt](../reporting/delivery-reports.md#tracking-indicators).

Sie können Ihre Sendungen auch mithilfe unterschiedlicher Berichte über das Versand-Dashboard nachverfolgen. Weiterführende Informationen hierzu finden Sie in diesem [Abschnitt](../reporting/delivery-reports.md).

>[!NOTE]
>
>Als Managed Cloud Services-Anwender von Campaign v8 wird die Infrastruktur von Adobe überwacht und verwaltet. Wenn anhaltende Probleme mit Versandindikatoren oder der Dashboard-Synchronisierung auftreten, wenden Sie sich an die Adobe-Kundenunterstützung.

## Fehlerbehebung bei langsamen Sendungen {#troubleshooting-slow-deliveries}

Wenn Ihr Versand länger als üblich dauert, nachdem Sie auf die Schaltfläche **[!UICONTROL Senden]** geklickt haben, überprüfen Sie die folgenden potenziellen Ursachen:

### Probleme mit der IP-Adresse und der Reputation

Einige E-Mail-Anbieter haben Ihre IP-Adressen möglicherweise auf eine Blockierungsliste gesetzt. Überprüfen Sie Ihre Versandlogs (Broadlogs) auf der Registerkarte **[!UICONTROL Versand]** auf Bounce-Nachrichten, die auf Reputationsprobleme hinweisen. Eine Anleitung zur Reputationsverwaltung finden Sie im Abschnitt [Zustellbarkeits-Monitoring](monitoring-deliverability.md).

### Versandgröße und -komplexität

Ihr Versand ist möglicherweise zu groß, um schnell verarbeitet zu werden. Dies kann vorkommen bei:

Umfangreiche JavaScript-Personalisierung, die eine umfangreiche Datenverarbeitung für jede Empfängerin und jeden Empfänger erfordert.

Versand mit einem Gewicht von mehr als 60 KB aufgrund großer HTML-Inhalte, eingebetteter Bilder oder umfassender Personalisierung.

Unter [Best Practices für den Versand](../start/delivery-best-practices.md) erfahren Sie mehr über Inhaltsrichtlinien und Best Practices für die Personalisierung. Die empfohlene maximale Größe beträgt etwa 35 KB, um eine optimale Leistung zu erzielen.

### Systemleistung

Systemprobleme können verhindern, dass Server Sendungen effizient verarbeiten. Wenn Sie Leistungsprobleme vermuten, überprüfen Sie die Versandlogs auf Zeitüberschreitungsfehler oder Kommunikationsprobleme.

>[!NOTE]
>
>Als Managed Cloud Services-Anwender von Campaign v8 wird die Überwachung der Serverinfrastruktur von Adobe verwaltet. Wenn beim Versand des Versands anhaltende Leistungsprobleme auftreten, wenden Sie sich mit Ihren Versandlogs an die Adobe-Kundenunterstützung.
