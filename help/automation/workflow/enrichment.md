---
product: campaign
title: Anreicherung
description: Erfahren Sie mehr über die Workflow-Aktivität "Anreicherung".
feature: Workflows, Enrichment Activity, Targeting Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 23bfabac-62cc-4f86-a739-a34a0e183c31
TQID: 'https://experienceleague.adobe.com/f5zQLS5AXT8OcK4BVB0oH6qShvjmZfTgUS6uchiEsZ8'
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
  - id: a643fca8-db7d-5178-8513-7b8f51dfd239
    internal-label: Enrichment Activity
  - id: ff84ab2f-a7c2-4ced-a3c8-5113f4348d99
    internal-label: Targeting Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1898'
ht-degree: 75%
---
# Anreicherung{#enrichment}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie mit der Aktivität Anreicherung Daten hinzufügen, eine Verknüpfung erstellen, die Datenabstimmung konfigurieren und Angebotsvorschläge einfügen können, damit Sie Informationen zu einer Profilliste hinzufügen und mit einer vorhandenen Tabelle verknüpfen können.

>[!ENDSHADEBOX]

Mit einer Aktivität **[!UICONTROL Anreicherung]** können Sie einer Profilliste Daten hinzufügen und eine vorhandene Tabelle mit Links ergänzen (neuen Join erstellen). Außerdem können Sie Abstimmkriterien für Profile in der Datenbank definieren.

![Workflow-Diagramm mit Anreicherungsaktivitäten, z. B. 3 Newslettern und dem Label-Service, das eine Top-1000-Aktivität befüllt.](assets/enrichment_design.png)

## Definitionen {#definitions}

Die Anreicherungsaktivität bietet verschiedene Optionen zur Hinzufügung von Daten:

![Aktivität „Anreicherung“ Datenlink hinzufügen, die den Assistenten für zusätzliche Daten mit den fünf hinzuzufügenden Datentypen öffnet.](assets/enrichment_edit.png)

Die Option **[!UICONTROL Daten in Relation mit der Filterdimension]** bietet Zugriff auf:

* Daten der Filterdimension: entspricht den Daten der Arbeitstabelle;
* Daten in Relation mit der Filterdimension: entspricht den Daten in Relation mit der Arbeitstabelle.

![Select-Felder zum Hinzufügen einer Seite mit Daten der Filterdimension und Daten, die mit den Filterdimensionsoptionen verknüpft sind.](assets/wf_enrich_linkoptions.png)

Die Option **[!UICONTROL Relation]** ermöglicht die Erstellung eines Joins mit jeder der in der Datenbank enthaltenen Tabellen.

![Seite mit der Link-Definition, auf der die vier Link-Typen aufgelistet sind, die Option „Sammlung definieren“ ausgewählt ist und der Abschnitt „Link-Ziel“.](assets/wf_enrich_linkstype.png)

Vier Relationstypen stehen zur Auswahl:

* **[!UICONTROL Sammlung definieren]**: erstellt eine 1:n-Relation zwischen zwei Tabellen.
* **[!UICONTROL Link definieren, Ziel muss immer verfügbar sein]**: erstellt eine 1:1-Relation zwischen zwei Tabellen. Die Join-Bedingungen müssen durch einen einzelnen Eintrag in der Zieltabelle definiert werden.
* **[!UICONTROL Relation definieren, Ziel muss in der Datenbank nicht zwingend existieren]**: erstellt eine 0:1-Relation zwischen zwei Tabellen. Die Join-Bedingung muss durch 0 oder 1 (max.) in der Zieltabelle definiert sein.

  Diese Option wird im Tab **[!UICONTROL Einfacher Join]** konfiguriert, auf den Sie über den Link **[!UICONTROL Zusätzliche Daten bearbeiten...]** in der Aktivität **[!UICONTROL Anreicherung]** zugreifen können.

