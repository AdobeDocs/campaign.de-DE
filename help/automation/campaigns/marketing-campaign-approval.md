---
product: campaign
title: Einrichten und Verwalten des Validierungsprozesses
description: Erfahren Sie, wie Sie Genehmigungen von Marketing-Kampagnen verwalten.
feature: Approvals, Campaigns
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 03be5058-436e-4de9-99a7-91d799aa17f6
TQID: 'https://experienceleague.adobe.com/YuwN3F1QHL4OR3KLaq2D2j-xxAGsuw4433TgKvMMzsI'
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
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: ce296ecd-3d06-45ab-83c3-37214e8ce31c
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2825'
ht-degree: 85%
---
# Einrichten und Verwalten des Validierungsprozesses {#approval-marketing-campaigns}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Validierungen aktivieren, Validierungsverantwortliche auswählen und Sendungen überprüfen und genehmigen können, damit Sie Benutzer benachrichtigen können, wenn eine Aktion erforderlich ist.

>[!ENDSHADEBOX]

Welche Methoden und Personen an der Erstellung und Validierung von Marketing-Kampagnen beteiligt sind, hängt von der jeweiligen Organisation ab. Der Kampagnenvalidierungsprozess umfasst die Koordinierung mehrerer Stakeholder: Mit digitalem Marketing Befasste, Versand-Manager, Content-Manager und externe Verantwortliche wie Partner oder Lieferanten.

Mit Adobe Campaign können Sie einen Validierungsfluss für Ihre Kampagnen einrichten und Benutzende darüber informieren, wann eine Aktion erforderlich ist. Validierungen können für jeden Schritt eines Versands definiert werden: Zielgruppenbestimmung, Inhalt, Budget, Extraktion und Testversand. Während Ihre Kampagnensendungen die verschiedenen Validierungsschritte durchlaufen, erstellt Adobe Campaign ein Protokoll über die Änderungen und Genehmigungen, einschließlich Feedback, Änderungsanfragen und Kommentaren.

Die Personen, die als Verantwortliche für die Validierung in Adobe Campaign ernannt worden sind, werden mittels Benachrichtigungen über Validierungsanfragen informiert.


Sie können die Validierung auf verschiedene Weise vornehmen:

* Von der Benachrichtigungsmeldung aus. Durch den Link in der E-Mail erhält die Person über einen Webbrowser Zugriff auf Campaign. Nach dem Verbinden kann die validierungsverantwortliche Person den Inhalt validieren oder auch nicht.
  ![Benachrichtigungs-E-Mail zur Inhaltsvalidierung mit dem Link Versandinhalt genehmigen oder ablehnen und Versanddetails.](assets/approval-content-email.png)

* Vom Kampagnen-Dashboard aus.
  ![Kampagnen-Dashboard in der Client-Konsole, wobei das Menü „Validierung“ geöffnet und die Option „Zielgruppe validieren“ hervorgehoben ist.](assets/approval-from-dashboard.png)

* Vom Versand-Dashboard aus.
  ![Versand-Dashboard mit geöffnetem Menü „Genehmigung“, in dem Inhalt einreichen, Zielgruppe validieren und Budget validieren](assets/approval-from-delivery-dashboard.png)

Benutzende können über das Validierungsfenster auf die Kampagne und den Versand zugreifen. Sie können auch einen Kommentar eingeben.

![Aktion im Versandfenster mit den Optionen „Akzeptieren“ oder „Ablehnen“, einem Kommentarfeld und der Schaltfläche „Zielgruppenvalidierung“.](assets/approval-target-confirm.png)

Wenn eine Validierung durchgeführt wird, werden die Informationen in den Kampagnen- und Versand-Dashboards sowie in den Protokollen angezeigt.

![Abschnitt zu Validierungen des Versand-Dashboards, der die genehmigte Zielgruppe und das zu genehmigende Budget mit der entsprechenden Frist anzeigt.](assets/approvals-from-delivery.png)

