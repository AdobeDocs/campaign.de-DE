---
product: campaign
title: Arbeiten mit Versandvorlagen
description: Erfahren Sie, wie Sie in Campaign Versandvorlagen erstellen und verwenden
feature: Email, Push, SMS, Direct Mail, Cross Channel Orchestration
role: User
level: Beginner
exl-id: 3a4de36e-ba24-49ec-8113-f32f12c8ecdd
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/bgnDExQAdWAsulXRjLGA46VthqPYWfNZRJ66C4ppF9M'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
  - id: ede6e1ec-9279-415e-b828-a09735018d48
    internal-label: Direct mail
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1225'
ht-degree: 81%
---
# Arbeiten mit Versandvorlagen {#work-with-delivery-template}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine integrierte Vorlage duplizieren, einen Versand konvertieren, eine Vorlage von Grund auf neu erstellen und Vorlagen verwenden, damit Sie eine Konfiguration wiederverwenden können, um Ihre Implementierung zu vereinfachen und zu standardisieren.

>[!ENDSHADEBOX]

## Erste Schritte mit Versandvorlagen

Jeder Versand wird basierend auf einer Vorlage erstellt. Eine Vorlage ist eine Konfiguration, die wiederverwendet werden kann, um eine Implementierung zu erleichtern und zu standardisieren. Sie können eine integrierte oder eine benutzerdefinierte Vorlage verwenden.

Eine Vorlage kann teilweise oder vollständige Konfigurationseinstellungen enthalten, z. B.:

* [Typologieregeln](../../automation/campaign-opt/campaign-typologies.md)
* Absender- und Antwortadressen
* Grundlegende [Gestaltungsbausteine](../send/personalization-blocks.md)
* Links zu [Mirrorseiten](../send/mirror-page.md) und Abmelde-Links
* Inhalt, Firmenlogo oder Signatur
* Andere Versandeigenschaften, z. B. die Gültigkeit der Ressource, die Parameter für erneute Versuche oder die Quarantäneeinstellungen.

