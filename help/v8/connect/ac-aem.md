---
title: Arbeiten mit Campaign und Adobe Experience Manager
description: Erfahren Sie, wie Sie Campaign und Adobe Experience Manager gemeinsam verwenden können
feature: Experience Manager Integration
role: Admin, User
level: Beginner
exl-id: e83893f7-a8be-48a3-a7a6-aced7b4d4f69
TQID: 'https://experienceleague.adobe.com/LM635Kjl7bucy1SMcEPuhCElUI7MNrO4B3fwo9fpyFQ'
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
subfeature_v2:
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1097'
ht-degree: 65%
---
# Arbeiten mit Campaign und Adobe Experience Manager {#ac-aem}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Adobe Experience Manager as a Cloud Service verbinden, E-Mail-Inhalte importieren und Assets importieren, damit Sie den Inhalt Ihrer E-Mail-Sendungen direkt in Adobe Experience Manager verwalten können.

>[!ENDSHADEBOX]

Die Integration von Adobe Campaign und Adobe Experience Manager ermöglicht es Ihnen, den Inhalt von E-Mail-Sendungen sowie von Formularen direkt in Adobe Experience Manager zu verwalten.

## Verwenden von Adobe Experience Manager as a Cloud Service mit der Campaign Web-Benutzeroberfläche {#aem-cs-web-ui}

Über die Web-Benutzeroberfläche von Campaign können Sie Ihre Adobe Experience Manager as a Cloud Service-Umgebung verbinden, um Ihre Inhalte zu zentralisieren. Eine zentrale Datenquelle für Assets und Vorlagen sorgt für konsistente E-Mails über alle Kanäle hinweg und vermeidet die Duplizierung von Inhalten zwischen den beiden Lösungen.

