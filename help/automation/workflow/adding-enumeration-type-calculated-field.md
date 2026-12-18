---
product: campaign
title: Hinzufügen eines berechneten Felds vom Typ "Aufzählung"
description: Erfahren Sie, wie Sie ein berechnetes Feld vom Typ "Aufzählung" hinzufügen
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 4fe2ae81-faa6-4777-a332-70c451bca75b
TQID: 'https://experienceleague.adobe.com/SC-bh-Ms6cMAg0YV14vjf0wA-Ijw-D4MY-s4kqWXZiQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '685'
ht-degree: 74%
---
# Hinzufügen eines berechneten Felds vom Typ &quot;Aufzählung&quot; {#adding-an-enumeration-type-calculated-field}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie einer Abfrage ein berechnetes Feld vom Typ „Auflistungen“ hinzufügen und fehlende Auflistungswerte mit einer Warnung oder einem Fehler behandeln, damit Sie das Abfrageergebnis leichter lesen können.

>[!ENDSHADEBOX]

Hier möchten wir eine Abfrage mit einem berechneten Feld vom Typ **[!UICONTROL Auflistungen]** erstellen. Dieses Feld generiert eine zusätzliche Spalte im Datenvorschaufenster. In dieser Spalte werden die numerischen Werte angegeben, die als Ergebnis für jede Empfängerin bzw. jeden Empfänger (0, 1 und 2) zurückgegeben werden. Jedem Wert in der neuen Spalte wird ein Geschlecht zugewiesen: „Männlich“ für „1“, „Weiblich“ für „2“ oder „Nicht angegeben“, wenn der Wert „0“ ist.

* Welche Tabelle soll ausgewählt werden?

  Die Empfängertabelle (nms:recipient)

* Felder, die als Ausgabespalten verwendet werden sollen?

  Nachname, Vorname, Geschlecht

* Nach welchen Kriterien sind die Informationen zu filtern?

  Nach der Sprache der Empfänger

Gehen Sie wie folgt vor:

1. Öffnen Sie den [generischen Abfrage-Editor](../../v8/start/query-editor.md) und wählen Sie die Empfängertabelle (**[!UICONTROL nms:recipient]**) aus.
1. Wählen Sie im Fenster **[!UICONTROL Zu extrahierende Daten]** die Felder **[!UICONTROL Nachname]**, **[!UICONTROL Vorname]** und **[!UICONTROL Geschlecht]**.

   ![Daten zum Extrahieren des Fensters mit Nachname, Vorname und Geschlecht in der Liste der Ausgabespalten.](assets/query_editor_nveau_73.png)

1. In diesem Beispiel ist keine **[!UICONTROL Sortierung]** erforderlich. Sie können somit direkt auf **[!UICONTROL Weiter]** klicken.
1. Wählen Sie dann im **[!UICONTROL Datenfilter]**-Fenster die Option **[!UICONTROL Filterbedingungen]**.
1. Konfigurieren Sie im Fenster **[!UICONTROL Zielelement]** eine Bedingung, die als Ergebnis alle deutschsprachigen Empfänger ausgibt.

   ![Fenster des Zielelements mit der Filterbedingungssprache (@language) gleich EN.](assets/query_editor_nveau_74.png)

1. Klicken Sie dann im Fenster **[!UICONTROL Datenformatierung]** auf die Schaltfläche **[!UICONTROL Berechnetes Feld hinzufügen]**.

   ![Datenformatierungsfenster mit hervorgehobener Schaltfläche „Berechnetes Feld hinzufügen“.](assets/query_editor_nveau_75.png)

