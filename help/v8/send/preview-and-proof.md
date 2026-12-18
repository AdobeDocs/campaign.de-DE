---
title: Erstellen einer E-Mail-Vorschau und Testen einer E-Mail
description: Erfahren Sie, wie Sie Ihren Versand vor dem Senden validieren
feature: Personalization
role: User
level: Beginner
exl-id: 5b9fa90c-c23e-47a7-b2ca-de75da4da2ab
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/uVVmB-6U7nTrC0ypEHAINNtp5tcE0gr8ambKwDK56ls'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '911'
ht-degree: 77%
---
# Erstellen einer E-Mail-Vorschau und Testen einer E-Mail {#preview-test}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Vorschau Ihres E-Mail-Inhalts anzeigen, Testversand-Empfänger definieren, Testsendungen durchführen und Testversand-Eigenschaften festlegen können, damit Sie mögliche Fehler im Nachrichteninhalt oder in den Personalisierungseinstellungen erkennen können.

>[!ENDSHADEBOX]

Sobald der Nachrichteninhalt definiert worden ist, können Sie ihn mithilfe von Testprofilen in der Vorschau sehen und testen. Wenn Sie [personalisierte Inhalte](personalize.md) eingefügt haben, können Sie mithilfe von Testprofildaten überprüfen, wie diese Inhalte in der Nachricht angezeigt werden. Zusätzlich können Sie Testsendungen an Testprofile durchführen, um mögliche Fehler im Nachrichteninhalt oder in den Personalisierungseinstellungen zu erkennen. Bei jeder Änderung sollte ein Testversand durchgeführt werden, um den aktuellen Inhalt zu validieren.

## Inhaltsvorschau {#preview-content}

Bevor Sie Testsendungen durchführen, sollten Sie den Nachrichteninhalt im Vorschaubereich des Versandfensters überprüfen.

Gehen Sie wie folgt vor, um eine Vorschau des Nachrichteninhalts anzuzeigen:

1. Navigieren Sie zur Registerkarte **Vorschau** des Versands.
1. Klicken Sie auf **[!UICONTROL Personalisierung testen]**, um ein Profil zum Ausfüllen der Personalisierungsdaten auszuwählen. Sie können eine bestimmte Empfängerin bzw. einen Empfänger in der Datenbank oder eine Testadresse auswählen oder ein Profil aus der Zielpopulation auswählen, sofern diese bereits definiert worden ist. Sie können den Inhalt auch ohne Personalisierung überprüfen.

   ![Personalisierungsmenü testen auf der Registerkarte „Vorschau“: Empfänger, Testadresse, Zielgruppe des Versands, keine Personalisierung](assets/test-personalization.png)

1. Die Vorschau wird erzeugt, damit Sie das Rendern der Nachricht überprüfen können. In der Nachrichtenvorschau werden personalisierte Elemente durch die ausgewählten Testprofildaten ersetzt.

   ![E-Mail-Vorschau mit Betreff und Überschrift, die mit dem ausgewählten Vornamen des Testprofils personalisiert wurden](assets/test-personalization-with-a-recipient.png)

1. Wählen Sie weitere Testprofile aus, um das E-Mail-Rendering für jede Variante Ihrer Nachricht in der Vorschau anzuzeigen.

## Durchführen eines Testversands {#send-proofs}

Bei E-Mail-Sendungen können Sie Testsendungen durchführen, um Ihren Nachrichteninhalt zu überprüfen. Mit Testsendungen können Sie den Ausschluss-Link, die Mirrorseite und andere Links testen, die Nachricht validieren, die Anzeige von Bildern überprüfen und mögliche Fehler erkennen. Außerdem können Sie das Design und die Darstellung auf verschiedenen Geräten testen.

Ein Testversand dient der Validierung einer Nachricht, bevor sie an die Haupt-Zielgruppe gesendet wird. Die Empfängerinnen und Empfänger des Testversands sind für die Validierung der Nachricht verantwortlich: Rendering, Inhalt, Personalisierungseinstellungen, Konfiguration.

### Testversand-Empfängerinnen und -Empfänger {#proofs-recipients}

Die Testversand-Zielgruppe kann in der Versandvorlage oder versandspezifisch definiert werden. Navigieren Sie in beiden Fällen über den Link **[!UICONTROL An]** zum Bildschirm der Zielgruppenbestimmung und wählen Sie die Registerkarte **[!UICONTROL Testversand-Zielgruppe]** aus.

![Dialogfeld &quot;Select-Zielgruppe“, Registerkarte „Testversand-Zielgruppe“, mit der Dropdown-Liste „Zielgruppenbestimmungsmodus“ und der Schaltfläche „Hinzufügen“](assets/target-of-proofs.png)

Der Typ der Testversand-Zielgruppe wird aus der Dropdown-Liste **[!UICONTROL Zielgruppenbestimmungsmodus]** ausgewählt.

