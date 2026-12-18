---
title: Freigeben und Synchronisieren von Zielgruppen und Profilattributen mit Adobe Experience Platform
description: Erfahren Sie, wie Sie Adobe Experience Platform-Zielgruppen und Profilattribute mit Campaign synchronisieren.
feature: Experience Platform Integration
role: Developer
level: Beginner
exl-id: 21cf5611-ccaa-4e83-8891-a1a2353515aa
TQID: 'https://experienceleague.adobe.com/sQgS-ig3-OfCLseGyqsbismNI-qqy1E2io6P17HZsUU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '682'
ht-degree: 73%
---
# Freigeben und Synchronisieren von Zielgruppen mit Adobe Experience Platform {#gs-ac-aep}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Adobe Experience Platform-Zielgruppen an Campaign senden, Versand- und Trackinglogs zur Analyse an Adobe Experience Platform zurücksenden und Profilattribute synchronisieren, damit sie regelmäßig aktualisiert werden können.

>[!ENDSHADEBOX]

Die Ziel- und Quell-Connectoren für Adobe Campaign Managed Cloud Service ermöglichen eine nahtlose Integration zwischen Adobe Campaign und Adobe Experience Platform. Diese Integration ermöglicht Ihnen Folgendes:

* Senden Sie Adobe Experience Platform-Zielgruppen an Adobe Campaign und senden Sie Versand- und Trackinglogs zu Analysezwecken zurück an Adobe Experience Platform.
* Überführen von Adobe Experience Platform-Profilattributen in Adobe Campaign und Ausführen eines Synchronisierungsprozesses, damit sie regelmäßig aktualisiert werden können

## Senden von Adobe Experience Platform-Zielgruppen an Campaign {#audiences}

Die wichtigsten Schritte zum Senden von Adobe Experience Platform-Zielgruppen an Adobe Campaign und zum Zurücksenden von Versand- und Trackinglogs sind:

* Verwenden Sie eine **Zielverbindung** von Adobe Campaign Managed Cloud Services, um Experience Platform-Segmente an Adobe Campaign zu senden:

  1. Greifen Sie auf den Adobe Experience Platform-Zielkatalog zu und erstellen Sie eine neue **[!UICONTROL Adobe Campaign Managed Cloud Services]**-Verbindung.
  1. Geben Sie Details zur zu verwendenden Campaign-Instanz an und wählen Sie **[!UICONTROL Zielgruppen-Synchronisierung]** als Synchronisierungstyp.

     ![Konfigurieren der neuen Zielseite in Experience Platform mit dem Synchronisierungstyp &quot;Select&quot; auf „Zielgruppensynchronisierung“](assets/aep-audience-sync.png){width="800" align="center"}

  1. Wählen Sie die Segmente aus, die an Adobe Campaign gesendet werden sollen.
  1. Konfigurieren Sie die Attribute, die Sie in die Zielgruppe exportieren möchten.
  1. Sobald der Ablauf konfiguriert wurde, stehen die ausgewählten Zielgruppen zur Aktivierung in Adobe Campaign zur Verfügung.

     ![Liste der Adobe Campaign-Konsole des AEP-Zielgruppenordners mit synchronisierten Segmenten und Zielgruppendetails](assets/aep-destination.png){width="800" align="center"}

  Detaillierte Informationen zum Konfigurieren des Ziels finden Sie in der [Dokumentation zur Adobe Campaign Managed Cloud Services-Verbindung](https://www.adobe.com/go/destinations-adobe-campaign-managed-cloud-services-en){target="_blank"}

* Verwenden Sie eine **Quellverbindung** von Adobe Campaign Managed Cloud Services, um die Versand- und Trackinglogs von Adobe Campaign an Adobe Experience Platform zu senden:

  Konfigurieren Sie eine neue Adobe Campaign Managed Cloud Services **Source-Verbindung**, um Campaign-Ereignisse in Adobe Experience Platform aufzunehmen. Geben Sie Details zur Campaign-Instanz und zu dem zu verwendenden Schema an, wählen Sie einen Datensatz aus, in den Daten aufgenommen werden sollen, und konfigurieren Sie die abzurufenden Felder. [Erfahren Sie, wie Sie eine Quellverbindung für Adobe Campaign Managed Cloud Services erstellen](https://www.adobe.com/go/sources-campaign-ui-en)

  ![Seite mit Dataset-Aktivitäten in Adobe Campaign-Trackinglogs mit aufgenommenen Datensätzen, Batches und Erfolgsstatus](assets/aep-logs.png){width="800" align="center"}

## Synchronisieren von Profilattributen zwischen Adobe Experience Platform und Adobe Campaign {#profile}

Durch die Verbindung von Adobe Campaign mit Adobe Experience Platform können Sie zusätzliche Profilattribute einbringen, die an ein Profil in Adobe Experience Platform gebunden sind, und einen Synchronisierungsprozess durchführen, sodass sie in der Adobe Campaign-Datenbank aktualisiert werden.

Nehmen wir beispielsweise an, Sie erfassen Opt-in- und Opt-out-Werte in Adobe Experience Platform. Mit dieser Verbindung können Sie diese Werte in Adobe Campaign übernehmen und einen Synchronisierungsprozess einrichten, damit sie regelmäßig aktualisiert werden.

>[!NOTE]
>
>Die Synchronisierung von Profilattributen ist für Profile verfügbar, die bereits in der Adobe Campaign-Datenbank vorhanden sind.

Die wichtigsten Schritte zum Synchronisieren von Adobe Experience Platform-Profilattributen mit Adobe Campaign sind:

1. Greifen Sie auf den Adobe Experience Platform-Zielkatalog zu und erstellen Sie eine neue **[!UICONTROL Adobe Campaign Managed Cloud Services]**-Verbindung.
1. Geben Sie Details zur zu verwendenden Campaign-Instanz an und wählen Sie **[!UICONTROL Profilsynchronisation (nur Aktualisieren)]** als Synchronisierungstyp.

   ![Konfigurieren der neuen Zielseite in Experience Platform mit dem Synchronisierungstyp &quot;Select&quot; auf „Profilsynchronisierung“ (nur Update)](assets/aep-profile-sync.png){width="800" align="center"}

1. Wählen Sie die Segmente aus, die auf die in der Adobe Campaign-Datenbank zu aktualisierenden Profile abzielen.
1. Konfigurieren Sie die Profilattribute, die Sie in Adobe Campaign aktualisieren möchten.
1. Sobald der Ablauf konfiguriert wurde, werden die ausgewählten Profilattribute mit Adobe Campaign synchronisiert und für alle Profile aktualisiert, die auf die im Ziel konfigurierten Segmente ausgerichtet sind.

Detaillierte Informationen zum Konfigurieren des Ziels finden Sie in der [Dokumentation zur Adobe Campaign Managed Cloud Services-Verbindung](https://www.adobe.com/go/destinations-adobe-campaign-managed-cloud-services-en){target="_blank"}