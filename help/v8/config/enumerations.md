---
title: Verwalten von Aufzählungen
description: Erfahren Sie, wie Sie mit Aufzählungen arbeiten.
feature: Configuration, Application Settings
role: Developer
version: Campaign v8, Campaign Classic v7
level: Intermediate, Experienced
exl-id: 799978e7-025d-4ab0-b198-0e568e4f8ea9
TQID: 'https://experienceleague.adobe.com/xXZIcDJ92-bWCjCvM0LuPPTxFWEwjG9eD6VS8wqv4Ms'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '909'
ht-degree: 80%
---
# Arbeiten mit Aufzählungen {#enumerations}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie mit den Auflistungstypen arbeiten und die Alias-Verwaltung einrichten können, damit Sie Feldwerte standardisieren können, die Dateneingabe konsistenter gestalten und Abfragen vereinfachen können.

>[!ENDSHADEBOX]

Eine Aufzählung (auch als Aufzählungsliste bezeichnet) ist eine vordefinierte Liste von Werten, die Sie zum Ausfüllen bestimmter Felder verwenden können. Aufzählungen helfen dabei, Feldwerte zu standardisieren, sodass die Dateneingabe konsistenter wird und Abfragen vereinfacht werden.

Wenn Werte definiert sind, werden sie in einer Dropdown-Liste angezeigt. Ein Wert kann direkt ausgewählt oder über eine prädiktive Eingabe eingegeben werden, bei der übereinstimmende Einträge vorgeschlagen und ausgefüllt werden. Einige Felder enthalten vordefinierte Aufzählungen. Bei Bedarf können zusätzliche Aufzählungen erstellt werden.

![Empfängerformular mit geöffneter Dropdown-Liste Sprache, in der die Auflistungswerte Englisch, Französisch, Italienisch, Russisch und Spanisch aufgelistet sind](assets/enum_values.png)


## Aufzählungstypen {#types-of-enum}

Aufzählungen werden im Ordner **[!UICONTROL Administration > Plattform > Aufzählungen]** des Explorers gespeichert.

![Zugreifen auf Aufzählungen](../config/assets/enumerations-menu.png)


Eine Auflistung kann sein: **Öffnen**, **System**, **Emoticon** oder **Schließen**.

* Eine Aufzählung des Typs **Offen** ermöglicht es Benutzerinnen und Benutzern, neue Werte direkt in die auf dieser Aufzählung basierenden Felder einzufügen.
* Ein Aufzählung des Typs **Geschlossen** verfügt über eine feste Liste von Werten, die nur über den Ordner **[!UICONTROL Administration > Plattform > Aufzählungen]** des Explorers geändert werden kann.
* Eine Aufzählung des Typs **Emoticon** wird verwendet, um die Emoticon-Liste zu aktualisieren. Weitere Informationen
* Eine Auflistung des Typs **System** ist mit Systemfeldern verknüpft und enthält einen internen Namen.

Für Aufzählungen des Typs **Offen** und **Geschlossen** sind spezifische Optionen verfügbar:

