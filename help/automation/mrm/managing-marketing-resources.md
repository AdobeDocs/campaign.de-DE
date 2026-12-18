---
product: campaign
title: Marketing-Ressourcen verwalten
description: Erfahren Sie, wie Sie Marketing-Ressourcen verwalten.
feature: Campaigns, Resource Management
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 4d91fb7d-f846-4644-b83d-5a6a988ae297
TQID: 'https://experienceleague.adobe.com/YowEClSN-SSHkR3yXX57hKjwXY-6JUjakGlccGKS6V8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 8d5d4b17-44c6-5e7b-891c-b4277613013d
    internal-label: Resource Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1434'
ht-degree: 80%
---
# Marketing-Ressourcen verwalten{#managing-marketing-resources}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Marketing-Ressourcen hinzufügen, sperren, genehmigen und veröffentlichen und sie mit Kampagnen verknüpfen können, damit Sie den Status und den Verlauf jeder Ressource jederzeit verfolgen können.

>[!ENDSHADEBOX]

Verwenden Sie Adobe Campaign, um die am Lebenszyklus der Kampagne beteiligten Marketing-Ressourcen zu verwalten und zu verfolgen. Bei diesen Marketing-Ressourcen kann es sich um Whitepapers, Datendateien, Logos oder andere Assets handeln, die mit einer Kampagne in Verbindung stehen.

Status, Verlauf und aktuelle Version der über Adobe Campaign verwalteten Marketing-Ressourcen können jederzeit angezeigt werden.

Marketing-Ressourcen werden standardmäßig im Ordner **[!UICONTROL MRM > Marketing-Ressourcen]** des Campaign-Explorers gespeichert.

## Hinzufügen von Marketing-Ressourcen {#adding-a-marketing-resource}

Gehen Sie wie folgt vor, um eine Marketing-Ressource hinzuzufügen:

1. Navigieren Sie zur Registerkarte **[!UICONTROL Kampagnen]** und wählen Sie **[!UICONTROL Marketing-Ressourcen]** aus.

1. Wählen Sie die **[!UICONTROL Erstellen]**-Schaltfläche aus.
   ![Liste der Marketing-Ressourcen auf der Registerkarte „Kampagnen“ mit hervorgehobener Schaltfläche „Erstellen“.](assets/add-a-mkt-resource.png)
1. Ziehen Sie die Datei in das Fenster „Marketing-Ressource“, um sie zum Campaign-Server hochzuladen. Sie können auch den Link **[!UICONTROL Datei auf den Server laden...]** verwenden.
   ![Fenster zur Erstellung von Marketing-Ressourcen mit dem Link „Datei auf den Server hochladen“, um die Datei hinzuzufügen.](assets/mkt-resource-creation.png)

Nach Abschluss des Hochladens wird die Ressource der Liste der verfügbaren Ressourcen hinzugefügt.

## Marketing-Ressourcen verwalten {#manage-marketing-resources}

Nach dem Hochladen ist die Marketing-Ressource für alle Adobe Campaign-Benutzer verfügbar. Sie können sie anzeigen, eine Kopie erstellen, um sie zu ändern, oder die Datei auf dem Server aktualisieren.

![Dashboard der Marketing-Ressource mit Dashboard, Registerkarten „Bearbeiten“ und „Vorschau“, Status, Datei und zugewiesenem Benutzer.](assets/open-a-marketing-resource.png)

Verwenden Sie die Dropdown-Liste **[!UICONTROL Zugewiesen an]** auf der Registerkarte **[!UICONTROL Bearbeiten]**, um den Benutzer auszuwählen, der für die Ressource verantwortlich ist.

![Registerkarte „Bearbeiten“ einer Marketing-Ressource mit geöffneter Dropdown-Liste „Zugewiesen an“ von Benutzern.](assets/assign-a-mkt-resource.png)

Sie können auch die Benutzer oder Benutzergruppen auswählen, die für die Ressourcenvalidierung und die Ressourcenveröffentlichung zuständig sind. Um auf diese Optionen zuzugreifen, klicken Sie auf den Link **[!UICONTROL Erweiterte Parameter]**.

