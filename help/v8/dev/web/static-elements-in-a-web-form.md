---
product: campaign
title: Statische Elemente in einem Webformular
description: Statische Elemente in einem Webformular
feature: Web Forms
version: Campaign v8, Campaign Classic v7
exl-id: 364d90af-4b18-4104-8b6a-be80cfde3b0b
TQID: 'https://experienceleague.adobe.com/X32IQAVVq68tRjHIXaHN99S-EbL3vqP0j7gTL0fvmNA'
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
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1446'
ht-degree: 74%
---
# Statische Elemente in einem Webformular{#static-elements-in-a-web-form}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie HTML-Inhalte, -Links und -Bilder einfügen, HTML-Inhalte personalisieren und Textvariablen verwenden können, damit Sie den Text von Web-Formularen nur einmal definieren und die Übersetzungen mithilfe des integrierten Übersetzungs-Tools verwalten können.

>[!ENDSHADEBOX]

Sie können Elemente, mit denen der Benutzer keine Interaktion hat, in die Seiten des Formulars einfügen; dies sind statische Elemente wie Bilder, HTML-Inhalte, eine horizontale Leiste oder ein Hypertext-Link. Diese Elemente werden über die erste Schaltfläche in der Symbolleiste erstellt, indem Sie **[!UICONTROL Statische Elemente]** auswählen.

![Seitensymbolleiste für statische Elemente: Wert, Link, HTML, Bild, Horizontalleiste, Tracking-Tag und Script](assets/s_ncs_admin_survey_add_static_element.png)

Folgende Feldtypen sind verfügbar:

* Wert auf der Basis der zuvor eingegebenen Antworten (im Kontext des Formulars) oder der Datenbank.
* Hypertext-Link, HTML, horizontaler Balken. Siehe [HTML-Inhalt einfügen](#inserting-html-content).
* Bild, das in der Ressourcenbibliothek oder auf einem für Benutzer zugänglichen Server gespeichert ist. Siehe [Bilder einfügen](#inserting-images).
* Skript, das Client- und/oder Server-seitig ausgeführt wird Es muss in JavaScript verfasst und mit den gängigen Browsern kompatibel sein, um die korrekte Ausführung auf dem Client zu gewährleisten.

  >[!NOTE]
  >
  >Auf der Serverseite kann das Script die in der [Campaign JSAPI-Dokumentation](https://experienceleague.adobe.com/de/tools/campaign-api) definierten Funktionen verwenden.

## HTML-Inhalt einfügen {#inserting-html-content}

Sie können in eine Formularseite HTML-Inhalte einfügen, wie z. B. Hypertext-Links, Bilder, formatierte Absätze, Videos usw.

Mit dem HTML-Editor können Sie den Inhalt eingeben, der in die Formularseite eingefügt werden soll. Um den Editor zu öffnen, klicken Sie auf **[!UICONTROL Statische Elemente]** > **[!UICONTROL HTML]**.

Sie können Inhalte direkt eingeben und formatieren oder das Fenster mit dem Quell-Code öffnen, um externen Code einzufügen. Um in den Modus „Quell-Code“ zu wechseln, klicken Sie auf das erste Symbol in der Symbolleiste:

![HTML-Editor einer Seite, wobei die Schaltfläche „Quellcode anzeigen“ hervorgehoben und die HTML-Quelle angezeigt wird](assets/s_ncs_admin_survey_html_editor.png)

Um ein Datenbankfeld einzufügen, verwenden Sie die Personalisierungs-Schaltfläche.

![Personalisierungsmenü des HTML-Editors, das Empfängerfelder wie Vorname, Nachname und Primärer Schlüssel anbietet](assets/webapp_perso_button_in_html.png)

>[!NOTE]
>
>Die im HTML-Editor eingegebenen Strings werden nur übersetzt, wenn sie in der Unterregisterkarte **[!UICONTROL Texte]** definiert sind. Anderenfalls werden sie nicht erfasst. Weitere Informationen finden Sie unter [Webformular übersetzen](translating-a-web-form.md).

### Links einfügen {#inserting-a-link}

Füllen Sie im Bearbeitungsfenster die Felder wie im folgenden Beispiel gezeigt aus:

Um einen Hypertext-Link hinzuzufügen, gehen Sie zu **[!UICONTROL Statische Elemente]** > **[!UICONTROL Link]**.

![Link-Eigenschaften: Bezeichnung, Aktion auf URL gesetzt, Mailto-URL, Fenster, QuickInfo und Anzeigeeinstellungen](assets/s_ncs_admin_survey_add_link.png)

* Im **[!UICONTROL Titel]** wird der Inhalt des Hypertext-Links so dargestellt, wie er auf der Formularseite erscheinen wird.
* Die **[!UICONTROL URL]** ist die gewünschte Adresse, z. B.: [https://www.adobe.com/de](https://www.adobe.com/de) für eine Website oder [info@adobe.com](mailto:info@adobe.com), um eine Nachricht zu senden.
* Im Feld **[!UICONTROL Fenster]** können Sie im Fall einer Website einen Anzeigemodus für den Link auswählen. Sie können den Link in einem neuen Fenster, dem aktuellen Fenster oder einem anderen Fenster öffnen.
* Sie können eine QuickInfo wie unten gezeigt hinzufügen:

  ![Darstellung des Links Nachricht senden mit QuickInfo Hier klicken, um uns eine E-Mail zu senden](assets/s_ncs_admin_survey_send_an_email.png)

* Der Link kann als Schaltfläche oder Bild dargestellt werden. Wählen Sie dazu im Feld **[!UICONTROL Typ]** den Typ der Anzeige aus.

### Link-Typen {#types-of-links}

Standardmäßig sind Links mit einer Aktion vom Typ &quot;URL&quot; verknüpft, sodass eine URL-Zieladresse im URL-Feld eingegeben werden kann.

![Eigenschaften mit einer mailto-URL verknüpfen, das Feld „Fenster“ auf „Neues Fenster erstellen“ setzen und eine QuickInfo](assets/s_ncs_admin_survey_link_url.png)

Sie können auch andere Aktionen für den Link definieren, sodass der Benutzer durch Anklicken des Links folgende Aktionen ausführen kann:

* Die Seite aktualisieren

  Wählen Sie dazu im Dropdown-Fenster des Felds **[!UICONTROL Aktion]** die Option **[!UICONTROL Seite aktualisieren]** aus.

  ![Dropdown-Liste „Aktion verknüpfen“: Keine, URL, Ansicht, Seite aktualisieren, nächste Seite und eine Transition aktivieren, mit ausgewählter Seite aktualisieren](assets/s_ncs_admin_survey_link_refresh.png)

* Die nächste/vorherige Seite anzeigen

  Wählen Sie dazu im Dropdown-Fenster des Felds **[!UICONTROL Aktion]** die Option **[!UICONTROL Nächste Seite]** oder **[!UICONTROL Vorherige Seite]** aus.

  ![Dropdown-Liste „Aktion verknüpfen“ mit ausgewählter nächster Seite für einen Link mit der Bezeichnung „Nächste Seite“](assets/s_ncs_admin_survey_link_next.png)

  Sie können die Schaltflächen **[!UICONTROL Weiter]** und/oder **[!UICONTROL Zurück]** verbergen, wenn diese durch einen Link ersetzt werden sollen. Mehr dazu erfahren Sie auf [dieser Seite](defining-web-forms-page-sequencing.md).

  Der Link ersetzt die standardmäßig verwendete Schaltfläche **[!UICONTROL Weiter]**.

  ![Formularseite mit den Feldern „Vorname“, „Nachname“ und „Kennwort“ und einem „Weiter“-Link mit einer Validierungs-QuickInfo](assets/s_ncs_admin_survey_link_next_ex.png)

* Eine weitere Seite anzeigen

  Mit der Option **[!UICONTROL Transition aktivieren]** können Sie eine bestimmte Seite anzeigen, die mit der im Feld **[!UICONTROL Transition]** ausgewählten ausgehenden Transition verknüpft ist.

  ![Link mit Aktionssatz zum Aktivieren einer Transition und der Transitionsliste, die als Nächstes anbietet und an einen Freund gesendet wurde](assets/s_ncs_admin_survey_link_viral.png)

  Standardmäßig hat eine Seite nur eine ausgehende Transition. Um neue Transitionen zu erstellen, wählen Sie wie unten gezeigt die Seite und klicken Sie danach im Bereich **[!UICONTROL Ausgehende Transitionen]** auf die Schaltfläche **[!UICONTROL Hinzufügen]**:

  ![Eigenschaften der Begrüßungsseite mit aktivierten ausgehenden Transitionen, Liste der nächsten und viralen Transitionen (an einen Freund gesendet) und Schaltfläche „Hinzufügen“](assets/s_ncs_admin_survey_add_transition.png)

  Im Diagramm sieht dies so aus:

  ![Ablauf von Web-Formularen, bei denen Ihre Verträge zu Ihrem Konto führen, oder über An einen Freund bzw. eine Freundin zum Sponsor gesendet, dann Speicherung und Ende](assets/s_ncs_admin_survey_add_transition_graph.png)

  >[!NOTE]
  >
  >Weitere Informationen zur Seitenreihenfolge in einem Webformular finden Sie unter [Seitenreihenfolge eines Webformulars definieren](defining-web-forms-page-sequencing.md).

### HTML-Inhalt personalisieren {#personalizing-html-content}

Sie können den HTML-Inhalt einer Formularseite mit Daten personalisieren, die auf einer vorherigen Seite aufgezeichnet wurden. So können Sie beispielsweise ein Web-Formular für eine Kfz-Versicherung erstellen, auf dessen erster Seite Sie die Möglichkeit haben, Kontaktinformationen und die Automarke einzugeben.

![Formular Seite 1 von 2, auf der nach Titel, Name, E-Mail, Kennung und Automarke gefragt wird, mit einer Schaltfläche „Weiter“](assets/s_ncs_admin_survey_tag_ctx_1.png)

Mit Personalisierungsfeldern können Sie den Benutzernamen und die ausgewählte Marke nochmals auf der nächsten Seite einfügen. Die zu verwendende Syntax hängt vom Informationsspeichermodus ab. Weitere Informationen hierzu finden Sie unter [Erfasste Informationen verwenden](web-forms-answers.md#using-collected-information).

>[!NOTE]
>
>Aus Sicherheitsgründen wird der in die Formel **`<%=`** eingegebene Wert durch Maskierungszeichen ersetzt.

In unserem Beispiel werden der Vor- und Nachname der empfangenden Person in einem Feld der Datenbank gespeichert, während das Automodell in einer Variablen gespeichert wird. Die Syntax der auf Seite 2 personalisierten Nachricht sieht wie folgt aus:

![Personalisierte Nachricht HTML mit Vorname, Nachname und einer Automarkenvariable des Empfängers, eingefügt mithilfe der Tag-Syntax](assets/webapp_perso_vars_include.png)

```xml
<P>Welcome <%= ctx.recipient.@firstName %> <%= ctx.recipient.@lastName %>,</P>
<P>To start your customized study, please select your car <%=ctx.vars.marque%> and its year of purchase.</P>
```

Das Ergebnis sieht folgendermaßen aus:

![Formular 2 von 2, auf dem der Empfänger nach Name und Marke begrüßt wird, mit Select als Modell und Jahr des Autos](assets/s_ncs_admin_survey_tag_ctx_2.png)

### Textvariablen verwenden {#using-text-variables}

Im Tab **[!UICONTROL Text]** können Sie Variablenfelder erstellen, die in HTML zwischen den Zeichen &lt;%= und %> mit der folgenden Syntax verwendet werden können: **$(IDENTIFIER)**.

Verwenden Sie diese Methode zur einfachen Lokalisierung Ihrer Strings. Siehe [Webformular übersetzen](translating-a-web-form.md).

Sie können beispielsweise das Feld **Kontakt** erstellen. Damit haben Sie die Möglichkeit, den String „Datum des letzten Kontakts:“ im HTML-Inhalt anzuzeigen. Gehen Sie dazu wie folgt vor:

1. Wählen Sie den Tab **[!UICONTROL Text]** des HTML-Texts aus.
1. Wählen Sie das Symbol **[!UICONTROL Hinzufügen]** aus.
1. Geben Sie in der Spalte **[!UICONTROL Kennung]** den Namen der Variablen ein.
1. Geben Sie in der Spalte **[!UICONTROL Text]** den Standardwert ein.

   ![Registerkarte mit den HTML-Elementtexten, auf der die Kennungen „Land“ und „DateFormat“ mit ihren Textwerten aufgeführt sind](assets/s_ncs_admin_survey_html_text.png)

1. Geben Sie im HTML-Inhalt diese Textvariable mithilfe der Syntax **&lt;%= $(Contact) %>** ein.

   ![HTML-Inhaltseditor mit eingefügter Kontakttextkennung neben dem Feld „Datum der letzten Änderung“](assets/s_ncs_admin_survey_html_content.png)

   >[!CAUTION]
   >
   >Wenn Sie diese Zeichen in den HTML-Editor eingeben, werden die Felder **&lt;** und **&#x200B;**&#x200B;durch deren Maskierungszeichen ersetzt. In diesem Fall müssen Sie den Quellcode korrigieren, indem Sie auf das Symbol **[!UICONTROL Quellcode anzeigen]** des HTML-Texteditors klicken.

1. Öffnen Sie den Titel **[!UICONTROL Vorschau]** des Formulars, um den in HTML eingegebenen Wert anzuzeigen:

   ![Formularseite 2 von 2, auf der das Datum des letzten Kontakts mit der übersetzten Textkennung angezeigt wird](assets/s_ncs_admin_survey_html_content_preview.png)

Mit diesem Verfahren können Sie den Text von Web-Formularen nur einmal festlegen und Übersetzungen mit dem integrierten Übersetzungs-Tool verwalten. Weitere Informationen finden Sie unter [Web-Formular übersetzen](translating-a-web-form.md).

## Bilder einfügen {#inserting-images}

Um in Formulare Bilder einzufügen, müssen diese auf einem Server gespeichert werden, auf den von außen zugegriffen werden kann.

Wählen Sie das Menü **[!UICONTROL Statische Elemente]** > **[!UICONTROL Bild]** aus.

Wählen Sie die Quelle des Bildes aus, das eingefügt werden soll: Es kann in einer öffentlichen Ressourcen-Bibliothek oder auf einem externen, von außen zugreifbaren Server gespeichert sein.

![Bildelementeigenschaften für ein Logo, wobei die Bildquellenliste eine Bibliothek und externe Elemente anbietet](assets/s_ncs_admin_survey_add_img.png)

Wenn das Bild aus einer Bibliothek stammt, wählen Sie es in der Dropdown-Liste des Felds aus. Wenn es in einer externen Datei gespeichert ist, geben Sie den Zugriffspfad ein. Der Titel wird angezeigt, wenn Sie den Cursor über das Bild bewegen (entspricht einem ALT-Feld in HTML) oder wenn das Bild nicht dargestellt wird.

Das Bild kann im mittleren Bereich des Editors angezeigt werden.
