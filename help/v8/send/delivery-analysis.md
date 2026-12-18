---
title: Versandanalyse
description: Erfahren Sie, wie Sie Ihren Versand vorbereiten und überprüfen
feature: Personalization
role: User
level: Beginner
exl-id: 1526048d-9f02-4853-948f-8fb618670dbd
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/A1EyDmVc2Y7okJFeFT7lsckZm8-IFDD-XFIqpb-Q7v8'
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '840'
ht-degree: 83%
---
# Versandanalyse {#analyze-delivery}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die Versandanalyse starten, ihre Ergebnisse lesen und die Analyseeinstellungen und Validierungsmodi konfigurieren, damit Sie die Analyse ohne Risiko starten oder abbrechen können.

>[!ENDSHADEBOX]

Die Analyse ist der Versandvorbereitungsschritt. Sie kann gestartet werden, sobald Ihre Zielgruppe definiert wurde und der Nachrichteninhalt bereit ist und getestet wurde. Bei der Versandanalyse wird die Zielpopulation berechnet und der Versandinhalt vorbereitet. Sobald sie abgeschlossen ist, ist der Versand startbereit.

## Starten der Analyse {#start-the-analysis}

Stellen Sie zur Vorbereitung des Versands sicher, dass der Versandinhalt und die Zielgruppe definiert wurden, und führen Sie dann die folgenden Schritte aus:

1. Klicken Sie im Versandfenster auf die Schaltfläche **[!UICONTROL Senden]**.
1. Wählen Sie **[!UICONTROL Sendungen schnellstmöglich abschicken]** aus, um die Zielgruppe-Berechnung und Inhaltsvorbereitung für einen sofortigen Versand durchzuführen. Sie können den Versand auch auf einen späteren Zeitpunkt verschieben oder eine Schätzung der Population abrufen, ohne den Inhalt vorzubereiten.

   ![Senden an die Hauptzielgruppe des Versands, wobei „Versand so bald wie möglich“ ausgewählt ist, plus Schaltfläche „Analysieren“](assets/delivery-analysis-start.png)

1. Klicken Sie auf **[!UICONTROL Analysieren]**, um die Analyse manuell zu starten. Die Fortschrittsleiste zeigt den Fortschritt der Analyse an.

   Bei der Versandanalyse wird ein Satz von Kontrollregeln angewendet. Diese Regeln werden in einer **Typologie** definiert, die auf der Registerkarte **[!UICONTROL Typologie]** in den Versandeigenschaften ausgewählt wird. Weitere Informationen zu Typologien finden Sie unter [Erste Schritte mit Kampagnentypologien](../../automation/campaign-opt/campaign-typologies.md).

   Standardmäßig umfasst die Analyse für E-Mails die folgenden Punkte:

   * Validierung des Betreffs,
   * Validierung von URLs und Bildern,
   * Validierung der URL-Titel,
   * Validierung des Abmelde-Links,
   * Prüfung der Testversandgröße,
   * Prüfung der Gültigkeitsdauer,
   * Prüfung der Schub-Planung.


1. Es ist jederzeit möglich, die Analyse durch Klicken auf die Schaltfläche **[!UICONTROL Stoppen]** zu unterbrechen.

   In der Vorbereitungsphase werden keine Nachrichten gesendet. Sie können die Analyse daher ohne Risiko starten oder abbrechen.

   >[!IMPORTANT]
   >
   >Beim Ausführen friert die Analyse den Versand (oder Testversand) ein. Auf jede Änderung am Versand (oder Testversand) muss eine weitere Analyse folgen, bevor sie anwendbar wird.

   Nach Abschluss der Analyse wird im oberen Bereich des Fensters angezeigt, ob die Sendungsvorbereitung abgeschlossen wurde oder ob Fehler aufgetreten sind. Alle Validierungsschritte, Warnungen und Fehler werden aufgelistet. Farbige Symbole zeigen den Nachrichtentyp an:

   * Ein blaues Symbol steht für eine informative Nachricht.
   * Ein gelbes Symbol steht für einen nicht kritischen Verarbeitungsfehler.
   * Ein rotes Symbol steht für einen kritischen Fehler, der die Durchführung des Versands verhindert.

   ![Analyseergebnisse: Vorbereitung abgeschlossen, 22 zu sendende Nachrichten, Protokoll mit Warnung und Schaltfläche „Versand bestätigen“](assets/delivery-analysis-results.png){width="800"}

