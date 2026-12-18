---
product: campaign
title: Definieren der Seitenreihenfolge von Web-Formularen
description: Definieren der Seitenreihenfolge von Web-Formularen
feature: Web Forms
version: Campaign v8, Campaign Classic v7
exl-id: c5b5c398-c13b-4ebe-88b2-8ff84741422e
TQID: 'https://experienceleague.adobe.com/G1sd0NfOozlAyvMZpi6R8IEbfr6ZHE2ibhnfttEd7J8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1014'
ht-degree: 73%
---
# Definieren der Seitenreihenfolge von Web-Formularen{#defining-web-forms-page-sequencing}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie einen Sprung zu einer anderen Seite oder einem anderen Formular einfügen, das Feld „Test“ verwenden und Skripte hinzufügen können, damit Sie ein Formular sequenzieren und je nach den von den Benutzern angegebenen Antworten verschiedene Seiten anzeigen können.

>[!ENDSHADEBOX]

Das Formular kann eine oder mehrere Seiten enthalten. Es wird mithilfe eines Diagramms erstellt, das die Abfolge von Seiten, Tests, Scriptausführung, Sprüngen zu Seiten und Aufzeichnungsschritten ermöglicht. Der globale Designmodus für Diagramme ist identisch mit dem für einen Campaign-Workflow.

## Die Schaltflächen &quot;Weiter&quot; und &quot;Zurück&quot; {#about-previous-page-and-next-page}

Für jede Seite können Sie die Schaltflächen **[!UICONTROL Weiter]** oder **[!UICONTROL Zurück]** löschen. Wählen Sie hierzu die entsprechende Seite und danach die Option **[!UICONTROL Weiter zur nächsten Seite deaktivieren]** oder **[!UICONTROL Rückkehr zur vorhergehenden Seite nicht zulassen]** aus.

![Seiteneigenschaften, Registerkarte „Allgemein“, wobei im Navigationsbereich die Option „Nächste Seite deaktivieren“ ausgewählt ist.](assets/s_ncs_admin_survey_no_next_page.png)

