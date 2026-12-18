---
product: campaign
title: Verwenden von Cubes zum Erstellen von Datenberichten
description: Erfahren Sie, wie Sie Cubes zum Erstellen von Berichten verwenden
feature: Reporting
role: User, Developer
level: Beginner
exl-id: 7dbc66ab-a468-40ff-9db2-b33e4fd27754
TQID: 'https://experienceleague.adobe.com/fVo8tGw-kPgGgB7djOQr8tv5MoRvrPr-MF2bzYYKDgI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1350'
ht-degree: 68%
---
# Verwenden von Cubes zur Datenanalyse{#use-cubes-to-create-reports}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Berichte auf der Grundlage eines Cubes erstellen, eine Zielpopulation aus Berichtszellen erstellen und eine Pivot-Tabelle einfügen, damit Sie Daten aus der Datenbank identifizieren und auswählen können.

>[!ENDSHADEBOX]

Verwenden Sie Cubes, um Berichte zu erstellen und um Daten aus der Datenbank zu identifizieren und auszuwählen. Sie haben folgende Möglichkeiten:

* Erstellung von Cube-basierten Berichten. [Weitere Informationen](#explore-the-data-in-a-report).
* Sammeln Sie die Daten in der Datenbank und gruppieren Sie sie in Listen, um beispielsweise Zielgruppen und Sendungen zu identifizieren und zu erstellen. [Weitere Informationen](#build-a-target-population).
* Fügen Sie eine Pivot-Tabelle in einen Bericht ein und verweisen Sie auf einen darin vorhandenen Cube. [Weitere Informationen](#insert-a-pivot-table-into-a-report).

## Erkunden der Daten in einem Bericht {#explore-the-data-in-a-report}

### Schritt 1: Erstellen eines Cube-basierten Berichts {#step-1---create-a-report-based-on-a-cube}

Nachdem der [Cube konfiguriert ist](cube-indicators.md), kann er als Vorlage für die Erstellung eines neuen Berichts verwendet werden.

Gehen Sie wie folgt vor, um einen auf einem vorhandenen Cube basierenden Bericht zu erstellen:

1. Klicken Sie im Tab **[!UICONTROL Berichte]** auf die Schaltfläche **[!UICONTROL Erstellen]** und wählen Sie den zuvor erstellten Cube aus.

   ![Erstellen einer neuen Berichtsseite mit ausgewählter Vorlage „Neuer Clientprofil-Cube“ und der Schaltfläche „Erstellen“](assets/new-report-based-on-cube.png)

1. Klicken Sie zur Bestätigung auf die Schaltfläche **[!UICONTROL Erstellen]**: Der Bildschirm zur Konfiguration und Ansicht des Berichts wird geöffnet.

   Die ersten beiden verfügbaren Dimensionen werden standardmäßig in Zeilen und Spalten angezeigt, die Tabelle enthält jedoch keine Werte. Um die Tabelle zu generieren, klicken Sie auf das Hauptsymbol:

   ![Neuer Client-Profilbericht mit Alter- und Erstellungsdatumsachsen und dem Symbol zur Anzeige der Pivot-Tabelle](assets/cube-report-config.png)

1. Sie können die Achsen der Dimension wechseln, löschen, neue Kennzahlen hinzufügen usw. Verwenden Sie dazu die entsprechenden Symbole.

   ![Dimension „Erstellungsdatum“ wurde im Bericht „Neues Kundenprofil“ von der linken Achse auf die obere Achse neben „Alter“ gezogen](assets/cube-switch-axis.png)

   Diese Vorgänge werden nachfolgend beschrieben.

### Schritt 2: Auswahl der Zeilen und Spalten {#step-2---select-lines-and-columns}

Die Standardanzeige beinhaltet die ersten beiden Dimensionen des Cubes (in unserem Beispiel: Alter und Stadt).

Über die oberhalb der jeweiligen Achse gelegenen **[!UICONTROL Hinzufügen]**-Schaltflächen können weitere Dimensionen hinzugefügt werden.

![Schaltfläche „Hinzufügen“ auf der Zeilenachse des Berichts „Neues Kundenprofil“ zum Hinzufügen einer Dimension](assets/cube-switch.png)

1. Wählen Sie die Dimensionen aus, die in den Zeilen und Spalten der Tabelle angezeigt werden sollen. Verwenden Sie dazu Drag-and-Drop für die verfügbaren Dimensionen.
1. Wählen Sie die der Tabelle hinzuzufügende Dimension aus den verfügbaren Dimensionen aus:
   ![Dimension zum Spalten-Dialogfeld hinzufügen, in dem Stadt, Land, Datum des letzten Kaufs und Kaufbetrag aufgelistet sind](assets/cube-select-dimension.png)

1. Legen Sie die Parameter dieser Dimension fest.

   ![Dimension-Einstellungen für Stadt: Beschriftung, beim Laden erweitern, Daten sortieren, Reihenfolge und Anzahl der angezeigten Zeilen](assets/cube-dimension-param.png)

   Diese Parameter hängen vom Datentyp der ausgewählten Dimension ab.

   Beispielsweise können für Daten mehrere Ebenen verfügbar sein. Weitere Informationen hierzu finden Sie unter [Anzeigen von Kennzahlen](customize-cubes.md#display-measures).

   In diesem Fall sind die folgenden Optionen verfügbar:

   ![Einstellungen der Datumsdimensionen pro Ebene, Jahr und Monat, einschließlich Format „Lang“ oder „Kurz“](assets/cube-config.png)

   Sie können

   * die Daten beim Laden auszuklappen: Die Werte werden bei Aktivierung dieser Option bei jeder Aktualisierung des Berichts angezeigt (Standardwert: Nein);
   * das Ergebnis am Zeilenende anzuzeigen: Für in Spalten angezeigte Daten wird eine zusätzliche Option angeboten, um das Gesamtergebnis am Ende der Zeile anzuzeigen. In diesem Fall wird der Tabelle eine zusätzliche Spalte hinzugefügt (Standardwert: Ja);
   * die Daten zu sortieren: Die Spaltenwerte können nach Wert, Titel oder Kennzahl sortiert werden (Standardwert: Nach Wert);
   * die Werte absteigend (A-Z, 0-9) oder aufsteigend (Z-A, 9-0) anzuzeigen;
   * die Anzahl der beim Laden anzuzeigenden Spalten ändern (Standardwert: 200).

1. Klicken Sie zur Bestätigung auf **[!UICONTROL OK]**: Die Dimension wird den existierenden Dimensionen hinzugefügt.

   Das gelbe Banner oberhalb der Tabelle zeigt an, dass Sie Änderungen vorgenommen haben. Klicken Sie auf die Schaltfläche **[!UICONTROL Speichern]**, wenn diese berücksichtigt werden sollen.

   ![Stadt wurde zur Linienachse hinzugefügt, wobei das gelbe Banner Sie auffordert, die Berichtsänderungen zu speichern](assets/cube-in-report.png)

### Schritt 3: Konfiguration der anzuzeigenden Kennzahlen {#step-3---configure-the-measures-to-display}

Nachdem die Zeilen und Spalten definiert wurden, wählen Sie aus, welche Kennzahlen angezeigt werden sollen. Standardmäßig wird nur eine Kennzahl angezeigt.

Gehen Sie wie folgt vor, um Kennzahlen hinzuzufügen und zu konfigurieren:

1. Klicken Sie auf die Schaltfläche **[!UICONTROL Kennzahlen]**.

   ![Schaltfläche „Kennzahlen“, die das Dialogfeld „Kennzahlen konfigurieren“ mit Beschriftungs-, Formatierungs- und Einheitenoptionen öffnet](assets/cube-measure-button.png)

1. Wählen Sie mit der Schaltfläche **[!UICONTROL Kennzahl verwenden]** eine der vorhandenen Kennzahlen aus.

   ![Eine vorhandene Kennzahl zur Pivot-Tabelle hinzufügen, in der Französisch, Deutsch, Männer und Frauen aufgelistet sind](assets/cube-add-measure.png)

   Wählen Sie die anzuzeigenden Informationen und die Formatierungsoptionen aus. Die Liste der Optionen hängt vom Typ der Kennzahl ab.

   ![Dialogfeld „Kennzahlen konfigurieren“ mit Formatierungsoptionen „Anzahl und Prozentsatz“ und Schaltfläche „Dynamische Kennzahl bearbeiten“](assets/cube-measure-options.png)

   Eine übergreifende Konfiguration der Kennzahlen ist über das Symbol **[!UICONTROL Konfiguration der Pivot-Tabelle bearbeiten]** möglich.

   ![Symbol für die Pivot-Tabelle-Konfiguration in der Berichtssymbolleiste bearbeiten](assets/cube-pivot-table-config.png)

   Sie können insbesondere bestimmen, ob die Titel der Kennzahlen angezeigt werden sollen. [Weitere Informationen](customize-cubes.md#configuring-the-display).

1. Sie können neue Kennzahlen auf Basis bestehender erstellen. Klicken Sie dazu auf **[!UICONTROL Kennzahl erstellen]** und konfigurieren Sie diese.

   ![Erstellen eines dynamischen Kennzahldialogfelds mit der Kombination aus Kennzahlentyp, Operator und zwei Kennzahlen](assets/cube-create-new-measure.png)

   Folgende Kennzahltypen sind möglich:

   * Kombination von Kennzahlen: ermöglicht die Erstellung der neuen Kennzahl auf Basis von existierenden Kennzahlen.

     Für diese Kennzahlen stehen folgende Operatoren zur Verfügung: Summe, Differenz, Produkt und Rate.

   * Anteil: ermöglicht die Berechnung der Anzahl der für eine bestimmte Dimension gemessenen Einträge. Sie können die Proportionalität anhand einer Dimension oder Unterdimension berechnen.
   * Abweichung: ermöglicht die Berechnung der Abweichungen der Werte einer Ebene.
   * Standardabweichung: ermöglicht die Berechnung der Abweichungen in jeder Gruppe von Zellen in Bezug auf den Durchschnitt der Werte. Sie können beispielsweise das Kaufvolumen für alle vorhandenen Segmente vergleichen.

   Sobald die Kennzahl erstellt ist, wird sie dem Bericht hinzugefügt.

   ![Pivot-Tabelle, die die neue Kennzahl für Deutsch und Englisch neben Männern und Frauen anzeigt, nach Unternehmen](assets/cube-display-new-measure.png)

   Sobald Sie eine Kennzahl erstellt haben, können Sie sie bearbeiten und ihre Konfiguration ändern. Klicken Sie dazu auf die Schaltfläche **[!UICONTROL Kennzahlen]** und navigieren Sie zur Registerkarte der zu bearbeitenden Kennzahl.

   Klicken Sie anschließend auf die Schaltfläche **[!UICONTROL Dynamische Kennzahl bearbeiten]**, um auf die Einstellungen zuzugreifen.

## Erstellen einer Zielpopulation {#build-a-target-population}

Mithilfe von Cubes erstellte Berichte ermöglichen es Ihnen, Daten aus der Tabelle zu erfassen und in einer Liste zu speichern.

Gehen Sie wie folgt vor, um eine Population in einer Liste zu gruppieren:

1. Markieren Sie durch Klick die Zellen, die die abzurufenden Populationen enthalten, und klicken Sie auf das Symbol **[!UICONTROL Zum Warenkorb hinzufügen]**.

   ![Symbol „Zum Warenkorb hinzufügen“ in der Symbolleiste der Pivot-Tabelle CLIENTS mit ausgewählten Zellen](assets/cube-add-to-cart.png)

   Wiederholen Sie diesen Vorgang so oft wie nötig, um verschiedene Profile zu erfassen.

1. Klicken Sie auf die Schaltfläche **[!UICONTROL Warenkorb anzeigen]**, um den Inhalt einzusehen, bevor er exportiert wird.

   ![Schaltfläche „Warenkorb anzeigen“ zum Öffnen des Dialogfelds „Warenkorbdetails“ mit Warenkorbartikeln und der Schaltfläche „Exportieren“](assets/cube-show-cart.png)

1. Verwenden Sie die Schaltfläche **[!UICONTROL Exportieren]**, um die Artikel im Warenkorb in einer Liste zu gruppieren.

   Geben Sie den Namen der Liste an und wählen Sie den gewünschten Exporttyp aus.

   ![Dialogfeld „Warenkorb 1/2 exportieren“ mit „In eine neue Liste exportieren“, „Beschriftung“, „Ordner“ und „Exporttyp“ und Schaltfläche „Starten“](assets/cube-export-report.png)

   Klicken Sie auf **[!UICONTROL Starten]**, um mit dem Export zu beginnen.

1. Nach Abschluss des Exports bestätigt eine Nachricht seine korrekte Ausführung und die Anzahl der verarbeiteten Datensätze.

   ![Dialogfeld „Warenkorb exportieren 2/2“, das den Abschluss des Exports mit der Anzahl der Datensätze bestätigt, und die Schaltflächen „Schließen“](assets/cube-export-confirm.png)

   Sie können den Inhalt des Warenkorbs beibehalten oder löschen.

   Die neue Liste ist über die Registerkarte **[!UICONTROL Profile und Ziele]** verfügbar.

   ![Listet die Seite unter Profile und Zielgruppen auf, die die neue GOLD-Empfängerliste anzeigt](assets/cube-list-available.png)

## Einfügen von Pivot-Tabellen in Berichte {#insert-a-pivot-table-into-a-report}

Um eine Tabelle zu erstellen und die Daten in einem Cube zu erkunden, gehen Sie wie folgt vor:

1. Erstellen Sie einen neuen Bericht mit einer einzigen Seite und fügen Sie eine Pivot-Tabelle ein.

   ![Berichtseditor mit Seitenaktivität und Pivot-Tabellenoption im Symbolleistenmenü](assets/cube-insert-in-report.png)

1. Im Tab **[!UICONTROL Daten]** haben Sie die Möglichkeit, einen existierenden Cube auszuwählen. Auf diese Weise werden automatisch die Dimensionen und Kennzahlen angezeigt, die zuvor konfiguriert wurden.

   Registerkarte ![Daten der Pivot-Tabelle mit dem im Feld Cube ausgewählten Cube „Neues Clientprofil“](assets/cube-selected-in-report.png)

   Auf diese Weise können Sie den anzuzeigenden Bericht erstellen. Weitere Informationen finden Sie unter [Schritt 2: Auswahl der Zeilen und Spalten](#step-2---select-lines-and-columns).
