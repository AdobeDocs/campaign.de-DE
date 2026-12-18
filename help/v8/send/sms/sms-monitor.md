---
title: Überwachen und Verfolgen von SMS
description: Informationen zum Überwachen und Verfolgen eines SMS-Versands
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: 42be45db-3a90-4ad0-896d-f082afff1f8e
TQID: 'https://experienceleague.adobe.com/wETwv6lIEctnfT54WQjulzGxeCPo6lZDF-rxlwBtF4I'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '354'
ht-degree: 46%
---
# Überwachen und Verfolgen einer SMS

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die Registerkarten „Zusammenfassung“, „Versand“, „Ausschlüsse“, „Tracking“ und „Audit“ des Dashboards „SMS-Versand“ lesen und SMS-Fehler verstehen können, um herauszufinden, was nach dem Versand passiert.

>[!ENDSHADEBOX]

Es ist wichtig, den SMS-Versand zu überwachen, um sicherzustellen, dass Ihre Marketing-Kampagnen effizient sind.

Im Folgenden finden Sie die Möglichkeiten, die Sie wissen müssen, was nach dem Versand Ihres Versands geschieht

## Das Dashboard des SMS-Versands

Im Versand-Dashboard erhalten Sie viele Informationen zu Ihrer SMS.

Doppelklicken Sie in der Versandliste auf Ihren Versand, um auf das Dashboard zuzugreifen.

Auf der Registerkarte **[!UICONTROL Zusammenfassung]** befinden sich die Hauptdaten wie die Anzahl der verarbeiteten Nachrichten und die Erfolgsanzahl.

![Registerkarte „Zusammenfassung“ des SMS-Versand-Dashboards mit zu sendenden Nachrichten, verarbeiteten und Erfolgsraten sowie dem Versandstatus](assets/sms_summary.png){zoomable="yes"}

Nach dem Versand der SMS ist die Registerkarte **[!UICONTROL SMS]**, die sich auf den Inhalt des Versands bezieht, nicht mehr für Änderungen zugänglich.

Auf der Registerkarte **[!UICONTROL Versand]** finden Sie Informationen zu den Versandlogs. Sie können für jede kontaktierte Adresse sehen, ob die SMS gesendet wurde oder nicht.

![Liste der Versandregisterkarten-Protokolle, in der für jede kontaktierte Adresse angegeben ist, ob die SMS gesendet wurde, mit Status und Grund](assets/sms_deliverylogs.png){zoomable="yes"}

Auf der Registerkarte **[!UICONTROL Ausschlüsse]** finden Sie Details dazu, warum einige Adressen aus der Zielgruppe ausgeschlossen wurden.

![Registerkarte „Ausschlüsse“ des Versands, auf der die ignorierten Adressen mit dem Grund aufgelistet sind, z. B. Auf die Blockierungsliste gesetzt Adresse oder Dublette](assets/sms_exclusions.png){zoomable="yes"}

Auf der Registerkarte **[!UICONTROL Tracking]** finden Sie Informationen zum Tracking. Nachfolgend finden Sie ein Beispiel für eine im SMS-Inhalt getrackte URL.

![Liste der Tracking-Registerkarten-URLs mit einer verfolgten URL aus dem SMS-Inhalt mit Titel, Typ und Quell-URL](assets/sms_trackinglogs.png){zoomable="yes"}

Und abschließend die Registerkarte **[!UICONTROL Audit]** mit allen Details während des Starts des Versands:

![Audit-Protokoll, in dem die beim Versandstart aufgezeichneten Nachrichten mit Spalten für Datum und Nachricht aufgeführt sind](assets/sms_audit.png){zoomable="yes"}

## Verstehen von SMS-Fehlschlägen

Die Typen und Ursachen für das Fehlschlagen von SMS sind dieselben wie für E-Mails.

Erfahren Sie mehr über [Versandfehler](../delivery-failures.md) und insbesondere über [SMS-Quarantänen](../delivery-failures.md#sms-quarantines).