Sie können diese Schaltflächen auch durch Links ersetzen. Siehe [HTML-Inhalt einfügen](static-elements-in-a-web-form.md#inserting-html-content).

## Sprung einfügen {#inserting-a-jump}

Mit dem Objekt **[!UICONTROL Sprung]** gelangt der Benutzer bei der Auswahl von **[!UICONTROL Weiter]** zu einer weiteren Seite oder einem weiteren Formular.

Folgende Zielorte sind möglich:

* Eine andere Seite des Formulars. Wählen Sie dazu **[!UICONTROL Interne Aktivität]** aus und spezifizieren Sie dann die gewünschte Seite wie unten dargestellt:

  ![Sprungdialogfeld mit ausgewählter interner Aktivität und der Aktivitätsliste mit den Formularseiten, zu denen gesprungen werden soll.](assets/s_ncs_admin_jump_param1.png)

* Ein anderes Formular. Wählen Sie dazu die Option **[!UICONTROL Explizit]** aus und spezifizieren Sie das Zielformular.

  ![Sprungdialogfeld mit ausgewählter Option „Explizit“ und einem im Feld der Ziel-Webanwendung ausgewählten Zielformular.](assets/s_ncs_admin_jump_param2.png)

* Das Ziel kann in einer Variablen gespeichert werden. Wählen Sie es in diesem Fall aus der Dropdown-Liste wie unten gezeigt aus.

  ![Sprungdialogfeld mit „In einer Variablen gespeichert“ ausgewählt und die Dropdown-Liste „Lokale Variable“ geöffnet.](assets/s_ncs_admin_jump_param3.png)

* Im Tab **[!UICONTROL Kommentar]** können Sie Informationen eingeben, die für den Operator sichtbar sind, wenn er das Objekt im Diagramm auswählt.

  ![Registerkarte „Kommentar“ des Sprungdialogfelds. Der Text wird als QuickInfo für das Sprungobjekt im Formulardiagramm angezeigt.](assets/s_ncs_admin_survey_jump_comment.png)

## Beispiel: Zugriff auf ein anderes Formular entsprechend einem URL-Parameter {#example--accessing-another-form-according-to-a-parameter-of-the-url}

Im folgenden Beispiel soll ein Web-Formular konfiguriert werden, das nach der Validierung abhängig vom Parameter der URL ein anderes Formular anzeigt. Gehen Sie hierzu wie folgt vor:

1. Fügen Sie am Ende eines Formulars einen Sprung ein. Dieser ersetzt die **[!UICONTROL Ende]**-Komponente.

   ![Formulardiagramm mit einem Sprungobjekt, das nach dem Speichern am Ende des Formulars eingefügt wird, und das Feld „Ende“ ersetzt.](assets/s_ncs_admin_survey_jump_sample1.png)

1. Fügen Sie in den Formulareigenschaften einen Parameter (**next**) hinzu, der in einer lokalen Variablen (**next**) gespeichert ist. Lokale Variablen werden unter [Daten in einer lokalen Variablen speichern](web-forms-answers.md#storing-data-in-a-local-variable) beschrieben.

   ![Registerkarte „Formulareigenschaften Parameter“: Fügen Sie den nächsten Parameter hinzu, der in der nächsten lokalen Variablen gespeichert ist.](assets/s_ncs_admin_survey_jump_sample2.png)

1. Bearbeiten Sie das Objekt **[!UICONTROL Sprung]**, wählen Sie die Option **[!UICONTROL In einer Variablen gespeichert]** und danach die Variable **Weiter** in der Dropdown-Liste aus.

   ![Sprungdialogfeld mit „In einer Variablen gespeichert“ ausgewählt und der nächsten Variablen in der Liste der lokalen Variablen ausgewählt.](assets/s_ncs_admin_survey_jump_sample3.png)

1. Die Versand-URL muss den internen Namen des Zielformulars enthalten, z. B.:

   ```text
   https://[myserver]/webForm/APP62?&next=APP22
   ```

   Wenn der Benutzer die Schaltfläche **[!UICONTROL Validieren]** auswählt, wird das Formular **APP22** angezeigt.

## Link zu einer anderen Seite des Formulars einfügen {#inserting-a-link-to-another-page-of-the-form}

Sie können Links zu anderen Formularseiten einfügen. Fügen Sie dazu ein statisches Element vom Typ **[!UICONTROL Link]** zur Seite hinzu. Weitere Informationen hierzu finden Sie unter [Link einfügen](static-elements-in-a-web-form.md#inserting-a-link).

## Bedingte Anzeige von Seiten {#conditional-page-display}

### Anzeige anhand von Antworten {#display-based-on-responses}

Mit dem Feld **[!UICONTROL Test]** können Sie die Sequenzierung von Seiten in einem Formular von Bedingungen abhängig machen. Je nach Testergebnissen können Sie damit verschiedene Verzweigungslinien definieren. Auf diese Weise können Sie je nach den Antworten der Benutzenden unterschiedliche Seiten anzeigen.

Beispielsweise können Sie Kunden, die zuvor eine Online-Bestellung aufgegeben haben, eine andere Seite anzeigen wie jenen, die über zehn Bestellungen aufgegeben haben. Fügen Sie dazu auf der ersten Formularseite ein Eingabefeld vom Typ **[!UICONTROL Zahl]** ein, in dem der Benutzer angeben kann, wie viele Bestellungen er bereits aufgegeben hat.

![Formular-Seite Ihre Angaben und Bestellungen mit Titel, Name, E-Mail-Feldern und einer Wie oft bestellen Sie im Internet?](assets/s_ncs_admin_survey_test_ex0.png)

Diese Informationen können entweder in einem Datenbankfeld oder einer lokalen Variablen gespeichert werden.

>[!NOTE]
>
>Die Speichermodi werden in [Speicherfelder für Antworten](web-forms-answers.md#response-storage-fields) beschrieben.

In unserem Beispiel soll eine Variable verwendet werden:

![Feld „Bestellanzahl“ der Seite, wobei der Speicher auf die Option „Variable“ gesetzt und die Variable „Bestellungen“ ausgewählt ist.](assets/s_ncs_admin_survey_test_ex1.png)

Fügen Sie im Diagramm des Formulars eine Test-Komponente ein, um die Bedingungen zu definieren. Für jede Bedingung wird am Ausgang der Test-Komponente eine neue Abzweigung hinzugefügt.

![Testet das Dialogfeld mit den Zweigen Orders +10 und Orders 1—>9 und das Dialogfeld Verzweigung bearbeiten, in dem ihre Bedingungen definiert sind.](assets/s_ncs_admin_survey_test_ex2.png)

Wählen Sie die Option **[!UICONTROL Standard-Verzweigung aktivieren]** aus, um eine Transition für Fälle hinzuzufügen, bei denen keine der Bedingungen wahr ist. Diese Option ist nicht erforderlich, wenn alle möglichen Fälle von den definierten Bedingungen abgedeckt werden.

Definieren Sie dann die Seitenreihenfolge, wenn eine der Bedingungen wahr ist, zum Beispiel:

![Formulardiagramm: die Bestellungen? Der Test führt zu neuen, standardmäßigen oder Gold-Seiten, die alle zu Speicher und Ende führen.](assets/s_ncs_admin_survey_test_ex3.png)

### Anzeige anhand von Parametern {#display-based-on-parameters}

Sie können die Seitenreihenfolge auch gemäß den Initialisierungsparametern des Webformulars oder den in der Datenbank gespeicherten Werten festlegen. Siehe [Parameter der Formular-URL](defining-web-forms-properties.md#form-url-parameters).

## Scripts hinzufügen {#adding-scripts}

Mit dem Objekt **[!UICONTROL Script]** können Sie ein JavaScript-Element direkt einfügen, z. B. um den Wert eines Feldes zu ändern, um Daten aus der Datenbank abzurufen oder um eine Adobe Campaign-API aufzurufen.

## Endseite personalisieren {#personalizing-the-end-page}

Am Ende des Diagramms muss eine Endseite platziert werden. Diese wird angezeigt, wenn der Benutzer im Webformular die Schaltfläche **[!UICONTROL Validieren]** auswählt.

Um diese Seite anzupassen, führen Sie einen Doppelklick auf die **[!UICONTROL Ende]**-Komponente aus und geben Sie in den mittig angeordneten Editor den Seiteninhalt ein.

![Beenden Sie das Dialogfeld mit dem Titel der Endseite und dem Inhaltseditor, in dem eine Dankesnachricht für das Ausfüllen der Umfrage angezeigt wird.](assets/s_ncs_admin_survey_end_page_edit.png)

* Sie können vorhandenen HTML-Inhalt kopieren und einfügen. Wählen Sie dazu **[!UICONTROL Quellcode anzeigen]** aus und geben Sie den HTML-Code ein.
* Sie können eine externe URL verwenden. Wählen Sie dazu die entsprechende Option aus und geben Sie die URL der anzuzeigenden Seite ein.