* **Assets**: Verwalten Sie Ihre Assets in Adobe Experience Manager Assets und verwenden Sie sie direkt in Ihrem E-Mail-Inhalt wieder. [Weitere Informationen](https://experienceleague.adobe.com/de/docs/campaign-web/v8/integrations/aem-assets){target="_blank"}
* **Vorlagen**: Erstellen und genehmigen Sie E-Mail-Vorlagen in Adobe Experience Manager as a Cloud Service und verwenden Sie sie dann als Inhaltsvorlagen in Ihren Sendungen. [Weitere Informationen](https://experienceleague.adobe.com/de/docs/campaign-web/v8/integrations/aem-content){target="_blank"}

Die Verbindung beruht auf einem externen **[!UICONTROL AEM]**-Konto, das in der Client-Konsole konfiguriert ist. Siehe [Externe Konten](../config/external-accounts.md).

## Verwenden von Adobe Experience Manager mit der Client-Konsole {#aem-console}

In den folgenden Abschnitten wird die Integration in der Campaign-Client-Konsole beschrieben.

[Weitere Informationen zu Adobe Experience Manager finden Sie in diesem Dokument](https://experienceleague.adobe.com/docs/experience-manager-65/administering/integration/campaignonpremise.html?lang=de#aem-and-adobe-campaign-integration-workflow){target="_blank"}.


>[!NOTE]
>
>Als Benutzerin bzw. Benutzer von Managed Cloud Services [kontaktieren Sie Adobe](../start/campaign-faq-comprehensive.md#support), um Adobe Experience Manager mit Campaign zu integrieren.

## Importieren von Inhalten aus Adobe Experience Manager {#integrating-with-aem}

Mit dieser Integration kann beispielsweise ein Newsletter in Adobe Experience Manager erstellt werden, der danach in Adobe Campaign als Teil einer E-Mail-Kampagne verwendet wird.

**In Adobe Experience Manager:**

1. Navigieren Sie zu Ihrer [!DNL Adobe Experience Manager]-Autoreninstanz und klicken Sie oben links auf der Seite auf „Adobe Experience“. Wählen Sie **[!UICONTROL Sites]** im Menü.

   ![Adobe Experience Manager-Navigationsmenü mit hervorgehobener Sites-Option](assets/aem_authoring_1.png)

1. Navigieren Sie zu **[!UICONTROL Kampagnen > Name Ihres Unternehmens (hier we.Shopping) > Hauptbereich > E-Mail]**.

1. Klicken Sie auf **[!UICONTROL Erstellen]** und wählen Sie **[!UICONTROL Seite]** im Dropdown-Menü aus.

   ![AEM Sites-E-Mail-Ordner mit geöffnetem Menü „Erstellen“ und ausgewählter Seite](assets/aem_authoring_2.png)

1. Wählen Sie die Vorlage **[!UICONTROL Adobe Campaign-E-Mail]** aus und benennen Sie Ihren Newsletter.

1. Öffnen Sie nach der Erstellung Ihrer Seite das Menü **[!UICONTROL Seiteninformationen]** und klicken Sie auf **[!UICONTROL Eigenschaften öffnen]**.

   ![Newsletter-Seiteneditor mit hervorgehobenem Menü „Seiteninformationen“ und hervorgehobener Option „Eigenschaften öffnen“](assets/aem_authoring_3.png)

1. Passen Sie den E-Mail-Inhalt an, indem Sie Komponenten hinzufügen, z. B. Personalisierungsfelder aus Adobe Campaign. Weitere Informationen hierzu finden Sie in der [Dokumentation zu Adobe Experience Manager](https://experienceleague.adobe.com/docs/experience-manager-65/content/sites/authoring/aem-adobe-campaign/campaign.html?lang=de#editing-email-content){target="_blank"}.

1. Wenn Ihre E-Mail fertig ist, navigieren Sie zum Menü **[!UICONTROL Seiteninformationen]** und klicken Sie auf **[!UICONTROL Workflow starten]**.

   ![Newsletter-Seiteneditor mit hervorgehobenem Menü „Seiteninformationen“, das „Öffnen“ und „Workflow starten“ enthält](assets/aem_authoring_4.png)

1. Wählen Sie in der ersten Dropdown-Liste als Workflow-Modell **[!UICONTROL Adobe Campaign genehmigen]** aus und klicken Sie auf **[!UICONTROL Workflow starten]**.

   ![Workflow-Dialogfeld starten, bei dem „Für Adobe Campaign genehmigen“ als Workflow-Modell ausgewählt ist](assets/aem_authoring_5.png)

1. Oben auf Ihrer Seite erscheint ein Haftungsausschluss mit folgendem Inhalt: `This page is subject to the workflow Approve for Adobe Campaign`. Klicken Sie neben dem Haftungsausschluss auf **[!UICONTROL Fertig]**, um die Überprüfung zu bestätigen, und klicken Sie dann auf **[!UICONTROL Ok]**.

1. Klicken Sie erneut auf **[!UICONTROL Fertig]** und wählen Sie danach **[!UICONTROL Newsletter-Genehmigung]** in der Dropdown-Liste **[!UICONTROL Nächster Schritt]**.

   ![Dialogfeld „Arbeitselement abschließen“ mit ausgewählter Newsletter-Genehmigung in der Liste Nächster Schritt und Schaltfläche „OK“](assets/aem_authoring_6.png)

Ihr Newsletter ist jetzt fertig und in Adobe Campaign synchronisiert.

**In Adobe Campaign:**

1. Wählen Sie im Tab **[!UICONTROL Kampagnen]** die Option **[!UICONTROL Sendungen]** und danach die Schaltfläche **[!UICONTROL Erstellen]** aus.

1. Wählen Sie die Vorlage **[!UICONTROL E-Mail-Versand mit AEM-Inhalt (mailAEMContent)]** aus dem Dropdown-Menü **[!UICONTROL Versandvorlagen]**.

   ![Liste der Kampagnenversandvorlagen mit ausgewähltem E-Mail-Versand mit AEM-Inhalt (mailAEMContent)](assets/aem_authoring_7.png)

1. Fügen Sie zu Ihrem Versand einen **[!UICONTROL Titel]** hinzu und wählen Sie dann **[!UICONTROL Fortfahren]** aus.

1. Klicken Sie auf **[!UICONTROL Synchronisieren]**, um auf Ihre AEM-Sendungen zuzugreifen.

   Wenn die Schaltfläche in der Benutzeroberfläche nicht sichtbar ist, navigieren Sie zur Schaltfläche **[!UICONTROL Eigenschaften]** und greifen Sie darüber auf die Registerkarte **[!UICONTROL Erweitert]** zu. Stellen Sie sicher, dass das Feld **[!UICONTROL Inhaltsbearbeitungsmodus]** auf **[!UICONTROL AEM]** eingestellt ist, und geben Sie Ihre AEM-Instanzdetails in das Feld **[!UICONTROL AEM Konto]** ein.

   ![Symbolleiste des E-Mail-Versands in Campaign mit hervorgehobener Schaltfläche „Synchronisieren“](assets/aem_authoring_8.png)

1. Wählen Sie den zuvor in [!DNL Adobe Experience Manager] erstellten Versand aus und bestätigen Sie durch Klicken auf **[!UICONTROL OK]**.

   ![Mit AEM-Inhaltsdialogfeld synchronisieren, in dem die genehmigten AEM-E-Mails mit der ausgewählten Newsletter-Zeile aufgelistet sind](assets/aem_authoring_11.png)

1. Stellen Sie sicher, dass Sie immer dann auf die Schaltfläche **[!UICONTROL Inhalt aktualisieren]** klicken, wenn Änderungen an Ihrem AEM-Versand vorgenommen werden.

   ![Synchronisierter E-Mail-Versand mit hervorgehobener Schaltfläche „Inhalt aktualisieren“ und der Schaltfläche „Synchronisierung aufheben“](assets/aem_authoring_12.png)

1. Um die Verknüpfung zwischen Experience Manager und Campaign zu entfernen, klicken Sie auf **[!UICONTROL Synchronisierung aufheben]**.

Ihre E-Mail kann jetzt an Ihre Audience gesendet werden.

## Importieren von Assets aus der Adobe Experience Manager Assets-Bibliothek {#assets-library}

Sie können Assets auch direkt aus Ihrer [!DNL Adobe Experience Manager Assets Library] einfügen, während Sie eine E-Mail oder Landingpage in Adobe Campaign bearbeiten. Diese Funktion wird in der [Dokumentation zu Adobe Experience Manager Assets](https://experienceleague.adobe.com/docs/experience-manager-65/content/assets/managing/manage-assets.html?lang=de){target="_blank"} näher beschrieben.

**In Adobe Experience Manager:**

1. Navigieren Sie zu Ihrer [!DNL Adobe Experience Manager]-Autoreninstanz und klicken Sie oben links auf der Seite auf „Adobe Experience“. Wählen Sie im Menü **[!UICONTROL Assets]** `>` **[!UICONTROL Dateien]**.

   ![AEM Assets-Navigationsmenü mit hervorgehobener Dateioption](assets/aem_assets_1.png)

1. Klicken Sie auf **Erstellen** und dann auf **Dateien**, um das Asset in Ihre **Adobe Experience Manager Assets-Bibliothek** zu importieren. Weitere Informationen hierzu finden Sie in der [Dokumentation zu Adobe Experience Manager](https://experienceleague.adobe.com/docs/experience-manager-65/content/assets/managing/manage-assets.html?lang=de#uploading-assets){target="_blank"}.

   ![Ansicht &quot;AEM Assets-Dateien“ mit geöffnetem Menü „Erstellen“ und ausgewählten Dateien zum Hochladen eines Assets](assets/aem_assets_2.png)

1. Benennen Sie Ihr Asset bei Bedarf um und klicken Sie auf **Hochladen**.

Ihr Asset wurde jetzt in Ihre **Adobe Experience Manager Assets-Bibliothek** hochgeladen.

**In Adobe Campaign:**

1. Um einen neuen Versand zu erstellen, gehen Sie in Adobe Campaign zur Registerkarte **Kampagnen**, klicken Sie auf **Sendungen** und anschließend oberhalb der Liste der vorhandenen Sendungen auf die Schaltfläche **Erstellen**.

   ![Liste der Kampagnensendungen auf der Registerkarte „Kampagnen“ mit hervorgehobener Schaltfläche „Erstellen“](assets/aem_assets_3.png)

1. Wählen Sie eine **Versandvorlage** aus und benennen Sie Ihren Versand.

1. Definieren und personalisieren Sie den Nachrichteninhalt. [Weitere Informationen](../send/email.md)

1. Navigieren Sie zum Verwenden Ihrer **Adobe Experience Manager Assets-Bibliothek** zu den **[!UICONTROL Eigenschaften]** Ihres AEM-Versands und öffnen Sie die Registerkarte **[!UICONTROL Erweitert]**.

   Wählen Sie Ihr **AEM-Konto** und aktivieren Sie die Option **[!UICONTROL obige AEM-Instanz als freigegebene Asset-Bibliothek verwenden]**.

   ![Registerkarte „Erweitert“ der Versandeigenschaften, auf der das AEM-Konto und die Option „Freigegebene Asset-Bibliothek“ aktiviert sind](assets/aem_authoring_9.png)

1. Navigieren Sie über das **Bild**-Symbol zum Menü **[!UICONTROL Ein freigegebenes Asset auswählen]**.

   ![Bildmenü des Kampagnen-E-Mail-Editors mit hervorgehobenem Select-Asset für freigegebene Assets](assets/aem_assets_4.png)

1. Wählen Sie im Auswahlfenster ein Bild aus Ihrer **Adobe Experience Manager Assets-Bibliothek** und klicken Sie auf **Auswählen**.

   ![Fenster für freigegebene Select-Assets mit AEM Assets-Bibliotheksdateien und ausgewähltem jogging-newsletter.jpg](assets/aem_assets_5.png)

Ihr Asset wird jetzt in Ihren E-Mail-Versand hochgeladen. Jetzt können Sie die Zielgruppe festlegen, den Versand bestätigen und mit dem Senden fortfahren.
