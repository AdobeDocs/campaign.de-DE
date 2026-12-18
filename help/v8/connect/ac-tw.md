---
title: Arbeiten mit Campaign und X (Twitter)
description: Erfahren Sie, wie Sie Ihre Campaign-Umgebung mit X (ehemals Twitter) integrieren
role: User, Admin
feature: Social Marketing
level: Beginner, Intermediate
exl-id: 5523217a-b95f-4639-b941-52eb7d5a0203
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/7Vd-T9MF-QnXjdkZJe0m0Z0r5n2HL3uWC3Md2C0lZAU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: c35aa8ae-39a1-5077-a11b-97cb512e4004
    internal-label: Social Marketing
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1266'
ht-degree: 77%
---
# Arbeiten mit Campaign und X (Twitter) {#tw-ac-ovv}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie ein X-Entwicklerkonto und -Programm einrichten, einen Twitter-Service in Campaign erstellen und Ihr X-Konto synchronisieren, damit Sie Nachrichten posten und Direktnachrichten an Ihre Follower senden können.

>[!ENDSHADEBOX]

Das Modul **Verwalten sozialer Netzwerke (Social-Media-Marketing)** ermöglicht die Interaktion mit Ihren Kundinnen und Kunden über X (ehemals Twitter). Verwenden Sie diese Funktion, um:

* Nachrichten zu posten und DMs zu senden – Mit dem Social-Media-Marketing in Adobe Campaign können Sie Nachrichten auf X posten. Sie können auch Direktnachrichten an alle Ihre Follower senden.

* Neue Kontakte zu sammeln – Mit Adobe Campaign Social-Media-Marketing können Sie auch einfach neue Kontakte über Facebook sammeln: Kontaktieren Sie die Benutzer und fragen Sie sie, ob sie ihre Profilinformationen weitergeben möchten. Wenn sie zustimmen, ruft Adobe Campaign die Daten automatisch ab, sodass Sie Zielgruppenbestimmungs-Kampagnen durchführen und kanalübergreifende Strategien implementieren können.


