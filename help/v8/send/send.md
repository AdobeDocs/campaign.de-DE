---
title: Senden und Überwachen Ihrer E-Mails
description: Erfahren Sie mehr über den Umfang und die Besonderheiten des E-Mail-Versands mit Adobe Campaign
feature: Email
role: Developer
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: f2c26351-8ed7-498a-ac83-d4c583fb98f3
TQID: 'https://experienceleague.adobe.com/LHKXRb4lBbTL6DVrnsnTIPE-Pj-f5I5qQcG3O57Wz5I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '904'
ht-degree: 85%
---
# Senden und Überwachen Ihrer E-Mails  {#send-and-monitor-emails}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Ihren E-Mail-Versand überwachen, den Campaign MTA verstehen und den Status des E-Mail-Feedback-Service befolgen, damit Sie bestätigen können, dass Nachrichten korrekt gesendet wurden.

>[!ENDSHADEBOX]

Stellen Sie sicher, dass Sie nach der Konfiguration des Versands die Versandanalyse ausgeführt haben, bevor Sie den Versand durchführen. [Weitere Informationen](delivery-analysis.md)

Bestätigen Sie anschließend den Versand, um den Versand der Nachrichten zu starten.

Sie können die Ausführung des Versands über die Registerkarte **Versand** verfolgen, die über die Details dieses Versands oder über die Versandliste zugänglich ist.

## Überwachen Ihrer E-Mails {#email-monitoring}

Nach dem Versand können Sie im **Versand-Dashboard** den Versandstatus überprüfen und auf Versandprotokolle und Berichte zugreifen, die bestätigen, dass die Nachrichten korrekt versendet wurden.

Im Versand-Dashboard können Sie außerdem die verarbeiteten Nachrichten und Versand-Auditlogs überprüfen. In den Versandlogs können Sie den Status der Nachrichten feststellen.

Weitere Informationen zum [Versandstatus](delivery-statuses.md).