1. Wählen Sie im Feld **[!UICONTROL Typ]** des Fensters **[!UICONTROL Definition eines berechneten Export-Feldes]** die Option **[!UICONTROL Aufzählungen]** aus.

   Definieren Sie die Spalte, auf die sich das neue berechnete Feld beziehen soll. Wählen Sie hierzu aus der Dropdown-Liste des Felds **[!UICONTROL Quellspalte]** die Spalte **[!UICONTROL Geschlecht]** aus. Die Zielwerte beziehen sich auf diese Spalte **[!UICONTROL Geschlecht]**.

   ![Berechnete Felddefinition mit Typ auf „Auflistungen“ und Source-Spaltensatz auf „Geschlecht“.](assets/query_editor_nveau_76.png)

   Definieren Sie **Quellwert** und **Zielwert**. Der Zielwert erleichtert die Lesbarkeit des Abfrageergebnisses. Diese Abfrage sollte das Empfängergeschlecht zurückgeben. Das Ergebnis ist entweder 0, 1 oder 2.

   Klicken Sie für jedes Quell- und Zielwertpaar auf **[!UICONTROL Hinzufügen]** rechts oberhalb der **[!UICONTROL Liste der Aufzählungswerte]**:

   * Geben Sie bei **[!UICONTROL Quellwert]** in neue Zeilen jeweils die dem Geschlecht entsprechenden Zahlenwerte ein (0, 1 und 2).
   * Geben Sie bei **[!UICONTROL Zielwert]** die den Zahlen entsprechende Bedeutung ein: &quot;Unbestimmt&quot; bei &quot;0&quot;, &quot;Männlich&quot; bei &quot;1&quot; und &quot;Weiblich&quot; bei &quot;2&quot;.

   Kreuzen Sie die Option **[!UICONTROL Quellwert]** beibehalten an und

   klicken Sie auf **[!UICONTROL OK]**, um die Konfiguration des berechneten Felds abzuschließen.

   ![Auflistungswerte, die die Quelle 0, 1 und 2 mit „Nicht angegeben“, „Männlich“ und „Weiblich“, zuordnen. Quellwert bleibt ausgewählt.](assets/query_editor_nveau_77.png)

1. Klicken Sie im Fenster **[!UICONTROL Datenformatierung]** auf **[!UICONTROL Weiter]**.
1. Nun können Sie die **[!UICONTROL Datenvorschau starten]**.

   Die berechnete Spalte zeigt an, welchem Geschlecht die drei Werte 0, 1 und 2 entsprechen:

   * 0 für &quot;Unbestimmt&quot;
   * 1 für &quot;Männlich&quot;
   * 2 für &quot;Weiblich&quot;

   ![Datenvorschau mit Spalten mit Geschlecht- und Geschlechtsspezifikationen, z. B. 1 mit Männlich und 0 mit Nicht angegeben.](assets/query_editor_nveau_78.png)

   Wenn Sie beispielsweise in der **[!UICONTROL Liste der Auflistungswerte]** Geschlecht „2“ nicht eingeben und die Funktion **[!UICONTROL Warnhinweis erzeugen und fortfahren]** des Felds **[!UICONTROL Andernfalls]** ausgewählt ist, erhalten Sie ein Warnprotokoll. Dieses Protokoll gibt an, dass Geschlecht „2“ (Weiblich) nicht eingegeben wurde. Dieser Hinweis wird im Bereich **[!UICONTROL Beim Export erzeugte Logs]** des Datenvorschaufensters angezeigt.

   ![Datenvorschau mit einer gekennzeichneten Zeile für Geschlecht 2 und dem Protokollauflistungswert 2 ist für Spalte @gender nicht vorhanden.](assets/query_editor_nveau_79.png)

   Nehmen wir ein anderes Beispiel und gehen wir davon aus, dass der Aufzählungswert „2“ nicht eingegeben wurde. Wählen Sie die Funktion **[!UICONTROL Fehler erzeugen und Zeile zurückweisen]** aus: Alle Empfangenden mit Geschlecht „2“ werden als Anomalien ausgegeben und die anderen Informationen in der Zeile (Vor- und Nachname usw.) werden nicht exportiert. Im Feld **[!UICONTROL Beim Export erzeugte Logs]** des Datenvorschaufensters wird eine entsprechende Fehlernachricht ausgegeben. Dieses Protokoll zeigt an, dass der Aufzählungswert „2“ nicht eingegeben wurde.

   ![Datenvorschau mit Fehlersymbolen in zurückgewiesenen Gender-2-Zeilen und der Log-Auflistungswert 2 ist nicht vorhanden.](assets/query_editor_nveau_80.png)
