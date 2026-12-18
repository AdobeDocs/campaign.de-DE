---
title: Zugriff auf Trackinglogs
description: Erfahren Sie, wie Sie auf Trackinglogs zugreifen und diese interpretieren können
feature: Monitoring
role: User
level: Beginner
exl-id: df494786-5950-4646-aa9c-4dde45845057
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/yiuHvMtsmTULvX9X0ZjlMexNMsXpyGhkosOyMc-VoTs'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '423'
ht-degree: 9%
---
# Zugriff auf Trackinglogs {#accessing-the-tracking-logs}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Tracking in Empfängerprofilen und in Sendungen anzeigen können, und überprüfen Sie den technischen Workflow Tracking , damit Sie das Empfängerverhalten analysieren und Interaktionsmuster identifizieren können.

>[!ENDSHADEBOX]

Wenn der Versand ausgeführt und das Tracking aktiviert wurde, ruft der technische Workflow **[!UICONTROL Tracking]** die Tracking-Daten ab. Sie wird standardmäßig stündlich ausgeführt.

## Tracking in Empfängerprofilen anzeigen {#recipient-tracking}

Die derart gesammelten Informationen reichern die im **[!UICONTROL Tracking]**-Tab der Versandempfänger angezeigten Daten an:

![Registerkarte „Tracking“ eines Empfängerprofils, auf der Klicks und Öffnungen mit Datum, Titel, Typ und Versand aufgelistet sind](assets/s_ncs_user_select_tracking_tab_from_recipient.png)

Auf dieser Registerkarte werden alle vom Empfänger getrackten und angeklickten URLs angezeigt, darunter:

* Die angeklickte URL
* Datum und Uhrzeit des Klicks
* Der Versand, in dem die URL gefunden wurde
* Alle anderen relevanten Tracking-Informationen

Sie können diese Informationen filtern und sortieren, um das Empfängerverhalten zu analysieren und Interaktionsmuster zu identifizieren.

## Tracking in Sendungen anzeigen {#delivery-tracking}

Tracking-Informationen sind auch über die Registerkarte **[!UICONTROL Tracking]** des Versands zugänglich.

![Registerkarte „Tracking“ eines Versands, auf der Trackinglogs mit Datum, Titel, Typ und Empfänger aufgelistet sind](assets/s_ncs_user_select_tracking_tab_from_del.png)

Auf dieser Registerkarte können Sie Folgendes anzeigen:

* **[!UICONTROL Tracking-Statistiken]**: Bietet einen Überblick über Öffnungen, Klicks und andere Tracking-Ereignisse
* **[!UICONTROL URLs und Clickstreams]**: Zeigt an, welche Links wie oft angeklickt wurden
* **[!UICONTROL Klicks]**: Zeigt an, wo Empfängerinnen und Empfänger auf Ihre Nachricht geklickt haben
* **[!UICONTROL Trackinglogs]**: liefert detaillierte, individuelle Trackinglogs

## Fehlerbehebung beim Tracking {#troubleshooting}

>[!NOTE]
>
>Wenn die Registerkarte **[!UICONTROL Tracking]** eines Versands nicht sichtbar ist, bedeutet dies, dass das Tracking nicht aktiviert wurde. Unter [Konfigurieren getrackter Links](tracked-links.md) erfahren Sie, wie Sie das Tracking konfigurieren.

### Überprüfen des technischen Workflows Tracking {#check-tracking-workflow}

Der technische Tracking-Workflow muss ausgeführt werden, um Tracking-Daten zu erfassen. Den technischen Tracking-Workflow finden Sie im Ordner **[!UICONTROL Administration > Produktion > Technische Workflows]**.

So überprüfen Sie den Workflow:

1. Öffnen des Workflows **[!UICONTROL Tracking]**
1. Letztes Ausführungsdatum überprüfen
1. Sicherstellen, dass die Workflow-Protokolle keine Fehler enthalten

Wenn der Workflow nicht ausgeführt wird oder Fehler aufweist, wenden Sie sich an Ihren Systemadministrator.

## Tracking-Datenerfassung überprüfen

Nach dem Versand eines Versands mit aktiviertem Tracking:

1. Warten Sie, bis der Tracking-Workflow ausgeführt wird (standardmäßig stündlich)
1. Versand öffnen und zur Registerkarte **[!UICONTROL Tracking]** wechseln
1. Überprüfen, ob Tracking-Daten angezeigt werden
1. Wenn keine Daten angezeigt werden, überprüfen Sie Folgendes:
   * Tracking wurde in den Versandeinstellungen aktiviert
   * Der technische Tracking-Workflow wird ausgeführt
   * Empfänger haben die E-Mail geöffnet und auf Links geklickt

## Verwandte Themen {#related-topics}

* [Erfahren Sie, wie Sie verfolgte Links konfigurieren](tracked-links.md)
* [Erfahren Sie, wie Sie das Tracking testen](testing-tracking.md)
* [Verstehen von Tracking-Berichten](../reporting/delivery-reports.md#tracking-indicators)