* **[!UICONTROL Link durch Suche nach einer Referenz aus mehreren möglichen definieren]**: Diese Art von Verknüpfung definiert einen Link zu einem eindeutigen Eintrag. Adobe Campaign erstellt einen Link zu einer Zieltabelle, indem ein Fremdschlüssel in die Zieltabelle eingefügt wird, der eine Referenz zum eindeutigen Eintrag enthält.

  Diese Option wird im Tab **[!UICONTROL Abstimmung &amp; Deduplizierung]** konfiguriert, auf den Sie über den Link **[!UICONTROL Zusätzliche Daten bearbeiten...]** in der Aktivität **[!UICONTROL Anreicherung]** zugreifen können.

Anwendungsbeispiele, mit denen die Funktionsweise der Aktivitäten des Typs „Anreicherung“ im Kontext ausführlich beschrieben wird, sind in folgenden Abschnitten verfügbar:

* [E-Mail-Anreicherung mit benutzerdefinierten Datumsfeldern](email-enrichment-with-custom-date-fields.md).
* [Anreicherung von Daten](enrich-data.md)
* [Erstellung einer zusammenfassenden Liste](create-a-summary-list.md)

## Informationen hinzufügen {#adding-information}

Verwenden Sie die **[!UICONTROL Anreicherung]**, um die Workflow-Arbeitstabelle um zusätzliche Daten zu ergänzen. Dies bietet sich insbesondere als Komplement zu einer Abfrage an.

