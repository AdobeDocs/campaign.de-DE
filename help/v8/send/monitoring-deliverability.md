---
product: campaign
title: Überwachen der Zustellbarkeit in Adobe Campaign
description: Erfahren Sie mehr über Tools und Richtlinien zum Überwachen der Zustellbarkeit in Adobe Campaign
feature: Deliverability
role: User, Admin
version: Campaign v8, Campaign Classic v7
exl-id: e4caa316-242f-46cd-a20b-a5eee5a0c456
TQID: 'https://experienceleague.adobe.com/vLLMfBeoa-v0XWTC-l6-Bzkb3fyTq3dWr6WVJadw2vA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 63876777-85c3-57e1-a2da-81f02956c63c
    internal-label: Deliverability
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '622'
ht-degree: 53%
---
# Überwachen der Zustellbarkeit{#monitoring-deliverability}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die Zustellbarkeits-Überwachungs-Tools wie Inbox Rendering, Broadcast-Statistiken und SpamAssassin-Tests verwenden und Überwachungsrichtlinien anwenden können, damit Sie die Datenqualität und Reputationsmetriken verfolgen können, die sich auf Ihre Zustellbarkeit auswirken können.

>[!ENDSHADEBOX]

Im Folgenden finden Sie Details zu den verschiedenen Monitoring-Tools, die Adobe Campaign zur Verfügung stellt, sowie einige zusätzliche Richtlinien zur Nutzung der von Adobe Campaign angebotenen Funktionen zur Überwachung der Zustellbarkeit Ihrer Plattform.

## Monitoring-Tools {#monitoring-tools}

Adobe Campaign bietet Ihnen Zugriff auf die unten aufgeführten Zustellbarkeits-Tools.

### Rendern des Posteingangs {#inbox-rendering-tool}

Mit dem [Inbox Rendering-Bericht](inbox-rendering.md) können Sie Ihre Nachrichten auf wichtigen E-Mail-Clients in der Vorschau anzeigen, um Inhalte zu überprüfen und die Reputation zu verbessern.

### Versanddurchsatz {#throughput-reports}

