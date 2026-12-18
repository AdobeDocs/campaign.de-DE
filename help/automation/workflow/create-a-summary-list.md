---
product: campaign
title: Erstellen einer zusammenfassenden Liste
description: Erstellen einer zusammenfassenden Liste
feature: Workflows, Data Management
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 86dee66a-357a-4927-916e-51cde6c006d5
TQID: 'https://experienceleague.adobe.com/-pe9wOpEgZGYZg-mC5EBSQ6sH-pxsLC1HvUEnVxVBPM'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1374'
ht-degree: 76%
---
# Erstellen einer zusammenfassenden Liste{#creating-a-summary-list}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Datei laden, die Daten über einen Link zu einer Referenztabelle anreichern, die Datenbank nach einer Abstimmung aktualisieren und eine Zusammenfassungsliste erstellen, damit Sie eine globale Ansicht der angereicherten Daten erstellen können.

>[!ENDSHADEBOX]

Das folgende Anwendungsbeispiel erläutert die Erstellung eines Workflows zum Abruf und zur Anreicherung von Dateien mit dem Ziel, eine zusammenfassende Liste zu erstellen. Das Beispiel basiert auf einer Liste von Kontakten, die in einem Geschäft Einkäufe getätigt haben.

![Workflow-Diagramm: Datei-Wächter, Laden (Datei), Anreicherung, Daten-Update, Anreicherung 2, Listen-Update und eine Wartezeit.](assets/uc2_enrich_overview.png)

Die Datenstruktur stellt sich wie folgt dar:

![Datenstruktur: Käufe und Kontakttabellen sind verknüpft und eine separate Stores-Tabelle mit refStoreName und zipCodeRef.](assets/uc2_enrich_data.png)

Sie ermöglicht Ihnen Folgendes:

* Verwendung der verschiedenen Optionen der Anreicherung;
* Aktualisierung der in der Datenbank gespeicherten Informationen im Anschluss an eine Abstimmung;
* Erstellung einer Gesamtübersicht der angereicherten Daten.

Gehen Sie wie folgt vor, um eine zusammenfassende Liste zu erstellen:

1. Abruf und Ladung einer Verkaufsdatei in die Workflow-Arbeitstabelle.
1. Anreicherung der importierten Daten durch Erstellung einer Relation zu einer Referenztabelle.
1. Aktualisierung der Verkaufsdatei mit den Anreicherungsdaten.
1. Anreicherung der Kontaktdaten mit einem aus der Verkaufstabelle stammenden Aggregat.
1. Erstellung einer zusammenfassenden Liste.

## Schritt 1: Laden der Datei und Abstimmung der importierten Daten {#step-1--loading-the-file-and-reconciling-the-imported-data}

Die zu ladenden Verkaufsdaten weisen folgende Struktur auf:

```
Product Name;Product price;Store
Computer;2000;London 3
Tablet;600;Cambridge
Computer;2000;London 5
Computer;2000;London 8
Tablet;600;Cambridge
Phone;500;London 5
```

Die Daten stammen aus der Datei &quot;Verkauf.txt&quot;

1. Ziehen Sie die Aktivitäten **Datei-Wächter** und **Laden (Datei)** in das Workflow-Diagramm.

   Der **Datei-Wächter** sammelt Dateien und sendet sie auf den Adobe Campaign-Server.

   Die Aktivität **Laden (Datei)** lädt die gesammelten Daten in die Arbeitstabelle des Workflows. Weitere Informationen zu dieser Aktivität finden Sie unter [Laden (Datei)](data-loading-file.md).

