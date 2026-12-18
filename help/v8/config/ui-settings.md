---
title: Einstellungen der Campaign-Benutzeroberfläche
description: Erfahren Sie, wie Sie die Einstellungen der Campaign-Benutzeroberfläche anpassen können.
feature: Application Settings
role: Admin, Developer
level: Beginner
exl-id: 9fa6fc42-45be-41db-9b4a-19b3b0c40dcd
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/2hwiutGxqcitRmeG9ceUMCW1rBGNomWMK8aM2ZDAJ-0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1156'
ht-degree: 70%
---
# Einstellungen der Campaign-Benutzeroberfläche {#ui-settings}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Listen verwalten und anpassen können, indem Sie weitere Datensätze laden, Spalten hinzufügen und entfernen, eine Listenkonfiguration speichern und Daten sortieren, damit Sie weitere Informationen anzeigen oder nicht verwendete Spalten ausblenden können.

>[!ENDSHADEBOX]

## Standardeinheiten {#default-units}

In Adobe Campaign können Werte für Felder, die eine Dauer angeben (z. B. Gültigkeitsdauer der Ressourcen, Validierungs-Deadline einer Aufgabe usw.), in den folgenden **Einheiten** ausgedrückt werden:

* **[!UICONTROL s]** für Sekunden
* **[!UICONTROL min]** für Minuten
* **[!UICONTROL h]** für Stunden
* **[!UICONTROL T]** für Tage

## Anpassen von Campaign Explorer{#customize-explorer}

Sie können Ordner zu Campaign Explorer hinzufügen, Ansichten erstellen und Berechtigungen zuweisen.

Erfahren Sie, wie Sie Ordner und Ansichten in [Ordnern und Ansichten](../audiences/folders-and-views.md) verwalten.

## Verwalten und Anpassen von Listen {#customize-lists}

In der Campaign-Client-Console werden die Daten in Listen angezeigt. Sie können diese Listen Ihren Bedürfnissen entsprechend anpassen. Sie können beispielsweise Spalten hinzufügen, Daten filtern, Einträge zählen und Ihre Einstellungen speichern und freigeben.

Darüber hinaus können Sie Filter erstellen und speichern.  Weitere Informationen zu Filtern finden Sie unter [Arbeiten mit Filtern in Adobe Campaign](../audiences/create-filters.md).

### Anzahl der Einträge {#number-of-records}

Standardmäßig lädt Adobe Campaign die ersten 200 Datensätze einer Liste. Das bedeutet, dass nicht unbedingt alle Datensätze der Tabelle angezeigt werden, die Sie gerade anzeigen. Sie können die Anzahl der Datensätze in der Liste zählen und weitere Datensätze laden.

Im rechten unteren Bereich der Listenanzeige zeigt ein **Zähler** die Anzahl an geladenen Datensätzen sowie die Gesamt-Datensatzanzahl an (unter Berücksichtigung aller angewendeten Filter):

![Anzeigen der Gesamtzahl der Einträge in einer Liste](assets/number-of-records.png)

Wenn rechts anstelle der Gesamtzahl ein Fragezeichen angezeigt wird, wie etwa `240/?`, klicken Sie auf den Zähler, um die Berechnung zu starten.

Um zusätzliche Einträge zu laden und anzuzeigen, klicken Sie auf **[!UICONTROL Weiter laden]**. Standardmäßig werden 200 Einträge geladen. Um die standardmäßige Anzahl der Einträge zu ändern, die geladen werden sollen, verwenden Sie das Symbol **[!UICONTROL Liste konfigurieren]** in der rechten unteren Ecke der Liste. Im Listenkonfigurationsfenster können Sie dann durch Klicken auf **[!UICONTROL Erweiterte Parameter]** (unten links) die Anzahl der abzurufenden Zeilen ändern.

Klicken Sie zum Laden aller Einträge mit der rechten Maustaste auf die Liste und wählen Sie **[!UICONTROL Alles laden]**.

>[!CAUTION]
>
>Wenn eine Liste eine große Menge an Einträgen enthält, kann das vollständige Laden einige Zeit in Anspruch nehmen.
>

### Hinzufügen und Entfernen von Spalten {#add-columns}