Der **[!UICONTROL Versanddurchsatz]**-Bericht bietet einen Überblick über den Durchsatz der gesamten Plattform für einen bestimmten Zeitraum. Weitere Informationen finden Sie unter [Versanddurchsatz](../reporting/global-reports.md#delivery-throughput).

### Broadcast-Statistiken {#broadcast-statistics}

Bei jedem Versand wird ein Bericht mit Versandstatistiken für die verschiedenen Internet-Dienstanbieter (ISPs) erstellt. Es werden verschiedene Datenqualitäts- und Reputationsmetriken angezeigt, die sich auf die Zustellbarkeit auswirken können, einschließlich der folgenden Zahlen:

**[!UICONTROL Hardbounces]** geben Auskunft über die Datenqualität. Diese Zahl sollte unter 2 % liegen.

**[!UICONTROL Softbounces]** geben Auskunft über die Reputation. Diese Zahl sollte bei keinem ISP über 10 % liegen.

<!--For more on this, see the [Delivery statistics](../reporting/global-reports.md#delivery-statistics) section.-->

### Versand-Dashboard {#delivery-dashboard-monitoring}

Allgemein bietet Ihnen das [Versand-Dashboard](delivery-dashboard.md) Zugriff auf:

Die Versandzusammenfassung, die Details zum Versand und die Anzahl der erfolgreich zu sendenden, verarbeiteten und gesendeten Nachrichten anzeigt.

Die Versandlogs und der Versandverlauf, aus denen hervorgeht, welche Zielgruppe ausgeschlossen wurde und warum.

Die Trackinglogs, die Tracking-Informationen wie Öffnungen und Klicks anzeigen.

### SpamAssassin-Tests {#spam-testing}

Verwenden Sie [SpamAssassin](spamassassin.md), um Ihren E-Mail-Inhalt zu testen und eine Punktzahl zu erhalten, um festzustellen, ob eine Nachricht von den Anti-Spam-Tools, die bei Erhalt verwendet werden, möglicherweise als Spam eingestuft wird.

### Control Panel {#control-panel-monitoring}

>[!NOTE]
>
>Das Control Panel ist für Benutzende von Campaign v8 Managed Cloud Services verfügbar. Weitere Informationen über das [Control Panel](../config/self-service.md).

Das Control Panel [&#x200B; von Campaign](https://experienceleague.adobe.com/docs/control-panel/using/control-panel-home.html?lang=de){target="_blank"} bietet Überwachungsfunktionen für die Zustellbarkeit, einschließlich der Verwaltung von Subdomains und Zertifikaten, der Überwachung aktiver Profile sowie von Durchsatz- und Latenzmetriken für Sendungen.

## Richtlinien für das Monitoring {#monitoring-guidelines}

Im Folgenden finden Sie einige zusätzliche Richtlinien zum Zustellbarkeits-Monitoring:

### Überwachung des Plattformdurchsatzes

Prüfen Sie regelmäßig den [Versanddurchsatz](../reporting/global-reports.md#delivery-throughput) für die gesamte Plattform, um festzustellen, ob er der ursprünglichen Einstellung entspricht.

### Konfiguration wiederholen

Achten Sie darauf, dass [weitere Zustellversuche](delivery-failures.md#retries) in den Versandvorlagen korrekt eingerichtet sind (30 Minuten für das Versuchsintervall und mehr als 20 weitere Versuche).

### Überprüfung des Bounce-Postfachs

Prüfen Sie regelmäßig, ob das [Bounce](delivery-failures.md#bounce-mail-qualification)-Postfach zugänglich ist, und sorgen Sie dafür, dass die Gültigkeit des Kontos nicht abläuft.

### Leistungsprüfungen beim Versand

Prüfen Sie, ob die einzelnen Versanddurchsätze (über das [&#x200B; Versand-Dashboard](delivery-dashboard.md) abrufbar) der Gültigkeit des Versandinhalts entsprechen (&quot;Flash Sales&quot; zum Beispiel sollten innerhalb von Minuten, nicht von Tagen zugestellt werden).

### Validierung des zeitlichen Verlaufs einer Welle

Wenn der Versand in [Schüben](configure-and-send.md#sending-using-multiple-waves) erfolgt, stellen Sie sicher, dass genügend Zeit vorhanden ist, damit ein Schub fertiggestellt werden kann, bevor der nächste beginnt.

### Quarantäneüberwachung

Prüfen Sie, ob die Anzahl der Fehler und der neuen [Quarantänen](quarantines.md) der anderer Sendungen entspricht.

### Analyse des Versandlogs

Prüfen Sie in den [Versandlogs](delivery-dashboard.md#delivery-logs-and-history) sorgfältig die Art der hervorgehobenen Fehler (Blockierungsliste, DNS-Probleme, Anti-Spam-Regeln usw.).

## Verwandte Themen

[Adobe-Handbuch mit den Best Practices zur Zustellbarkeit](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/introduction.html?lang=de){target="_blank"} enthält umfassende Anleitungen zu Zustellbarkeitsstrategien, Definitionen, Metriken und Best Practices.

[Was ist Zustellbarkeit](about-deliverability.md) führt wichtige Zustellbarkeitskonzepte ein und zeigt, wie Sie Ihre Zustellbarkeitsrate in Campaign verbessern können.

[Fehlgeschlagene Sendungen und Bounces](delivery-failures.md) beschreibt die verschiedenen Arten von fehlgeschlagenen Sendungen und erläutert, wie Campaign mit ihnen umgeht. Außerdem enthält er Anleitungen zur Fehlerbehebung bei häufigen Problemen.

[Quarantäneverwaltung](quarantines.md) erläutert, wie Campaign unter Quarantäne gestellte Adressen verwaltet, um Ihre Reputation als Versender zu schützen.

[Kontrollieren des Nachrichteninhalts](control-message-content.md) bietet Anleitungen, um sicherzustellen, dass Ihr Inhalt für die Zustellbarkeit optimiert ist.