1. Konfigurieren Sie die Aktivität **Datei-Wächter** so, dass Textdateien (&#42;.txt) aus dem ausgewählten Verzeichnis gesammelt werden.

   ![Aktivität „Datei-Wächter“: Registerkarte „Verzeichnis“ mit aktiviertem *.txt-Filter und aktivierter Option „Datei-Nichtvorhandensein verarbeiten“.](assets/uc2_enrich_collecteur.png)

   Mit der Aktivität **Datei-Wächter** können Sie die Abwesenheit einer Datei im Quellverzeichnis verwalten. Kreuzen Sie hierzu die Option **[!UICONTROL Fehlen von Dateien bearbeiten]** an. In diesem Workflow wurde eine Aktivität **Warten** hinzugefügt, um eine weitere Dateisammlung zu versuchen, wenn sie zum Zeitpunkt der Sammlung im Verzeichnis fehlt.

1. Konfigurieren Sie die Aktivität **Laden (Datei)**, indem Sie eine Beispieldatei angeben, die die gleiche Datenstruktur wie die zu importierenden Daten aufweist.

   ![Aktivität zum Laden (Datei) von Daten mit Purchases.txt als Beispieldatei und einer Vorschau von productName, productPrice, storeName.](assets/uc2_enrich_chargement1.png)

   Klicken Sie auf den Link **[!UICONTROL Zur Formatänderung hier klicken...]**, um die Spaltenbezeichnungen denen der Verkauf-Tabelle anzupassen.

   ![Dateiformatfenster mit Spalten „productName“, „productPrice“ und „storeName“, Semikolon-Trennzeichen und erster Zeile als Kopfzeile.](assets/uc2_enrich_chargement2.png)

Nach dem Import der Daten, werden diese durch Erstellung einer Relation zur Referenztabelle (hier Geschäft) angereichert.

Ziehen Sie die Aktivität „Anreicherung“ in das Diagramm und konfigurieren Sie sie wie folgt:

1. Definieren Sie als Hauptmenge die aus der Aktivität **Laden (Datei)** stammenden Daten.

   ![Anreicherungsaktivität mit Laden (Datei) von Daten als Primärem Satz sowie Verknüpfungen „Daten hinzufügen“ und „Zusätzliche Daten bearbeiten“.](assets/uc2_enrich_enrich1.png)

1. Klicken Sie auf **[!UICONTROL Daten hinzufügen]** und wählen Sie die Option **[!UICONTROL Relation]** aus.

   ![Select : Der Datentyp, der hinzugefügt werden soll, wenn die Option „Link A“ ausgewählt ist.](assets/uc2_enrich_enrich2.png)

1. Aktivieren Sie die Option **[!UICONTROL Sammlung definieren]**.
1. Wählen Sie das Schema &quot;Geschäfte&quot; als Zielschema aus.

   ![Linkdefinition: Definieren Sie eine Sammlung, die als Link-Typ ausgewählt wurde, mit dem Schema „Speichert“ als Zielschema.](assets/uc2_enrich_enrich3.png)

Weitere Informationen zu den verschiedenen Link-Typen finden Sie unter [Daten anreichern und ändern](targeting-workflows.md#enrich-and-modify-data).

Im nächsten Bildschirm ist der Join zu erstellen, der die Abstimmung zwischen den Daten erlaubt. Wählen Sie aus der Hauptmenge die Quelle und aus dem Schema &quot;Geschäfte&quot; den Zieldatensatz aus.

![Join-Bedingungen für die Relationsdefinition, die dem Quellfeld „storeName“ mit dem Zielfeld „refStoreName“ entsprechen.](assets/uc2_enrich_enrich4.png)

Dank des Joins ist es nun möglich, die Workflow-Arbeitstabelle um eine aus dem Schema &quot;Geschäfte&quot; stammende Spalte zu erweitern: hier &quot;Referenz-Postleitzahl&quot;.

1. Öffnen Sie die Anreicherung.
1. Klicken Sie auf **[!UICONTROL Zusätzliche Daten bearbeiten...]**
1. Fügen Sie &quot;Referenz-Postleitzahl&quot; zu den **[!UICONTROL Ausgabespalten]** hinzu.

![Feld für die Postleitzahl-Referenz aus dem Speicher-Link wurde den Ausgabespalten der Anreicherung hinzugefügt.](assets/uc2_enrich_enrich5.png)

Nach der Anreicherung stellen sich die Daten der Workflow-Arbeitstabelle wie folgt dar:

![Arbeitstabellendaten nach der Anreicherung, mit der Spalte „Postleitzahl-Referenz“ neben „productName“, „productPrice“ und „storeName“.](assets/uc2_enrich_population1.png)

## Schritt 2: Schreiben der angereicherten Daten in die Tabelle &quot;Käufe&quot; {#step-2--writing-enriched-data-to-the--purchases--table}

In diesem Schritt wird beschrieben, wie die importierten und angereicherten Daten in die Tabelle „Käufe“ geschrieben werden. Dafür müssen wir eine Aktivität vom Typ **Daten-Update** verwenden.

Vor der Aktualisierung sind die Daten der Workflow-Arbeitstabelle mit denen aus der Zielgruppendimension **Verkauf** abzustimmen.**&#x200B;**

1. Gehen Sie in den Tab **[!UICONTROL Abstimmung]** der Anreicherung.
1. Wählen Sie die Zielgruppendimension, im vorliegenden Beispiel also das Schema &#39;Verkauf&#39;, aus.
1. Geben Sie einen Quellausdruck für die Daten der Workflow-Arbeitstabelle an (hier &quot;NameGeschäft&quot;).
1. Geben Sie dann einen Zielausdruck für die Daten der Verkauf-Tabelle an (hier &quot;NameGeschäft&quot;).
1. Aktivieren Sie die Option **[!UICONTROL Nicht abgestimmte Daten aus der Arbeitstabelle beibehalten]**.

![Registerkarte „Abstimmung“ mit der Zielgruppendimension „Käufe“ und dem StoreName, der mit @storeName abgeglichen wurde.](assets/uc2_enrich_reconciliation.png)

Konfigurieren Sie die **Datenaktualisierung**-Aktivität wie folgt:

1. Aktivieren Sie im Feld **[!UICONTROL Aktionstyp]** die Option **[!UICONTROL Hinzufügen oder aktualisieren]**, um zu vermeiden, dass bei jedem Datenabruf neue Datensätze erstellt werden.
1. Geben Sie bei der Option **[!UICONTROL Datensatz-Identifizierung]** den Wert **[!UICONTROL Über die Zielgruppendimension]** an.
1. Wählen Sie als **[!UICONTROL Dokumenttyp]** das Schema &quot;Verkauf&quot; aus.
1. Geben Sie die Liste der zu aktualisierenden Felder an. In der Spalte **[!UICONTROL Ziel]** können Sie die Felder des Schemas „Käufe“ definieren. In der Spalte **[!UICONTROL Ausdruck]** können Sie die Felder der Arbeitstabelle auswählen, um eine Zuordnung vorzunehmen.
1. Aktivieren Sie die Option **[!UICONTROL Ausgehende Transition erzeugen]**.


## Schritt 3: Anreicherung der &quot;Kontakt&quot;-Daten {#step-3--enriching--contact--data-}

Das Schema „Kontakte“ ist physisch mit dem Schema „Käufe“ verknüpft. Dies ermöglicht die Verwendung einer weiteren Option der Anreicherungsaktivität, nämlich das Hinzufügen von mit der Filterdimension verbundenen Daten.

Ziel dieser zweiten Anreicherung ist es, ein Aggregat von Verkaufsdaten zu erstellen, um den Gesamtumsatz pro identifiziertem Kontakt zu berechnen.

1. Ziehen Sie eine **Abfrage** in das Workflow-Diagramm, um alle in der Datenbank gespeicherten **Kontakte** abzurufen.
1. Schließen Sie eine **Anreicherung** an und definieren Sie als Hauptmenge die Population aus der vorangehenden Abfrage.
1. Klicken Sie auf **[!UICONTROL Daten hinzufügen]**.
1. Aktivieren Sie die Option **[!UICONTROL Daten in Relation mit der Filterdimension]**.
1. Wählen Sie im Fenster **[!UICONTROL Auswahl der hinzuzufügenden Daten]** erneut die Option **[!UICONTROL Daten in Relation mit der Filterdimension]** aus.
1. Markieren Sie den Knoten **[!UICONTROL Verkauf]** und klicken Sie auf **[!UICONTROL Weiter]**.

   ![Select-Felder zum Hinzufügen eines Fensters mit Daten, die mit der ausgewählten Filterdimension verknüpft sind, und hervorgehobenem Kaufknoten.](assets/uc2_enrich_enrich9.png)

1. Wählen Sie aus der Dropdown-Liste des Felds **[!UICONTROL Abgerufene Daten]** die Option **[!UICONTROL Aggregate]** aus.

   ![Allgemeine Parameter der Purchases-Sammlung, wobei das Feld „Erfasste Daten“ auf „Aggregate“ gesetzt ist.](assets/uc2_enrich_enrich10.png)

1. Klicken Sie auf **[!UICONTROL Weiter]**.
1. Geben Sie folgenden Ausdruck an, um für jeden Kontakt die Summe der Verkäufe zu berechnen: &quot;Sum(@artikelpreis)&quot;.

   ![Daten zum Hinzufügen des Fensters mit dem Ausdruck „Summe(Produktpreis)“, der als Ausgabespalte definiert ist, um die Gesamtkäufe zu ergänzen.](assets/uc2_enrich_enrich6.png)

Für die zusammenfassende Liste werden Felder aus dem Verkaufsschema und aus der ersten Anreicherung benötigt.

1. Klicken Sie daher in der Anreicherung auf den Link **[!UICONTROL Zusätzliche Daten bearbeiten...]**.
1. Fügen Sie die Felder &quot;Verkauf/NameGeschäft&quot; und &quot;Verkauf/Referenz-Postleitzahl&quot; hinzu.

   ![Ausgabespalten der Anreicherung 2: Kauf-Link, Summe(productPrice), storeName und das Feld Postleitzahl-Referenz.](assets/uc2_enrich_enrich7.png)

1. Gehen Sie in den Tab **[!UICONTROL Eigenschaften]**.
1. Ändern Sie die zweite Relation, um nur eine Zeile zu erstellen.

## Schritt 4: Erstellen einer zusammenfassenden Liste und Hinzufügen der Daten {#step-4--creating-and-adding-to-a-summary-list}

Im letzten Schritt werden die angereicherten Daten in eine Liste geschrieben.

1. Fügen Sie dem Workflow eine Aktivität **Liste aktualisieren** hinzu. Diese Aktivität muss mit der ausgehenden Transition der zweiten Anreicherungsaktivität verknüpft werden.
1. Aktivieren Sie die Option **[!UICONTROL Wenn nötig Liste erstellen (Titel berechnet)]**.
1. Wählen Sie einen Wert für den berechneten Namen aus. Im vorliegenden Beispiel wird das aktuelle Datum als Titel für die Liste verwendet: &lt;%= formatDate(new Date(), &quot;%2D/%2M/%2Y&quot;) %>.

Nach Ausführung des Workflows enthält die Liste folgende Informationen:

* eine Liste an Kontakten,
* eine Spalte mit Gesamtumsätzen,
* eine Spalte mit Geschäftsbezeichnungen,
* eine Spalte mit der Referenz-Postleitzahl für die Geschäfte, die im Referenzschema der Geschäfte enthalten sind.

![Abschließender Listeninhalt mit Kontakten, Summe(productPrice), Storename und Postleitzahl-Spalten.](assets/uc2_enrich_listfinal.png)