Diese Informationen sind auch in den Validierungsprotokollen des Versands und im Validierungsprotokoll der Kampagne verfügbar. Auf diese Protokolle kann über die Registerkarten **[!UICONTROL Bearbeiten > Audit > Validierungen]** zugegriffen werden.

![Registerkarte „Validierungen für die Versandprüfung“ mit dem Zeitplan für die Validierungsfristen und einem Eintrag im Validierungsprotokoll für die Zielgruppenbestimmung.](assets/approval-logs.png)


## Aktivieren von Validierungen{#enable-approvals}

Für jeden Prozess, für den eine Validierung aktiviert wurde, werden Benachrichtigungen über die Validierung an die entsprechenden Personen gesendet.

Diese Benachrichtigungen können für einzelne Kampagnenvorlagen, für einzelne Kampagnen oder für einen Versand aktiviert werden.

Alle Aufträge, für die eine Validierung erforderlich ist, werden in der Kampagnenvorlage über die Registerkarte **[!UICONTROL Eigenschaften]** > **[!UICONTROL Erweiterte Kampagnenparameter...]** > **[!UICONTROL Validierungen]** ausgewählt. Auf dieser Registerkarte werden Validierungsverantwortliche oder Gruppen von Validierungsverantwortlichen ausgewählt. Diese Personen erhalten Benachrichtigungen, es sei denn, diese Option ist nicht aktiviert. [Weitere Informationen](#approving-processes).

Diese Einstellungen können für jede mit dieser Vorlage erstellte Kampagne sowie für jeden Versand einzeln überschrieben werden. Klicken Sie dazu auf die Schaltfläche **[!UICONTROL Eigenschaften]** des Versands, dann auf die Registerkarte **[!UICONTROL Validierungen]**.

Im nachfolgenden Beispiel wird der Inhalt des Briefpost-Versands nicht zur Validierung unterbreitet:

![Registerkarte „Validierungen“ der Versandeigenschaften mit aktivierter Inhaltsvalidierung geleert, während die Validierungen von Zielgruppen und Budgets aktiviert sind.](assets/approval-not-enabled.png)


>[!CAUTION]
>
>Vergewissern Sie sich, dass die Validierungsverantwortlichen über die **erforderlichen Berechtigungen** zur Validierung verfügen und dass ihre Sicherheitszone korrekt definiert ist. [Weitere Informationen](#selecting-reviewers).

Der Validierungsprozess für Sendungen wird im Abschnitt [Überprüfen und Genehmigen von Sendungen](#review-and-approve-deliveries) beschrieben.

## Auswahl von Validierungsverantwortlichen {#select-reviewers}

Für jeden Validierungstyp werden die für die Validierung verantwortlichen Benutzer oder Benutzergruppen aus der Dropdown-Liste im Versand ausgewählt. Weitere Benutzer können mit dem Link **[!UICONTROL Bearbeiten...]** hinzugefügt werden. In diesem Fenster können Sie auch die Validierungs-Deadline bearbeiten. Standardmäßig haben Validierungsverantwortliche ab dem Unterbreitungsdatum drei Tage Zeit, um einen Prozess zu validieren. Um eine automatische Erinnerung hinzuzufügen, können Sie den Link **[!UICONTROL Erinnerung hinzufügen]** verwenden.

![Registerkarte „Erweiterte Einstellungen - Genehmigungen“ und Fenster „Prüfer bearbeiten“ mit zusätzlichen Prüfern, Verzögerung und Erinnerung hinzufügen.](assets/add-reviewers.png)

Wenn keine Validierungsverantwortlichen angegeben werden, ist der/die Kampagnenverantwortliche für die Validierungen verantwortlich und erhält die Benachrichtigungen. Diese Person wird auf der Registerkarte **[!UICONTROL Bearbeiten > Eigenschaften]** der Kampagne angegeben:

![Registerkarte „Kampagnenbearbeitung“ mit hervorgehobenem Feld „Zugewiesen an“, um den Kampagneneigentümer festzulegen.](assets/campaign-owner.png)

Alle anderen, die in Adobe Campaign über **[!UICONTROL Admin]**-Rechte verfügen, können ebenfalls Aufträge validieren, erhalten jedoch keine Benachrichtigungen.

>[!NOTE]
>
>Standardmäßig kann der/die Kampagnenverantwortliche keine Validierung durchführen und auch nicht den Versand starten, wenn Validierungsverantwortliche festgelegt wurden. Als Administrator von Adobe Campaign können Sie dieses Verhalten ändern und es den Kampagnenverantwortlichen ermöglichen, Sendungen zu validieren/zu starten, indem Sie die Option **NmsCampaign_Activate_OwnerConfirmation** erstellen und auf **1** setzen.


Wenn eine Liste von Validierungsverantwortlichen definiert ist, ist ein Auftrag validiert, sobald ihn eine validierungsverantwortliche Person validiert hat. Der Validierungs-Link ist dann nicht mehr in den Kampagnen- und Versand-Dashboards verfügbar. Wenn das Senden von Benachrichtigungen aktiviert ist und ein anderer Validierungsverantwortlicher auf den Validierungs-Link in der Benachrichtigung klickt, wird ihm mitgeteilt, dass ein anderer Validierungsverantwortlicher den Auftrag bereits validiert hat.

![Benachrichtigungs-E-Mail, die bestätigt, dass die Zielgruppe des Versands bereits von einem anderen Benutzer genehmigt wurde.](assets/delivery-target-already-approved.png)


## Prüfen und Validieren von Sendungen {#review-and-approve-deliveries}

Für jede Kampagne können Sie die Zielgruppe eines Versands, [die Inhalte des Versands](#approving-content) und seine Kosten validieren lassen. Die für die Validierung zuständigen Adobe Campaign-Benutzer bzw. -Benutzerinnen können per E-Mail benachrichtigt werden und eine Validierung über die Client-Konsole oder eine Web-Verbindung annehmen oder ablehnen. [Weitere Informationen](#approving-processes).

Bei Briefpost-Versand können Adobe Campaign-Benutzer die Extraktionsdatei vor der Übermittlung an den Router einsehen. Bei Bedarf haben sie die Möglichkeit, das Format zu verändern und die Extraktion erneut zu starten. [Weitere Informationen](#approve-an-extraction-file).

Sobald diese Validierungsphasen beendet sind, kann der Versand gestartet werden. [Weitere Informationen](marketing-campaign-deliveries.md#start-a-delivery).

>[!NOTE]
>
>Die Prozesse, für die eine Validierung erforderlich ist, können in der Kampagnenvorlage ausgewählt werden. [Weitere Informationen](marketing-campaign-templates.md).
>

### Schritte zur Validierung eines Versands {#approving-processes}

Die Phasen, für die eine Validierung erforderlich ist, werden im Kampagnen-Dashboard (über die Client-Konsole oder die Web-Schnittstelle) angezeigt. Sie werden auch in der Versandverfolgungstabelle und im Versand-Dashboard angezeigt.

![Versandzusammenfassung mit dem Menü „Validierung“, in dem Inhalt übermitteln, Zielgruppe validieren und Budget validieren aufgeführt sind.](assets/delivery-approval-actions.png)

Folgende Validierungsvorgänge stehen für Kampagnensendungen zur Verfügung:

* **Zielgruppenbestimmung, Inhalt und Budget**

  Wenn die Optionen **[!UICONTROL Zielgruppenvalidierung aktivieren]**, **[!UICONTROL Inhaltsvalidierung aktivieren]** oder **[!UICONTROL Budgetvalidierung aktivieren]** im Fenster der Validierungseinstellungen ausgewählt sind, werden die entsprechenden Links in den Kampagnen- und Versand-Dashboards angezeigt.

  ![Registerkarte für erweiterte Einstellungsgenehmigungen mit den Genehmigungsoptionen für Inhalt, Zielgruppe, Budget und Extraktion aktivieren und ihren Validierungsverantwortlichen.](assets/template-activate-6.png)

  >[!NOTE]
  >
  >Die Budgetvalidierung ist nur verfügbar, wenn die Zielgruppenvalidierung im Fenster der Validierungseinstellungen aktiviert ist. Der Link zur Budgetvalidierung wird erst nach der Zielgruppenanalyse angezeigt.

  Wenn die Optionen **[!UICONTROL Inhaltsbearbeitung zuweisen]** oder **[!UICONTROL Externe Inhaltsvalidierung]** im Fenster der Validierungseinstellungen ausgewählt sind, werden im Dashboard die entsprechenden Links **[!UICONTROL Inhalt unterbreiten]** und **[!UICONTROL Externe Inhaltsvalidierung]** angezeigt.

  Die Inhaltsvaldiierung ermöglicht den Zugriff auf die durchgeführtenTestsendungen.

* **Validierung der Extraktion (Briefpost)**

  Wenn die Option **[!UICONTROL Extraktionsvalidierung aktivieren]** im Fenster der Validierungseinstellungen ausgewählt ist, muss die Extraktionsdatei validiert werden, bevor der Router benachrichtigt werden kann.

  Die Option **[!UICONTROL Datei validieren]** ist im Kampagnen- und Versand-Dashboard verfügbar.

  ![Web-Bereitstellungsseite mit der Schaltfläche „Datei genehmigen“ und dem Fenster „Aktion beim Versand“, um die Datei anzunehmen oder abzulehnen.](assets/approve-file-preview.png)

  Sie können vor der Validierung die Ausgabedatei in der Vorschau anzeigen. Die Vorschau der Extraktionsdatei zeigt nur eine Auswahl der Daten. Es wird nicht die gesamte Datei geladen.

* **Validierung der Sendungen**

  Die Option **[!UICONTROL Individuelle Validierung jedes zugeordneten Versands aktivieren]** wird für einen primären Versand verwendet, der mit sekundären Sendungen verknüpft ist. Standardmäßig ist diese Option nicht aktiviert, sodass eine Gesamtvalidierung des Hauptversands durchgeführt werden kann. Wenn diese Option aktiviert ist, muss jeder Versand einzeln validiert werden.

  ![Registerkarte „Erweiterte Einstellungsvalidierungen“ mit aktivierter individueller Validierung für jeden ausgewählten zugeordneten Versand.](assets/enable-ind-approval.png)


>[!NOTE]
>
>Wenn in einem Zielgruppen-Workflow während der Nachrichtenvorbereitung ein Konfigurationsfehler auftritt, wird der Link **[!UICONTROL Nachrichtenvorbereitung neu starten]** im Dashboard angezeigt. Korrigieren Sie den Fehler und verwenden Sie diesen Link, um die Nachrichtenvorbereitung neu zu starten, wobei der Schritt der Zielgruppenbestimmung übersprungen wird.


### Validieren eines Inhalts {#approve-content}

>[!CAUTION]
>
>Zum Validieren von Inhalten ist ein Testversandzyklus obligatorisch. Mit Testsendungen können Sie die Anzeige von Informationen sowie Personalisierungsdaten validieren und die Funktionsfähigkeit von Links überprüfen.
>
>Die im Folgenden beschriebenen Funktionen für die Inhaltsvalidierung beziehen sich auf den Testversand.

Es ist möglich, einen Validierungszyklus für Inhalte zu konfigurieren. Wählen Sie dazu im Fenster mit den Validierungseinstellungen die Option **[!UICONTROL Inhaltsvalidierung aktivieren]**. Die Inhaltsvalidierung gliedert sich in folgende Schritte:

1. Nach der Erstellung eines neuen Versands klickt der Kampagnenverantwortliche auf den Link **[!UICONTROL Inhalt unterbreiten]** im Kampagnen-Dashboard, um den Zyklus der Inhaltsvalidierung zu starten.

   >[!NOTE]
   >
   >Wenn im Fenster der Validierungseinstellungen die Option **[!UICONTROL Testversand aktivieren]** (für einen E-Mail-Versand) oder die Option **[!UICONTROL Testversandvalidierung]** (für einen Briefpost-Versand) aktiviert ist, erfolgt der Testversand automatisch.

1. Der Inhaltsverantwortliche wird daraufhin per E-Mail benachrichtigt und entscheidet, ob er den Inhalt validiert oder nicht:

   * über die Benachrichtigungs-E-Mail: Die Benachrichtigungs-E-Mail enthält einen Link zu den bereits erfolgten Testsendungen und möglicherweise zu einer Darstellung der Nachricht für die verschiedenen Webmails, sofern das Add-on **Zustellbarkeit** für diese Instanz aktiviert ist.

   * über die Client-Konsole oder die Web-Schnittstelle, in der Versandverfolgung oder dem Kampagnen- oder Versand-Dashboard. Im Kampagnen-Dashboard kann die Liste der durchgeführten Testsendungen durch Öffnen des Links **[!UICONTROL Inbox Rendering…]** angezeigt werden. Klicken Sie auf das Symbol **[!UICONTROL Details]** rechts von der Liste, um ihren Inhalt anzuzeigen.

1. Der Kampagnenverantwortliche wird per E-Mail benachrichtigt, ob der Inhalt validiert wurde oder nicht. Die für die Kampagne verantwortliche Person kann zu jedem Zeitpunkt den Zyklus der Inhaltsvaldierung neu starten. Öffnen Sie hierzu den Link oberhalb der Zeile **[!UICONTROL Inhaltsstatus]** im Kampagnen-Dashboard (auf Ebene des Versands) und klicken Sie auf **[!UICONTROL Inhaltsvalidierung zurücksetzen, um sie erneut durchzuführen]**.

#### Zuweisen einer Inhaltsbearbeitung {#assign-content-editing}

Diese Option ermöglicht die Bestimmung einer für die Inhaltsbearbeitung verantwortlichen Person, zum Beispiel einen Webmaster. Wenn die Option **[!UICONTROL Inhaltsbearbeitung zuweisen]** im Fenster der Validierungseinstellungen aktiviert ist, werden zwischen der Versanderstellung und dem Versand der Benachrichtigungs-E-Mail an die Inhaltsverantwortlichen mehrere Validierungsetappen hinzugefügt:

1. Nach Erstellung eines neuen Versands klickt der Kampagnenverantwortliche auf den Link **[!UICONTROL Inhaltsbearbeitung unterbreiten]** im Kampagnen-Dashboard, um den Inhaltsbearbeitungszyklus zu starten.

1. Der Verantwortliche der Inhaltsbearbeitung erhält daraufhin eine E-Mail, die ihn über die Inhaltsfreigabe informiert.

1. Er kann sich dann mit der Client-Konsole verbinden, um den Versand zu öffnen und diesen mittels eines vereinfachten Assistenten zu bearbeiten, der die Änderung des Betreffs, der HTML- und Textinhalte sowie die Durchführung von Testsendungen ermöglicht.

   >[!NOTE]
   >
   >Wenn im Fenster der Validierungseinstellungen die Option **[!UICONTROL Testversand aktivieren]** (für einen E-Mail-Versand) oder die Option **[!UICONTROL Testversandvalidierung]** (für einen Briefpost-Versand) aktiviert ist, erfolgt der Testversand automatisch.

1. Nach Beendigung der Bearbeitung kann der Verantwortliche der Inhaltsbearbeitung den Inhalt zur Verfügung stellen.

   Hierfür gibt es folgende Möglichkeiten:

   * den Link **[!UICONTROL Verfügbare Inhalte]** in der Adobe Campaign-Client-Konsole.
   * den Link in der Benachrichtigung.
     Der Benutzer kann der Validierung einen Kommentar hinzufügen, bevor er den Inhalt dem Kampagnenverantwortlichen unterbreitet.
     Über die Benachrichtigungs-E-Mail kann der Kampagnenverantwortliche den ihm unterbreiteten Inhalt akzeptieren oder ablehnen.

#### Externe Inhaltsvalidierung {#external-content-approval}

Mit dieser Option können Sie eine externe Person definieren, die für das Validieren des Versand-Renderings verantwortlich sein soll, wie Konsistenz von Markenkommunikation, Raten usw. Wenn im Fenster mit den Validierungseinstellungen die Option **[!UICONTROL Externe Inhaltsvalidierung]** ausgewählt ist, werden mehrere Validierungsschritte zwischen der Inhaltsvalidierung und dem Versand der Benachrichtigung an die für die Kampagne verantwortliche Person hinzugefügt:

1. Der externe Inhaltsverantwortliche wird per E-Mail benachrichtigt, sobald der Inhalt intern validiert wurde und die externe Validierung erfolgen muss.
1. Die Benachrichtigungs-E-Mail enthält Links zu den Testsendungen, die der Überprüfung der Darstellung des Versandinhalts dienen, und eine Schaltfläche, über die der Versandinhalt validiert oder abgelehnt werden kann.

Diese Links sind nur verfügbar, wenn eine oder mehrere Testsendungen durchgeführt wurden. Andernfalls ist das Versand-Rendering nur über die Client-Konsole oder die Web-Schnittstelle verfügbar.

### Validieren einer Extraktionsdatei {#approve-an-extraction-file}

Für Offline-Sendungen generiert Adobe Campaign eine Extraktionsdatei, die je nach Einrichtung an den Router gesendet wird. Ihr Inhalt hängt von der verwendeten Exportvorlage ab.

Sobald Inhalt, Zielgruppenbestimmung und Budget validiert sind, erhält der Versand den Status **[!UICONTROL Extraktion ausstehend]**, bis der Extraktions-Workflow für Kampagnen gestartet wird.

Wenn das Datum der Extraktionsanfrage erreicht ist, wird die Extraktionsdatei erstellt und der Versandstatus wird zu **[!UICONTROL Datei zu validieren]**.

Sie können den Inhalt der Extraktionsdatei ansehen, indem Sie auf ihren Titel klicken. Über die verschiedenen Links im Dashboard haben Sie zudem die Möglichkeit, die Datei zu validieren oder bei Bedarf ihr Format zu verändern und die Extraktion erneut durchzuführen.

Nachdem die Datei validiert wurde, können Sie die Benachrichtigungs-E-Mail an den Router senden. [Weitere Informationen](marketing-campaign-deliveries.md#start-an-offline-delivery).

## Validierungsmodi {#approval-modes}

Aufträge können im Kampagnen-Dashboard, in der Registerkarte zum Versand-Tracking, im Versand-Dashboard oder über die an die Validierungsverantwortlichen gesendete E-Mail-Benachrichtigung validiert werden.

### Im Dashboard validieren {#approval-via-the-dashboard}

Um einen Auftrag über die Client-Console oder die Web-Schnittstelle zu genehmigen, klicken Sie auf den entsprechenden Link auf dem Kampagnen-Dashboard.

Beispielsweise nach Ausführung der Versandanalyse:

1. Wählen Sie **[!UICONTROL Zielgruppenbestimmung validieren]**.

![Kampagnen-Dashboard mit geöffneter Dropdown-Liste „Validierung“ und den Optionen Inhalt validieren und Zielgruppenbestimmung validieren.](assets/target-validation-from-console.png)

1. Überprüfen Sie im Popup-Fenster die zu validierenden Informationen.
1. Wählen Sie **[!UICONTROL Akzeptieren]** oder **[!UICONTROL Ablehnen]** und verfassen Sie gegebenenfalls einen Kommentar. Dieser Kommentar wird in den Validierungsprotokollen angezeigt.
1. Bestätigen Sie Ihre Auswahl mit der Schaltfläche **[!UICONTROL Zielgruppenvalidierung]**.

![Aktion im Versandfenster mit ausgewähltem „Akzeptieren“, eingegebenem Kommentar und hervorgehobener Schaltfläche „Zielgruppenvalidierung“.](assets/confirm-validation-from-console.png)


Wenn ein Vorgang bereits von einem anderen Benutzer validiert wurde, ist der Validierungs-Link nicht mehr verfügbar.

Wenn ein Prozess abgelehnt wurde, werden die Informationen im Versand-Dashboard wie folgt angezeigt:

![Das Versand-Dashboard, das die Zielgruppenvalidierung anzeigt, wurde mit der Schaltfläche Zielgruppe validieren und dem Status Zielgruppenbestimmung abgelehnt.](assets/target-approval-rejected.png)


### Über eine Benachrichtigung validieren {#approval-via-notification-messages}

So validieren Sie einen Auftrag über die [Benachrichtigung](#notifications):

1. Klicken Sie auf den Link in der Benachrichtigung.
1. Melden Sie sich bei Adobe Campaign an.
1. Überprüfen Sie die zu validierenden Informationen.
1. Wählen Sie **[!UICONTROL Akzeptieren]** oder **[!UICONTROL Ablehnen]** und erfassen Sie gegebenenfalls einen Kommentar.
1. Validieren Sie den Inhalt. Ihre Auswahl und Ihr Kommentar werden in den Validierungsprotokollen angezeigt.

>[!NOTE]
>
>Wenn der Vorgang Warnungen erzeugt hat, erscheint in der Benachrichtigung ein Warnhinweis.

### Validierung nachverfolgen{#approval-tracking}

In der Benutzeroberfläche sind Validierungsprotokolle verfügbar:

* Im Validierungsprotokoll der Kampagne, Unterregisterkarte **[!UICONTROL Validierungen]** der Registerkarte **[!UICONTROL Bearbeiten > Audit]**:

  ![Kampagnenbearbeitung > Audit > Validierungen -Unterregisterkarte, auf der das Validierungsprotokoll mit Versand, Aktion, Typ und Genehmiger aufgeführt ist.](assets/approval-tracking-from-campaign.png)

* Im Versandprotokoll der Kampagne, Unterregisterkarte **[!UICONTROL Sendungen]** der Registerkarte **[!UICONTROL Bearbeiten > Audit]**:

  ![Kampagnenbearbeitung > Audit > Sendungen , auf der jede Sendung mit ihrem Zielgruppen- und Inhaltsstatus aufgelistet ist.](assets/approval-tracking-from-campaign-deliveries.png)

* Der Validierungsstatus jedes Versands kann durch Klicken auf die Option **[!UICONTROL Protokolle ausblenden/anzeigen]** auf der Registerkarte **[!UICONTROL Zusammenfassung]** angezeigt werden.

  ![Registerkarte „Versandzusammenfassung“ mit hervorgehobenem Link „Protokolle ausblenden/anzeigen“ und den unten aufgeführten Validierungsprotokollen.](assets/approval-tracking-delivery-dashboard.png)

* Diese Informationen sind zudem über die Registerkarte **[!UICONTROL Audit > Validierungen]** jedes Versands zugänglich.

  ![Registerkarte „Versand-Audit“ > „Validierungen“ mit Datum, Aktion, Typ, genehmigender Person und Kommentar.](assets/approval-tracking-delivery-tab.png)

>[!NOTE]
>
>Nachdem ein Auftrag genehmigt oder abgelehnt wurde, können die anderen Validierungsverantwortlichen ihn nicht mehr ändern.

### Automatische/manuelle Validierungen {#automatic-and-manual-approval}

Wenn bei der Erstellung eines Zielgruppen-Workflows die Validierung automatisch erfolgt (Standardmodus), zeigt Adobe Campaign den Validierungslink an oder sendet eine Benachrichtigung, sobald eine Validierung erforderlich ist.

Um den Validierungsmodus (manuell oder automatisch) auszuwählen, klicken Sie auf die Registerkarte **[!UICONTROL Bearbeiten > Eigenschaften]** der Kampagne oder der Kampagnenvorlage, dann auf **[!UICONTROL Erweiterte Kampagnenparameter...]** und schließlich auf die Registerkarte **[!UICONTROL Validierungen]**.
par
![Registerkarte „Erweiterte Einstellungen - Genehmigungen“ mit geöffneter Dropdown-Liste „Genehmigungsmodus“, auf der „Automatisch“ und „Manuell“ angezeigt werden.](assets/approval-mode.png)

>[!NOTE]
>
>Der gewählte Validierungsmodus wird auf alle Sendungen der Kampagne angewandt.

Bei der Erstellung eines Zielgruppen-Workflows vermeidet die manuelle Validierung die Erstellung von Validierungs-Links oder den automatischen Versand von Benachrichtigungen. Das Kampagnen-Dashboard bietet einen Link **[!UICONTROL Zielgruppenbestimmung zur Genehmigung übermitteln]**, um den Genehmigungsprozess manuell zu starten.

Über eine Bestätigungsnachricht können die Validierungen der ausgewählten Aufgräge für diesen Versand erlaubt werden.

Daraufhin werden die Validierungsschaltflächen im Dashboard der Kampagne (für diesen Versand), im Dashboard des Versands sowie im Versand-Tracking angezeigt. Wenn Benachrichtigungen aktiviert sind, werden sie parallel gesendet.

Diese Art der Validierungsaktivierung ermöglicht es, die Zielgruppenbestimmungsrecherchen zu bearbeiten, ohne die validierenden Benutzer fälschlicherweise zu benachrichtigen.

## Benachrichtigungen {#notifications}

Benachrichtigungen sind spezifische E-Mail-Nachrichten, die an Validierungsverantwortliche gesendet werden, um sie darüber zu informieren, dass eine Genehmigung für einen Prozess aussteht. Wenn die benutzende Person auf den Link in der Nachricht klickt, wird eine Authentifizierungsseite angezeigt. Nach der Anmeldung kann die Person die Informationen einsehen und den Auftrag validieren oder zurückweisen. Im Validierungsfenster kann auch ein Kommentar eingegeben werden.

Der Inhalt der E-Mail-Benachrichtigungen kann angepasst werden. Siehe [Inhalt der Benachrichtigungen](#notification-content).

### Aktivieren/Deaktivieren von Benachrichtigungen {#enabling-disabling-notification}

Benachrichtigungs-E-Mails werden automatisch versendet, wenn die Validierung des entsprechenden Auftrags in der Kampagnenvorlage, der Kampagne selbst oder im betreffenden Versand aktiviert wurde. Die Benachrichtigungen können jedoch auch deaktiviert werden, um nur Validierungen über die Client-Konsole zu erlauben.

Öffnen Sie hierzu das Fenster der Validierungseinstellungen der Kampagne oder der betreffenden Kampagnenvorlage (Registerkarte **[!UICONTROL Bearbeiten > Eigenschaften]** > **[!UICONTROL Erweiterte Kampagnenparameter...]** > **[!UICONTROL Validierungen]**) und wählen Sie **[!UICONTROL Keine Benachrichtigungen senden]**.

![Registerkarte für Genehmigungen bei erweiterten Einstellungen mit der Option „Benachrichtigungsversand nicht aktivieren“ ausgewählt.](assets/enable-disable-notifications.png)

### Inhalt der Benachrichtigungen {#notification-content}

Der Benachrichtigungsinhalt wird in einer bestimmten Vorlage definiert: **[!UICONTROL Benachrichtigung über Validierungen für die Marketing-Kampagne]**. Diese Vorlage wird im Ordner **[!UICONTROL Administration > Kampagnenverwaltung > Vorlagen technischer Sendungen]** des Adobe Campaign-Navigationsbaums gespeichert.
