---
product: campaign
title: Versand
description: Erfahren Sie mehr über die Workflow-Aktivität "Versand".
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 58574983-86c7-46f5-b41b-bae90171048d
TQID: 'https://experienceleague.adobe.com/ui9ry7GeEH28K6h0jTg6Eg0JHdMQFak9KogF-h6LkX0'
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
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1286'
ht-degree: 81%
---
# Versand{#delivery}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die Versandaktivität konfigurieren können, indem Sie den Versand, die Empfänger, den Inhalt und die auszuführende Aktion auswählen, damit Sie einen Testversand erstellen, vorbereiten, starten oder senden können.

>[!ENDSHADEBOX]

Mit einer Aktivität des Typs **Versand** können Sie eine Versandaktion erstellen. Sie kann mithilfe von ursprünglichen Elementen eingerichtet werden.

Öffnen Sie die Aktivität und wählen Sie in den verschiedenen Bereichen die gewünschten Optionen aus.

![Fenster der Versandaktivität mit Versand, Empfängern, Inhalt und Aktion zur Durchführung von Abschnitten und ausgehenden Transitionen](assets/edit_diffusion.png)

1. **Versand**

   Sie haben folgende Möglichkeiten:

   * Handeln Sie gemäß dem in der eingehenden Transition angegebenen Versand. Wählen Sie dazu die erste Option im Abschnitt **[!UICONTROL Versand]** des Fensters aus.

     Diese Option kann verwendet werden, wenn der Versand bereits durch eine frühere Workflow-Aktivität erstellt oder angegeben wurde. Dies kann wie im folgenden Beispiel durch eine Aktivität desselben Typs erfolgen, die eine ausgehende Transition generiert.

     Im folgenden Beispiel wird der Versand erstmals erstellt. Die Population und der Inhalt werden später definiert. Als Nächstes werden die Informationen dieser drei Elemente mithilfe der eingehenden Transition erneut in eine neue Versandaktivität eingeben, sodass sie gesendet werden können.

     ![Workflow, bei dem eine Aktivität Versand erstellen eine zweite Versandaktivität speist, die auf in der Transition angegeben ist](assets/specified_transition_option_exemple.png)

   * Wählen Sie den betreffenden Versand direkt aus. Wählen Sie in diesem Fall einen zuvor erstellten Versand aus der Dropdown-Liste des Felds **[!UICONTROL Versand]** aus.**&#x200B;**

     Standardmäßig enthält die Liste die im Ordner **Sendungen** gespeicherten Kommunikationen, die noch nicht abgeschlossen sind. Klicken Sie auf das Symbol **[!UICONTROL Verknüpftes Element auswählen]**, um auf andere Ordner zugreifen zu können.

     ![Versandabschnitt mit ausgewähltem „Explizit“ und dem Link-Symbol von Select neben dem Versandfeld](assets/diffusion_edit_1.png)

     Wählen Sie im Feld **[!UICONTROL Ordner]** den gewünschten Ordner aus oder klicken Sie auf **[!UICONTROL Unterordner anzeigen]**, um alle in den Unterordnern enthaltenen Sendungen anzuzeigen:

     ![Fenster zur Versandauswahl mit dem Feld „Ordner“ auf „Sendungen“ und dem Symbol „Unterordner anzeigen“](assets/diffusion_edit_2.png)

     Nach der Auswahl des gewünschten Versands können Sie diesen durch Klick auf das Symbol **[!UICONTROL Verknüpftes Element öffnen]** anzeigen.

   * Erstellen Sie ein Script zur Berechnung des Versands. Wählen Sie dazu die Option **[!UICONTROL Wird durch ein Script erstellt]** und geben Sie das Script ein. Sie können ein Eingabefenster öffnen, indem Sie auf **[!UICONTROL Bearbeiten...]** klicken. Im folgenden Beispiel wird die Versandkennung wiederhergestellt:

     ![Wird durch eine Skriptoption berechnet, wobei im Fenster Skript bearbeiten der Ausdruck vars.deliveryId angezeigt wird](assets/diffusion_edit_3.png)

   * Erstellen Sie einen neuen Versand. Wählen Sie die gewünschte Versandvorlage aus.**&#x200B;**

     ![Neu, basierend auf einer Vorlagenoption mit ausgewählter Versandvorlage und dem Symbol Link bearbeiten](assets/diffusion_edit_4.png)

     Klicken Sie auf das Symbol **[!UICONTROL Verknüpftes Element auswählen]**, um die Ordner zu durchsuchen und auf **[!UICONTROL Verknüpftes Element öffnen]**, um die ausgewählte Vorlage anzuzeigen.

