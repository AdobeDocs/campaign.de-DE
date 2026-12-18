---
title: Erstellen und Veröffentlichen einer Vorlagen für Transaktionsnachrichten
description: Erfahren Sie, wie Sie eine Vorlage für Transaktionsnachrichten erstellen und veröffentlichen
feature: Transactional Messaging
role: User
level: Beginner, Intermediate
exl-id: 858c9216-c5a0-4bf9-b4b0-91e403293f73
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/uHf2o7h-iEwuPhNgjT-sAOES0A-uzpye9UGgZkgxdOA'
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
  - id: d3b34fea-a110-482f-adb2-aae8d686bac8
    internal-label: Transactional messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1586'
ht-degree: 74%
---
# Erstellen und Veröffentlichen einer Vorlagen für Transaktionsnachrichten{#template-transactional-messages}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Vorlage und ihren Inhalt erstellen, mit Testadressen, der Vorschau und Testsendungen testen und dann veröffentlichen, um Nachrichten senden zu können, die mit Echtzeit- und Batch-Ereignissen verknüpft sind.

>[!ENDSHADEBOX]

Jedes Ereignis kann eine personalisierte Nachricht auslösen. Dazu müssen Sie für jeden Ereignistyp eine passende Nachrichtenvorlage erstellen. Vorlagen enthalten die notwendigen Informationen zur Personalisierung der Transaktionsnachricht. Sie können Vorlagen auch verwenden, um die Vorschau der Nachricht zu testen und einen Testversand an Testadressen zu senden, bevor Sie an die endgültige Zielgruppe versenden.

## Vorlage erstellen{#create-message-template}

Gehen Sie wie folgt vor, um eine Nachrichtenvorlage zu erstellen:

1. Wechseln Sie zum Knoten **[!UICONTROL Message Center > Transaktionsnachrichten-Vorlagen]** im Adobe Campaign-Navigationsbaum.
1. Klicken Sie mit der rechten Maustaste in die Liste der Vorlagen und wählen Sie **[!UICONTROL Neu]** im Kontextmenü aus oder klicken Sie direkt auf die Schaltfläche **[!UICONTROL Neu]** oberhalb der Liste.

   ![Neue Schaltfläche in der Liste der Transaktionsnachrichten-Vorlagen, mit der eine Nachrichtenvorlage erstellt wird](assets/messagecenter_create_model_001.png)

1. Wählen Sie im Versand-Assistenten die Versandvorlage aus, die dem gewünschten Kommunikationskanal entspricht.

   ![Liste der Versandvorlagen mit Android-, Briefpost-, E-Mail-, iOS- und mobilen Transaktionsnachrichtenvorlagen](assets/messagecenter_create_model_002.png)