>[!NOTE]
>
>Der Versandstatus wird nicht in Echtzeit angezeigt. Weitere Informationen zum E-Mail-Feedback-Service finden Sie [in diesem Abschnitt](#email-feedback-service).

## Campaign MTA {#mta}

Der Mail Transfer Agent (MTA) von Campaign v8 bietet eine marktführende Versandinfrastruktur, die eine Verbesserungen bei Zustellbarkeit, Reputation, Durchsatz, Reporting, Handhabung von Bounces, IP-Anwärmphase und Verwaltung der Verbindungsparameter bietet.

Er ist für alle Campaign v8-Kunden verfügbar und garantiert Skalierbarkeit und einen hohen Versanddurchsatz, was einen schnelleren Versand von mehr E-Mails ermöglicht. Erreicht wird dies durch neue adaptive Versandtechniken, die die Einstellungen für den E-Mail-Versand in Echtzeit auf der Grundlage von Rückmeldungen von ISPs (Internetanbietern) ändern.

### Vorteile

Adobe Campaign verwendet den **Enhanced MTA** (Mail Transfer Agent), eine leistungsstarke E-Mail-Versand-Engine.

Der Enhanced MTA umfasst intelligentere Handhabung von Bounce-E-Mails und eine automatische Zustellbarkeitsoptimierung, die den Absenderinnen und Absendern hilft, optimale Versandraten im Posteingang zu erreichen und beizubehalten.

* Der MTA ermöglicht eine beachtliche Steigerung der Gesamtdurchsatzgeschwindigkeit und eine deutliche Verringerung der Softbounces.
* Er nutzt die neueste MTA-Technologie, um Ihnen optimale Durchsatzgeschwindigkeiten für Ihren E-Mail-Versand zu bieten.
* Durch die sofortige und automatische Anpassung an die Rückmeldungen, die er erhält, sorgt er außerdem für einen genaueren und intelligenteren E-Mail-Versand mit Versanddaten in Echtzeit.

### Bounce-Qualifizierung

Bei Fehlermeldungen zu **synchronen** Versandfehlern bestimmt der MTA den Bounce-Typ und die Qualifizierung und sendet diese Informationen an Campaign zurück.

Der MTA qualifiziert den SMTP-Bounce und sendet diese Qualifizierung zurück an Campaign in Form eines Bouncecodes, der in Campaign einer Bounce-Ursache und einer Bounce-Qualifikation zugeordnet ist.

>[!NOTE]
>
>Derzeit werden **asynchrone** Bounces durch den inMail-Prozess über die Regeln für **[!UICONTROL eingehende E-Mails]** als solche qualifiziert.

Erfahren Sie mehr über fehlgeschlagene Sendungen in [fehlgeschlagenen Sendungen in Campaign](delivery-failures.md).


### Spezifische MX-Regeln

MX-Regeln (Mail eXchanger) dienen zur Verwaltung der Kommunikation zwischen einem Sende- und einem Empfangs-Server.

Der MTA hat seine eigenen MX-Regeln. Mit diesen kann Ihr Durchsatz anhand Ihrer historischen E-Mail-Reputation und des Echtzeit-Feedbacks, das von den Domains stammt, von denen Sie E-Mails senden, angepasst werden.

### DKIM-Signierung

Domain Keys Identified Mail (DKIM) ist eine Authentifizierungsmethode, mit der gefälschte Absenderadressen (häufig als &quot;Spoofing&quot; bezeichnet) erkannt werden.

In Adobe Campaign wird die DKIM-E-Mail-Authentifizierungssignatur vom MTA durchgeführt.

Im [Handbuch von Adobe mit den Best Practices zur Zustellbarkeit](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/transition-process/infrastructure.html?lang=de#authentication){target="_blank"} erfahren Sie mehr über DKIM.

## E-Mail-Feedback-Service {#email-feedback-service}

Der Campaign Email Feedback Service (EFS) zeigt den Status jedes mit Adobe Campaign gesendeten E-Mail-Versands an.

Nachdem der Versand gestartet wurde, ändert sich der **[!UICONTROL Erfolgsprozentsatz]** nicht, wenn die Nachricht erfolgreich von Campaign an den MTA weitergeleitet wurde. Die Versandlogs zeigen für jede Zieladresse den Status **[!UICONTROL Vom Dienstleister berücksichtigt]** an.

Wenn die Nachricht den Zielgruppenprofilen zugestellt wird und diese Information vom MTA in Echtzeit zurückgemeldet wird, zeigen die Versandlogs für jede Adresse, die die Nachricht erfolgreich erhalten hat, den Status **[!UICONTROL Gesendet]** an. Der **[!UICONTROL Erfolgsprozentsatz]** wird mit jedem erfolgreichen Versand erhöht.

Wenn Hardbounces vom MTA zurückgemeldet werden, ändert sich ihr Log-Status von **[!UICONTROL Vom Dienstleister berücksichtigt]** in **[!UICONTROL Fehlgeschlagen]**<!-- and the **[!UICONTROL Bounces + errors]** percentage is increased accordingly-->.

Wenn Softbounces vom MTA zurückgemeldet werden, bleibt ihr Log-Status unverändert (**[!UICONTROL Vom Dienstleister berücksichtigt]**). Nur die [Fehlerursache](delivery-failures.md#delivery-failure-reasons) wird aktualisiert<!-- and the **[!UICONTROL Bounces + errors]** percentage is increased accordingly-->. Der **[!UICONTROL Erfolgsprozentsatz]** bleibt unverändert. Nachrichten, bei denen ein Softbounce aufgetreten ist, erhalten dann während des [Gültigkeitszeitraums](https://experienceleague.adobe.com/docs/campaign-classic/using/sending-messages/communication-channels){target="_blank"} des Versands einen erneuten Zustellversuch:

* Wenn ein erneuter Versuch vor Ende der Gültigkeitszeitraums erfolgreich ist, ändert sich der Nachrichtenstatus in **[!UICONTROL Gesendet]** und der **[!UICONTROL Erfolgsprozentsatz]** wird entsprechend erhöht.

* Andernfalls ändert sich der Status in **[!UICONTROL Fehlgeschlagen]**. Der **[!UICONTROL Erfolgsprozentsatz]** <!--and **[!UICONTROL Bounces + errors]** -->bleibt unverändert.

>[!NOTE]
>
>Weitere Informationen zu Hard- und Softbounces finden Sie unter [Warum ist der Nachrichtenversand fehlgeschlagen?](delivery-failures.md#delivery-failure-reasons).
>
>Weitere Informationen zu weiteren Zustellversuchen nach einem vorübergehend fehlgeschlagenen Versand finden Sie unter [Verwaltung von weiteren Zustellversuchen](delivery-failures.md#retries).

Die nachstehende Tabelle zeigt, wie die Status der KPIs und Versandlogs bei jedem Schritt des Versandvorgangs aktualisiert werden.

| Schritt im Versandprozess | KPI-Zusammenfassung | Versandlogstatus |
|--- |--- |--- |
| Nachricht wird erfolgreich von Campaign an den MTA weitergeleitet | **[!UICONTROL Erfolgsprozentsatz]** wird nicht angezeigt (beginnt bei 0 %) | Vom Dienstleister berücksichtigt |
| Hardbounces werden vom MTA zurückgemeldet. | Keine Änderung des **[!UICONTROL Erfolgsprozentsatzes]** | Fehlgeschlagen |
| Softbounces werden vom MTA zurückgemeldet. | Keine Änderung des **[!UICONTROL Erfolgsprozentsatzes]** | Vom Dienstleister berücksichtigt |
| Softbounce-Nachrichtenwiederholungen sind erfolgreich | **[!UICONTROL Erfolgsprozentsatz]** wird entsprechend erhöht | Gesendet |
| Weitere Zustellversuche von Nachrichten, bei denen ein Softbounce aufgetreten ist, schlagen fehl | Keine Änderung des **[!UICONTROL Erfolgsprozentsatzes]** | Fehlgeschlagen |