1. **Bereich Empfänger**

   Die Empfängerinnen und Empfänger können durch die eingehenden Ereignisse angegeben werden, beispielsweise nach einem Dateiimport oder in einer Versandaktion. Sie können auch in einer oder mehreren Dateien gespeichert werden.

   ![Empfängerabschnitt mit den durch das/die eingehende(n) Ereignis(e) angegebenen Optionen, angegeben im Versand und Datei(en)](assets/diffusion_edit_5.png)

1. **Content**

   Der Versandinhalt kann entweder direkt im Versand oder über das eingehende Ereignis definiert werden.

   ![Inhaltsabschnitt mit Angabe in den Versandoptionen durch das eingehende Ereignis und angegeben](assets/diffusion_edit_6.png)

1. **Auszuführende Aktion**

   Der Versand kann gespeichert, vorbereitet oder gestartet werden. Weitere Optionen sind die Schätzung der Zielgruppe und das Auslösen eines Testversands.

   ![Aktion zur Durchführung der Optionen „Speichern“, „Vorbereiten und starten“ und „Ausgehende Transition erzeugen“](assets/diffusion_edit_7.png)

   Wählen Sie eine der möglichen Optionen aus:

   * **[!UICONTROL Speichern]**: Diese Option ermöglicht Ihnen das Erstellen und Speichern des Versands. Er wird nicht analysiert oder gesendet.
   * **[!UICONTROL Zielgruppe schätzen]**: Die Zielgruppe wird berechnet, um das Potential der Kampagne einschätzen zu können (erste Phase der Analyse). Diese Aktion entspricht den Optionen **[!UICONTROL Zielpopulation schätzen]** und **[!UICONTROL Analysieren]** in einem klassischen Versand an eine Hauptzielgruppe mit dem **Delivery**-Modul.
   * **[!UICONTROL Vorbereiten]**: Diese Option ermöglicht Ihnen das Ausführen des vollständigen Analyseprozesses (Zielgruppenberechnung und Inhaltsvorbereitung). Der Versand wird nicht gesendet. Diese Aktion entspricht den Optionen **[!UICONTROL Sendungen schnellstmöglich abschicken]** und **[!UICONTROL Analysieren]** in einem klassischen Versand an eine Hauptzielgruppe mit **Versand**.
   * **[!UICONTROL Testversand durchführen]**: Dieser Befehl ermöglicht den Versand eines Testversands. Diese Aktion entspricht dem Klicken auf die **[!UICONTROL Testversand durchführen]** in der Symbolleiste eines Versands mit **Versand**
   * **[!UICONTROL Vorbereiten und Starten]**: Diese Option startet den gesamten Analyseprozess (Zielgruppenberechnung und Inhaltsvorbereitung) und sendet den Versand. Diese Aktion entspricht den Optionen **[!UICONTROL Sendungen schnellstmöglich abschicken]**, **[!UICONTROL Analysieren]** und **[!UICONTROL Absendung bestätigen]** in einem klassischen Versand an eine Hauptzielgruppe mit **Versand**.

   Eine im weiteren Verlauf des Workflows platzierte Aktivität des Typs **[!UICONTROL Versand bearbeiten]** erlaubt die Ausführung der für den Versandstart noch fehlenden Etappen (Zielgruppenberechnung, Inhaltsvorbereitung, Versand). Weitere Informationen hierzu finden Sie unter [Versand bearbeiten](delivery-control.md).

   Darüber hinaus stehen folgende Optionen für die Aktivität zur Verfügung:

   * **[!UICONTROL Ausgehende Transition erzeugen]**

     Erstellt eine ausgehende Transition, die am Ende der Ausführung aktiviert wird. Sie können die Zielgruppe des ausgehenden Versands entweder abrufen oder auch nicht.

   * **[!UICONTROL Zielgruppe nicht übermitteln]**

     Die Zielgruppe wird nicht mit der ausgehenden Transition übermittelt.

   * **[!UICONTROL Fehler verarbeiten]**

     Siehe [Versand bearbeiten](delivery-control.md).

   Im Tab **Script** können die Versandparameter angepasst werden.

   Registerkarte ![Script der Versandaktivität mit einem Script zur Änderung des Versandobjekts, das die Versandbezeichnung festlegt](assets/edit_diffusion_fil_script.png)

## Beispiel: Versand-Workflow {#example--delivery-workflow}

