---
title: Konfigurieren von Push-Benachrichtigungen mit der Datenerfassung
description: Erste Schritte mit Push-Benachrichtigungen in Campaign
feature: Push
role: Developer
level: Intermediate
badge: label="Eingeschränkte Verfügbarkeit" type="Informative"
exl-id: 0f22b17c-ed01-4add-8300-8689b8a9f963
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1822'
ht-degree: 70%
---
# Überarbeitete Konfiguration für Push-Benachrichtigungen {#push-notifications-config}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine App-Oberfläche erstellen, Ihre Programmeinstellungen in Adobe Campaign konfigurieren und eine Mobile-Eigenschaft in der Datenerfassung konfigurieren, damit Sie Push-Benachrichtigungen mit dem Campaign v8.5-Service senden und eine höhere Skalierbarkeit und Zuverlässigkeit erwarten können.

>[!ENDSHADEBOX]

Campaign v8.5 führt unseren neuesten Push-Benachrichtigungsdienst ein. Dieser wird durch ein robustes Framework gestützt, das auf moderner Spitzentechnologie aufbaut. Dieser Dienst wurde entwickelt, um neue Ebenen der Skalierbarkeit zu erschließen und sicherzustellen, dass Ihre Benachrichtigungen eine größere Zielgruppe mit nahtloser Effizienz erreichen können. Mit unserer verbesserten Infrastruktur und optimierten Prozessen können Sie höhere Skalierbarkeit und Zuverlässigkeit erwarten, die es Ihnen ermöglicht, mit Ihren App-Nutzenden wie nie zuvor in Kontakt zu treten und Verbindungen herzustellen.

>[!AVAILABILITY]
>
> Diese Funktion steht nur neuen Kundinnen und Kunden ab Campaign v8.5 zur Verfügung und wird schrittweise für ausgewählte Kundinnen und Kunden eingeführt. Wenn Ihre Umgebung vor Juni 2023 bereitgestellt wurde, gilt diese Seite nicht für Sie und Sie müssen die [auf dieser Seite](push-settings.md) erläuterten Verfahren befolgen.

Führen Sie im Kontext dieser aktualisierten Implementierung die folgenden Schritte aus, um Push-Benachrichtigungen in Adobe Campaign zu senden:

1. [Erstellen einer App-Oberfläche in der Adobe Experience Platform-Datenerfassung](#create-app-surface)

1. [Konfigurieren der Anwendungseinstellungen in Adobe Campaign](#push-config-campaign)

1. [Erstellen und Konfigurieren einer Mobile-Eigenschaft in der Adobe Experience Platform-Datenerfassung](#create-mobile-property)

1. [Adobe Experience Platform Assurance-Erweiterung hinzufügen](https://developer.adobe.com/client-sdks/documentation/platform-assurance-sdk/){target="_blank"}(empfohlen)

1. [Hinzufügen von Campaign Classic zur App](#campaign-mobile-ap)

1. [Erstellen eines Versands sowohl für iOS als auch für Android](##push-create)

>[!NOTE]
>
> Legacy-FCM und APNS p12 werden von der Datenerfassung nicht unterstützt.

## Erstellen einer App-Oberfläche in der Adobe Experience Platform-Datenerfassung {#create-app-surface}

Sie müssen Ihre Push-Anmeldedaten für Apps in der [!DNL Adobe Experience Platform Data Collection] hinzufügen.

Die Registrierung der Push-Anmeldedaten für Apps ist erforderlich, damit Adobe Push-Benachrichtigungen in Ihrem Namen senden kann. Gehen Sie wie folgt vor:

1. Wählen Sie von der [!DNL Adobe Experience Platform Data Collection] aus die Registerkarte **[!UICONTROL App-Oberflächen]** im linken Panel.

1. Klicken Sie auf **[!UICONTROL App-Oberfläche erstellen]**, um eine neue Konfiguration zu erstellen.

   ![Liste der Programmoberflächen in der Datenerfassung mit hervorgehobener Schaltfläche „Programmoberfläche erstellen“](assets/push-config-1.png)

1. Geben Sie einen **[!UICONTROL Namen]** für die Konfiguration ein.

1. Wählen Sie in der Konfiguration von **[!UICONTROL Mobile Apps]** das Betriebssystem aus:

>[!BEGINTABS]

>[!TAB iOS]

![Programmoberfläche für Apple iOS erstellen: Programm-ID, Umschalter für Push-Anmeldeinformationen und Ablagebereich für p8-Schlüsseldateien](assets/push-config-2.png)

1. Geben Sie die **Paket-ID** der App in das Feld **[!UICONTROL App ID (iOS Bundle ID)]** ein.

   Die Paket-ID der App finden Sie auf der Registerkarte **Allgemein** des primären Ziels in **XCode** Ihres Apple-Entwicklerkontos.

1. Schalten Sie **[!UICONTROL Push-Anmeldedaten]** ein, um Ihre Anmeldedaten hinzuzufügen.

1. Ziehen Sie die .p8-Datei mit dem Apple-Authentifizierungsschlüssel für Push-Benachrichtigungen per Drag-und-Drop in den Arbeitsbereich.

   Dieser Schlüssel kann über die Seite **Zertifikate**, **Kennungen** und **Profile** Ihres Apple-Entwicklerkontos erworben werden.

1. Stellen Sie die **Schlüssel-ID** bereit. Dies ist eine 10-stellige Zeichenfolge, die bei der Erstellung des p8-Authentifizierungsschlüssels zugewiesen wurde.

   Sie finden sie auf der Registerkarte **Schlüssel** auf der Seite **Zertifikate**, **Kennungen** und **Profile** Ihres Apple-Entwicklerkontos.

1. Stellen Sie die **Team-ID** bereit. Dies ist ein Zeichenfolgenwert, der auf der Registerkarte **Mitgliedschaft** zu finden ist.

1. Klicken Sie auf **[!UICONTROL Speichern]**, um Ihre App-Konfiguration zu erstellen.

>[!TAB Android]

![Programmoberfläche für Android erstellen: App-ID (Android-Paketname), Push-Anmeldedaten-Schalter und JSON-Schlüssel-Ablagebereich](assets/push-config-3.png)

1. Stellen Sie die **[!UICONTROL App-ID (Android-Paketname)]** bereit. Normalerweise ist der Paketname die App-ID in Ihrer `build.gradle`-Datei.

1. Schalten Sie **[!UICONTROL Push-Anmeldedaten]** ein, um Ihre Anmeldedaten hinzuzufügen.

1. Ziehen Sie die FCM-Push-Anmeldedaten per Drag-und-Drop in den Arbeitsbereich. Weitere Informationen zum Abrufen der Push-Anmeldeinformationen finden Sie in der [Dokumentation zu Google](https://firebase.google.com/docs/admin/setup#initialize-sdk){target="_blank"}.

1. Klicken Sie auf **[!UICONTROL Speichern]**, um Ihre App-Konfiguration zu erstellen.

>[!ENDTABS]

## Konfigurieren der Anwendungseinstellungen in Adobe Campaign{#push-config-campaign}

### Erstellen eines Dienstes {#create-service}

Bevor Sie Push-Benachrichtigungen senden, müssen Sie Ihre Mobile App-Einstellungen für iOS und Android in Adobe Campaign definieren.

Push-Benachrichtigungen werden über einen dedizierten Dienst an die Benutzerinnen und Benutzer Ihrer App gesendet. Wenn Benutzerinnen und Benutzer Ihre Anwendung installieren, abonnieren sie diesen Dienst: Adobe Campaign greift auf diesen Dienst zurück, um nur die Abonnentinnen und Abonnenten Ihrer App anzusprechen. In diesem Dienst müssen Sie Ihre iOS- und Android-Apps hinzufügen, um etwas auf iOS- und Android-Geräten zu senden.

Gehen Sie wie folgt vor, um einen Dienst zum Senden von Push-Benachrichtigungen zu erstellen:

1. Navigieren Sie zu **[!UICONTROL Profile und Zielgruppen > Services und Abonnements]** und klicken Sie auf **[!UICONTROL Erstellen]**.

   ![Dialogfeld „Neuer Service“ mit Titel, internem Namen, Typ der Mobile App und Zielzuordnung für Abonnentenanwendungen](assets/push-config-4.png){width="800"}

1. Geben Sie einen **[!UICONTROL Titel]** und einen **[!UICONTROL internen Namen]** ein und wählen Sie den Typ **[!UICONTROL Mobile App]** aus.

   >[!NOTE]
   >
   >Das standardmäßige Zielgruppen-Mapping für **[!UICONTROL abonnierte Anwendungen (nms:appSubscriptionRcp)]** ist mit der Empfängertabelle verknüpft. Wenn Sie ein anderes Zielgruppen-Mapping verwenden möchten, müssen Sie ein neues Zielgruppen-Mapping erstellen und es im Feld **[!UICONTROL Zielgruppen-Mapping]** des Dienstes eingeben. Weitere Informationen zu Zielgruppen-Mappings finden Sie unter [Arbeiten mit Zielgruppen-Mappings](../audiences/target-mappings.md).

1. Klicken Sie dann auf das Symbol **[!UICONTROL Hinzufügen]** oben rechts, um die Mobile Apps zu definieren, die diesen Dienst verwenden.

   ![Dialogfeld „Dienst“ mit hervorgehobenem Symbol „Hinzufügen“, um die Mobile Apps zu definieren, die den Dienst verwenden](assets/push-config-5.png)

### Erstellen einer App {#create-sapp}

Nachdem Sie Ihren Dienst erstellt haben, müssen Sie jetzt die Apps definieren, die diesen Dienst verwenden werden.

>[!BEGINTABS]

>[!TAB iOS]

Gehen Sie wie folgt vor, um eine App für iOS-Geräte zu erstellen:

1. Klicken Sie in Ihrem Dienst auf **[!UICONTROL Hinzufügen]** und wählen Sie **[!UICONTROL iOS-Anwendung erstellen]**. Klicken Sie auf **[!UICONTROL Weiter]**.

   Assistent zum Erstellen von ![Mobile Apps mit ausgewählter Option &quot;iOS-App erstellen“](assets/push-config-6.png)

1. Wählen Sie im Fenster **[!UICONTROL Launch-App-Konfigurationsliste]** die zuvor in diesem Abschnitt erstellte App-Oberfläche aus. Klicken Sie auf **[!UICONTROL Weiter]**.

   ![Liste der Launch-App-Konfigurationen mit der auszuwählenden Oberfläche der Demo-App](assets/push-config-7.png)

1. (Optional) Sie können den Inhalt einer Push-Nachricht mit einigen **[!UICONTROL Anwendungsvariablen]** anreichern. Diese sind vollständig anpassbar und Teil der an das mobile Gerät gesendeten Nachrichten-Payload.

   Im folgenden Beispiel werden die Variablen **mediaURl** und **mediaExt** hinzugefügt, um Rich-Push-Benachrichtigungen zu erstellen. Danach wird der Anwendung das Bild bereitgestellt, das in der Benachrichtigung angezeigt werden soll.

   ![Allgemeine Parameter mit den Anwendungsvariablen „mediaURL“ und „mediaExt“ hinzugefügt](assets/push-config-8.png)

1. Navigieren Sie zur Registerkarte **[!UICONTROL Abonnementparameter]**, um die Zuordnung mit einer Erweiterung des Schemas **[!UICONTROL Abonnierte Anwendungen (nms:appsubscriptionRcp)]** zu definieren.

1. Navigieren Sie zur Registerkarte **[!UICONTROL Töne]**, um einen Ton festzulegen, der wiedergegeben werden soll. Klicken Sie auf **[!UICONTROL Hinzufügen]** und füllen Sie das Feld **[!UICONTROL Interner Name]** aus, das den Namen der in die Anwendung eingebetteten Datei oder den Namen des Systemtons enthalten muss.

1. Klicken Sie auf **[!UICONTROL Weiter]**, um mit dem Konfigurieren der Entwicklungsanwendung zu beginnen.

1. Der **[!UICONTROL Integrationsschlüssel]** ist für jede Anwendung spezifisch. Er verknüpft die App mit Adobe Campaign und wird bei der Konfiguration der Campaign-Erweiterung verwendet.

   Stellen Sie sicher, dass in Adobe Campaign und im Appcode über das SDK derselbe **[!UICONTROL Integrationsschlüssel]** definiert ist

   Weitere Informationen finden Sie in der [Developer-Dokumentation](https://developer.adobe.com/client-sdks/documentation/adobe-campaign-classic/#configuration-keys){target="_blank"}.


   >[!NOTE]
   >
   > Der **[!UICONTROL Integrationsschlüssel]** kann mit einem Zeichenfolgenwert vollständig angepasst werden, muss jedoch mit dem im SDK angegebenen Schlüssel identisch sein.
   >
   > Sie können nicht dasselbe Zertifikat sowohl für die Entwicklungsversion (Sandbox) als auch für die Produktionsversion der Anwendung verwenden.

   ![Anwendungsschritt „Entwicklung“ mit den Feldern „Integrationsschlüssel“ und „Anwendungssymbol“ für iOS](assets/push-config-9.png)

1. Select verwendet das Symbol aus dem Feld **[!UICONTROL Anwendungssymbol]**, um die Mobile App in Ihrem Dienst zu personalisieren.

1. Nun können Sie die Produktions-App konfigurieren, indem Sie auf **[!UICONTROL Weiter]** klicken und nach dem gleichen Verfahren wie oben beschrieben vorgehen. Sie können nicht denselben **[!UICONTROL Integrationsschlüssel]** sowohl für die Entwicklungsversion (Sandbox) als auch für die Produktionsversion der App verwenden.

1. Klicken Sie auf **[!UICONTROL Beenden]**.

Ihre iOS-Anwendung kann jetzt in Campaign verwendet werden.

>[!TAB Android]

Gehen Sie wie folgt vor, um eine App für Android-Geräte zu erstellen:

1. Klicken Sie in Ihrem Dienst auf **[!UICONTROL Hinzufügen]** und wählen Sie **[!UICONTROL Android-Anwendung erstellen]**. Klicken Sie auf **[!UICONTROL Weiter]**.

   Assistent zum Erstellen von ![Mobile Apps mit ausgewählter Option &quot;Android-App erstellen“](assets/push-config-10.png)

1. Wählen Sie im Fenster **[!UICONTROL Launch-App-Konfigurationsliste]** die in diesem Abschnitt erstellte App-Oberfläche aus und klicken Sie auf **[!UICONTROL Weiter]**.

   ![Liste der Launch-App-Konfigurationen mit der Oberfläche der Demo-App für das Android-Programm](assets/push-config-11.png)

1. Der Integrationsschlüssel ist für jede Anwendung spezifisch. Er verknüpft die App mit Adobe Campaign und wird bei der Konfiguration der Campaign-Erweiterung verwendet.

   Stellen Sie sicher, dass in Adobe Campaign und im Appcode über das SDK derselbe **[!UICONTROL Integrationsschlüssel]** definiert ist

   Weitere Informationen finden Sie in der [Developer-Dokumentation](https://developer.adobe.com/client-sdks/documentation/adobe-campaign-classic/#configuration-keys){target="_blank"}.

   >[!NOTE]
   >
   > Der **[!UICONTROL Integrationsschlüssel]** kann mit einem Zeichenfolgenwert vollständig angepasst werden, muss jedoch mit dem im SDK angegebenen Schlüssel identisch sein.

   ![Allgemeine Parameter für Android mit Integrationsschlüssel, Anwendungssymbol und Anwendungsvariablen](assets/push-config-12.png)

1. Wählen Sie im Feld **[!UICONTROL Anwendungssymbol]** das Symbol aus, um die Mobile App in Ihrem Dienst zu personalisieren.

1. Bei Bedarf können Sie die Inhalte von Push-Nachrichten mit bestimmten **[!UICONTROL Anwendungsvariablen]** anreichern. Diese sind vollständig anpassbar und Teil der an das mobile Gerät gesendeten Nachrichten-Payload.

1. Navigieren Sie zur Registerkarte **[!UICONTROL Abonnementparameter]**, um die Zuordnung mit einer Erweiterung des Schemas **[!UICONTROL Abonnierte Anwendungen (nms:appsubscriptionRcp)]** zu definieren.

1. Klicken Sie auf **[!UICONTROL Beenden]** und danach auf **[!UICONTROL Speichern]**.

Ihre Android-Anwendung kann jetzt in Campaign verwendet werden.

>[!ENDTABS]

Im Folgenden finden Sie die FCM-Payload-Namen, mit denen Sie Ihre Push-Benachrichtigung weiter personalisieren können:

| Nachrichtentyp | Konfigurierbares Nachrichtenelement (FCM-Payload-Name) | Konfigurierbare Optionen (Name der FCM-Payload) |
|:-:|:-:|:-:|
| Datennachricht | K. A. | validate_only |
| Benachrichtigungsinhalt | title, body, android_channel_id, icon, sound, tag, color, click_action, image, ticker, sticky, visibility, notification_priority, notification_count <br> | validate_only |

## Einrichten einer Mobile-Eigenschaft in der Adobe Experience Platform-Datenerfassung {#create-mobile-property}

1. Rufen Sie auf der Homepage der Datenerfassung das Menü „Tags“ auf.

1. Klicken Sie auf **[!UICONTROL Neue Eigenschaft]**.

   ![Liste der Tag-Eigenschaften in der Datenerfassung mit hervorgehobener Schaltfläche „Neue Eigenschaft“](assets/push-config-13.png)

1. Geben Sie einen Namen für die Eigenschaft ein und wählen Sie **[!UICONTROL Mobile]** als Plattform.

   ![Erstellen Sie ein Eigenschaftsformular mit einem eingegebenen Namen und der ausgewählten mobilen Plattform](assets/push-config-14.png)

1. Klicken Sie auf **[!UICONTROL Speichern]**, um die Mobile-Eigenschaft zu erstellen.

1. Greifen Sie auf Ihre neu erstellte Mobile-Eigenschaft zu.

1. Rufen Sie über das Dashboard Ihrer Mobile-Eigenschaften erst das Menü **[!UICONTROL Erweiterungen]** und dann die Registerkarte **[!UICONTROL Katalog]** auf.

   ![Seite mit mobilen Eigenschaftenerweiterungen, auf der die Registerkarte „Katalog“ hervorgehoben ist](assets/push-config-15.png)

1. Installieren Sie die **[!DNL Adobe Campaign Classic]**-Erweiterung. [Weitere Informationen zur Campaign-Erweiterung](https://developer.adobe.com/client-sdks/documentation/adobe-campaign-classic/#configure-campaign-classic-extension)

   ![Erweiterungskatalog mit hervorgehobener Schaltfläche „Installieren“ in der Adobe Campaign Classic-Erweiterung](assets/push-config-16.png)

1. Füllen Sie Ihre Instanzdetails aus:

   * Die URLs für den **[!UICONTROL Registrierungs-Endpunkt]** oder **[!UICONTROL Tracking-Endpunkt]** finden Sie im Abschnitt **[!UICONTROL Tools]** > **[!UICONTROL Erweitert]** > **[!UICONTROL Bereitstellungsassistent]** in Campaign.
   * **[!UICONTROL Integrationsschlüssel]** finden Sie in der App, die in [diesem Abschnitt](#create-app) konfiguriert ist.

   ![Seite „Erweiterung installieren“ mit Registrierungs- und Tracking-Endpunkten und iOS- und Android-Integrationsschlüsseln](assets/push-config-17.png)

1. Klicken Sie auf **[!UICONTROL Speichern]**.

1. Sie müssen die Konfiguration jetzt über das Menü **[!UICONTROL Veröffentlichungsfluss]** veröffentlichen. [Weitere Informationen](https://developer.adobe.com/client-sdks/documentation/getting-started/create-a-mobile-property/#publish-the-configuration)

Ihre Mobile-Eigenschaft wird jetzt automatisch mit dem technischen Workflow **[!UICONTROL Adobe Experience Platform-Datenerfassung]** synchronisiert. [Weitere Informationen](../../automation/workflow/technical-workflows.md#list-technical-workflows)

## Hinzufügen von Campaign Classic zur App {#campaign-mobile-app}

Die Adobe Experience Platform Mobile SDK unterstützt [!DNL Adobe CX Enterprise]-Lösungen und -Services in Ihren Mobile Apps. Die SDK-Konfiguration wird über die Datenerfassungs-Benutzeroberfläche verwaltet, um eine flexible Konfiguration und erweiterbare, regelbasierte Integrationen zu ermöglichen.

[Weitere Informationen finden Sie in der Dokumentation zu Adobe Developer](https://developer.adobe.com/client-sdks/documentation/adobe-campaign-classic/#add-campaign-classic-to-your-app){target="_blank"}.

## Erstellen der ersten Push-Benachrichtigung{#push-create}

Nachdem Sie Ihre App in der Datenerfassung erfolgreich konfiguriert haben, können Sie jetzt Push-Benachrichtigungen in Adobe Campaign erstellen und senden.

Unter [Erste Push-Benachrichtigung erstellen](push.md#push-create) finden Sie die detaillierten Elemente, die für den Versand von iOS- und Android-Benachrichtigungen spezifisch sind.