1. Klicken Sie auf **[!UICONTROL Schließen]**, um Fehler (falls vorhanden) zu korrigieren. Nachdem Sie die Änderungen vorgenommen haben, starten Sie die Analyse neu, indem Sie auf **[!UICONTROL Analysieren]** klicken.

   >[!NOTE]
   >
   >Klicken Sie auf den Link **[!UICONTROL Hauptzielgruppe des Versands ändern]**, wenn die Anzahl der zu sendenden Nachrichten nicht Ihren Erwartungen entspricht. Mit dieser Option können Sie die Definition der Zielpopulation ändern und die Analyse neu starten.
   >

1. Nachdem Sie das Ergebnis der Analyse geprüft haben, klicken Sie auf **[!UICONTROL Versand bestätigen]**, um die Nachricht an die Hauptzielgruppe zu senden.


## Analyseeinstellungen {#analysis-settings}

Navigieren Sie zur Registerkarte **[!UICONTROL Analyse]** in den Versandeigenschaften, um die Einstellungen für die Nachrichtenvorbereitung während der Analysephase zu definieren.

![Registerkarte „Analyse“ der Versandeigenschaften mit Titel- und Code-Optionen, dem auf „Manuell“ gesetzten Validierungsmodus und den FFDA-Einstellungen](assets/delivery-properties-analysis-tab.png){width="800"}

Folgende Optionen stehen zur Verfügung:

* **[!UICONTROL Titel und Versandcode]**: Die Optionen in diesem Abschnitt werden bei der Versandanalyse zur Berechnung der Werte dieser Felder verwendet. Das Feld **[!UICONTROL Ausführungsordner bei der Versandanalyse berechnen]** berechnet den Namen des Ordners, der in der Analysephase diese Versandaktion enthält.

* **[!UICONTROL Validierungsmodus]**: In diesem Feld können Sie nach Abschluss der Analyse einen manuellen oder automatischen Versand definieren.

  Wenn bei der Analyse Warnungen erzeugt werden (z. B. wenn im Betreff des Versands bestimmte Zeichen mit einem Akzent versehen wurden usw.), können Sie den Versand so konfigurieren, dass festgelegt wird, ob er trotzdem ausgeführt werden soll oder nicht. Standardmäßig müssen Benutzende den Nachrichtenversand am Ende der Analysephase bestätigen: Hierbei handelt es sich um eine **manuelle** Validierung.

  In der Dropdown-Liste des entsprechenden Felds

  stehen folgende Validierungsmodi zur Verfügung:

  * **[!UICONTROL Manuell]**: Am Ende der Analysephase muss der Benutzer die Absendung bestätigen, um die Nachrichten abzuschicken. Klicken Sie dazu auf die Schaltfläche **[!UICONTROL Start]**, um den Versand zu starten.
  * **[!UICONTROL Halbautomatisch]**: Die Nachrichten werden automatisch abgeschickt, wenn die Analysephase ohne Warnhinweise abschließt.
  * **[!UICONTROL Automatisch]**: Die Nachrichten werden unabhängig vom Ergebnis der Analysephase automatisch abgeschickt.

* **[!UICONTROL Auftrag in einem separaten Prozess starten]**: Mit dieser Option können Sie die Versandanalyse in einem separaten Prozess durchführen. Standardmäßig verwendet die Analysefunktion den Prozess des Adobe Campaign-Anwendungs-Servers (nlserver web). Durch Ankreuzen dieser Option stellen Sie sicher, dass die Analyse selbst im Falle eines Problems mit dem Anwendungs-Server vollständig durchgeführt wird.
* **[!UICONTROL Zielbestimmungs- und Personalisierungsabfragen im Protokoll speichern]**: Mit dieser Option werden in der Analysephase die SQL-Abfrage-Logs in das Versandprotokoll geschrieben.
* **[!UICONTROL Personalisierungsscripts beim Versand ignorieren]**: Mit dieser Option können Sie die im HTML-Inhalt enthaltene Interpretation von JavaScript-Anweisungen umgehen. Sie werden so, wie sie sind, in den bereitgestellten Inhalten angezeigt. Diese Anweisungen werden mit dem Tag `<%=` eingeführt.
