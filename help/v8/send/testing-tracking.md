---
title: Testen des Nachrichten-Trackings
description: Erfahren Sie, wie Sie das Nachrichten-Tracking testen können, bevor Sie Ihre Sendungen durchführen
feature: Monitoring
role: User
level: Beginner
exl-id: 16ad36b7-c13e-4b77-86ca-41c9ef174172
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/sCrSBuIMzs-KanEWOMDXuWTHjSnwNtkJe-PxOcumIBE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a39dbcf0-89cb-4765-9bcb-cf9dfbe2875f
    internal-label: Troubleshooting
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
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '765'
ht-degree: 6%
---
# Testen des Nachrichten-Trackings {#testing-tracking}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie einen Testversand erstellen und durchführen, den Tracking-Workflow und die Trackinglogs überprüfen und die Registerkarte für das Tracking der Empfänger überprüfen, damit Sie Tracking-Probleme identifizieren und beheben können, bevor Ihre Kampagne live geht.

>[!ENDSHADEBOX]

Bevor Sie den Versand an Ihre gesamte Zielgruppe senden, müssen Sie die Tracking-Funktion testen, um sicherzustellen, dass alle Links ordnungsgemäß funktionieren und Tracking-Daten ordnungsgemäß erfasst werden. Dieser Verifizierungsprozess hilft Ihnen, Tracking-Probleme zu identifizieren und zu beheben, bevor Ihre Kampagne live geht, und verhindert potenzielle Probleme mit Linkumleitungen, dem Laden von Tracking-Pixeln oder der Datenerfassung.

Durch das Testen des Trackings haben Sie folgende Möglichkeiten:

* Stellen Sie sicher, dass alle Links in Ihrer Nachricht korrekt getrackt und ordnungsgemäß umgeleitet werden
* Bestätigen Sie, dass der Mirrorseiten-Link funktioniert und verfolgt wird
* Sicherstellen, dass die Tracking-Pixel für das Öffnungs-Tracking korrekt geladen werden
* Überprüfen, ob personalisierte Parameter in URLs korrekt erfasst werden
* Überprüfen, ob der technische Tracking-Workflow Daten korrekt verarbeitet

Gehen Sie wie folgt vor, um das Tracking auf Mirrorseiten, E-Mail-Protokollen und Links zu testen:

## Schritt 1: Erstellen eines Testversands {#create-test-delivery}

1. Erstellen Sie einen neuen E-Mail-Versand, der zum Testen verwendet wird. [Weitere Informationen zum Erstellen eines Versands](../start/create-message.md)
1. Gestalten Sie Ihren E-Mail-Inhalt mit Links, die Sie verfolgen möchten. [Informationen zur Inhaltserstellung für E-Mails](defining-the-email-content.md)
1. Fügen Sie dem E-Mail-Inhalt einen Gestaltungsbaustein für die Mirrorseite hinzu. [Erfahren Sie mehr über Gestaltungsbausteine](personalization-blocks.md)

   ![Personalization-Menü mit im E-Mail-Inhaltseditor ausgewähltem „Einschließen“ und „Link zur Mirrorseite“](assets/mirror-page-insert.png)

1. Geben Sie den Empfänger der E-Mail an. Da dieser Benutzer die E-Mail öffnen und auf die darin enthaltenen Links klicken muss, müssen Sie sicherstellen, dass Sie eine Testempfängeradresse auswählen, die Sie steuern. [Informationen zu Testprofilen](../audiences/test-profiles.md)

## Schritt 2: Durchführen des Testversands {#send-test}

1. Stellen Sie sicher, dass das Tracking in den Versandeinstellungen aktiviert ist:
   * Öffnen Sie die **[!UICONTROL Eigenschaften]** Ihres Versands
   * Zum Abschnitt **[!UICONTROL Tracking und Bilder]**
   * Stellen Sie sicher, dass **[!UICONTROL Tracking aktivieren]** aktiviert ist
   * Stellen Sie sicher, dass **[!UICONTROL Öffnungs-Tracking]** aktiviert ist, wenn Sie Öffnungen verfolgen möchten

   ![Dialogfeld „Tracking und Bilder“ mit aktiviertem Tracking und Öffnungs-Tracking und der Liste der getrackten URLs](assets/s_ncs_user_email_del_tracking_param.png)

   [Weitere Informationen zu URL-Tracking-Optionen](url-tracking.md)

1. Senden Sie den Versand an die Empfängerin bzw. den Empfänger des Tests. [Erfahren Sie mehr über das Senden von Sendungen](configure-and-send.md)

## Schritt 3: Tracking-Funktion überprüfen {#verify-tracking}