* **Einfache Aufzählung** ist der Standardtyp.
* **Alias-Verwaltung** für die Aufzählung wird verwendet, um die in der Datenbank gespeicherten Aufzählungswerte zu harmonisieren. [Weitere Informationen](#alias-cleansing)
* **Reserviert für Klassierung** ist eine Option, durch die Sie Cube-Werte mit dieser Aufzählung verknüpfen können. [Weitere Informationen](../reporting/gs-cubes.md)


## Alias-Bereinigung {#alias-cleansing}

In Auflistungsfeldern kann ein Wert aus der Dropdown-Liste ausgewählt oder manuell eingegeben werden, wenn er nicht in der Liste verfügbar ist. Benutzerdefinierte Werte können zur Auflistung hinzugefügt werden, wenn die Option **[!UICONTROL Öffnen]** aktiviert ist. Diese Werte können später durch die Alias-Verwaltung standardisiert werden, die Varianten automatisch durch den richtigen Begriff ersetzt (z. B. die Konvertierung von `Adob` in `Adobe`).


>[!CAUTION]
>
>Die Datenbereinigung ist ein kritischer Vorgang, der sich auf Datenbankwerte auswirkt. Adobe Campaign führt Massenaktualisierungen von Daten durch, die zum Löschen bestimmter Werte führen können. Dieser Vorgang ist nur für erfahrene Benutzer gedacht.

Aktivieren Sie die Option **[!UICONTROL Alias-Verwaltung]**, um Datenbereinigungsfunktionen für eine Aufzählung zu verwenden. Wenn diese Option ausgewählt ist, wird unten im Fenster die Registerkarte **[!UICONTROL Alias]** angezeigt.

Wenn ein Wert eingegeben wird, der nicht in der Aufzählung einer Alias-Verwaltung vorhanden ist, wird er zur **Werte**-Liste hinzugefügt. Sie können [Aliase aus diesen Werten erstellen](#convert-to-alias) oder [neue Aliase von Grund auf erstellen](#create-alias).

### Erstellen eines Alias{#create-alias}

Gehen Sie wie folgt vor, um einen Alias zu erstellen:

1. Klicken Sie auf die Schaltfläche **[!UICONTROL Hinzufügen]** der Registerkarte **[!UICONTROL Alias]**.
1. Geben Sie den Alias an, der konvertiert werden soll, und wählen Sie in der Dropdown-Liste den anzuwendenden Wert aus.

   ![Erstellen eines neuen Alias](assets/new-alias.png)

1. Klicken Sie auf **[!UICONTROL OK]** und bestätigen Sie.

1. Speichern Sie Ihre Änderungen. Die Ersetzung von Werten erfolgt durch den Workflow der **Alias-Verwaltung**, der jede Nacht ausgeführt wird. Weitere Informationen finden Sie unter [Datenbereinigung durchführen](#running-data-cleansing).

Wenn der Wert **Adob** in einem firmenbezogenen Feld (in der Adobe Campaign-Client-Konsole, in einem Web-Formular) eingegeben wird, wird er in allen Feldern, die auf dieser Aufzählung basieren, automatisch durch den Wert **Adobe** ersetzt.

### Konvertieren eines falschen Werts in einen Alias{#convert-to-alias}

Sie können auch einen vorhandenen Aufzählungswert in einen Alias konvertieren. Um dies durchzuführen:

1. Klicken Sie mit der rechten Maustaste in der Werteliste einer Aufzählung und navigieren Sie zu **[!UICONTROL Aktionen… > Werte in Alias konvertieren…]**.

   ![Konvertieren eines Wertes in einen Alias](assets/convert-into-aliases.png)

1. Wählen Sie die Werte aus, die in Aliasse konvertiert werden sollen, und klicken Sie auf **[!UICONTROL Weiter]**.
1. Klicken Sie auf **[!UICONTROL Starten]**, um die Konvertierung zu starten.

   Nach Abschluss der Ausführung werden die Aliasse auf der Registerkarte **Alias** der Liste hinzugefügt. Sie können einen korrekten Wert verknüpfen, um falsche Einträge zu ersetzen. Um dies durchzuführen:

1. Wählen Sie einen zu bereinigenden Wert aus.
1. Klicken Sie auf die Schaltfläche **Detail…**.
1. Wählen Sie den neuen Wert in der Dropdown-Liste aus.

   ![Erstellen eines neuen Alias](assets/define-new-alias.png)


>[!NOTE]
>
>Sie können die Anzahl von Eingaben eines Alias in der **[!UICONTROL Treffer]**-Spalte auf der Unterregisterkarte **[!UICONTROL Alias]** nachverfolgen. Sie zeigt an, wie oft dieser Wert eingegeben wurde.  [Weitere Informationen](#calculate-entry-occurrences).

### Durchführen einer Datenbereinigung {#running-data-cleansing}

Die Datenbereinigung wird vom technischen Workflow der **[!UICONTROL Alias-Verwaltung]** durchgeführt. Er wird standardmäßig täglich ausgeführt.

Die Datenbereinigung kann über den Link **[!UICONTROL Werte bereinigen…]** ausgelöst werden.

Der Link **[!UICONTROL Erweiterte Parameter...]** ermöglicht die Festlegung des Datums, ab dem die gesammelten Werte berücksichtigt werden.

Klicken Sie auf die Schaltfläche **[!UICONTROL Starten]**, um die Datenbereinigung zu beginnen.

### Überwachen der Eingabeanzahl {#calculate-entry-occurrences}

Mit der Unterregisterkarte **[!UICONTROL Alias]** einer Aufzählung kann die Anzahl der Vorkommen eines Alias unter allen eingegebenen Werten angezeigt werden. Es handelt sich bei dieser Information um eine Schätzung. Sie wird in der Spalte **[!UICONTROL Treffer]** angezeigt.

>[!CAUTION]
>
>Die Berechnung der Alias-Eingabeanzahl kann lange dauern.
>

Sie können die Trefferberechnung manuell über den Link **[!UICONTROL Werte bereinigen…]** ausführen. Klicken Sie dazu auf die Schaltfläche **[!UICONTROL Erweiterte Parameter…]** und wählen Sie die gewünschten Optionen aus.

* **[!UICONTROL Anzahl der Alias-Erscheinungen aktualisieren]**: Ermöglicht es, die bereits berechneten Treffer ab dem angegebenen Berücksichtigungsdatum zu aktualisieren.
* **[!UICONTROL Anzahl der Alias-Erscheinungen von Beginn an neu berechnen]**: Ermöglicht die Durchführung der Berechnung auf der gesamten Adobe Campaign-Plattform.

Sie können auch einen dedizierten Workflow erstellen, um die Berechnung automatisch in bestimmten Abständen durchzuführen, beispielsweise jede Woche.

Erstellen Sie hierfür eine Kopie des Workflows **[!UICONTROL Alias-Verwaltung]**, passen Sie die Planung an und konfigurieren Sie in der Aktivität **[!UICONTROL Bereinigung der Aufzählungswerte]** folgende Parameter:

* **-updateHits**, um die Anzahl der Alias-Erscheinungen zu aktualisieren;
* **-updateHits:full** zur Neuberechnung aller Alias-Treffer.
