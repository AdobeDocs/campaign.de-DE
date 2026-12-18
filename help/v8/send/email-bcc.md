---
title: Senden einer Kopie Ihrer Nachrichten an eine BCC-Adresse
description: Erfahren Sie mehr über die Aktivierung von BCC für E-Mails in Adobe Campaign
feature: Email
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 35702b81-1984-4a62-8f00-c2bc32ab2b42
TQID: 'https://experienceleague.adobe.com/gBiPYIxSPqG0ks8b680AjfJK4eY1uCovk61e3ORbKug'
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
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '438'
ht-degree: 71%
---
# Senden einer Kopie Ihrer Nachrichten an eine BCC-Adresse {#bcc}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie E-Mail-BCC für eine Versandvorlage aktivieren und den Leitplanken folgen, damit Sie eine Kopie der gesendeten E-Mails in einer BCC-Adresse speichern können, wo ein externes System sie verarbeiten und archivieren kann.

>[!ENDSHADEBOX]

<!--
>[!NOTE]
>
>This capability is available starting Campaign v8.3. To check your version, refer to [this section](../start/compatibility-matrix.md#how-to-check-your-campaign-version-and-buildversion)
-->

## Über BCC für E-Mails {#gs-bcc}

Sie können Adobe Campaign so konfigurieren, dass eine Kopie der von der Plattform gesendeten E-Mails beibehalten wird. Mit dieser Option können Sie Nachrichten an eine dedizierte BCC-E-Mail-Adresse (Blind Carbon Copy) senden, von der aus sie mithilfe eines externen Systems verarbeitet und archiviert werden können.

>[!CAUTION]
>
>Aus Datenschutzgründen müssen BCC-E-Mails von einem Archivierungssystem bearbeitet werden, in dem personenbezogene Daten (PII, Personally Identifiable Information) sicher aufbewahrt werden.

Adobe Campaign selbst ermöglicht keine Verwaltung von archivierten Dateien. Die .eml-Dateien, die den gesendeten E-Mails entsprechen, können dann auf einen Remote-Server wie z. B. einen SMTP-E-Mail-Server übertragen werden.

Das Archivierungsziel ist die von Ihnen ausgewählte BCC-E-Mail-Adresse, die für die Empfängerinnen und Empfänger des Versands unsichtbar bleibt. Nachdem die BCC-E-Mail-Adresse definiert wurde, müssen Sie die entsprechende Option auf der Ebene der [Versandvorlage](create-templates.md) aktivieren.

>[!NOTE]
>
>Wenn Sie Managed Cloud Services verwenden, [wenden Sie sich an Adobe](../start/campaign-faq-comprehensive.md#support){target="_blank"}, um die für die Archivierung zu verwendende BCC-E-Mail-Adresse mitzuteilen.

## Aktivieren von BCC für E-Mails {#enable-bcc}

Gehen Sie wie folgt vor, um BCC für eine bestimmte [Versandvorlage](create-templates.md) zu aktivieren:

1. Navigieren Sie im Campaign-Explorer zum Ordner „Versandvorlagen“. Standardmäßig werden Versandvorlagen im Ordner **[!UICONTROL Ressourcen]** > **[!UICONTROL Vorlagen]** > **[!UICONTROL Versandvorlagen]** gespeichert.
1. Bearbeiten Sie die Versandvorlage, um sie mit BCC zu aktualisieren.
1. Wählen Sie die **[!UICONTROL Eigenschaften]**-Schaltfläche aus.
1. Überprüfen Sie auf der Registerkarte **[!UICONTROL Versand]** die Option **[!UICONTROL E-Mail-BCC mit erweitertem MTA]**.

   ![Versandeigenschaften auf der Registerkarte „Versand“ mit hervorgehobener Option „E-Mail-BCC mit erweitertem Momentum“](assets/email-bcc.png)

1. Klicken Sie zum Bestätigen auf **[!UICONTROL OK]**.

Eine Kopie aller gesendeten Nachrichten wird für jeden Versand, der auf dieser Vorlage basiert, an die für Ihre Plattform konfigurierte E-Mail-BCC-Adresse gesendet.

## Leitlinien und Empfehlungen {#recommendations-bcc}

Bei der Verwendung von E-Mail-BCC mit Adobe Campaign gelten die folgenden Leitlinien und Empfehlungen:

* Sie können nur eine einzige BCC-E-Mail-Adresse verwenden.

* Stellen Sie sicher, dass die BCC-Adresse über genügend Aufnahmekapazität verfügt, um alle gesendeten E-Mails zu archivieren.

* E-Mail-BCC <!--with Enhanced MTA--> sendet die Nachrichten an die BCC-E-Mail-Adresse, bevor sie an die Empfänger gesendet werden. Dies kann dazu führen, dass BCC-Nachrichten gesendet werden, auch wenn die Original-Sendungen möglicherweise einen Bounce erzeugt haben. Weitere Informationen zu Bounces finden Sie unter [Fehlgeschlagene Sendungen](delivery-failures.md).

* E-Mails, die an eine BCC-Adresse gesendet werden, sollten nicht geöffnet und angeklickt werden, da diese Aktivitäten in den **[!UICONTROL Gesamtöffnungen]** berücksichtigt werden. **[!UICONTROL Klicks]** aus der Versandanalyse können zu falschen Berechnungen führen.

<!--Only successfully sent emails are taken in account, bounces are not.-->