* Verwenden Sie die Option **[!UICONTROL Bestimmung einer speziellen Testversand-Zielgruppe]**, um die Empfängerinnen und Empfänger in der Datenbank als die Testversand-Zielgruppe auszuwählen.
* Verwenden Sie die Option **[!UICONTROL Adressersetzung]** zur Eingabe der E-Mail-Adressen und zur Validierung des Inhalts mithilfe der Zielgruppen-Empfängerdaten. Die Ersatzadressen können manuell eingegeben oder aus der Dropdown-Liste ausgewählt werden. Die zugehörige [Auflistung](../config/enumerations.md) ist **Ersatzadresse (rcpAddress)**.

  Standardmäßig wird die Ersetzung nach dem Zufallsprinzip durchgeführt. Sie können jedoch eine bestimmte Empfängerin oder einen bestimmten Empfänger aus der Hauptzielgruppe über das **[!UICONTROL Detail]**-Symbol auswählen.

  ![Adressenmodus mit Testversand-Adressen durch das Detailsymbol zur Auswahl eines bestimmten Profils ersetzen](assets/target-of-proofs-substitution-details.png){width="800"}

  Wählen Sie die Option **[!UICONTROL Profil auswählen (muss Teil der Zielgruppe sein)]** und wählen Sie eine Empfängerin oder einen Empfänger aus.

  ![Dialogfeld für eigenständige Testversand-Empfänger mit der Profiloption Select a und einer aus der Liste ausgewählten Empfängerin oder einem Empfänger](assets/target-of-proofs-substitution.png){width="800"}


* Verwenden Sie die Option **[!UICONTROL Testadressen]** zur Verwendung von Testadressen als Testversand-Zielgruppe. Diese Adressen können aus einer Datei importiert oder manuell eingegeben werden.

  >[!NOTE]
  >
  >Testadressen gehören nicht zur Standard-Empfängertabelle (nms:recipient), sondern werden in einer separaten Tabelle erstellt. Wenn Sie die Empfängertabelle um neue Daten erweitern, müssen Sie die Testadressen-Tabelle ebenfalls um die gleichen Daten erweitern.

  Weitere Informationen zu Testadressen finden Sie unter [Erstellen von Testprofilen in Campaign](../audiences/test-profiles.md).

* Verwenden Sie die Option **[!UICONTROL Spezifische Zielgruppen und Testadressen]** zur Kombination von Testadressen und spezifischen E-Mail-Adressen. Die entsprechenden Konfigurationen werden dann in zwei separaten Unterregisterkarten definiert.

### Durchführen eines Testversands {#proofs-send}

Gehen Sie wie folgt vor, um einen Testversand durchzuführen:

1. Klicken Sie im Bildschirm zur Nachrichtendefinition auf die Schaltfläche **[!UICONTROL Testversand durchführen]**.
1. Überprüfen Sie im Fenster **[!UICONTROL Testversand durchführen]** die Empfängerinnen und Empfänger des Testversands.
1. Klicken Sie auf **[!UICONTROL Analysieren]**, um die Vorbereitung der Testversand-Nachricht zu starten.

   ![Durchführen eines Testversands mit Ersatzadressen und Ausführung des Versandanalyseprotokolls nach dem Klicken auf „Analysieren“](assets/send-proof-analyze.png){width="800"}

1. Sobald die Versandvorbereitung abgeschlossen ist, verwenden Sie die Option **[!UICONTROL Versand bestätigen]**, um mit dem Versand von Testversandnachrichten zu beginnen.

Navigieren Sie zur Registerkarte **[!UICONTROL Audit]** des Versands, um den Versand der Testsendungen zu überprüfen.

Es wird empfohlen, nach jeder Änderung am Nachrichteninhalt Testsendungen durchzuführen.

>[!NOTE]
>
>Bei Testsendungen ist der Link zur Mirrorseite nicht aktiv. Er wird nur in den endgültigen Nachrichten aktiviert.

### Eigenschaften des Testversands {#proofs-properties}

Die Eigenschaften des Testversands werden im Fenster mit den Versandeigenschaften auf der Registerkarte **[!UICONTROL Erweitert]** festgelegt. Klicken Sie auf den Link **[!UICONTROL Testversandeigenschaften...]**, um die Parameter und den Titel der Testsendungen zu definieren. Sie können wählen, Folgendes beizubehalten:

* Doppelte Adressen im Testversand
* Adressen auf der Blockierungsliste im Testversand
* In Quarantäne befindliche Adressen im Testversand

Standardmäßig werden Testversandnachrichten durch die Variable `Proof #N` im Betreff identifiziert. Dabei ist `N` die Nummer des Testversands. Diese Nummer wird bei jeder Analyse des Testversands erhöht. Sie können das Präfix `proof` bei Bedarf ändern.

![Dialogfeld „Eigenschaften von Korrekturabzügen“ auf der Registerkarte „Erweitert“ mit Korrekturabzugsoptionen und dem Feld „Titelpräfix“, das auf „Korrekturabzug“ gesetzt ist](assets/proof-parameters.png){width="800"}


## Anleitungsvideo {#video-proof}

Hier erfahren Sie, wie Sie einen E-Mail-Testversand durchführen und validieren.

>[!VIDEO](https://video.tv.adobe.com/v/3447008?captions=ger)