>[!NOTE]
>
>Als Benutzerin bzw. Benutzer von Managed Cloud Service müssen Sie [Adobe kontaktieren](../start/campaign-faq-comprehensive.md#support), um Campaign mit X zu verbinden. Das Add-on zum **Verwalten sozialer Netzwerke (Social-Media-Marketing)** muss in Ihrer Umgebung über das dedizierte Paket installiert sein und das externe Twitter-Konto muss konfiguriert sein.


Um Adobe Campaign so zu konfigurieren, dass Tweets in Ihren X-Konten veröffentlicht werden, delegieren Sie den Schreibzugriff für diese Konten an Adobe Campaign. Gehen Sie dazu folgendermaßen vor:

1. Erstellen Sie ein X-Konto und melden Sie sich für ein Entwicklerkonto an. [Weitere Informationen](#dev-account)
1. (Optional) Erstellen Sie ein X-Testkonto für den Testversand. [Weitere Informationen](#tw-test-account)
1. Erstellen Sie eine X-Anwendung (eine App pro X-Konto). [Weitere Informationen](#create-an-app-on-twitter)
1. Erstellen Sie einen neuen Service für **[!UICONTROL Twitter]** (ein Service pro X-Konto). [Weitere Informationen](#create-tw-service)
1. Synchronisieren Sie Ihr X-Konto mit Campaign. [Weitere Informationen](#synchro-tw-accounts)

## X-Entwicklerkonto {#dev-account}

Um mit dieser Integration zu beginnen, müssen Sie sich für ein [X-Entwicklerkonto](https://developer.twitter.com){target="_blank"} anmelden.

Campaign verwendet die X-API-Version 1.1. Um sie verwenden zu können, müssen Sie über das Entwicklerportal einen erweiterten Zugriff beantragen. [Auf dieser Seite](https://developer.twitter.com/en/portal/products/elevated){target="_blank"} erfahren Sie mehr über den erweiterten Zugriff auf X.

## Erstellen einer Anwendung auf X {#create-an-app-on-twitter}

Nachdem Sie den erweiterten Zugriff erhalten haben, erstellen Sie eine X-Anwendung, damit Adobe Campaign Beiträge in Ihrem X-Konto erstellen kann. Gehen Sie dazu wie folgt vor:

1. Melden Sie sich bei Ihrem X-Konto an.
1. Stellen Sie eine Verbindung mit dem [X-Entwicklerportal](https://developer.twitter.com/en/apps){target="_blank"} her.
1. Wählen Sie **App erstellen** aus.
1. Der X-Assistent führt Sie durch den Prozess.
1. Damit Adobe Campaign Beiträge in Ihrem Konto erstellen kann, bearbeiten Sie die **App-Berechtigungen** im Abschnitt „Benutzerauthentifizierung einrichten“ Ihrer App. Wählen Sie **Lesen, Schreiben und Direktnachrichten**.

   ![App-Berechtigungen mit ausgewähltem Lese- und Schreibzugriff und Direktnachricht](assets/tw-permissions.png)

1. Wählen Sie im Bereich **Anwendungstyp** **Web-Anwendung, automatisierte Anwendung oder Bot**. Sie können das Feld **Callback-URL** leer lassen und Ihre Konfiguration speichern.

   ![Anwendungstyp mit Web-Anwendung, automatisierter Anwendung oder Bot als vertraulicher Client ausgewählt](assets/tw-app-type.png)

1. Gehen Sie zurück zu Ihrem Anwendungs-Dashboard, wählen Sie Ihre Anwendung aus und wechseln Sie zur Registerkarte **Schlüssel und Token**. Wenn unter **Zugriffs-Token und Geheimnis** die Berechtigung **Lesen, Schreiben und Direktnachrichten** nicht aufgeführt wird, müssen Sie das Token und das Geheimnis Ihrer Anwendung neu generieren. Beachten Sie, dass alle Schlüssel und Token bei der Erstellung gespeichert werden müssen. Sie benötigen sie, um Ihren Campaign-Twitter-Service zu konfigurieren.

   ![Authentifizierungs-Token mit Zugriffs-Token und Geheimnis, erstellt mit Lese-, Schreib- und Direktnachrichten-Berechtigungen](assets/tw-permissions-check.png)


>[!NOTE]
>
>Pro X-Konto benötigen Sie eine Anwendung. Daher müssen Sie eine weitere Testanwendung erstellen, um Testsendungen an Ihr Testkonto durchzuführen.
>

## Erstellen eines Twitter-Service in Campaign. {#create-tw-service}

Um Ihre Campaign-Instanz mit Ihrem X-Konto zu verknüpfen, erstellen Sie einen **Twitter**-Service und delegieren Sie Schreibzugriff an Campaign.

>[!CAUTION]
>
>Erstellen Sie einen **Twitter**-Service pro X-Konto. Infolgedessen müssen Sie einen weiteren Test-Service erstellen, um Testsendungen an Ihr [Testkonto](#tw-test-account) zu senden.
>
>Jeder **Twitter**-Service muss ebenfalls von Adobe auf Ihrer Mid-Sourcing(MID)-Instanz erstellt werden. Wenden Sie sich an den Adobe-Support, um Ihre Umgebung konfigurieren zu lassen.
>

Um Einstellungen vorzunehmen, müssen Sie sowohl auf Ihre Adobe Campaign-Client-Konsole als auch auf Ihre X-App-Berechtigungen zugreifen.

1. Gehen Sie in **Adobe Campaign** zur Registerkarte **[!UICONTROL Profile und Zielgruppen]** und klicken Sie auf den Link **[!UICONTROL Services und Abonnements]**.
1. Erstellen Sie einen neuen Service.
1. Wählen Sie den Typ **[!UICONTROL Twitter]**.
1. Geben Sie den Titel und den internen Namen des Services ein.

   >[!CAUTION]
   >
   >Der **[!UICONTROL interne Name]** des Services muss mit dem Namen des X-Kontos identisch sein.
   >

1. Standardmäßig werden Follower im Ordner **[!UICONTROL Besucher]** gespeichert. Sie können über das Feld **[!UICONTROL Besucherordner]** eine andere Position auswählen. [Weitere Informationen](../send/twitter.md#direct-tw-messages)

   ![Formular für verfügbare Service-Angebote mit Titel, E-Mail-Typ, Besucherordner und den Feldern OAuth-Verbraucher und Zugriffstoken](assets/tw-service-in-ac.png)

   >[!NOTE]
   >
   >Die Option **[!UICONTROL Abonnements synchronisieren]** ist standardmäßig aktiviert: Diese Option ruft automatisch die Liste Ihrer Twitter-Follower ab, damit Sie ihnen [Direktnachrichten senden](../send/twitter.md#direct-tw-messages) können. Die Synchronisation wird von einem [dedizierten technischen Workflow](#synchro-tw-accounts) ausgeführt.

1. Kopieren Sie in Ihrer X-App den Inhalt der Felder **API-Schlüssel** und **[API-Schlüsselgeheimnis]** und fügen Sie sie in die Felder **[!UICONTROL Kundenschlüssel]** und **[!UICONTROL Kundengeheimnis]** Ihres Campaign-**Twitter**-Services ein.

1. Kopieren Sie in Ihrer X-App den Inhalt der Felder **Zugriffstoken** und **Zugriffstoken-Geheimnis** und fügen Sie ihn in die Felder **[!UICONTROL Zugriffstoken]** und **[!UICONTROL Zugriffstoken-Geheimnis]** Ihres Campaign-**Twitter**-Services ein.

1. Klicken Sie in der Client-Konsole von Campaign auf **[!UICONTROL Speichern]**. Sie haben jetzt den Schreibzugriff an Adobe Campaign delegiert.

Um Ihre Einstellungen zu überprüfen, gehen Sie folgendermaßen vor:

* Bearbeiten Sie den **Twitter**-Service, den Sie gerade erstellt haben.
* Öffnen Sie die Registerkarte **[!UICONTROL Twitter-Seite]**: Ihr Twitter-Konto sollte angezeigt werden.
  ![Registerkarte „Twitter-Seite“ des Dienstes in der Adobe Campaign-Konsole mit dem verknüpften Jane Marge-Konto](assets/tw-page.png)

## Synchronisieren Ihres X-Kontos {#synchro-tw-accounts}

Die Synchronisation zwischen Campaign und X wird mithilfe dedizierter technischer Workflows verwaltet. Diese Workflows werden im Ordner **[!UICONTROL Administration > Produktion > Technische Workflows > Social Marketing]** verwaltet.

Sie werden standardmäßig angehalten: Sie müssen sie manuell starten, wenn Sie mit der Verwendung des Moduls **Social-Media-Marketing** beginnen.

Der technische Workflow **[!UICONTROL Synchronisation von Twitter-Konten]** synchronisiert X-Konten in Adobe Campaign. Durch diesen Workflow wird die Liste der X-Follower abgerufen, sodass Sie ihnen Direktnachrichten senden können. [Weitere Informationen](../send/twitter.md#direct-tw-messages)

Standardmäßig wird dieser Workflow jeden Donnerstag um 7.30 Uhr ausgelöst. Sie können die Option **[!UICONTROL Ausstehende Aufgabe(n) jetzt ausführen]** verwenden, um den Workflow bei der Implementierung dieser Integration jederzeit zu starten.  Sie können auch die Planung bearbeiten, um die Häufigkeit der Auslösung des Workflows zu ändern. Weitere Informationen finden Sie unter [Konfigurieren der Planungsaktivität](../../automation/workflow/scheduler.md#configuring-scheduler-activity).

>[!CAUTION]
>
>Um die Liste der X-Abonnentinnen und -Abonnenten abzurufen, muss die **[!UICONTROL Synchronisation von Twitter-Konten]** für den mit dem Konto verknüpften Service aktiviert sein. [Weitere Informationen](#create-tw-service)

Die Follower werden in einer spezifischen Tabelle gespeichert: der Besuchertabelle. Um die Liste der Twitter-Follower anzuzeigen, gehen Sie zu **[!UICONTROL Profile und Zielgruppen > Besucher]**.

Für jeden Follower speichert Adobe Campaign die folgenden Informationen:

* **[!UICONTROL Herkunft]**: Twitter
* **[!UICONTROL Externe Kennung]**: Benutzerkennung
* **[!UICONTROL Benutzername]**: Kontoname der/des Benutzenden
* **[!UICONTROL Vollständiger Name]**: Name des/r Benutzenden
* **[!UICONTROL Anzahl Freunde]**: Anzahl der Follower
* **[!UICONTROL Geprüft]**: Dieses Feld gibt an, ob die/der Benutzende über ein bestätigtes Twitter-Konto verfügt

Sobald diese Konfiguration abgeschlossen ist, können Sie Tweets auf Ihren X-Konten posten und Direktnachrichten an Ihre Follower senden. [Weitere Informationen](../send/twitter.md)

## Erstellen eines Testkontos auf X {#tw-test-account}

Erstellen Sie zusätzlich zu einem X-Konto ein privates X-Konto, das zum Senden von [Tweet-Testsendungen verwendet werden kann](../send/twitter.md). Gehen Sie dazu wie folgt vor:

1. Erstellen Sie ein neues X-Konto.
1. Öffnen Sie die **Einstellungen** des Kontos.
1. Gehen Sie zu **Datenschutz und Sicherheit** und **Zielgruppe und Markieren** und setzen Sie ein Häkchen neben der Option **Meine Tweets schützen**. Ihre Beiträge und andere Kontoinformationen sind dann nur für Personen sichtbar, die Ihnen folgen.

![X-Einstellungen für Zielgruppe, Medien und Tagging bei ausgewählter Option „Schütze deine Beiträge“](assets/do-not-localize/social_tw_test_page.png)

Konfigurieren Sie Ihre X-App und Ihren Campaign-Service, um dieses Testkonto wie oben beschrieben zu verwenden.