Die Konfiguration der zusätzlichen Spalten wird im Abschnitt [Daten hinzufügen](query.md#adding-data) beschrieben.

Wählen Sie im Feld **[!UICONTROL Hauptmenge]** die eingehende Transition aus, deren Arbeitstabelle angereichert werden soll.

Klicken Sie auf den Link **[!UICONTROL Daten hinzufügen]** und wählen Sie den Typ der hinzuzufügenden Daten aus. Die Liste der angebotenen Datentypen hängt von den auf Ihrer Plattform installierten Modulen und Optionen ab. In einer minimalen Konfiguration können Sie immer Daten hinzufügen, die mit der Filterdimension und einem Link verknüpft sind.

![Aktivität „Anreicherung“ Datenlink hinzufügen, die den Assistenten für zusätzliche Daten mit den fünf hinzuzufügenden Datentypen öffnet.](assets/enrichment_edit.png)

Im folgenden Beispiel wird die Arbeitstabelle mit Informationen zum Alter der Zielpopulation angereichert.

![Daten zum Hinzufügen einer Seite, wobei das Feld „Alter“ unter der Zielgruppendimension ausgewählt und in den Ausgabespalten aufgeführt ist.](assets/enrichment_add_data.png)

Klicken Sie mit der rechten Maustaste auf die eingehende Transition der Anreicherungsaktivität, um die Daten vor der Anreicherung anzusehen.

![Kontextmenü auf der Transition nach Vereinigung 2 mit hervorgehobener Option „Zielgruppe anzeigen“.](assets/enrichment_content_before.png)

Die Arbeitstabelle enthält das zugeordnete Schema und folgende Daten:

![Zeigen Sie die Population mit den Arbeitstabellendaten vor der Anreicherung und ihr Schema mit dem Primären Schlüssel und der Zielgruppendimension an.](assets/enrichment_content_before_a.png)

Sehen Sie sich nun die Daten nach der Anreicherung an, indem Sie mit der rechten Maustaste auf die ausgehende Transition klicken.

![Kontextmenü auf der Transition nach der Aktivität „Anreicherung 3“ mit hervorgehobener Option „Zielgruppe anzeigen“.](assets/enrichment_content_after.png)

Sie stellen fest, dass das Alter hinzugefügt wurde:

![Zeigen Sie die Population mit der hinzugefügten Altersspalte und das angereicherte Schema mit Alter, Primärem Schlüssel und Zielgruppendimension an.](assets/enrichment_content_after_a.png)

Auch das Schema wurde entsprechend angereichert.

## Umgang mit Zusatzdaten {#managing-additional-data}

Deaktivieren Sie die Option **[!UICONTROL Alle Zusatzdaten der Hauptmenge beibehalten]**, wenn Sie die zuvor definierten zusätzlichen Daten nicht beibehalten möchten. In diesem Fall werden nur die in der Anreicherungsaktivität ausgewählten zusätzlichen Spalten zur ausgehenden Arbeitstabelle hinzugefügt. Die zusätzlichen Informationen, die den vorgelagerten Aktivitäten hinzugefügt werden, werden nicht gespeichert.

![Registerkarte „Anreicherung“ mit „Alle zusätzlichen Daten aus der Hauptmenge beibehalten“ gelöscht und nur Alter (Zielgruppendimension) aufgelistet.](assets/enrichment_edit_without_additional.png)

Die Daten und das Schema der ausgehenden Arbeitstabelle nach Durchführung der Anreicherung stellen sich dann wie folgt dar:

![Populationsfenster mit der Altersspalte und ihrem Schema nach der Anreicherung ohne den Hauptsatz an zusätzlichen Daten anzeigen.](assets/enrichment_content_after_without_additional.png)

## Relation erzeugen {#creating-a-link}

Es besteht die Möglichkeit, mithilfe der Anreicherungsaktivität eine Relation zwischen den Daten der Arbeitstabelle und denen der Datenbank herzustellen. Es handelt sich in diesem Fall um eine auf den Workflow begrenzte Relation zwischen den eingehenden Daten.

Wenn Sie beispielsweise Daten aus einer Datei laden, die die Kundennummer, das Land und die E-Mail-Adresse der Empfänger enthält, ist die Erzeugung einer Relation zur Ländertabelle erforderlich, um die entsprechende Information im Empfängerprofil zu aktualisieren.

Gehen Sie hierzu wie folgt vor:

1. Laden Sie eine dem folgenden Muster entsprechende Datei:

   ```
   Account number;Country;Email
   18D65;FRANCE;agnes@gmail.com
   243PP;RUSSIA;paul@gmail.com
   55H87;CROATIA;dave@gmail.com
   56U81;USA;susan@gmail.com
   853PI;ITALY;anna@gmail.com
   890LP;FRANCE;robert@gmail.com
   83TY2;SWITZERLAND;mike@gmail.com
   ```

1. Öffnen Sie die Anreicherungsaktivität und klicken Sie auf den Link **Daten hinzufügen...**, um eine Relation zur Ländertabelle herzustellen.

   ![Workflow mit dem Datei-Wächter, Laden (Datei) und Anreicherung, mit dem Datenlink „Hinzufügen“ der Anreicherungsaktivität.](assets/enrichment_edit_after_file_box.png)

1. Wählen Sie die Option **[!UICONTROL Link definieren]** aus und klicken Sie auf die Schaltfläche **[!UICONTROL Weiter]**. Geben Sie den Typ des zu erstellenden Links an. In diesem Beispiel soll das Land der die eingehende Datei empfangenden Person mit einem Land aus der entsprechenden Datenbanktabelle abgestimmt werden. Wählen Sie daher die Option **[!UICONTROL Relation durch Suche nach einer Referenz aus mehreren möglichen definieren]**. Wählen Sie im Feld **[!UICONTROL Zielschema]** die Ländertabelle an.

   ![Relationsdefinition mit Relation definieren durch Suchen nach einer Referenz zwischen mehreren Optionen und dem Ziel „Land (nms)“.](assets/enrichment_add_a_link_select_option4.png)

1. Definieren Sie schließlich das oder die Felder, die die Zuordnung der Werte der Quelldatei zu denen der Datenbank ermöglichen.

   ![Join-Bedingungen für die Relationsdefinition, die das Quellland dem englischen Titelfeld des Länderschemas zuordnen.](assets/enrichment_add_a_link_select_join.png)

Nach Ausführung der Anreicherungsaktivität enthält das temporäre Schema wie zuvor konfiguriert die Relation zur Ländertabelle:

![Registerkarte des Ergebnisfensterschemas mit der generierten Struktur und dem Fremdschlüssel sowie der Länder-Relation und ihren Feldern.](assets/enrichment_external_link_schema.png)

## Datenabstimmung {#data-reconciliation}

Die Anreicherungsaktivität kann zur Abstimmung von Daten genutzt werden, beispielsweise wenn externe Daten in die Datenbank geladen werden. In diesem Fall kann im Tab **[!UICONTROL Abstimmung]** die Relation zwischen den existierenden Daten und denen der Arbeitstabelle definiert werden.

Kreuzen Sie die Option **[!UICONTROL Dokument zur Zielgruppenbestimmung aufgrund der Arbeitsdaten identifizieren]** an und geben Sie das Schema an, zu dem die Relation hergestellt werden soll. Geben Sie dann die abzustimmenden Felder an: im Feld **[!UICONTROL Quellausdruck]** die der Arbeitsdaten und im Feld **[!UICONTROL Zielausdruck]** die der Zielgruppendimension.

Es können mehrere Abstimmkriterien definiert werden.

![Registerkarte „Abstimmung“ mit „Dokument über die Arbeitsdaten und Quell- und Zielausdrücke identifizieren“.](assets/enrichment_reconciliations_tab_01.png)

Bei mehreren Abstimmkriterien müssen ALLE erfüllt sein, damit die Relation hergestellt werden kann.

## Hinzufügung von Angebotsvorschlägen {#inserting-an-offer-proposition}

Die Anreicherungsaktivität ermöglicht das Hinzufügen von Angeboten oder von Relationen zu Angeboten für Versandempfänger.

Nähere Informationen zur Anreicherungsaktivität erhalten Sie in [diesem Abschnitt](enrichment.md).

Sie können beispielsweise aus einer Abfrage stammende Empfängerdaten vor Durchführung eines Versands anreichern.

![Workflow mit einer Abfrage -Aktivität, einer Anreicherung -Aktivität und einer Briefpost-Versandaktivität, die nacheinander verbunden sind.](assets/int_enrichment_offer1.png)

Erstellen Sie zunächst Ihre Zielbestimmungsabfrage (siehe diesen [Abschnitt](query.md)). Gehen Sie dann wie folgt vor:

1. Platzieren Sie im Anschluss an die Abfrage eine Anreicherungsaktivität und öffnen Sie sie zur weiteren Bearbeitung.
1. Wählen Sie **[!UICONTROL Daten hinzufügen]** im Tab **[!UICONTROL Anreicherung]**.
1. Wählen Sie **[!UICONTROL Angebotsvorschlag]** als hinzuzufügenden Datentyp aus.

   ![Select gibt den Datentyp an, der hinzugefügt werden soll, wenn eine Seite mit einem Angebotsvorschlag ausgewählt ist.](assets/int_enrichment_offer2.png)

1. Geben Sie eine Kennung und einen Titel für den hinzuzufügenden Vorschlag an.
1. Geben Sie die Angebotsauswahl an. Dafür stehen zwei Optionen zur Verfügung:

   * **[!UICONTROL Suche nach dem besten Angebot in einer Kategorie]**: Aktivieren Sie diese Option und geben Sie die Parameter für Aufrufe des Angebotsmoduls an (Platzierung, Kategorie oder Themen, Kontaktdatum, Anzahl der beizubehaltenden Angebote). Das Modul berechnet automatisch die hinzuzufügenden Angebote, die den Parametern entsprechen. Wir empfehlen, entweder das Feld **[!UICONTROL Kategorie]** oder das Feld **[!UICONTROL Thema]** vollständig auszufüllen, und nicht beide gleichzeitig.

     ![Seite mit Angebotsvorschlägen mit Feldern für Kennung, Titel, Platzierung, Angebotskategorie und Kontaktdatum für die beste Angebotssuche.](assets/int_enrichment_offer3.png)

   * **[!UICONTROL Vordefiniertes Angebot]**: Bei Ankreuzen dieser Option können Sie ohne Abfrage des Angebotsmoduls direkt das einzufügende Angebot konfigurieren (Platzierung, Kontaktdatum).

     ![Seite mit Angebotsvorschlägen mit Kennung, Titel, Platzierung, einem bestimmten Angebot und Kontaktdatum für ein vordefiniertes Angebot.](assets/int_enrichment_offer4.png)

1. Konfigurieren Sie dann eine Versandaktivität, die dem von Ihnen gewählten Kanal entspricht. Siehe [Kanalübergreifender Versand](cross-channel-deliveries.md).

   Die Anzahl an für die Vorschau verfügbaren Vorschlägen hängt von der Konfiguration der Anreicherung und nicht von im Versand konfigurierten Parametern ab.

Um Angebotsvorschläge anzugeben, können Sie auch auf einen Link zu einem Angebot verweisen. Weitere Informationen hierzu finden Sie im Abschnitt [Referenzierung einer Relation zu einem Angebot](#referencing-a-link-to-an-offer).

## Referenzierung einer Relation zu einem Angebot {#referencing-a-link-to-an-offer}

In einer Anreicherungsaktivität besteht darüber hinaus die Möglichkeit, eine Relation zu einem Angebot zu referenzieren.

Gehen Sie dazu wie folgt vor:

1. Klicken Sie im Tab **[!UICONTROL Anreicherung]** der Aktivität auf den Link **[!UICONTROL Daten hinzufügen...]**.
1. Wählen Sie im folgenden Fenster den Datentyp **[!UICONTROL Relation]** aus.
1. Definieren Sie den Typ und das Ziel der einzurichtenden Relation. In diesem Fall ist das Angebotsschema die Zielgruppe.

   ![Verknüpfen Sie die Definitionsseite mit einem Link, dessen Ziel immer verfügbar ist, und mit Marketing-Angeboten (nms) als Zielschema.](assets/int_enrichment_link1.png)

1. Definieren Sie die Art der Relation zwischen den Daten der Eingangstabelle der Aktivität „Anreicherung“ (hier die Empfängertabelle) und der Angebotstabelle. Sie können beispielsweise einen Angebots-Code mit einer Empfängerin bzw. einem Empfänger verknüpfen.

   ![Join-Bedingungen der Relationsdefinition, die die cryptedId der Quelle mit dem Angebotscode verknüpfen, mit der Angebotskennung.](assets/int_enrichment_link2.png)

1. Konfigurieren Sie dann eine Versandaktivität, die dem von Ihnen gewählten Kanal entspricht. Siehe [Kanalübergreifender Versand](cross-channel-deliveries.md).

   >[!NOTE]
   >
   >Die Anzahl an für die Vorschau verfügbaren Vorschlägen hängt von den im Versand konfigurierten Parametern ab.

## Ranking und Gewichtung von Angeboten speichern {#storing-offer-rankings-and-weights}

Standardmäßig werden Ranking und Gewichtung bei Verwendung der Aktivität **Anreicherung** nicht in der Vorschlagstabelle gespeichert.

Die Aktivität **[!UICONTROL Angebotsmodul]** speichert diese Informationen standardmäßig.

Gehen Sie wie folgt vor, wenn Sie diese Informationen dennoch speichern möchten:

1. Erstellen Sie eine Angebotsmodul-Abfrage in einer Anreicherungsaktivität, die nach einer Abfrage und vor einer Versandaktivität platziert wird.
1. Klicken Sie auf der Registerkarte &quot;Anreicherung&quot; der gleichnamigen Aktivität auf den Link **[!UICONTROL Zusätzliche Daten bearbeiten...]**.

   ![Registerkarte „Anreicherung“ mit Liste der Angebotsvorschlags-Spalten und hervorgehobenem Link „Zusätzliche Daten bearbeiten“.](assets/ita_enrichment_rankweight_1.png)

1. Fügen Sie für das Ranking die Spalte **[!UICONTROL @rank]** und für die Gewichtung die Spalte **[!UICONTROL @weight]** hinzu.

   ![Select-Fenster mit zusätzlichen Spalten, in dem die Gewichtungs- und Rangfolgespalten dem Vorschlag mithilfe von Unterelement hinzufügen hinzugefügt werden.](assets/ita_enrichment_rankweight_2.png)

1. Bestätigen Sie Ihre Wahl und speichern Sie den Workflow.

Der Versand speichert automatisch die Rangfolge und Gewichtung der Angebote. Diese Informationen werden in der Registerkarte **[!UICONTROL Angebote]** des Versands angezeigt.