Diese Benutzer werden per E-Mail benachrichtigt, wenn der Ressourcenvalidierungsprozess gestartet wird.

Wenn kein validierungsverantwortlicher Benutzer ausgewählt wurde, **[!UICONTROL kann]** die Ressource nicht zur Validierung unterbreitet werden.

Verwenden Sie die Registerkarte **[!UICONTROL Audit]**, um einen Testsendungs-Leser hinzuzufügen und ein Verfügbarkeitsdatum für die Ressource festzulegen. Nach diesem Datum wird sie mit dem Status **[!UICONTROL Überfällig]** angezeigt.

>[!NOTE]
>
>Die Registerkarte **[!UICONTROL Verlauf]** enthält das Download- und Aktualisierungsprotokoll für die Ressource. Über die Schaltfläche **[!UICONTROL Details]** können Sie die ausgewählte Version anzeigen.
>
>Die Registerkarte **[!UICONTROL Audit]** ermöglicht die Überwachung der an der Ressource vorgenommenen Aktionen: Validierungen, Validierungsablehnungen, Kommentare und Veröffentlichungen.

### Ressourcen sperren/entsperren {#locking-unlocking-a-resource}

Nach ihrer Erstellung sind die Ressourcen für die Benutzer im Dashboard der Marketing-Ressourcen verfügbar und sie können bearbeitet und verändert werden.

Wenn ein Benutzer mit der Arbeit an einer Ressource beginnt, empfiehlt es sich, diese zu sperren, damit andere Benutzer sie nicht gleichzeitig ändern können. Die Ressource wird dann reserviert: Sie bleibt verfügbar, kann jedoch von einem anderen Benutzer nicht veröffentlicht oder auf dem Server aktualisiert werden.

Eine Marketing-Ressource kann nur gesperrt werden, wenn sie nicht genehmigt wurde.

Um eine Ressource zu sperren, klicken Sie auf die Ressource und anschließend auf die Schaltfläche **[!UICONTROL Sperren]** im Ressourcen-Dashboard.

![Dashboard der Marketing-Ressource mit einem Pfeil, der auf die Schaltfläche „Sperren“ verweist.](assets/lock-a-resource.png)


Wenn die Ressource aktualisiert wurde, klicken Sie auf die Schaltfläche **[!UICONTROL Sperren]** im Ressourcen-Dashboard, um sie allen Benutzern wieder verfügbar zu machen.

Folgende Nachricht informiert Benutzer, die auf eine reservierte Ressource zugreifen möchten:

![Meldung auf der Registerkarte „Bearbeiten“, dass sich die Datei auf dem Server befindet und von einem anderen Benutzer bearbeitet wird.](assets/mkt-resource-locked.png)

Die Registerkarte **[!UICONTROL Tracking]** gibt den Namen des Benutzers an, der die Ressource gesperrt hat.

![Registerkarte „Audit“ einer Marketing-Ressource mit Testsendungs-Leser, Verfügbarkeitsdatum, Besitzer und Sperreintrag im Protokoll.](assets/mkt-resource-audit-tab.png)


>[!NOTE]
>
>Nur der Benutzer, der die Ressource gesperrt hat, und solche mit Administrator-Berechtigungen sind befugt, eine gesperrte Ressource zu entsperren.

### Diskussionsforen {#discussion-forums}

An einer Ressource beteiligte Benutzer haben auf der Registerkarte **[!UICONTROL Forum]** die Möglichkeit, Informationen austauschen.

![Dialogfeld eines Diskussionsforums zu einer Marketing-Ressource mit Betreff, Nachricht und Benutzer, um Felder zu benachrichtigen.](assets/mkt-resource-forum.png)

Weitere Informationen finden Sie im Abschnitt [Diskussionsforen](discussion-forums.md).

### Validierungsprozess {#approval-process}