1. Öffnen Sie die E-Mail nach Erhalt und klicken Sie auf den Link Mirrorseite . [Informationen zu Mirrorseiten](mirror-page.md)
1. Klicken Sie auf verschiedene Links in der E-Mail, um Tracking-Daten zu generieren.
1. Nachdem Sie korrekt zur Mirrorseite umgeleitet wurden, greifen Sie auf den Ordner **[!UICONTROL Administration > Produktion > Technische Workflows]** zu. [Informationen zu Workflows](../config/workflows.md)
1. Öffnen Sie den Workflow **[!UICONTROL Tracking]**.
1. Starten Sie den Workflow oder klicken Sie mit der rechten Maustaste auf die Aktivität **[!UICONTROL Planung]** und wählen Sie **[!UICONTROL Aufgabe jetzt ausführen]**.
1. Warten Sie etwa 30 Sekunden, bis der Workflow die Trackinglogs verarbeitet.
1. Select: Registerkarte **[!UICONTROL Audit]** des Workflows. Stellen Sie sicher, dass mindestens ein Trackinglog-Eintrag gefunden wird. Falls Sie keine neuen Logs sehen, klicken Sie auf **[!UICONTROL Aktualisieren]**.

1. Überprüfen Sie die Trackinglogs im Versand:
   * Zurück zum Versand
   * Select: Registerkarte **[!UICONTROL Tracking]**
   * Überprüfen Sie, ob die Liste der Trackinglogs mit den angeklickten URLs und anderen Trackingereignissen angezeigt wird.

   ![Registerkarte „Versand-Tracking“ mit einer Liste von Trackinglogs, in denen Bezeichnungen, Typen von Klick und Öffnen sowie Empfänger und Empfänger zu sehen sind](assets/s_ncs_user_delivery_tracking_tab.png)

## Schritt 4: Registerkarte „Empfängerverfolgung“ überprüfen {#check-recipient-tracking}

1. Navigieren Sie zur Profilseite des Empfängers, den Sie für den Test verwendet haben. [Erfahren Sie mehr über das Anzeigen von Profilen](../audiences/view-profiles.md)
   * Standardmäßig befindet sich die Profilseite des Empfängers im Ordner **[!UICONTROL Profile und Zielgruppen > Empfänger]**.

1. Select die Registerkarte **[!UICONTROL Tracking]**. [Weitere Informationen zu Trackinglogs](tracking-logs.md)

   ![Registerkarte „Empfängerprofil-Tracking“ mit Trackinglogs mit Datum, Titel, Typ und Versand](assets/s_ncs_user_select_tracking_tab_from_recipient.png)

1. Vergewissern Sie sich, dass Tracking-Datensätze angezeigt werden mit:
   * Der Wert **[!UICONTROL Mirrorseite]** in der Spalte **[!UICONTROL Typ]**
   * **[!UICONTROL Öffnen]**-Werte in der Spalte **[!UICONTROL Typ]** für E-Mail-Öffnungen
   * **[!UICONTROL E-Mail-Klick]**-Werte in der Spalte **[!UICONTROL Typ]** für Link-Klicks

## Fehlerbehebung bei Tracking-Tests {#troubleshooting-tracking-test}

Wenn die Trackinglogs nicht angezeigt werden:

1. **Versandeinstellungen überprüfen**: Wechseln Sie zum Versand und greifen Sie auf seine **[!UICONTROL Eigenschaften]** zu, um sicherzustellen, dass die Optionen **[!UICONTROL Tracking aktivieren]** und **[!UICONTROL Tracking der Öffnungen]** aktiviert sind. [Weitere Informationen zu URL-Tracking-Optionen](url-tracking.md)

1. **Tracking-Workflow überprüfen**: Stellen Sie sicher, dass der technische Workflow **[!UICONTROL Tracking]** fehlerfrei ausgeführt wird. [Informationen zur Fehlerbehebung bei Tracking-Workflows](tracking-logs.md#check-tracking-workflow)

1. **URL-Format überprüfen**: Vergewissern Sie sich, dass Ihre URLs korrekt formatiert und in Trennzeichen eingeschlossen sind. [Weitere Informationen zum Konfigurieren von getrackten Links](tracked-links.md)

1. **Verhalten des E-Mail-Clients überprüfen**: Einige E-Mail-Clients blockieren möglicherweise Tracking-Pixel oder ändern Links. Versuchen Sie, mit verschiedenen E-Mail-Clients zu testen. [Informationen zu Best Practices für den Versand](../start/delivery-best-practices.md)

1. **Auf Verarbeitung warten**: Der Tracking-Workflow wird standardmäßig stündlich ausgeführt. Wenn Sie sie manuell Trigger durchführen, lassen Sie ausreichend Zeit für die Verarbeitung, bevor Sie die Ergebnisse überprüfen. [Weitere Informationen zu Trackinglogs](tracking-logs.md)

## Verwandte Themen {#related-topics}

* [Erfahren Sie, wie Sie verfolgte Links konfigurieren](tracked-links.md)
* [Erfahren Sie, wie Sie auf Trackinglogs zugreifen](tracking-logs.md)
* [Verstehen von Tracking-Berichten](../reporting/delivery-reports.md#tracking-indicators)