Für jede Liste kann die native Spaltenkonfiguration angepasst werden, um weitere Informationen anzuzeigen oder nicht verwendete Spalten auszublenden.

Wenn Daten in der Detailansicht eines Eintrags sichtbar sind, klicken Sie mit der rechten Maustaste auf das Feld und wählen Sie **[!UICONTROL Der Liste hinzufügen]** aus.

![Hinzufügen eines Felds in der Liste](assets/add-in-the-list.png)

Die Spalte wird rechts von den bereits angezeigten Spalten hinzugefügt.

![Hinzufügen einer Feldspalte](assets/add-a-column.png)

Sie können auch den Listenkonfigurationsbildschirm verwenden, um Spalten hinzuzufügen und zu entfernen:

1. Klicken Sie in einer Datensatzliste auf das Symbol **[!UICONTROL Liste konfigurieren]** unten rechts.
1. Doppelklicken Sie auf die Felder, die der Liste **[!UICONTROL Verfügbare Felder]** hinzugefügt werden sollen, und sie werden zur Liste **[!UICONTROL Ausgabespalten]** hinzugefügt.

   ![Listenkonfigurationsbildschirm](assets/list-config-screen.png)


   >[!NOTE]
   >
   >Erweiterte Felder werden standardmäßig nicht angezeigt. Um sie anzuzeigen, klicken Sie auf das Symbol **Erweiterte Felder anzeigen** unten rechts in der Liste der verfügbaren Felder.
   >
   >Die Art der Felder (SQL-Felder, verknüpfte Tabellen, berechnete Felder usw.) wird durch verschiedene Symbole verdeutlicht. Für das jeweils ausgewählte Feld wird unter der Liste der verfügbaren Felder die entsprechende Beschreibung angezeigt.
   >

1. Mit den Pfeilen nach oben/unten können Sie die **Anzeigereihenfolge** ändern.

1. Wählen Sie **[!UICONTROL OK]** aus, um die Konfigurationen zu bestätigen und das Ergebnis anzuzeigen.

Wenn Sie eine Spalte entfernen möchten, wählen Sie sie aus und klicken Sie auf das **Papierkorb**-Symbol.

Sie können das Symbol **[!UICONTROL Werteverteilung]** verwenden, um die Aufteilung der Werte für das ausgewählte Feld im aktuellen Ordner anzeigen.

![Dialogfeld „Werteverteilung“, in dem jeder Typ mit seiner Anzahl und seinem Prozentsatz für den Ordner „Services und Abonnements“ aufgeführt ist](assets/value-distribution.png)


### Erstellen einer neuen Spalte {#create-a-new-column}

Sie können neue Spalten erstellen, um zusätzliche Felder in der Liste anzuzeigen.

Gehen Sie wie folgt vor, um eine Spalte zu erstellen:

1. Klicken Sie in einer Datensatzliste auf das Symbol **[!UICONTROL Liste konfigurieren]** unten rechts.
1. Klicken Sie auf das Symbol **[!UICONTROL Hinzufügen]**, um ein neues Feld in der Liste anzuzeigen.
1. Konfigurieren Sie Feld, das in der Spalte hinzugefügt werden soll.


### Anzeigen von Daten in Unterordnern {#display-sub-folders-records}

Bei Listen stehen zwei verschiedene Anzeigemodi zur Verfügung:

* Alle im ausgewählten Ordner enthaltenen Einträge (Standard)
* Alle im ausgewählten Ordner und dessen Unterordnern enthaltenen Einträge

Um zwischen den beiden Anzeigemodi zu wechseln, klicken Sie in der Campaign-Symbolleiste auf **[!UICONTROL Unterordner anzeigen]**.

### Speichern einer Listenkonfiguration {#saving-a-list-configuration}

Die Listenkonfigurationen werden für jede Benutzerin und jeden Benutzer lokal definiert. Wenn der lokale Cache gelöscht wird, werden lokale Konfigurationen deaktiviert.

Standardmäßig gelten die Einstellungsparameter für alle Listen mit dem entsprechenden Ordnertyp. Wenn Sie die Weise ändern, wie die Empfängerliste in einem Ordner angezeigt wird, wird diese Konfiguration auf alle anderen Empfängerordner angewendet.

