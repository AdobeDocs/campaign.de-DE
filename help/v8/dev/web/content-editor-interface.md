---
product: campaign
title: Benutzeroberfläche des Inhaltseditors
description: Benutzeroberfläche des Inhaltseditors
feature: Web Apps, Web Forms, Landing Pages, Email Design
version: Campaign v8, Campaign Classic v7
exl-id: cb76f3dc-7f3a-49de-89cb-c106865ecb17
TQID: 'https://experienceleague.adobe.com/azxivK9YlO8E7jQzYWJX-8BechsrZiY51DNy2q6n8bw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
subfeature_v2:
  - id: f391046b-0cf3-4e76-bd3b-97fe06654506
    internal-label: Web Apps
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
  - id: d7be2b01-dc9c-40f7-aace-a151707504ed
    internal-label: Landing pages
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '695'
ht-degree: 74%
---
# Benutzeroberfläche des Inhaltseditors{#content-editor-interface}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie das Bearbeitungsfenster, globale Optionen, Blockoptionen und die Inhaltssymbolleiste verwenden können, um den Status des Inhalts anzuzeigen, zu ändern und zu überprüfen.

>[!ENDSHADEBOX]

## Bearbeitungsfenster {#editing-window}

Das DCE-Bearbeitungsfenster ist in drei verschiedene Abschnitte unterteilt. Dort können Sie den Inhalt anzeigen, ändern und seinen Status prüfen.

![DCE-Bearbeitungsfenster mit drei nummerierten Abschnitten: Statusmeldung, Inhaltsbereich und rechtes Optionsfeld](assets/dce_decoupe_window_nb.png)

