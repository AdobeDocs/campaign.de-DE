---
product: campaign
title: SQL-Code und JavaScript-Code
description: Weitere Informationen zu Workflow-Aktivitäten mit SQL- und JavaScript-Code
feature: Workflows
Role: User
level: Experienced
version: Campaign v8, Campaign Classic v7
exl-id: 8c385847-a320-4cd9-9048-2bf9daf2ee07
TQID: 'https://experienceleague.adobe.com/J1oZUE7vCyJvodf0-09QoG24gWY9P9sSgqsH7rXibgk'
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
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '515'
ht-degree: 56%
---
# SQL-Code und JavaScript-Code{#sql-code-and-javascript-code}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie ein SQL-Script ausführen, befolgen Sie die Best Practices im Fehlerfall, um die reibungslose Ausführung Ihrer Workflows bei der Ausführung von benutzerdefiniertem SQL zu gewährleisten, und führen Sie JavaScript-Code mit einer Ausführungsverzögerung aus, die Sie ändern können.

>[!ENDSHADEBOX]

## SQL-Code {#sql-code}

Die Aktivität **[!UICONTROL SQL-Code]** führt ein SQL-Skript aus. Das Skript ist eine JST-Vorlage.

![Dialogfeld für die Aktivität „SQL-Code“ mit dem Feld „Bezeichnung“, dem SQL-Script-Editor und der Option „Fehler verarbeiten“](assets/sql_code.png)

* **[!UICONTROL Script]**

  Das auszuführende Skript wird im zentralen Bereich des Editors angezeigt. Da es sich beim Skript um eine JST-Vorlage handelt, kann es entsprechend dem Workflow-Kontext konfiguriert werden.

* **[!UICONTROL Fehler verarbeiten]**

  Siehe [Fehler verarbeiten](monitor-workflow-execution.md#processing-errors).

### Wichtige Hinweise {#important-notes}

Ab 8.9.1 wurden die Workflow-Aktivitäten **[!UICONTROL SQL-Code]** und **[!UICONTROL SQL-Daten-Management]** verbessert, um PostgreSQL-Datenbanken besser zu schützen und dafür zu sorgen, dass Ihre Workflows reibungslos ausgeführt werden, wenn benutzerdefinierte SQL von Campaign aus ausgeführt wird. Im Folgenden finden Sie Best Practices für den Fall von Fehlern.

Optionen sind unter **[!UICONTROL Administration]** > **[!UICONTROL Plattform]** > **[!UICONTROL Optionen]** verfügbar. Für den Fall von Fehlern stehen zwei Lösungen zur Verfügung:

**Lösung 1**

`XtkSecurity_FeatureFlag_SqlSensitive` auf `0` setzen. Die Funktion ist deaktiviert.

**Lösung 2**

`XtkSecurity_SqlSensitive_Methods` ändern. Sie können `<method name="TRUNCATE" action="block"/>` in `<method name="TRUNCATE" action="warn"/>` ändern

Andere Methoden wie VACUUM FULL, REINDEX, CREATE INDEX, DROP INDEX sind ebenfalls standardmäßig blockiert, um die Datenbankintegrität zu schützen. Seien Sie vorsichtig, wenn Sie sie auf WARNUNG anstelle von BLOCK einstellen möchten. Diese Methoden können bei der Ausführung schwerwiegende Auswirkungen auf die Datenbankleistung haben.

## JavaScript-Code und erweiterter JavaScript-Code {#javascript-code}

Aktivitäten mit **[!UICONTROL JavaScript-Code]** und **[!UICONTROL erweitertem JavaScript-Code]** führen im Kontext von Workflows ein JavaScript-Script aus. Weitere Informationen zur Scripterstellung finden Sie in diesen Abschnitten:

* [JavaScript-Scripte und -Vorlagen](javascript-scripts-and-templates.md)
* [Beispiele für JavaScript-Code in Workflows](javascript-in-workflows.md)

### Ausführungsverzögerung {#exec-delay}

Ab Version 20.2 wurde eine Ausführungsverzögerung zu den Aktivitäten **[!UICONTROL JavaScript-Code]** und **[!UICONTROL Erweiterter JavaScript-Code]** hinzugefügt. Standardmäßig darf die Ausführungsphase nicht länger als eine Stunde sein. Nach dieser Verzögerung wird der Vorgang mit einer Fehlermeldung abgebrochen und die Ausführung der Aktivität schlägt fehl.

Sie können diese Verzögerung im Feld **[!UICONTROL Ausführung stoppen nach]** in diesen Aktivitäten ändern.

Um diese Begrenzung zu ignorieren, müssen Sie den Wert auf **0** setzen.

### JavaScript-Code {#js-code-desc}

![Dialogfeld der JavaScript-Code-Aktivität mit der Option Bezeichnung, Ausführung nach und Skript anhalten und Fehler verarbeiten](assets/javascript_code.png)

* **[!UICONTROL Script]**: Das auszuführende Script wird in den zentralen Bereich des Editors eingefügt.

* **[!UICONTROL Fehler verarbeiten]**: Siehe [Fehler verarbeiten](monitor-workflow-execution.md#processing-errors).

### Erweiterter JavaScript-Code {#adv-js-code-desc}

![Erweiterte JavaScript-Code-Aktivität mit dem Skript-Editor „Erster Aufruf“ und „Nächster Aufruf“ und der OK-Transition](assets/advanced_javascript_code.png)

* **[!UICONTROL Erster Aufruf]**: Das beim ersten Aufruf auszuführende Script wird im oberen Bereich des Editors eingefügt.
* **[!UICONTROL Nächste Aufrufe]**: Das bei allen weiteren Aufrufen auszuführende Script wird im unteren Bereich des Editors eingefügt.
* **[!UICONTROL Transitionen]**: Es ist möglich, mehrere aus dieser Aktivität ausgehende Transitionen zu definieren.
* **[!UICONTROL Zeitplan]** Im Tab **[!UICONTROL Planung]** können der Ausführungszeitpunkt und -rhythmus der Aktivität definiert werden.

Erweitertes JavaScript ist eine persistente Aufgabe und wird in regelmäßigen Abständen zurückgerufen, wenn es nicht als abgeschlossen markiert wurde. Um die Aufgabe zu beenden und künftige Rückrufe zu verhindern, müssen Sie die **task.setCompleted()**-Methode im Abschnitt **[!UICONTROL Nächste Aufrufe]** verwenden:

```
task.postEvent(task.transitionByName("ok")); // to transition to Ok branch
task.setCompleted();

return 0;
```