Erstellen Sie einen neuen Workflow und fügen Sie Aktivitäten aus der unten dargestellten Grafik hinzu:

![Workflow mit Start-, Versand- und Validierungsaktivitäten, dann Versandkontrolle auf Ja und Ende auf Nein](assets/new-workflow-5.png)

Öffnen Sie die **Versand**-Aktivität und definieren Sie die Eigenschaften folgendermaßen:

* Aktivieren Sie im Bereich **[!UICONTROL Versand]** die Option **[!UICONTROL Neu, basierend auf einer Vorlage erstellt]** und wählen danach Sie eine Versandvorlage aus.
* Aktivieren Sie im Bereich **[!UICONTROL Empfänger]** die Option **[!UICONTROL Im Versand angegeben]**.
* Behalten Sie im Bereich **[!UICONTROL Auszuführende Aktion]** die Standardoption **[!UICONTROL Vorbereiten]** bei.

![Versandaktivität mit Neu, basierend auf einer Vorlage erstellt, in den Versandempfängern angegeben und ausgewählt &#x200B;](assets/new-workflow-param-delivery.png)

Klicken Sie nun auf **[!UICONTROL OK]**, um das Eigenschaftenfenster zu schließen. Sie haben nun eine Aktivität konfiguriert, mit der ein neuer Versand erstellt und vorbereitet wird, und zwar basierend auf einer Versandvorlage, in der die Zielgruppe angegeben wird.

Öffnen Sie die Aktivität **Validierung** und definieren Sie folgende Eigenschaften:

1. Wählen Sie im Feld **[!UICONTROL Zuweisungstyp]** eine Gruppe aus, in der Sie registriert sind. Wenn Sie mit dem Konto „Admin“ angemeldet sind, wählen Sie die Administrationsgruppe.
1. Vergeben Sie einen Titel und geben Sie folgenden Text in den Nachrichten-Textkörper ein:

   ```
   Do you wish to approve delivery (<%= vars.recCount %> recipient(s))?
   ```

   Es handelt sich hierbei um eine Nachricht mit einem JavaScript-Ausdruck: **[!UICONTROL vars.recCount]** bezeichnet die Anzahl an Empfängern, die in der vorangehenden Aktivität in die Zielgruppe des Versands aufgenommen wurden. Weitere Informationen zu JavaScript-Ausdrücken finden Sie unter [Scripts/JavaScript-Templates](javascript-scripts-and-templates.md).

   ![Validierungsaktivität mit Gruppenzuweisungstyp und eine Meldung mit dem Befehl vars.recCount, die Zielgruppe zu genehmigen](assets/new-workflow-param-validation.png)

   Weiterführende Informationen zur Validierungsaufgabe finden Sie unter [Validierung](approval.md).

## Eingabeparameter {#input-parameters}

Kennung des Versands, wenn im Bereich **[!UICONTROL Versand]** die Option **[!UICONTROL Wird durch die Transition angegeben]** ausgewählt wurde.

* deliveryId
* tableName
* schema

Jedes eingehende Ereignis muss eine durch diese Parameter definierte Zielgruppe angeben.

>[!NOTE]
>
>Dieser Parameter erscheint nur, wenn im Bereich **[!UICONTROL Empfänger]** die Option **[!UICONTROL Werden durch das oder die Eingangsereignis(se) angegeben]** angekreuzt wurde.

* filename

  Vollständiger Name der erzeugten Datei, wenn im Bereich **[!UICONTROL Empfänger]** die Option **[!UICONTROL Dateien werden durch die Eingangsereignisse angegeben]** angekreuzt wurde.

* contentId

  Kennung des Inhalts, wenn im Bereich **[!UICONTROL Inhalt]** die Option **[!UICONTROL Wird durch das Eingangsereignis angegeben]** angekreuzt wurde.

## Ausgabeparameter {#output-parameters}

* tableName
* schema
* recCount

Anhand der drei Werte lässt sich die durch den Versand ermittelte Zielgruppe identifizieren. **[!UICONTROL tableName]** ist der Name der Tabelle, in der die Kennungen der Zielgruppe gespeichert sind. **[!UICONTROL schema]** ist das Schema der Population (in der Regel „nms:recipient“). **[!UICONTROL recCount]** ist die Anzahl der Elemente in der Tabelle.

Die Transition des Komplements weist die gleichen Parameter auf.

>[!NOTE]
>
>Wenn die Option **[!UICONTROL Zielgruppe nicht übermitteln]** aktiviert wurde, gibt es keine Ausgabeparameter.