1. Der **obere** Abschnitt ist ein Anzeigebereich für Nachrichten an die benutzende Person. Diese Meldungen geben den Status der Web-Anwendung oder des erstellten Versands sowie Warnungen und Fehlermeldungen im Zusammenhang mit dem Inhalt an. Weitere Informationen hierzu finden Sie unter [HTML-Inhaltsstatus](content-editing-best-practices.md#html-content-statuses).
1. Der Abschnitt **links** im Fenster ist der Bereich für die Bearbeitung von Inhalten. Hier kann die benutzende Person direkt über die Popup-Symbolleiste einen Link in ein Bild einfügen, die Schriftart ändern, ein Feld löschen etc. Weitere Informationen finden Sie unter [Bearbeiten von Formularen](editing-content.md#editing-forms).
1. Der Abschnitt **rechts** im Fenster ist der Control Panel-Bereich. Hier werden die Optionen des Editors gruppiert dargestellt, vor allem jene zur Konfiguration der Seitenüberschrift und allgemeine Optionen für Bausteine. Sie können einen Rand hinzufügen, ein Datenbankfeld mit einem Eingabefeld verknüpfen, auf die Eigenschaften einer Web-Seite zugreifen etc. Weitere Informationen finden Sie in den Abschnitten [Globale Optionen](#global-options) und [Bearbeiten von Inhalten](editing-content.md).

## Globale Optionen {#global-options}

Über den rechten oberen Bereich des Editors können Sie auf die globalen Optionen für den aktuell erstellten Inhalt zugreifen.

![Oben rechts im Editor mit vier globalen Optionssymbolen über dem Bedienfeld mit den Blockoptionen](assets/dce_global_options.png)

Dort finden Sie vier Symbole:

![Symbole für globale Optionen: Blöcke anzeigen/ausblenden, einen anderen Inhalt auswählen, als Vorlage speichern und Eigenschaften der Seite](assets/dce_icons_sidebar.png)

* Mit dem Symbol **Bausteine anzeigen/ausblenden** können Sie Inhaltsbausteine mit blauen Rahmen versehen (entspricht dem HTML-Tag `<div>`).

* Über das Symbol **Anderen Inhalt wählen** können Sie neuen Inhalt aus einer (bereits erstellten oder nativen) Vorlage laden.

  ![Wählen Sie ein Inhaltsdialogfeld mit Aus einer Datei und verfügbaren Vorlagen wie Kontakt und Clickthrough](assets/dce_popup_templatechoice.png)

  >[!CAUTION]
  >
  >Bei der Auswahl eines neuen Inhalts wird der aktuelle Inhalt automatisch ersetzt.

* Mit dem Symbol **Als Vorlage speichern** können Sie den aktuellen Inhalt als Vorlage speichern. Geben Sie den Titel und den internen Namen der Vorlage ein. Vorlagen werden im Knoten **[!UICONTROL Ressourcen > Vorlagen > Inhaltsvorlagen]** gespeichert.

  ![Dialogfeld „Als Vorlage speichern“ mit den Feldern „Bezeichnung“, „Interner Name“ und „Ordner“](assets/dce_popup_savetemplate.png)

  Nach dem Speichern ist die Vorlage verfügbar und kann für neuen Inhalt wieder ausgewählt werden.

  ![Registerkarte für E-Mail-Versand-HTML-Inhalt mit der gespeicherten Vorlage für Musik und Kunst , die in den Inhaltsvorlagen verfügbar ist](assets/dce_create_fromtemplate.png)

* Mit dem Symbol **Seiteneigenschaften** können Sie Informationen zum Inhalt am oberen Rand der HTML-Seite auswählen.

  ![Eigenschaften des Seitendialogfelds mit den Feldern „Titel“, „Schlüsselwörter“ und „Beschreibung“ für die HTML-Seitenkopfzeile](assets/dce_popup_headerhtml.png)

  >[!NOTE]
  >
  >Diese Informationen entsprechen den HTML-Tags **`<title>`** und **`<meta>`** auf der Seite.
  >
  >Die Schlüsselwörter müssen durch Kommata getrennt sein.

## Optionen für Bausteine {#block-options}

Im rechten Bereich des Editors befinden sich die wichtigsten Optionen zum Bearbeiten des Inhalts. Diese Optionen werden nur angezeigt, wenn ein Baustein ausgewählt wird. Die Art der Optionen hängt vom ausgewählten Baustein ab.

![Rechter Abschnitt des Editors mit den Blockoptionen: Sichtbarkeitsbedingung, Rahmen und Hintergrundfarbe](assets/dce_right_section.png)

Sie haben folgende Möglichkeiten:

* Anzeige für einen oder mehrere Blöcke festlegen, siehe [Sichtbarkeitsbedingung definieren](editing-content.md#defining-a-visibility-condition),
* Ränder und Rahmen angeben, siehe [Rahmen und Hintergründe hinzufügen &#x200B;](editing-content.md#adding-a-border-and-background),
* Bildattribute (Größe, Beschriftung) festlegen, siehe [Bildeigenschaften bearbeiten](editing-content.md#editing-image-properties),
* Datenbank mit einem Formularelement (Eingabefeld, Checkbox) verknüpfen, siehe [Dateneigenschaften für ein Formular ändern](editing-content.md#changing-the-data-properties-for-a-form),
* Einen Teil eines Formulars obligatorisch machen, siehe [Dateneigenschaften für ein Formular ändern](editing-content.md#changing-the-data-properties-for-a-form),
* Eine Aktion für eine Schaltfläche hinzufügen , siehe [Eine Aktion zu einer Schaltfläche hinzufügen](editing-content.md#adding-an-action-to-a-button).

## Symbolleiste für die Inhaltsbearbeitung {#content-toolbar}

Diese Symbolleiste ist ein **Pop-up-Element** in der Benutzeroberfläche des DCE, das je nach ausgewähltem Baustein unterschiedliche Funktionen aufweist.

>[!CAUTION]
>
>Gewisse Funktionen der Schaltfläche betreffen die Formatierung des HTML-Inhalts. Wenn die betroffene Seite jedoch ein CSS-Stylesheet enthält, können sich die **Anweisungen** des Stylesheets als **vorrangig** erweisen.
