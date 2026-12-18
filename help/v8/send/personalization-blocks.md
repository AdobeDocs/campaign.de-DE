---
title: Verwenden von Gestaltungsbausteinen
description: Erfahren Sie, wie Sie in Ihrem Nachrichteninhalt integrierte Gestaltungsbausteine verwenden
feature: Personalization
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 214ad693-d456-47ec-a9c8-199ba23c3d9c
TQID: 'https://experienceleague.adobe.com/741rGWSBuFksbOfXbuszEXq56DOI-Pfg8tEiHQLhQf8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '802'
ht-degree: 77%
---
# Verwenden von Gestaltungsbausteinen{#personalization-blocks}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie integrierte Gestaltungsbausteine einfügen und benutzerdefinierte erstellen können, damit Sie Ihren Sendungen dynamische Inhalte mit einem bestimmten Rendering hinzufügen können.

>[!ENDSHADEBOX]

Gestaltungsbausteine sind dynamische Inhalte, die ein spezifisches Rendering enthalten, das Sie in Ihre Sendungen einfügen können. Sie können zum Beispiel ein Logo, eine Grußnachricht oder einen Link zur Mirrorseite hinzufügen.

Um auf personalisierte Inhaltsbausteine zuzugreifen, navigieren Sie zum Knoten **[!UICONTROL Ressourcen > Kampagnen-Management > Gestaltungsbausteine]** des Explorers. Integrierte Gestaltungsbausteine werden in [Integrierten Gestaltungsbausteinen](#ootb-personalization-blocks) aufgeführt.

Sie können auch neue Bausteine definieren, um die Personalisierung Ihrer Sendungen zu optimieren. [Weitere Informationen](#create-custom-personalization-blocks).

## Einfügen von Gestaltungsbausteinen {#insert-personalization-blocks}

Gehen Sie folgendermaßen vor, um Gestaltungsbausteine in eine Nachricht einzufügen:

1. Klicken Sie im Inhaltseditor des Versand-Assistenten auf das Personalisierungssymbol und wählen Sie danach das Menü **[!UICONTROL Einfügen]** aus.
1. Wählen Sie einen Gestaltungsbaustein aus der Liste aus oder klicken Sie auf das Menü **[!UICONTROL Sonstige...]**, um auf die vollständige Liste zuzugreifen.

   ![Untermenü in das Personalisierungsmenü einbeziehen, in dem Bausteine wie Mirrorseiten-Link aufgeführt sind, mit Sonstige… am Ende](assets/perso-content-block.png)

1. Der Gestaltungsbaustein wird dann als Skript eingefügt. Er wird automatisch an das Profil der Empfängerin bzw. des Empfängers angepasst, wenn die Personalisierung generiert wird.
1. Navigieren Sie zur Registerkarte **[!UICONTROL Vorschau]** und wählen Sie eine Person aus, um den Inhalt dieses Bausteins für eine bestimmte Empfängerin oder einen bestimmten Empfänger anzuzeigen.

Sie können den Quell-Code eines Gestaltungsbausteins in den Versandinhalt einfügen. Wählen Sie die Option **[!UICONTROL HTML-Quell-Code des Bausteins einfügen]** aus.

## Integrierte Gestaltungsbausteine {#ootb-personalization-blocks}

Integrierte Gestaltungsbausteine sind:

* **[!UICONTROL Ermöglicht durch Adobe Campaign]**: Hiermit wird das Logo „Ermöglicht durch Adobe Campaign“ eingefügt.
* **[!UICONTROL Formatierungsfunktion für Eigennamen]**: Hiermit wird die JavaScript-Funktion **[!UICONTROL toSmartCase]** generiert, mit der der erste Buchstabe eines jeden Worts in einen Großbuchstaben umgewandelt wird.
* **[!UICONTROL Grußformeln]**: fügt Grußformeln mit dem vollständigen Namen der Empfängerin bzw. des Empfängers ein, gefolgt von einem Komma. Beispiel: „Sehr geehrter Herr Mustermann,“.
* **[!UICONTROL Logo einfügen]**: Fügt ein Logo ein, das in den Instanzeinstellungen definiert ist.
* **[!UICONTROL Mirrorseiten-Link]**: Hiermit wird ein Link zur [Mirrorseite](mirror-page.md) eingefügt. Das Standardformat lautet: „Wenn diese Nachricht nicht richtig angezeigt wird, bitte hier klicken“.
* **[!UICONTROL Mirrorseiten-URL]**: Hiermit wird die URL der Mirrorseite eingefügt, damit Versand-Designerinnen und -Designer den Link prüfen können.
* **[!UICONTROL Annahme-URL eines Angebots im Einzelmodus]**: Hiermit wird eine URL eingefügt, die es ermöglicht, ein Angebot auf **[!UICONTROL Angenommen]** zu setzen. (Dieser Baustein ist verfügbar, wenn das Interaction-Modul aktiviert ist)
* **[!UICONTROL Anmeldebestätigung]**: Hiermit wird ein Link eingefügt, mit dem die Anmeldung bestätigt werden kann.
* **[!UICONTROL Anmelde-Link]**: Hiermit wird ein Anmelde-Link eingefügt. Dieser Link wird in den Instanzeinstellungen definiert. Der Standardinhalt lautet: „Klicken Sie hier, um sich zu registrieren.“
* **[!UICONTROL Anmelde-Link (mit Werber)]**: Hiermit wird ein Anmelde-Link eingefügt, über den der Besucher bzw. die Besucherin sowie der Versand identifiziert werden können. Dieser Link wird in den Instanzeinstellungen definiert.
* **[!UICONTROL Anmeldungsseiten-URL]**: Hiermit wird eine Abonnement-URL eingefügt
* **[!UICONTROL Stil der Inhalts-E-Mails]** und **[!UICONTROL Stil der Benachrichtigungen]**: Hiermit wird Code erstellt, mit dem eine E-Mail mit vordefinierten HTML-Stilen formatiert wird.
* **[!UICONTROL Abmelde-Link]**: Fügt einen Link ein, der es ermöglicht, das Abo aller Sendungen zu kündigen (Blockierungsliste). Der standardmäßig verknüpfte Inhalt ist: „Sie erhalten diese Nachricht, da Sie mit ***Name Ihres Unternehmens*** oder einem Tochterunternehmen in Kontakt standen. Um keine Nachrichten mehr von ***Name Ihres Unternehmens*** zu erhalten, klicken Sie hier.“

## Erstellen von benutzerdefinierten Gestaltungsbausteinen {#create-custom-personalization-blocks}

>[!IMPORTANT]
>
>Version 8.9.3 enthält eine Aktualisierung der externen URL-Zulassungsliste. Wenn ein benutzerdefinierter Gestaltungsbaustein auf eine externe URL verweist (beispielsweise auf ein extern gehostetes Bild), stellen Sie sicher, dass die Domain der genehmigten Zulassungsliste Ihrer Instanz hinzugefügt wird, damit die Ressource weiterhin ohne Unterbrechung geladen wird. Verwenden Sie als Campaign-Admin das Control Panel, um der Zulassungsliste URLs hinzuzufügen und diese zu verwalten. Entsprechende Schritte finden Sie unter [Hinzufügen von URL-Berechtigungen](https://experienceleague.adobe.com/de/docs/control-panel/using/instances-settings/url-permissions){target="_blank"}.

Über das Personalisierungssymbol können Sie neue, personalisierte Inhaltsbausteine definieren.

Gehen Sie wie folgt vor, um einen Gestaltungsbaustein zu erstellen:

1. Navigieren Sie zum Ordner **[!UICONTROL Ressourcen > Kampagnen-Management > Gestaltungsbausteine]** des Campaign-Explorers.
1. Klicken Sie über der Liste der integrierten Bausteine auf **[!UICONTROL Neu]**.

   ![Liste der Gestaltungsbausteine in Campaign Explorer mit einem Pfeil auf der Schaltfläche Neu](assets/perso-new-block.png)

1. Konfigurieren Sie den Gestaltungsbaustein:

   ![Neues Gestaltungsbaustein-Formular mit Titel, internem Namen, Inhaltstyp und Skript-Inhalt für einen Ausschluss-Link](assets/perso-custom-block.png)

   * Geben Sie den Titel des Bausteins ein. Dieser Titel wird im Einfügefenster des Personalisierungsfelds angezeigt.
   * Wählen Sie einen **Versand**-Inhaltstyp aus.
   * Aktivieren Sie die Option **[!UICONTROL Im Personalisierungsmenü anzeigen]**, um den Baustein über das Einfügen-Symbol der Personalisierungsfelder verfügbar zu machen.
   * Aktivieren Sie bei Bedarf die Option **[!UICONTROL Der Inhalt des Gestaltungsbausteins ist formatabhängig]**, um zwei verschiedene Bausteine für HTML- und Text-E-Mails zu definieren.
   * Geben Sie den Inhalt (in HTML, Text, JavaScript usw.) des Gestaltungsbausteins und klicken Sie auf **[!UICONTROL Speichern]**.

Nach der Speicherung ist der neue Gestaltungsbaustein im Versand-Editor verfügbar.

## Anleitungsvideo {#personalization-blocks-video}

Im folgenden Video erfahren Sie, wie Sie dynamische Inhaltsbausteine erstellen und diese zur Personalisierung des Inhalts Ihres E-Mail-Versands verwenden können.

>[!VIDEO](https://video.tv.adobe.com/v/3449015?captions=ger&quality=12)