![Wiedergabesymbol für den Video-Link](assets/do-not-localize/how-to-video.png) [Funktion im Video entdecken](#delivery-template-video)

Versandvorlagen werden im Ordner **[!UICONTROL Ressourcen > Vorlagen > Versandvorlagen]** des Explorers gespeichert. In Adobe Campaign können Sie zwei Arten von Vorlagen verwenden:

1. In Adobe Campaign **integrierte** Versandvorlagen – Integrierte Vorlagen sind für jeden Kanal verfügbar. Sie dürfen NICHT geändert und NICHT gelöscht werden. Sie enthalten eine Basiskonfiguration für jeden Versandkanal. Als Admin können Sie Standardwerte festlegen oder bestimmte Funktionen für Endbenutzende beschränken, z. B. die Änderung von Tracking-Parametern und Absender-E-Mail-Adressen. Integrierte Versandvorlagen werden in der Vorlagenliste fett gedruckt angezeigt.

1. **Benutzerdefinierte** Versandvorlagen – Als Adobe Campaign-Admin können Sie neue Versandvorlagen erstellen. Es empfiehlt sich, eine integrierte Vorlage zu duplizieren und zu aktualisieren, anstatt eine Vorlage von Grund auf neu zu erstellen. Sie können beispielsweise eine E-Mail-Versandvorlage konfigurieren. Wenn Benutzende einen Versand aus dieser Vorlage erstellen, müssen sie dann nur noch den Text oder den HTML-Inhalt eingeben. Alle anderen Einstellungen sind bereits festgelegt.

>[!NOTE]
>
>Die verfügbaren Vorlagen hängen von Ihren Zugriffsrechten, Ihrer Instanzkonfiguration und dem Kontext ab. Wenn Sie beispielsweise einen Informations-Service erstellen, können Sie eine Versandvorlage für Bestätigungsnachrichten verknüpfen: Sie können dann nur auf die Vorlagen zugreifen, deren Zielgruppen-Mapping das Abonnement-Mapping ist. Andere Vorlagen sind in diesem Zusammenhang nicht sichtbar. Weitere Informationen hierzu finden Sie unter [Arbeiten mit Zielgruppen-Mappings](../audiences/target-mappings.md) und [Abonnements und Abmeldungen verwalten](../start/subscriptions.md).


## Erstellen einer Vorlage {#create-a-delivery-template}

Um eine Versandvorlage zu erstellen, können Sie eine integrierte Vorlage duplizieren oder einen existierenden Versand in eine Vorlage konvertieren. Sie können eine Versandvorlage auch von Grund auf neu erstellen. Dies wird jedoch nicht empfohlen. Diese Methoden werden nachfolgend beschrieben.

### Angebotsvorlagen duplizieren{#copy-an-existing-template}

Campaign verfügt über eine Reihe integrierter Vorlagen für jeden Kanal: E-Mail, Push, SMS, Briefpost und mehr.

Die einfachste Möglichkeit, eine Versandvorlage zu erstellen, besteht darin, eine integrierte Vorlage zu duplizieren und anzupassen.

Gehen Sie wie folgt vor, um eine Versandvorlage zu duplizieren:

1. Navigieren Sie im Adobe Campaign-Explorer zu **[!UICONTROL Ressourcen > Vorlagen > Versandvorlagen]**.
1. Wählen Sie eine integrierte Versandvorlage aus. Integrierte Vorlagen sind in der Liste fett hervorgehoben.
1. Klicken Sie mit der rechten Maustaste darauf und wählen Sie **[!UICONTROL Duplizieren]**.

   ![Liste der Versandvorlagen mit Rechtsklick, die über eine integrierte Vorlage geöffnet und dupliziert wurden](assets/duplicate-built-in-template.png)

1. Definieren Sie die Vorlageneinstellungen und speichern Sie die neue Vorlage.

   ![Eigenschaften einer duplizierten E-Mail-Vorlage mit Titel, Absenderadresse, Betreff und HTML-Inhalt](assets/delivery-template-new.png)

Die Vorlage wird der Liste der Versandvorlagen hinzugefügt. Sie können sie jetzt bei der Erstellung eines neuen Versands auswählen.

![Dropdown-Liste für Versandvorlagen mit integrierten Vorlagen und dem neuen benutzerdefinierten E-Mail-Versand zur Vorlagenankündigung](assets/select-the-new-template.png)

### Konvertieren eines bestehenden Versands in eine Vorlage {#convert-an-existing-delivery}

Ein Versand kann für neue wiederholte Versandaktionen in eine Vorlage umgewandelt werden.

Gehen Sie wie folgt vor, um einen Versand in eine Vorlage zu konvertieren:

1. Wählen Sie den Versand aus der Versandliste aus, auf die über den Knoten von **[!UICONTROL Kampagnenverwaltung]** des Campaign-Explorers zugegriffen werden kann.

1. Klicken Sie mit der rechten Maustaste und wählen Sie **[!UICONTROL Aktionen > Als Vorlage speichern...]**.

   ![Rechtsklickmenü der Versandliste mit Aktionen und ausgewählter Option „Als Vorlage speichern“](assets/save-as-template.png)

1. Bearbeiten Sie die Versandeigenschaften und wählen Sie (im Feld **[!UICONTROL Ordner]**) den Ordner aus, in dem die neue Vorlage gespeichert werden soll, sowie den Ordner, in dem die auf dieser Vorlage basierenden Sendungen erstellt werden sollen (im Feld **[!UICONTROL Ausführungsordner]**).

   ![Versandeigenschaften mit den Feldern Ausführungsordner, Ordner und Routing für die neue Vorlage](assets/template-select-folders.png)

### Erstellen einer neuen Vorlage {#create-a-new-template}

>[!NOTE]
>
>Zur Vermeidung von Konfigurationsfehlern wird empfohlen, keine neuen Vorlagen zu erstellen, sondern [eine integrierte Vorlage zu duplizieren](#copy-an-existing-template) und die Eigenschaften je nach Bedarf anzupassen.

Gehen Sie wie folgt vor, um eine Versandvorlage von Grund auf zu konfigurieren:

1. Navigieren Sie zum Ordner **Ressourcen** im Campaign-Explorer und wählen Sie **Vorlagen** und dann **Versandvorlagen** aus.
1. Klicken Sie in der Symbolleiste auf **Neu**, um eine neue Versandvorlage zu erstellen.
1. Legen Sie die **Bezeichnung** und den **internen Namen** des Ordners fest.
1. Speichern Sie Ihre Vorlage und öffnen Sie sie erneut.
1. Passen Sie über die Schaltfläche **Eigenschaften** die Einstellungen an.
1. Bestätigen Sie im Tab **Allgemein** die in den Dropdown-Menüs **Ausführungsordner**, **Ordner** und **Routing** ausgewählten Speicherorte oder ändern Sie sie.
1. Tragen Sie der Kategorie **E-Mail-Parameter** den E-Mail-Betreff und die Zielpopulation ein.
1. Fügen Sie Ihren **HTML-Inhalt** ein, um Ihre Vorlage zu personalisieren. Sie können auch einen Mirrorseite-Link und einen Abmelde-Link angeben.[&#128279;](../send/mirror-page.md)
1. Wählen Sie die Registerkarte **Vorschau**. Wählen Sie im Dropdown-Menü **Personalisierung testen** die Option **Empfänger** aus, um sich Ihre Vorlage in der Vorschau anzusehen.
1. Klicken Sie auf **Speichern**. Ihre Vorlage kann jetzt in einem Versand verwendet werden.


## Vorlagen verwenden {#use-a-delivery-template}

### Erstellen eines Versands aus einer Vorlage {#create-a-delivery-from-a-template}

Um einen Versand auf Basis einer existierenden Vorlage zu erstellen, wählen Sie diese aus der Liste der Versandvorlagen aus.

![Dropdown-Liste für Versandvorlagen mit integrierten Vorlagen und dem neuen benutzerdefinierten E-Mail-Versand zur Vorlagenankündigung](assets/select-the-new-template.png)

Wenn Ihre Vorlage nicht angezeigt wird, klicken Sie auf den Ordner **[!UICONTROL Link auswählen]** rechts neben dem Feld, um Campaign-Ordner zu durchsuchen.

![Dialogfeld zur Ordnerauswahl mit Versandvorlagen, geöffnet über das Feld Versandvorlage](assets/browse-templates.png)

Wählen Sie im Feld **[!UICONTROL Ordner]** das gesuchte Verzeichnis aus oder klicken Sie auf das Symbol **[!UICONTROL Unterordner anzeigen]**.

Wählen Sie dann die zu verwendende Versandvorlage aus und klicken Sie auf **[!UICONTROL OK]**.

### Ausführen einer Vorlage {#execute-a-template}

Sie können die Ausführung einer Vorlage direkt über die Vorlagenliste starten, ohne zuvor einen Versand zu erstellen. Die Versandvorlage kann manuell ausgeführt werden, wie unten beschrieben, oder durch ein Ereignis ausgelöst werden (das zu einem bestimmten Zeitpunkt ausgeführt wird, wenn eine Datei auf dem Server verfügbar ist), wie in [diesem Abschnitt](https://experienceleague.adobe.com/de/docs/campaign/automation/workflows/wf-activities/action-activities/delivery) beschrieben.

Gehen Sie wie folgt vor, um eine Vorlage manuell auszuführen:

1. Wählen Sie die auszuführende Vorlage aus und klicken Sie mit der rechten Maustaste darauf. Wählen Sie **[!UICONTROL Aktionen > Ausgewählte Versandvorlage ausführen...]** aus.

   Sie können auch das Menü **[!UICONTROL Datei > Aktionen > Ausgewählte Versandvorlage ausführen...]** verwenden.

   ![Liste der Versandvorlagen mit ausgewählter Menüoption „Versandvorlage ausführen“](assets/execute-delivery-template.png)

1. Geben Sie die Versandparameter an und klicken Sie auf **[!UICONTROL Senden]**.

Dadurch wird ein Versand im Ordner erzeugt, der mit der Vorlage verknüpft ist. Der Name dieses Versands ist der Name der Versandvorlage, aus der er erstellt wurde.

## Anleitungsvideos {#delivery-template-video}

### Konfigurieren einer Versandvorlage

Das folgende Video zeigt, wie man eine Vorlage für einen Ad-hoc-Versand konfiguriert.

>[!VIDEO](https://video.tv.adobe.com/v/3409820?captions=ger&quality=12)

### Einrichten der Eigenschaften von Versandvorlagen

Das folgende Video zeigt, wie die Eigenschaften der Versandvorlage festgelegt werden, und erklärt die einzelnen Eigenschaften im Detail.

>[!VIDEO](https://video.tv.adobe.com/v/3443410?captions=ger&quality=12)

### Bereitstellen einer Ad-hoc-Versandvorlage

In diesem Video wird erläutert, wie man eine Ad-hoc-E-Mail-Versandvorlage bereitstellt. Außerdem wird der Unterschied zwischen einem E-Mail-Versand- und einem Versand-Workflow erläutert.

>[!VIDEO](https://video.tv.adobe.com/v/3444966?captions=ger&quality=12)

Weitere Anleitungsvideos zu Campaign finden Sie [hier](https://experienceleague.adobe.com/docs/campaign-learn/tutorials/getting-started/introduction-to-adobe-campaign.html?lang=de){target="_blank"}.
