---
title: SMS in einer Mid-Sourcing-Infrastruktur
description: Erfahren Sie, wie Sie einen SMS-Versand in einer Mid-Sourcing-Infrastruktur konfigurieren.
feature: SMS
role: User
level: Beginner, Intermediate
exl-id: b5eb9eaa-0ca8-478c-9ed5-e5006e9b5609
TQID: 'https://experienceleague.adobe.com/JMj3tFG6i-bWXlEGyvFzlNpAj4fZoqZC4mdej5N3Qcw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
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
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '873'
ht-degree: 68%
---
# SMS in einer Mid-Sourcing-Infrastruktur {#sms-mid}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie den SMS-Benutzer, das externe SMS-Konto und das externe SMPP-Konto erstellen und eine Versandvorlage konfigurieren, die auf das externe Konto verweist, um den Versandprozess in einer Mid-Sourcing-Infrastruktur zu optimieren.

>[!ENDSHADEBOX]

Für SMS-Sendungen mit einer Mid-Sourcing-Infrastruktur ist Folgendes erforderlich:

1. Eine SMS-Benutzerin oder ein SMS-Benutzer auf dem Mid-Server. [Hier erfahren Sie, wie Sie sie oder ihn erstellen.](#sms-operator-mid)
1. Ein externes SMS-Konto auf dem Marketing-Server, das die zuvor erstelle Benutzerin bzw. den zuvor erstellten Benutzer verwendet. [Hier erfahren Sie, wie Sie es erstellen.](#sms-external-account)
1. Ein externes SMPP-Konto auf dem Mid-Server, das den Kanal und den Mid-Sourcing-Versandmodus angibt. [Hier erfahren Sie, wie Sie es erstellen.](#smpp-external-account-mid)
1. Eine Versandvorlage, die auf das externe Konto verweist, um den Versandprozess zu optimieren. [Hier erfahren Sie, wie Sie sie erstellen.](#sms-delivery-template)

## Erstellen der SMS-Benutzerin oder des SMS-Benutzers auf dem Mid-Server {#sms-operator-mid}

Sie müssen zunächst eine SMS-Benutzerin oder einen SMS-Benutzer auf dem Mid-Server erstellen, die bzw. der vom externen SMS-Konto auf dem Marketing-Server verwendet wird.

Gehen Sie wie folgt vor, um Ihren SMS-Benutzer zu erstellen:

1. Klicken Sie unter **[!UICONTROL Administration]** > **[!UICONTROL Zugriffsverwaltung]** > **[!UICONTROL Benutzer]** auf **[!UICONTROL Neu]** und füllen Sie das Formular im neu geöffneten Fenster aus.

   * **[!UICONTROL Name (Login)]** und **[!UICONTROL Titel]** sind obligatorisch.
   * Passwort ist nicht obligatorisch, wird aber aus Sicherheitsgründen dringend empfohlen.

   Beachten Sie, dass „Name (Login)“ später verwendet wird, um Ihr externes SMPP-Konto auf dem Mid-Server zu benennen.

   ![Neues SMS-Benutzerformular auf dem Mid-Server mit Name (Anmeldung), Kennwort und Titel und der Schaltfläche „Hinzufügen“ für Berechtigungen](assets/smsoperator_mid.png){zoomable="yes"}

1. Klicken Sie im Teil **[!UICONTROL Gruppen und spezifische Berechtigungen]** auf die Schaltfläche **[!UICONTROL Hinzufügen]**.
Wählen Sie im sich öffnenden neuen Fenster in der Liste **[!UICONTROL Ordner]** die Option **[!UICONTROL Spezifische Berechtigungen]** und dann in der rechten Liste **[!UICONTROL ADMINISTRATION]** aus.

1. Klicken Sie auf die Schaltfläche **[!UICONTROL OK]**.

   ![Dialogfeld „Gruppen oder spezifische Berechtigungen hinzufügen“ mit ausgewählter Berechtigung „ADMINISTRATION“](assets/smsoperator_rights.png){zoomable="yes"}

1. Klicken Sie auf die Schaltfläche **[!UICONTROL Speichern]**, um die Erstellung der SMS-Benutzerin bzw. des SMS-Benutzers abzuschließen.

   ![SMS-Benutzerformular mit ADMINISTRATORRECHT hinzugefügt und hervorgehobener Schaltfläche „Speichern“](assets/smsoperator_save.png){zoomable="yes"}

Sie können sie bzw. ihn jetzt in der Benutzerliste sehen.

![Benutzerliste mit dem neuen Mid-SMS-Benutzer (smsOperator)](assets/smsoperator_list.png){zoomable="yes"}

## Erstellen eines externen SMS-Kontos auf dem Marketing-Server {#sms-external-account}

In einer Mid-Sourcing-Infrastruktur müssen Sie wie unten beschrieben ein externes SMS-Konto auf dem Marketing-Server erstellen

>[!IMPORTANT]
>
>Die Verwendung desselben Kontos und Kennworts für mehrere externe SMS-Konten kann zu Konflikten und Überschneidungen zwischen den Konten führen. Weitere Informationen finden Sie auf der [Seite „SMS-Fehlerbehebung“](smpp-connection.md#sms-troubleshooting).

1. Klicken Sie unter **[!UICONTROL Administration]** > **[!UICONTROL Plattform]** > **[!UICONTROL Externe Konten]** auf das Symbol **[!UICONTROL Neu]**.

   ![Liste der externen Konten in Administration > Plattform mit hervorgehobenem Symbol „Neu“](assets/sms_extaccount.png){zoomable="yes"}

1. Legen Sie den **[!UICONTROL Titel]** und den **[!UICONTROL internen Namen]** Ihres externen Kontos fest. Definieren Sie den Kontotyp als **[!UICONTROL Routing]**, aktivieren Sie das Feld **[!UICONTROL Aktiviert]** und wählen Sie **[!UICONTROL Mobiltelefon (SMS)]** als Kanal sowie **[!UICONTROL Mid-Sourcing]** als Versandmodus aus.

   ![Registerkarte „Allgemein“ des externen Kontos: Routing-Typ, Aktiviert, Mobile-Kanal (SMS) und Mid-Sourcing-Versandmodus](assets/mid_smsextaccount.png){zoomable="yes"}

1. Füllen Sie auf der Registerkarte **[!UICONTROL Mid-Sourcing]** das Formular mit der URL des Mid-Sourcing-Servers und der bzw. dem zuvor auf dem Mid-Sourcing-Server erstellten SMS-Benutzerin bzw. SMS-Benutzer aus.

   Bestätigen Sie die Verbindung, indem Sie auf die Schaltfläche **[!UICONTROL Verbindung testen]** klicken.

   ![Registerkarte „Mid-Sourcing“ mit Server-URL, SMS-Benutzerkonto, Passwort und Schaltfläche „Verbindung testen“](assets/midtab_smsextaccount.png){zoomable="yes"}

1. Klicken Sie auf **[!UICONTROL Speichern]**.

## Erstellen eines externen SMPP-Kontos auf dem Mid-Server {#smpp-external-account-mid}

>[!IMPORTANT]
>
>Die Verwendung desselben Kontos und Kennworts für mehrere externe SMS-Konten kann zu Konflikten und Überschneidungen zwischen den Konten führen. Siehe die [Seite zur SMS-Fehlerbehebung](smpp-connection.md#sms-troubleshooting).

Das Ziel besteht nun darin, Ihr externes SMPP-Konto auf dem Mid-Server einzurichten.

Gehen Sie dazu wie folgt vor:

1. Klicken Sie auf dem Mid-Server unter **[!UICONTROL Administration]** > **[!UICONTROL Plattform]** > **[!UICONTROL Externe Konten]** auf das Symbol **[!UICONTROL Neu]**.

1. Legen Sie den **[!UICONTROL Titel]** und den **[!UICONTROL internen Namen]** Ihres externen Kontos fest.

   >[!WARNING]
   >
   >Beim Zuweisen eines internen Namens müssen Sie die angegebene Namenskonvention befolgen: `SMS Operator Name_Internal Name of the Marketing SMS external account`.
   >

   Definieren Sie den Kontotyp als **[!UICONTROL Routing]**, aktivieren Sie das Feld **[!UICONTROL Aktiviert]** und wählen Sie **[!UICONTROL Mobiltelefon (SMS)]** als Kanal sowie **[!UICONTROL Gebündelter Versand]** als Versandmodus aus.
   ![Registerkarte „Allgemeines“ des externen Mid-Server-Kontos: Routing-Typ, Aktiviert, Mobile-Kanal (SMS) und Massenversandmodus](assets/mid_extaccount.png){zoomable="yes"}

1. Wählen Sie auf der Registerkarte **[!UICONTROL Mobiltelefon]** aus der Dropdown-Liste **[!UICONTROL Connector]** die Option **[!UICONTROL Erweitertes allgemeines SMPP]** aus.

   Das Kästchen **[!UICONTROL Nachrichten über einen speziellen Prozess senden]** ist standardmäßig aktiviert.

   ![Registerkarte „Mobil“ mit dem erweiterten allgemeinen SMPP-Connector und „Nachrichten über einen speziellen Prozess senden“ aktiviert](assets/sms_extaccount_connector.png){zoomable="yes"}

   Um die Verbindung einzurichten, müssen Sie die Registerkarten dieses Formulars ausfüllen. Weitere Informationen über das externe SMPP-Konto finden Sie [hier](smpp-external-account.md#smpp-connection-settings).

## Konfigurieren der Versandvorlage {#sms-delivery-template}

Um die Erstellung Ihres SMS-Versands zu erleichtern, erstellen Sie eine SMS-Versandvorlage, in der alle Ihre Einstellungen referenziert werden.

Klicken Sie auf dem Marketing-Server unter **[!UICONTROL Ressourcen]** > **[!UICONTROL Vorlagen]** > **[!UICONTROL Versandvorlagen]** mit der rechten Maustaste auf die vorhandene Mobile-Versandvorlage und wählen Sie **[!UICONTROL Duplizieren]** aus.

![Liste der Versandvorlagen, deren Duplikat im Kontextmenü der Mobile-Vorlage (SMS) ausgewählt wurde](assets/sms_template_duplicate.png){zoomable="yes"}

Ändern Sie den **[!UICONTROL Titel]** und den **[!UICONTROL internen Namen]** Ihrer Vorlage, um sie leicht zu erkennen, und klicken Sie auf die Schaltfläche **[!UICONTROL Eigenschaften]**.

![Duplizierte Versandvorlage mit hervorgehobenen Feldern für Titel und internen Namen und der Schaltfläche „Eigenschaften“](assets/sms_template_name.png){zoomable="yes"}

Wählen Sie auf der Registerkarte **[!UICONTROL Allgemein]** unter **[!UICONTROL Routing]** Ihr externes SMPP-Konto aus.

![Registerkarte „Allgemein“ der Versandeigenschaften, auf der das Feld „Routing“ auf das externe SMPP-Konto festgelegt ist](assets/mid_template.png){zoomable="yes"}

Auf der Registerkarte **[!UICONTROL SMS]** können Sie optionale Parameter zu Ihrer Vorlage hinzufügen.

![Registerkarte „SMS“ der Versandeigenschaften mit allgemeinen Parametern und optionalen SMPP-Parametern (TLV)](assets/sms_template_properties.png){zoomable="yes"}

[Erfahren Sie mehr über die Konfiguration dieser SMS-Registerkarte](sms-delivery-settings.md).