Sie können mehr als eine Konfiguration speichern, um sie auf verschiedene Ordner desselben Typs anzuwenden. Die Konfiguration wird mit den Eigenschaften des Ordners gespeichert, der die Daten enthält, und kann erneut angewendet werden.

Gehen Sie folgendermaßen vor, um eine Listenkonfiguration zu speichern, damit sie wiederverwendet werden kann:

1. Klicken Sie im Explorer mit der rechten Maustaste auf den Ordner, der die angezeigten Daten enthält.
1. Wählen Sie **[!UICONTROL Eigenschaften]** aus.
1. Wählen Sie **[!UICONTROL Erweiterte Parameter]** aus und geben Sie im Feld **[!UICONTROL Konfiguration]** einen Namen ein.
1. Wählen Sie **[!UICONTROL OK]** und danach **[!UICONTROL Speichern]** aus.

Sie können diese Konfiguration dann auf einen anderen Ordner desselben Typs anwenden. Erfahren Sie mehr über Ordner in [Ordnern und Ansichten](../audiences/folders-and-views.md).

### Exportieren einer Liste {#exporting-a-list}

Um Daten aus einer Liste zu exportieren, müssen Sie einen Export-Assistenten verwenden. Um darauf zuzugreifen, wählen Sie die zu exportierenden Elemente in der Liste aus, klicken Sie mit der rechten Maustaste und wählen Sie **[!UICONTROL Exportieren…]** aus.

<!--The use of the import and export functions is explained in [Generic imports and exports](../../platform/using/about-generic-imports-exports.md).-->

>[!CAUTION]
>
>Listenelemente dürfen nicht mithilfe der Kopieren/Einfügen-Funktion exportiert werden.

### Sortieren einer Liste {#sorting-a-list}

Listen können eine große Datenmenge enthalten. Sie können diese Daten sortieren oder einfache oder erweiterte Filter anwenden. Mit der Sortierung können Sie Daten in auf- oder absteigender Reihenfolge anzeigen. Mit Filtern können Sie Kriterien definieren und kombinieren, damit nur ausgewählte Daten angezeigt werden.

Klicken Sie auf die Spaltenüberschrift, um eine aufsteigende oder absteigende Sortierung anzuwenden oder die Datensortierung abzubrechen. Der aktive Sortierstatus und die Sortierreihenfolge werden durch einen blauen Pfeil vor der Spaltenbeschriftung angezeigt. Ein roter Bindestrich vor der Spaltenbeschriftung bedeutet, dass die Sortierung auf Daten angewendet wird, die aus der Datenbank indiziert wurden. Diese Sortiermethode wird verwendet, um Sortieraufträge zu optimieren.

Sie können auch eine Sortierung konfigurieren oder Sortierkriterien kombinieren. Gehen Sie dazu wie folgt vor:

1. Wählen Sie rechts unten von der Liste **[!UICONTROL Liste konfigurieren]** aus.
1. Wählen Sie im Listenkonfigurationsfenster den Tab **[!UICONTROL Sortierung]** aus.
1. Wählen Sie die zu sortierenden Felder und die Sortierrichtung aus (auf- oder absteigend).
1. Die Sortierpriorität wird durch die Reihenfolge der Sortierspalten definiert. Um die Priorität zu ändern, ändern Sie mithilfe der entsprechenden Symbole die Reihenfolge der Spalten.

   Die Anzeige der Spalten in der Liste ist unabhängig von der Priorität der Sortierkriterien.

1. Wählen Sie **[!UICONTROL OK]** aus, um die Einstellungen zu bestätigen und das Ergebnis anzuzeigen.


## Zusätzliche Ressourcen

* **[Erste Schritte mit der Campaign-Benutzeroberfläche](../start/campaign-ui.md)** - Erfahren Sie, wie Sie auf die Adobe Campaign-Benutzeroberfläche zugreifen und diese durchsuchen können.
* **[Arbeiten mit Auflistungen](../config/enumerations.md)** - Standardisieren Sie Feldwerte mit vordefinierten Dropdown-Listen, um eine schnellere, konsistentere Dateneingabe zu ermöglichen.