1. Ändern Sie bei Bedarf den Titel.
1. Wählen Sie den Ereignistyp aus, der der zu sendenden Nachricht entspricht. Ereignistypen, die zur Verarbeitung durch Adobe Campaign bestimmt sind, müssen zuvor erstellt werden. [Weitere Informationen](../send/transactional.md#create-event-types)

   ![Dropdown-Liste „Ereignistyp“ im Fenster „Neuer Versand von Transaktionsnachrichten“ mit den Ereignistypen „Kauf“ und „Befehl“](assets/messagecenter_create_model_003.png)

   >[!CAUTION]
   >
   >Ein Ereignistyp sollte nie mit mehr als einer Vorlage verknüpft werden.

1. Geben Sie die Art sowie eine Beschreibung der Vorlage an und klicken Sie auf **[!UICONTROL Fortfahren]**, um den Nachrichteninhalt zu erstellen.

## Inhalt erstellen{#create-message-content}

Die Definition des Inhalts der Transaktionsnachricht entspricht der für alle Sendungen in Adobe Campaign. So können Sie z. B. für einen E-Mail-Versand Inhalte im HTML- oder Textformat erstellen, Anhänge hinzufügen oder das Versandobjekt personalisieren. [Weitere Informationen](../start/create-message.md).

>[!CAUTION]
>
>Die in der Nachricht enthaltenen Bilder müssen öffentlich zugänglich sein. Adobe Campaign verfügt über keinen Mechanismus zum Hochladen von Bildern für Transaktionsnachrichten.\
>Im Gegensatz zu JSSP oder webApp bietet `<%=` keine standardmäßige Escape-Funktion.
>
>Sie müssen alle Daten, die aus dem Ereignis stammen, ordnungsgemäß maskieren. Dieses Escape-Sequenz hängt davon ab, wie dieses Feld verwendet wird. Verwenden Sie beispielsweise innerhalb einer URL encodeURIComponent. Für eine Anzeige im HTML-Code, können Sie escapeXMLString verwenden.

Nachdem Sie Ihren Nachrichteninhalt definiert haben, können Sie Ereignisinformationen in den Nachrichtentext integrieren und ihn personalisieren. Ereignisinformationen werden mithilfe von Personalisierungs-Tags in den Text eingefügt.

![HTML-Inhaltseditor, bei dem das Menü Nachricht geöffnet ist, um Personalisierungsfelder in eine Transaktionsnachricht einzufügen](assets/messagecenter_create_content.png)

* Alle Personalisierungsfelder stammen aus der Payload.
* Es ist möglich, in einer Transaktionsnachricht auf einen oder mehrere Gestaltungsbausteine zu verweisen. <!--The block content will be added to the delivery content during the publication to the execution instance.-->

Gehen Sie wie folgt vor, um Personalisierungsfelder in einen E-Mail-Nachrichteninhalt einzufügen:

1. Klicken Sie in der Nachrichtenvorlage auf den Tab, der dem E-Mail-Format entspricht (HTML oder Text).
1. Verfassen Sie den Inhalt der Nachricht.
1. Fügen Sie das Personalisierungsfeld mithilfe des Menüs **[!UICONTROL Echtzeit-Ereignisse > Ereignis-XML]** ein.

   ![Menü „Echtzeit-Ereignisse“ mit ausgewählter Ereignis-XML zum Einfügen eines Ereignis-Personalisierungs-Tags in den HTML-Inhalt](assets/messagecenter_create_custo_1.png)

1. Geben Sie den Tag unter Verwendung der folgenden Syntax ein: **element name**.@**attribute name**, wie unten gezeigt.

   ![Ereignispersonalisierungs-Tags im HTML-Inhalt unter Verwendung des Elementnamens und der Attributsyntax, ein Tag unterstrichen](assets/messagecenter_create_custo_2.png)

## Testen der Transaktionsnachrichtenvorlage {#test-message-template}

### Hinzufügen von Testadressen{#add-seeds}

Mit einer Testadresse können Sie eine Vorschau Ihrer Nachricht anzeigen, einen Testversand senden und die Personalisierung der Nachricht testen, bevor Sie die Nachricht senden. Testadressen sind mit dem Versand verknüpft und können nicht für andere Sendungen verwendet werden.

1. Klicken Sie in der Transaktionsnachrichten-Vorlage auf die Registerkarte **[!UICONTROL Testadressen]** und dann auf die Schaltfläche **[!UICONTROL Hinzufügen]**.

   ![Registerkarte „Testadressen“ der Vorlage mit hervorgehobener Schaltfläche „Hinzufügen“](assets/messagecenter_create_seed_1.png)

1. Weisen Sie eine Bezeichnung zur einfachen späteren Auswahl zu und geben Sie dann die Testadresse ein (E-Mail oder Mobiltelefon je nach Kommunikationskanal).

1. Externe Kennung eingeben: In diesem optionalen Feld können Sie einen Geschäftsschlüssel eingeben (eindeutige Kennung, Name und E-Mail usw.), den alle Anwendungen auf Ihrer Website gemeinsam verwenden und zur Identifikation von Profilen nutzen. Wenn dieses Feld auch in der Adobe Campaign-Marketing-Datenbank vorhanden ist, können Sie ein Ereignis mit einem Profil in der Datenbank abstimmen.

   ![Dialogfeld für Testadressen mit ausgefüllten Feldern für Titel, E-Mail und externe Kennung](assets/messagecenter_create_seed_2.png)

1. Fügen Sie Testdaten ein. [Weitere Informationen zu Personalisierungsdaten finden Sie in der Dokumentation zu Campaign Classic v7](https://experienceleague.adobe.com/en/docs/campaign-classic/using/transactional-messaging/testing-message-templates#personalization-datal){target="_blank"}.

   ![Dialogfeld der Testadresse mit Testdaten im Abschnitt Inhalt, in XML für den Ereigniskontext geschrieben](assets/messagecenter_create_custo_3.png)

1. Klicken Sie auf **[!UICONTROL OK]**, um die Erstellung der Testadresse zu bestätigen.

1. Wiederholen Sie diesen Vorgang, um beliebig viele weitere Testadressen zu erstellen.

   ![Registerkarte „Testadressen“ mit drei für die Vorlage „Kaufversand“ erstellten Testadressen](assets/messagecenter_create_seed_6.png)

Sobald die Adressen erstellt wurden, können Sie eine Vorschau der Nachricht und ihrer Personalisierung erzeugen.

<!--
### Add personalization data{#personalization-data}

You can add data in the message template to test transactional message personalization. This will allow you to generate a preview or send a proof. If you install the **Deliverability** module, this data allows you to display a rendering of the messages for various desktop, web or mobile clients.

The purpose of this data is to test your messages before their final delivery. These messages do not coincide with actual data to be processed by Message Center.

However, the XML structure must be identical to that of the event stored in the execution instance, as shown below.

![](assets/messagecenter_create_custo_4.png)

This information enables you to personalize message content using personalization tags.

1. In the message template, click the **[!UICONTROL Seed addresses]** tab.
1. In the event content, enter the test information in XML format.

   ![](assets/messagecenter_create_custo_3.png)
-->

### Vorschau für Transaktionsnachricht anzeigen{#transactional-message-preview}

Nach der Erstellung einer oder mehrerer Testadressen sowie des Nachrichteninhalts können Sie eine Vorschau Ihrer Nachricht erzeugen und ihre Personalisierung überprüfen:

1. Klicken Sie in der Nachrichtenvorlage auf die Registerkarte **[!UICONTROL Vorschau]** und wählen Sie dann in der Dropdown-Liste eine **[!UICONTROL Testadresse]** aus.

   ![Registerkarte „Vorschau“ mit geöffnetem Menü „Personalisierung testen“ und ausgewählter Testadresse](assets/messagecenter_preview_1.png)

1. Wählen Sie eine der vorab erstellten Testadressen aus, um die personalisierte Nachrichtenvorschau zu erzeugen.

   ![Auswahldialogfeld für Testadressen und Vorschau mit personalisiertem Nachrichteninhalt](assets/messagecenter_create_seed_7.png)

### Durchführen eines Testversands {#send-proof}

Mithilfe von Testadressen haben Sie die Möglichkeit, vor dem eigentlichen Versand einen Testversand durchzuführen.

Das Senden eines Testversands erfolgt nach demselben Verfahren wie bei jedem Versand.

Weitere Informationen zu Testsendungen finden Sie unter [Testversand durchführen](../send/preview-and-proof.md#proofs-send).

Um jedoch einen Testversand einer Transaktionsnachricht zu senden, müssen Sie die folgenden Vorgänge ausführen:

* Erstellen Sie eine oder mehrere [Testadressen](#add-seeds) mit Personalisierungstestdaten.
* Nachrichteninhalt erstellen

Gehen Sie zur Durchführung des Testversands wie folgt vor:

1. Klicken Sie auf die Schaltfläche **[!UICONTROL Testversand]** im Versandfenster.
1. Analysieren Sie den Versand.
1. Korrigieren Sie eventuelle Fehler und bestätigen Sie den Versand.

   ![Durchführen der Versandvorbereitung in einem Testversanddialogfeld mit den zu sendenden Nachrichten und Schaltfläche „Versand bestätigen“](assets/messagecenter_send_proof_001.png)

1. Stellen Sie sicher, dass die Nachricht an die Testadresse geschickt wurde und der Inhalt Ihren Konfigurationen entspricht.

   ![Erhaltene Korrekturabzugs-E-Mail mit Personalisierungswerten aus den Daten der Testadresse unterstrichen](assets/messagecenter_send_proof_002.png)

Die Testsendungen können im Tab **[!UICONTROL Verfolgung]** jeder Vorlage eingesehen werden.

![Registerkarte „Audit“ der Vorlage, auf der die gesendeten Testsendungen mit den zu sendenden Nachrichten, verarbeiteten Nachrichten und der Erfolgsanzahl aufgelistet sind](assets/messagecenter_send_proof_003.png)

#### Wechsel von [!DNL Campaign Classic] v7 {#transition-from-v7}

Wenn Sie [von Campaign Classic v7 wechseln](../start/v7-to-v8.md), durchlaufen alle Sendungen den Mid-Sourcing(MID)-Server.

Bei der Erstellung einer Transaktionsnachrichtenvorlage ist jedoch das Routing, das für eine erfolgreiche Verwendung der Vorlage erforderlich ist, der **interne E-Mail-Versand**. Dieses Routing verhindert den Versand von Testsendungen.

Um einen Testversand für Ihre Transaktionsnachrichtenvorlage durchzuführen, müssen Sie daher das Routing vom internen E-Mail-Versand zum **Mid-Sourcing-Routing-Konto** ändern.

![Registerkarte „Allgemein“ der Versandeigenschaften mit ausgewähltem Routing-Feld und E-Mail-Routing mit Mid-Sourcing-Konto](assets/messagecenter_send_proof_004.png)

Nach dem Versand der Testsendungen müssen Sie das Routing zurück zum internen E-Mail-Versand ändern, bevor Sie die Transaktionsnachrichtenvorlage veröffentlichen.

## Veröffentlichen der Vorlage {#publish-message-template}

Wenn die erstellte Nachrichtenvorlage<!-- on the control instance--> vollständig ist, können Sie sie veröffentlichen, wodurch Sie Nachrichten versenden können, die mit Echtzeit- und Batch-Ereignissen verknüpft sind.

<!--
This process will also publish it on all execution instances.

NOTE: When publishing transactional message templates, typology rules are also automatically published on the execution instances.

Publication lets you automatically create two message templates on the execution instances, which will allow you to send messages linked to real-time and batch events.
-->

>[!CAUTION]
>
>Wenn Sie an einer Vorlage Änderungen vornehmen, stellen Sie sicher, dass Sie sie erneut veröffentlichen, damit diese Änderungen während des Versands der Transaktionsnachricht wirksam werden.

1. Gehen Sie im Navigationsbaum zum Ordner **[!UICONTROL Message Center > Transaktionsnachrichtenvorlagen]**.
1. Wählen Sie die Vorlage aus, die Sie veröffentlichen möchten<!--on your execution instances-->.
1. Klicken Sie auf **[!UICONTROL Veröffentlichen]**.

   ![Das Veröffentlichen des Vorlagendialogfelds mit Prozess abgeschlossen und das Protokoll der Veröffentlichung, nachdem auf Veröffentlichen geklickt wurde](assets/messagecenter_publish_template.png)

Nach Abschluss der Veröffentlichung werden die beiden Nachrichtenvorlagen, die auf die Echtzeit- und Batch-Ereignisse angewendet werden, im Ordner **[!UICONTROL Administration > Produktion > Message Center-Ausführung > Standard > Transaktionsnachrichten-Vorlagen]** erstellt.

![Veröffentlichte Vorlage in der Liste und die beiden bereitgestellten Vorlagen im Ausführungsordner des Message Centers](assets/messagecenter_deployed_model.png)

Sobald eine Vorlage veröffentlicht wurde und das entsprechende Ereignis ausgelöst wird, erhält Adobe Campaign<!--execution instance--> das Ereignis, verknüpft es mit der Transaktionsvorlage und sendet die entsprechende Transaktionsnachricht an jeden Empfänger.

<!--
>[!NOTE]
>
>If you replace an existing field of the transactional message template, such as the sender address, with an empty value, the corresponding field on the execution instance(s) will not be updated once the transactional message is published again. It will still contain the previous value.
>
>However, if you add a non-empty value, the corresponding field will be updated as usual after the next publication.
-->

## Veröffentlichung einer Vorlage aufheben

Sobald eine Nachrichtenvorlage <!--on the execution instances--> veröffentlicht wurde, kann die Veröffentlichung aufgehoben werden.

* Eine veröffentlichte Vorlage kann weiterhin aufgerufen werden, wenn das entsprechende Ereignis ausgelöst wird. Wenn Sie eine Nachrichtenvorlage nicht mehr verwenden, wird deshalb empfohlen, deren Veröffentlichung aufzuheben. Damit wird verhindert, dass versehentlich unerwünschte Transaktionsnachrichten gesendet werden.

  Gehen wir beispielsweise davon aus, dass Sie eine Nachrichtenvorlage veröffentlicht haben, die Sie nur für Weihnachtskampagnen verwenden. Sie können die Veröffentlichung der Vorlage nach der Weihnachtszeit aufheben und im nächsten Jahr erneut veröffentlichen.

* Zudem können Sie keine Transaktionsnachrichten-Vorlagen löschen, die den Status **[!UICONTROL Veröffentlicht]** aufweisen. In diesem Fall müssen Sie die Veröffentlichung der Vorlage zuerst aufheben.

Gehen Sie wie folgt vor, um die Veröffentlichung einer Transaktionsnachrichten-Vorlage aufzuheben.

1. Navigieren Sie zum Ordner **[!UICONTROL Message Center > Transaktionsnachrichten-Vorlagen]**.
1. Wählen Sie die Vorlage aus, deren Veröffentlichung aufgehoben werden soll.
1. Klicken Sie auf **[!UICONTROL Veröffentlichung aufheben]**.
1. Klicken Sie auf **[!UICONTROL Starten]**.

![Veröffentlichung des Vorlagendialogfelds mit der Schaltfläche „Start“ rückgängig machen, geöffnet über die Schaltfläche „Veröffentlichung rückgängig machen“ einer veröffentlichten Vorlage](assets/message-center-unpublish.png)

Der Status der Transaktionsnachrichten-Vorlage ändert sich von **[!UICONTROL Veröffentlicht]** in **[!UICONTROL In Bearbeitung]**.

Nach Abschluss der Aufhebung der Veröffentlichung:

* Beide Nachrichtenvorlagen (auf Batch- und Echtzeit-Ereignisse angewendet) werden gelöscht<!-- from each execution instance-->.

  Sie werden im Ordner **[!UICONTROL Administration > Produktion > Message Center > Standard > Transaktionsnachrichten-Vorlagen]** nicht mehr angezeigt.

* Nachdem die Veröffentlichung einer Vorlage aufgehoben wurde, können Sie sie löschen<!-- from the control instance-->.

  Wählen Sie dazu die gewünschte Vorlage aus der Liste aus und klicken Sie oben rechts im Bildschirm auf die Schaltfläche **[!UICONTROL Löschen]**.
