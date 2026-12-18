---
product: campaign
title: Erstellen einer lokalen Kampagne
description: Erstellen einer lokalen Kampagne
feature: Distributed Marketing
version: Campaign v8, Campaign Classic v7
role: User
exl-id: b46530b5-cb81-40d7-b596-c7685359782a
TQID: https://experienceleague.adobe.com/hxeStkXhnSKoLew2gYv3nIDeoRjwgTYINF83w70aFxo
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2406'
ht-degree: 69%
---
# Erstellen einer lokalen Kampagne{#creating-a-local-campaign}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Vorlage für eine lokale Kampagne erstellen, das Kampagnenkit erstellen und eine Kampagne anordnen können, damit Sie Ihren lokalen Kommunikationsanforderungen mithilfe einer von der Zentralstelle eingerichteten und konfigurierten Kampagnenvorlage gerecht werden können.

>[!ENDSHADEBOX]

Eine lokale Kampagne ist eine über eine in der Liste der **[!UICONTROL Kampagnenkits]** referenzierte Vorlage erstellte Kampagneninstanz mit einer **spezifischen Ausführungsplanung**. Lokale Kampagnen ermöglichen es, mit einer von der Zentralstelle formalisierten und konfigurierten Vorlage auf lokale Kommunikationsbedürfnisse zu reagieren. Die wichtigsten Phasen für die Implementierung eines lokalen Vorgangs sind folgende:

**Zentralstellenseitig**

1. Erstellen Sie eine Vorlage für eine lokale Kampagne.
1. Erstellen Sie anhand dieser ein Kampagnenkit.
1. Veröffentlichen Sie das Kampagnenkit.
1. Validieren Sie die Bestellungen.

**Lokalstellenseitig**

1. Bestellen Sie die Kampagne.
1. Führen Sie die Kampagne aus.

## Erstellen Sie eine Vorlage für eine lokale Kampagne {#creating-a-local-campaign-template}

Um ein Kampagnenkit zu erstellen, muss zunächst eine **Kamapgnenvorlage** im Navigationsknoten **[!UICONTROL Ressourcen > Vorlagen]** erstellt werden.

Um eine neue Vorlage für eine lokale Kampagne zu erstellen, duplizieren Sie die Standard-Vorlage **[!UICONTROL Lokale Kampagne (opLocal)]**.

![Liste der Kampagnenvorlagen mit hervorgehobenem Kontextmenü der lokalen Kampagne (opLocal) und hervorgehobener Option „Duplizieren“](assets/mkg_dist_local_op_creation.png)

Benennen Sie die Kampagnenvorlage und erfassen Sie die verfügbaren Felder.

![Dialogfeld für neue Marketing-Kampagne mit Feldern für Bezeichnung, Art, Vorgangstyp, Hauptkanal, Dauer und Beschreibung](assets/mkg_dist_local_op_creation1.png)

Klicken Sie im Kampagnenfenster auf die Registerkarte **[!UICONTROL Bearbeiten]** und dann auf den Link **[!UICONTROL Erweiterte Kampagnenparameter...]**.

Registerkarte ![Kampagnenbearbeitung mit dem Link Erweiterte Kampagnenparameter im Abschnitt Eigenschaften](assets/mkt_distr_4.png)

### Web-Schnittstelle {#web-interface}

Im Tab **Dezentrales Marketing** können Sie den Typ der Web-Schnittstelle sowie die Standardwerte und die erweiterten Parameter festlegen, die bei der Bestellung durch eine Lokalstellen einzugeben sind.

Die Web-Schnittstelle stellt ein Formular dar, dass von der Lokalstelle bei der Kampagnenbestellung auszufüllen ist.

Wählen Sie den Web-Schnittstellentyp aus, der für die auf dieser Vorlage basierenden Kampagnen angewandt werden soll:

![Registerkarte „Verteiltes Marketing“ mit erweiterten Einstellungen und der Liste der Web-Schnittstellentypen: Vordefiniert, Nach Zusammenfassung, Nach Formular, Nach externem Formular](assets/mkt_distr_1.png)

Es stehen vier unterschiedliche Web-Schnittstellentypen zur Verfügung:

* **[!UICONTROL Kurz]**: Die Lokalstelle muss eine Beschreibung der Kampagnenkonfigurationen bereitstellen. Sobald die Bestellung validiert wurde, konfiguriert die Zentralstelle die Kampagne und führt sie insgesamt aus.

  ![Web-Seite für Kampagnenbestellungen für die Kurzschnittstelle mit den Feldern „Zielgruppenbestimmung“ und „Inhaltsbeschreibung“ und der Schaltfläche „Validieren“](assets/mkt_distr_6.png)

* **[!UICONTROL Standardformular]**: Die Lokalstelle hat Zugriff auf ein Web-Formular, in dem sie je nach der verwendeten Vorlage Inhalt, Zielgruppe, maximale Zielgruppengröße sowie Erstellungs- und Extraktionsdaten mithilfe von Personalisierungsfeldern bearbeiten kann. Zudem hat die Lokalstelle über dieses Web-Formular die Möglichkeit, die Zielgruppe auszuwerten und den Inhalt in einer Vorschau zu überprüfen.

  ![Web-Formular für Kampagnenbestellungen mit Kontaktdatum, bevorzugtem Kanal, Alterssegment, Bild, Nachrichtenfeldern und Auswertungs-Links](assets/mkt_distr_8.png)

  Das angebotene Formular wird in einer Web-Anwendung definiert, die in der Vorlage unter dem Link **[!UICONTROL Erweiterte Kampagnenparameter...]** in der Dropdown-Liste des Felds **[!UICONTROL Web-Schnittstelle]** ausgewählt werden muss. Siehe [Erstellung einer lokalen Kampagne (Standardformular)](examples.md#creating-a-local-campaign--by-form-).

  >[!NOTE]
  >
  >Die in diesem Beispiel verwendete Web-Anwendung ist ein Beispiel. Damit Sie ein Formular verwenden können, müssen Sie eine spezifische Web-Anwendung erstellen.

  ![Erweiterte Einstellungen der Web-Benutzeroberfläche Dropdown-Liste der Web-Anwendungen wie Personalisierung der Kampagnenbestellung](assets/mkt_distr_7.png)

* **[!UICONTROL Externes Formular]**: Die Lokalstelle hat Zugriff auf Kampagnenparameter im Extranet (nicht in Adobe Campaign). Diese Parameter sind mit denen einer **lokalen Kampagne (nach Formular)** identisch.
* **[!UICONTROL Einfach]**: Die Lokalstelle gibt die Kampagne über das Standardformular in Auftrag, ohne sie zu lokalisieren.

  ![Bestellformular für Kampagnen mit den Feldern „Start“, „Ende“, „Zugewiesen an“, „Prüfer 1 und 2“, „Beschreibung“ und der Schaltfläche „Validieren“](assets/mkt_distr_5.png)

### Standardwerte {#default-values}


Wählen Sie die **[!UICONTROL Standardwerte]** aus, die von den Lokalstellen angegeben werden sollen. Beispiel:

* Kontakt- und Extraktionsdatum,
* Zielgruppeneigenschaften (Altersgruppe etc.).

![Erweiterte Einstellungen Standardwerte mit bevorzugten Kanälen, Kontaktdatum und angeforderten Mengen](assets/mkg_dist_local_op_creation2.png)

Wählen Sie **[!UICONTROL Zugehörigkeitsprogamm]** und **[!UICONTROL Budget]** (Anrechnung) aus.

![Erweiterte Einstellungen mit Hervorhebung der Felder „Übergeordnetes Marketing-Programm“ und „Gebühren“ unter der Tabelle „Standardwerte“](assets/mkg_dist_local_op_creation3.png)

### Validierungen {#approvals}

Über den Link **[!UICONTROL Erweiterte Kampagnenerfassungs-Parameter...]** kann die maximale Anzahl an Validierungsverantwortlichen festgelegt werden.

![Erweiterte Parameter für das Dialogfeld „Kampagneneingabe“ mit den Feldern „Anzahl der Validierungsverantwortlichen“ und „Anzahl der Dokumente“](assets/s_advuser_mkg_dist_add_valid_op1.png)

Die Validierer werden von der Lokalstelle bei der Kampagnenbestellung angegeben.

![Bestellformular für Kampagnen mit den Feldern „Start“, „Ende“, „Zugewiesen an“, „Prüfer 1 und 2“, „Beschreibung“ und der Schaltfläche „Validieren“](assets/mkt_distr_5.png)

Wenn keine Angabe validierungsverantwortlicher Benutzer für die Kampagnen gewünscht ist, muss die Anzahl auf 0 gesetzt werden.

### Dokumente {#documents}

Sie können Benutzenden von Lokalstellen erlauben, beim Erstellen der Bestellung Dokumente (Textdateien, Tabellen, Bilder, Kampagnenbeschreibungen etc.) mit der lokalen Kampagne zu verknüpfen. Über den Link **[!UICONTROL Erweiterte Kampagnenerfassungs-Parameter…]** können Sie die Anzahl der Dokumente einschränken. Geben Sie dazu einfach die maximal zulässige Anzahl in das Feld **[!UICONTROL Anzahl Dokumente]** ein.

Feld ![Anzahl der Dokumente auf 2 gesetzt, die maximale Anzahl der beim Erstellen der Bestellung definierten Dokumente](assets/s_advuser_mkg_dist_local_docs.png)

Bei der Bestellung eines Kampagnenkits bietet das Eingabeformular die Möglichkeit, so viele Dokumente wie im entsprechenden Feld angegeben hinzuzufügen.

![Web-Formular für Kampagnenbestellungen mit den Feldern für den Upload von Dokument 1- und Dokument 2-Dateien sowie den Feldern für Prüfer und Budget](assets/s_advuser_mkg_dist_add_docs.png)

Wenn Sie das Hochladen von Dokumenten nicht zulassen möchten, geben Sie im Feld **[!UICONTROL Anzahl Dokumente]** den Wert **[!UICONTROL 0]** an.

>[!NOTE]
>
>Der Zugriff auf die **[!UICONTROL Erweiterten Kampagnenerfassungs-Parameter]** kann per Klick auf **[!UICONTROL Kampagnenparameter-Formular ausblenden]** deaktiviert werden.

![Erweiterte Einstellungen mit Option „Die Seite, auf der die Kampagnenparameter eingegeben werden, nicht anzeigen“ aktiviert](assets/s_advuser_mkg_dist_disable_op_parameters.png)

### Workflow {#workflow}

Erstellen Sie auf der Registerkarte **[!UICONTROL Zielgruppenbestimmungen und Workflows]** den Kampagnen-Workflow, der die Sendungen erstellt und dabei die **[!UICONTROL Standardwerte]** verwendet, die unter **[!UICONTROL Erweiterte Kampagnenparameter...]** angegeben sind.

Registerkarte ![Zielgruppenbestimmungen und Workflows mit einem Standard-Workflow: Abfrage, Aufspaltung, E-Mail-Versand und Versand per Briefpost](assets/mkg_dist_local_op_creation4b.png)

Doppelklicken Sie auf die Aktivität **[!UICONTROL Abfrage]**, um diese entsprechend den festgelegten **[!UICONTROL Standardwerten]** zu konfigurieren.

![Abfrageaktivität mit Link „Abfrage bearbeiten“, der einen Filter öffnet, bei dem das Segment „Alter“ dem Segment „Alter“ der aktuellen Bestellung entspricht](assets/mkt_dist_local_campaign_localize_query.png)

### Versand {#delivery}

Klicken Sie im Tab **[!UICONTROL Verfolgung]** auf das Symbol **[!UICONTROL Details]**, um auf die **[!UICONTROL Planung]** des gewählten Versands zuzugreifen.

![Versandliste auf der Registerkarte „Audit“ mit der Schaltfläche „Detail“ zum Öffnen eines Versands, dessen Planungssymbol hervorgehoben ist](assets/mkg_dist_local_op_creation4c.png)

Im Fenster der **[!UICONTROL Planung]** können Kontakt- und Ausführungsdatum des Versands festgelegt werden.

![Dialogfeld „Planung“ mit ausgewählter Option „Versand planen“ und Berechnung des Kontaktdatums basierend auf zusätzlichen Feldern](assets/mkg_dist_local_op_creation4d.png)

Konfigurieren Sie bei Bedarf die Maximalgröße des Versands:

![Dialogfeld „Ausschlusseinstellungen“ mit dem Feld Versand beschränken auf, geöffnet von der Registerkarte &quot;Select-Zielausschlüsse“](assets/mkg_dist_local_op_creation4e.png)

Suchen Sie die HTML Ihres Versands. Gehen Sie beispielsweise zu **[!UICONTROL Versand > Aktuelle Bestellung > Zusätzliche Felder]** und nutzen Sie das Feld **[!UICONTROL Altersgruppe]**, um den Versand anhand des Alters der Zielgruppe zu suchen.

![Dialogfeld zur Feldauswahl mit dem zusätzlichen Datenfeld „Segmentcode“, eingefügt über „Nachricht“ und „Andere“](assets/mkt_dist_local_campaign_localize_html.png)

Speichern Sie Ihre Kampagnenvorlage. Sie steht Ihnen nun in der Ansicht **[!UICONTROL Kampagnenkits]** im Tab **[!UICONTROL Kampagnen]** zur Verfügung, indem Sie auf die Schaltfläche **[!UICONTROL Erstellen]** klicken.

![Kampagnenkits anzeigen mit der Schaltfläche Erstellen, wodurch das Dialogfeld Kampagnenkit mit Vorlage und Referenzkampagne geöffnet wird](assets/mkt_distr_9.png)

>[!NOTE]
>
>Kampagnenvorlagen und ihre allgemeine Konfiguration werden im Abschnitt [Vorlagen für Marketing-Kampagnen](../campaigns/marketing-campaign-templates.md) beschrieben.

## Kampagnenkit erstellen {#creating-the-campaign-package}

Damit die Kampagnenvorlage für die Lokalstellen zur Verfügung zu steht, muss sie der Liste hinzugefügt werden. Dazu muss die zentrale Agentur ein neues Paket erstellen.

Gehen Sie wie folgt vor:

1. Klicken Sie im Menü **[!UICONTROL Navigation]** der Rubrik **Kampagnen** auf den Link **[!UICONTROL Kampagnenkits]**.
1. Wählen Sie die **[!UICONTROL Erstellen]**-Schaltfläche aus.

   ![Dialogfeld des Kampagnenkits mit den Feldern „Vorlage“, „Referenzkampagne“, „Bezeichnung“, „Ordner“ und „Ausführungsplanung“](assets/mkg_dist_add_an_entry.png)

1. Im oberen Bereich des Fensters kann die [zuvor](#creating-a-local-campaign-template) definierte Kampagnenkit-Vorlage ausgewählt werden.

   Die Vorlage **[!UICONTROL Neues Kampagnenkit (localEmpty)]** kann standardmäßig für lokale Kampagnen genutzt werden.

1. Bestimmen Sie Titel und Speicherort des Kampagnenkits und legen Sie die Ausführungsplanung fest.

### Datum-Funktionen {#dates}

Beginn- und Enddatum bestimmen die Dauer der Sichtbarkeit der Kampagne in der Kampagnenkit-Liste.

Ab dem Verfügbarkeitsdatum können die Lokalstellen die Kampagne bestellen.

>[!CAUTION]
>
>Um an einer Kampagne teilnehmen zu können, muss diese vor dem Anmeldeschluss von der Lokalstelle bestellt werden.

Diese und andere Informationen sind über den Link in der den Lokalstellen gesendeten Benachrichtigungs-E-Mail zugänglich:

![Benachrichtigungs-E-Mail für neue Katalogeinträge mit Kampagnenlink, Paketzeitplan und Verfügbarkeitsdatum der Kampagne bestellen](assets/s_advuser_mkg_dist_local_notif.png)

### Zielgruppe {#audience}

Für eine lokale Kampagne kann die Zentralstelle die teilnehmenden Lokalstellen durch Ankreuzen der Option **[!UICONTROL Kampagnenkit auf gewisse Lokalstellen beschränken]** festlegen.

![Dialogfeld des Kampagnenkits mit hervorgehobener Option „Kampagnenkit auf mehrere Lokalstellen beschränken“](assets/s_advuser_mkg_dist_create_mutual_entry3.png)

### Ergänzende Konfigurationen {#additional-settings}

Nach der Speicherung kann die Zentralstelle das Kit über den **[!UICONTROL Bearbeiten]**-Tab verändern.

![Registerkarte „Bearbeiten“ des Kampagnenkits: Allgemeiner Abschnitt mit Link zu Validierungsparametern, Bestelloptionen und Ausführungsplanung](assets/mkg_dist_edit_kit.png)

Im Tab **[!UICONTROL Allgemein]** kann die Zentralstelle:

* den oder die Validierungsverantwortlichen des Kampagnenkits über den Link **[!UICONTROL Validierungsparameter...]** bestimmen,
* die Erfüllungsplanung überprüfen,
* Lokalstellen hinzufügen oder entfernen.

>[!NOTE]
>
>Standardmäßig kann jede Lokalstelle eine **lokale Kampagne** nur ein einziges Mal bestellen.
>   
>Kreuzen Sie die Option **[!UICONTROL Multiple Erstellung zulassen]** an, um einer Lokalstelle die Erstellung mehrerer lokaler Kampagnen auf Basis des Kampagnenkits zu ermöglichen.

![Registerkarte „Package-Bearbeitung“ der Kampagne mit aktivierter Option „Mehrfache Erstellung aktivieren“ und Liste der Lokalstellen](assets/mkg_dist_local_op_multi_crea.png)

### Benachrichtigungen {#notifications}

Wenn eine Kampagne verfügbar ist oder der Anmeldeschluss erreicht ist, erhalten die Benutzer der lokalen Benachrichtigungsgruppe eine Nachricht. Weitere Informationen hierzu finden Sie unter [Organisationseinheiten](about-distributed-marketing.md#organizational-entities).

## Kampagne bestellen {#ordering-a-campaign}

Kampagnenkits stehen Lokalstellen zur Verfügung, sobald sie validiert wurden und ihr Implementierungszeitraum begonnen hat. Lokalstellen werden per E-Mail informiert, wenn ein neues Kampagnenkit verfügbar ist (sobald dessen Verfügbarkeitsdatum erreicht ist).

>[!NOTE]
>
>Wenn bei der Erstellung des Kampagnenkits bestimmte Lokalstellen angegeben wurden, erhalten nur diese eine Benachrichtigung. Anderenfalls werden alle Lokalstellen benachrichtigt.

![E-Mail, die ein neues Paket benachrichtigt, ist verfügbar, mit dem Link Kampagne bestellen und Details zum Zeitplan des Pakets](assets/mkg_dist_local_op_notification.png)

Um eine von der Zentralstelle angebotene Kampagne nutzen zu können, muss die Lokalstelle den entsprechenden Kit bestellen.

Gehen Sie wie folgt vor:

1. Klicken Sie auf den Link **[!UICONTROL Kampagne bestellen]** in der Benachrichtigungs-E-Mail oder klicken Sie auf die entsprechende Schaltfläche in Ihrer Adobe Campaign-Konsole.

   Geben Sie Ihre ID und Ihr Passwort ein, um die Kampagne zu bestellen. Die Schnittstelle umfasst eine Reihe von Seiten, die in einer Web-Anwendung definiert sind.

1. Geben Sie auf der ersten Seite Informationen wie Bestelltitel und Kommentar ein und klicken Sie auf **[!UICONTROL Weiter]**.

   ![Web-Seite für Kampagnenbestellungen mit den Feldern „Bestellnummer“, „Lokalstelle“, „Bestelltitel“ und „Kommentar bestellen“ und „Weiter“](assets/mkg_dist_subscribe_step1.png)

1. Konfigurieren Sie die verfügbaren Parameter und bestätigen Sie die Bestellung.

1. Der Verantwortliche der der bestellenden Lokalstelle übergeordneten Organisationseinheit wird per E-Mail zur Validierung der Bestellung aufgefordert.

   ![Web-Seite zur Bestellvalidierung mit den Optionen „Akzeptieren“ und „Ablehnen“, Kommentarfeld und der Schaltfläche „Genehmigung“](assets/mkg_dist_subscribe_step3.png)

1. Die Informationen werden an die Lokal- und Zentralstelle zurückgegeben. Während jede Lokalstelle nur ihre eigenen Bestellungen sieht, kann die Zentralstelle alle Bestellungen aller Lokalstellen einsehen, wie im folgenden Beispiel gezeigt:

   ![Registerkarte „Kampagnenkit-Bestellungen“ mit vier Sommerkaufträgen mit Status „Verfügbar“, Kampagnen, Start- und Enddatum](assets/mkg_dist_subscribe_central_view.png)

   Die Benutzer können Details der Bestellung anzeigen lassen:

   ![Dashboard „Bestellung“ über die Liste „Bestellungen“ mit Status, Kampagnenkit, Lokalstelle und Kampagnendetails geöffnet](assets/mkg_dist_local_op_catalog_detail_1.png)

   Der Tab **[!UICONTROL Allgemein]** enthält alle von der Lokalstelle bei der Bestellung angegebenen Informationen:

   ![Registerkarte „Bestellbearbeitung“ mit Titel, Organisationseinheit, Status und dem von der Lokalstelle eingegebenen Kommentar](assets/mkg_dist_local_op_catalog_detail_1b.png)

1. Zum endgültigen Abschluss der Bestellung muss diese nun auch von der Zentralstelle validiert werden.

   ![Dashboard mit Status „Ausstehende Genehmigung“ und Schaltfläche „Abonnement genehmigen“ bestellen](assets/mkg_dist_local_op_catalog_detail_3.png)

   Weitere Informationen hierzu finden Sie im Abschnitt [Validierungsprozess](#approval-process).

1. Der lokale Benutzer wird daraufhin über die Verfügbarkeit der Kampagne informiert: Sie ist über die Liste der Kampagnenkits im Tab **Kampagnen** zugänglich. Die Kampagne kann dann verwendet werden. Weitere Informationen hierzu finden Sie unter [Auf Kampagnen zugreifen](accessing-campaigns.md).

   Die Option **[!UICONTROL Zielgruppenbestimmung bei Bestellvalidierung starten]** ermöglicht es der Lokalstelle, die Kampagne auszuführen, sobald die Bestellung validiert wurde.

   ![Kampagnenkits werden auf der Registerkarte „Kampagnen“ aufgelistet, wobei ein veröffentlichtes lokales Paket zur Verwendung verfügbar ist](assets/mkg_dist_local_op_catalog_use.png)

## Bestellung bestätigen {#approving-an-order}

Um die Bestellung einer Kampagne zu bestätigen, muss die Zentralstelle diese validieren.

Die über den entsprechenden Link im Tab **Kampagnen** zugängliche Übersicht **[!UICONTROL Kampagnenbestellungen]** informiert über den Status der Bestellungen und ermöglicht deren Validierung.

>[!NOTE]
>
>Solange eine Bestellung noch nicht validiert wurde, kann sie von lokalen Benutzern verändert werden.

### Validierungsprozess {#approval-process}

#### E-Mail-Benachrichtigung {#email-notification}

Wenn eine Lokalstelle eine Kampagne bestellt hat, werden die validierungsverantwortlichen Benutzer der Lokalstelle per E-Mail benachrichtigt, wie im folgenden Beispiel:

![Validierungs-E-Mail für Kampagnenbestellungen mit Link zum Akzeptieren oder Ablehnen, Details und Fristen für Bestellungen und Pakete](assets/mkg_dist_valid_notif_email.png)

>[!NOTE]
>
>Die Auswahl der Validierungsverantwortlichen wird im Abschnitt [Validierungsverantwortliche](#reviewers) beschrieben. Sie können die Bestellung annehmen oder ablehnen.

![Validierungs-Web-Seite mit ausgewähltem „Akzeptieren“, einem Kommentar und der Schaltfläche „Validieren“ bestellen](assets/mkg_dist_command_valid_web.png)

#### Genehmigen über die Client-Konsole {#approving-via-the-adobe-campaign-console}

Die Bestellung kann auch über die Client-Konsole in der Übersicht der Kampagnenbestellungen genehmigt werden. Um einen Auftrag zu genehmigen, wählen Sie ihn aus und klicken Sie auf **[!UICONTROL Bestellung genehmigen]**.

![Bestellen-Dashboard in der Konsole mit der Schaltfläche „Abonnement genehmigen“, wodurch das Dialogfeld „Genehmigung akzeptieren oder ablehnen“ geöffnet wird](assets/mkg_dist_local_order_valid.png)

>[!NOTE]
>
>Die Kampagne kann bis zum Verfügbarkeitsdatum der Kampagne bearbeitet und neu konfiguriert werden. Die Lokalstellen können die Kampagne auch durch Klicken auf die Schaltfläche **[!UICONTROL Abbrechen]** ablehnen.

#### Erstellen einer Kampagne {#creating-a-campaign}

Wenn eine Bestellung validiert wurde, kann es von der Lokalstelle konfiguriert und ausgeführt werden.

![Kampagnenkits enthalten die Status Genehmigt, Abgelehnt und In Bearbeitung. Der Kampagnen-Link wird angeklickt](assets/mkg_dist_mutual_op_created.png)

Weitere Informationen hierzu finden Sie unter [Auf Kampagnen zugreifen](accessing-campaigns.md).

### Ablehnung einer Validierung {#rejecting-an-approval}

Ein validierungsverantwortlicher Benutzer kann die Validierung eines Kampagnenkits oder einer Bestellung ablehnen.

![Aktion im Paketdialogfeld mit ausgewählter Option „Ablehnen“, Kommentarfeld und Genehmigungsschaltfläche](assets/mkg_dist_do_not_valid.png)

Wenn der validierungsverantwortliche Benutzer eine Bestellung ablehnt, werden die betroffenen Lokalstellen hiervon automatisch per E-Mail benachrichtigt. Die E-Mail enthält gegebenenfalls einen Kommentar des Validierers.

Informationen werden auf der Seite mit der Liste der Kampagnenkits oder auf der Kampagnenbestellseite angezeigt. Wenn sie Zugriff auf die Adobe Campaign-Client-Konsole haben, werden die Lokalstellen über diese Ablehnung informiert.

![Kampagnenkit-Liste mit hervorgehobenem Abzeichen für den Status „Abgelehnt“ in einem lokalen Kampagnenkit](assets/mkg_dist_do_not_valid_view.png)

Der Kommentar kann auf der Registerkarte **[!UICONTROL Bearbeiten > Verfolgung]** des Kampagnenkits eingesehen werden.

![Registerkarte „Kampagnenkit-Audit“ mit Validierungsjournal, das eine abgelehnte Aktion mit Kommentar-Spalte anzeigt](assets/mkg_dist_do_not_valid_tab.png)

### Validierung {#reviewers}

Die validierungsverantwortlichen Benutzer werden per E-Mail benachrichtigt, wenn eine Validierung erforderlich ist.

Für jede Lokalstelle werden Validierungsverantwortliche für die Kampagnenbestellungsvalidierung und die Kampagnenvalidierung ausgewählt. Weitere Informationen zur Auswahl lokaler Validierungsverantwortlicher finden Sie unter [Organisationseinheiten](about-distributed-marketing.md#organizational-entities).

>[!NOTE]
>
>Die Auswahl der validierungsverantwortlichen Benutzer ist nur möglich, wenn die Bestellung noch nicht validiert wurde.

### Abbruch einer Bestellung {#canceling-an-order}

Die Zentralstelle hat die Möglichkeit, eine Bestellung über die entsprechende Schaltfläche im Dashboard der Bestellung zu löschen und damit abzubrechen.**&#x200B;**

![Dashboard des Kampagnenkits mit hervorgehobenem Aktionsmenü für eine Bestellung und hervorgehobener Löschoption](assets/mkg_dist_local_op_cancel.png)

Die Kampagne wird daraufhin aus der Liste der **[!UICONTROL Kampagnenbestellungen]** entfernt.