Das erwartete Verfügbarkeitsdatum wird in den Ressourcendetails angezeigt, wenn es auf der Registerkarte **[!UICONTROL Tracking]** angegeben wurde. Sobald dieses Datum erreicht ist, können Sie den Validierungsprozess über die Schaltfläche **[!UICONTROL Zur Validierung unterbreiten]** im Ressourcen-Dashboard ausführen. Der Ressourcenstatus ändert sich dann in **[!UICONTROL Validierung in Gang]**.

Um eine Ressource zu genehmigen, klicken Sie auf dem Dashboard auf **[!UICONTROL Ressource validieren]**.

![Dashboard der Marketing-Ressource mit einem Pfeil, der auf die Schaltfläche „Ressource genehmigen“ verweist.](assets/mkt-resouce-approve.png)

Autorisierte Benutzerinnen und Benutzer können dann die Validierung akzeptieren oder ablehnen. Diese Aktion kann über den Link in der E-Mail-Benachrichtigung oder über die Schaltfläche **[!UICONTROL Genehmigen]** in der Client-Konsole ausgeführt werden.

Im Validierungsfenster kann ein Kommentar eingegeben werden.

![Aktion im Dialogfeld „Ressource“ mit den Optionen „Akzeptieren“ und „Ablehnen“, einem Kommentarfeld und der Schaltfläche „Genehmigung“.](assets/mkt-resource-approval-confirmation.png)

Navigieren Sie zur Registerkarte **[!UICONTROL Tracking]**, um Genehmigungen zu überprüfen.

>[!NOTE]
>
>Neben dem in jeder Marketing-Ressource bestimmten Validierer sind auch Benutzer mit Administrator-Berechtigungen sowie der Ressourcen-Verantwortliche befugt, die jeweilige Ressource zu validieren.

### Veröffentlichen von Ressourcen {#publishing-a-resource}

Nach der Validierung muss die Marketing-Ressource veröffentlicht werden. Der Veröffentlichungsprozess muss entsprechend den Anforderungen des Unternehmens spezifisch implementiert werden. So können Ressourcen in einem Extranet oder auf einem beliebigen anderen Server veröffentlicht, bzw. an einen externen Dienstleister übermittelt werden usw.

Geben Sie den Zugriff auf eine Ressource frei, indem Sie auf die Schaltfläche **[!UICONTROL Veröffentlichen]** in ihrem Dashboard klicken.

![Dashboard für genehmigte Marketing-Ressourcen mit einem Pfeil, der auf die Schaltfläche „Veröffentlichen“ verweist.](assets/mkt-resource-publish.png)

Die Ressourcenveröffentlichung kann auch über einen Workflow automatisiert werden.

Das Veröffentlichen einer Ressource bedeutet, sie zur Verwendung bereitzustellen (z. B. durch eine andere Aufgabe). Der eigentliche Vorgang der Veröffentlichung hängt von der Art der Ressource ab: Ein Flyer zum Beispiel kann zum Druck als Datei an einen Dienstleister geschickt oder aber auf einer Website online gestellt werden.

Damit Adobe Campaign eine Ressource veröffentlichen kann, müssen Sie einen geeigneten Workflow erstellen und ihn mit der Ressource verknüpfen. Öffnen Sie dazu das Dialogfeld **[!UICONTROL Erweiterte Einstellungen…]** der Ressource und wählen Sie dann den gewünschten Workflow im Feld **[!UICONTROL Anschlussvorgang]** aus.

![Dialogfeld „Erweiterte Parameter“ mit dem Feld „Nachbearbeitungs-Workflow“ unter „Ressourcenveröffentlichung“.](assets/mkt-resource-post-processing-wf.png)

Der Workflow wird ausgeführt:

* der Validierer der Veröffentlichung (oder, wenn dieser nicht definiert wurde, der Ressourcen-Verantwortliche) auf **[!UICONTROL Ressource veröffentlichen]** klickt
* Wenn die Ressource über eine Aufgabe zur Erstellung einer Marketing-Ressource verwaltet wird und die Aufgabe den Status **[!UICONTROL Abgeschlossen]** hat. Zudem muss die Option **[!UICONTROL Marketing-Ressource veröffentlichen]** in der Aufgabe aktiviert worden sein. [Weitere Informationen](creating-and-managing-tasks.md#marketing-resource-creation-task))

Wenn ein Workflow nicht sofort gestartet wird (beispielsweise wenn der Workflow gestoppt), ändert sich der Status der Ressource zu **[!UICONTROL Veröffentlichung ausstehend]**. Nach dem Start des Workflows ändert sich der Status der Ressource in **[!UICONTROL Veröffentlicht]**. Dieser Status berücksichtigt keine möglichen Fehler im Veröffentlichungsprozess. Überprüfen Sie den Status Ihres Workflows, um sicherzustellen, dass er ordnungsgemäß ausgeführt wurde.

## Verknüpfung einer Ressource mit einer Kampagne {#linking-a-resource-to-a-campaign}

### Referenzieren einer Marketing-Ressource {#referencing-a-marketing-resource}

Marketing-Ressourcen können mit Kampagnen verknüpft werden, sofern dieses Feature in der [Kampagnenvorlage](../campaigns/marketing-campaign-templates.md) ausgewählt wurde.

Gehen Sie hierzu im Dashboard der Kampagne zur Registerkarte **[!UICONTROL Bearbeiten > Dokumente > Ressourcen]** und klicken Sie auf **[!UICONTROL Hinzufügen]**, um eine Ressource auszuwählen.

Registerkarte ![Ressourcen einer Kampagne mit der Schaltfläche Hinzufügen und dem Dialogfeld zur Auswahl von Marketing-Ressourcen.](assets/link-a-mkt-resource-to-a-campaign.png)

Sie können die Ressourcen nach Status, Dokumentart und Ressourcentyp filtern oder einen benutzerdefinierten Filter anwenden.

Verwenden Sie die Schaltfläche **[!UICONTROL Details]**, um die Ressource zu bearbeiten und in der Vorschau anzuzeigen.

### Hinzufügen einer Marketing-Ressource zu einem Versandentwurf {#adding-a-marketing-resource-to-a-delivery-outline}

Marketing-Ressourcen können über Versandentwürfe mit Sendungen verknüpft werden.

Weitere Informationen zu Versandentwürfen finden Sie unter [Sendungen von Marketing-Kampagnen](../campaigns/marketing-campaign-deliveries.md).

Klicken Sie dazu mit der rechten Maustaste auf einen Versandentwurf und wählen Sie **Neu > Ressource** aus.

![Kontextmenü der Versandentwürfe mit der Option Neu und der ausgewählten Ressource.](assets/mkt-resource-add-in-del-outline.png)

Geben Sie den Namen des Assets ein und wählen Sie es aus der Dropdown-Liste **Marketing-Ressource** aus.

![Dropdown-Liste der Marketing-Ressourcen des Versandentwurfs mit den auszuwählenden verfügbaren Ressourcen.](assets/mkt-resource-select-in-del-outline.png)


## Lagerverwaltung {#stock-management}

Sie können eine Marketing-Ressource mit einem oder mehreren Lagern verknüpfen, um den Vorrat zu verwalten und bei unzureichendem Vorrat einen Warnhinweis im Dashboard anzuzeigen.


Gehen Sie wie folgt vor, um eine Marketing-Ressource mit einem Lager zu verknüpfen:

1. Bearbeiten Sie ein Lager oder erstellen Sie ein neues Lager. Erfahren Sie mehr über Lager in [Lagerverwaltung](../campaigns/providers-stocks-and-budgets.md#stock-management).

1. Fügen Sie eine Lagerposition hinzu und wählen Sie die entsprechende Marketing-Ressource aus.

   ![Dialogfeld „Lagerposition“ mit dem Feld „Marketing-Ressource“, Anfangsbestand und Warnstufe.](assets/mkt-resource-in-a-stock-line.png)

   Bei Bedarf können Sie die ausgewählte Ressource über das Symbol **[!UICONTROL Link bearbeiten]** rechts von der Ressource bearbeiten.

1. Geben Sie den Anfangsbestand sowie den Meldebestand an und speichern Sie.

Das Lager wird auf der Registerkarte **Lager** der Marketing-Ressource angezeigt.
