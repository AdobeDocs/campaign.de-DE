---
product: campaign
title: Best Practices für Adobe Campaign Interaction
description: Best Practices für die Verwaltung des Interaction-Moduls in Adobe Campaign
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
role: User, Admin
exl-id: 28f3a5bc-67f5-413e-b2ba-35c341f9ec5f
TQID: 'https://experienceleague.adobe.com/OUP5tiLtOXdnbtE-Q-Y673b2sinBqHj3071zUMc23bc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1306'
ht-degree: 80%
---
# Best Practices für Interaction {#interaction-best-practices}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die Best Practices für Eignungsregeln und die Vorschlagstabelle befolgen und wie Sie Platzierungen in einer E-Mail einrichten, um Probleme zu vermeiden und die Leistung zu steigern.

>[!ENDSHADEBOX]

## Allgemeine Empfehlungen {#general-recommendations}

Die Verwaltung von Angeboten in Adobe Campaign erfordert für effiziente Arbeit eine sorgfältige Verwaltung. Um Probleme zu vermeiden, müssen Sie ein Gleichgewicht zwischen der Anzahl der Kontakte und der Anzahl der Angebotskategorien und Angebote finden.

In diesem Abschnitt werden Best Practices für die Verwaltung des **Interaction**-Moduls in Adobe Campaign vorgestellt, einschließlich Eignungsregeln, vordefinierter Filter, Workflow-Aktivitäten und Datenbankoptionen.

* Wenn Sie **Interaktionen implementieren und konfigurieren**, müssen Sie die folgenden Empfehlungen beachten:

  * Bei der Batch-Engine (die normalerweise in ausgehenden Nachrichten wie E-Mails verwendet wird) ist der Durchsatz das Hauptproblem, da mehrere Kontakte gleichzeitig verarbeitet werden können. Der typische Engpass ist die Datenbankleistung.
  * Die Haupteinschränkung für die einheitliche Engine (die normalerweise in eingehenden Kommunikationen wie einem Banner auf einer Website verwendet wird) ist Latenz, da jemand eine Antwort erwartet. Der typische Engpass ist die CPU-Leistung.
  * Das Design des Angebotskatalogs hat einen großen Einfluss auf die Performance von Adobe Campaign.
  * Bei der Arbeit mit vielen Angeboten empfiehlt es sich, diese in mehrere Angebotskataloge aufzuteilen.

* Im Folgenden finden Sie einige Best Practices für die Arbeit mit **Eignungsregeln**:

  * Vereinfachen Sie die Regeln. Die Regelkomplexität wirkt sich auf die Leistung aus, da sie die Suche erweitert. Als komplexe Regeln gelten alle Regeln, die mehr als fünf Bedingungen enthalten.
  * Um die Performance zu verbessern, können Regeln in verschiedene vordefinierte Filter zerlegt werden, die von mehreren Angeboten gemeinsam verwendet werden.
  * Platzieren Sie die restriktivsten Regeln für Angebotskategorien an der höchstmöglichen Position in der Struktur. Auf diese Weise filtern sie zuerst die meisten Kontakte heraus, wodurch die Zielgruppe verkleinert wird und diese Kontakte nicht mehr von den anderen Regeln verarbeitet werden müssen.
  * Positionieren Sie die umfassendsten Regeln in Bezug auf Zeit oder Verarbeitung ganz unten in der Struktur. Auf diese Weise werden diese Regeln nur für die verbleibende Zielgruppe ausgeführt.
  * Beginnen Sie bei einer bestimmten Kategorie, um zu vermeiden, dass der gesamte Baum durchsucht wird.
  * Berechnen Sie zur Reduzierung der Verarbeitungszeit Aggregate vorab, anstatt komplexe Regeln mit Joins zu erstellen. Speichern Sie dazu Kundendaten in einer Referenztabelle, die anhand von Eignungsregeln durchsucht werden kann.
  * Verwenden Sie eine minimale Anzahl von Gewichtungen, um die Anzahl der Abfragen zu begrenzen.
  * Es wird empfohlen, eine begrenzte Anzahl von Angeboten pro Platzierung zu haben. Dadurch wird ein schnellerer Abruf von Angeboten in allen Platzierungen gewährleistet.
  * Verwenden Sie Indizes, insbesondere für häufig verwendete Suchspalten.

* Nachfolgend sind einige Best Practices bezüglich der **Vorschlagstabelle** aufgeführt:

  * Verwenden Sie möglichst wenige Regeln, um die Verarbeitung so schnell wie möglich zu gestalten.
  * Beschränken Sie die Anzahl der Datensätze in der Vorschlagstabelle: Bewahren Sie nur die Datensätze auf, die zum Tracken der Statusaktualisierung und für die Regeln erforderlich sind, und archivieren Sie sie dann in einem anderen System.
  * Führen Sie eine intensive Datenbankwartung für die Vorschlagstabelle durch, z. B. Neuerstellen von Indizes oder Neuerstellen der Tabelle.
  * Begrenzen Sie die Anzahl an pro Zielgruppe abgefragten Vorschlägen. Legen Sie nicht mehr als die tatsächlich verwendete Anzahl fest.
  * Vermeiden Sie möglichst Joins in den Regelbedingungen.

## Tipps zum Verwalten von Angeboten {#tips-managing-offers}

Dieser Abschnitt enthält ausführlichere Ratschläge zur Verwaltung von Angeboten und zum Einsatz des Interaction-Moduls in Adobe Campaign.

### Mehrere Platzierungen in einer E-Mail {#multiple-offer-spaces}

Wenn Angebote in Sendungen einbezogen werden, werden die Angebote in der Regel zuvor im Campaign-Workflow über die Worfklow-Aktivität **Anreicherung** (oder eine andere ähnliche Aktivität) ausgewählt.

Bei der Auswahl von Angeboten in einer Aktivität **Anreicherung** können Sie festlegen, welche Platzierung verwendet werden soll. Das Menü zur Anpassung des Versands hängt jedoch unabhängig von der ausgewählten Platzierung von jener Platzierung ab, die im Versand eingerichtet wurde.

Im folgenden Beispiel lautet die im Versand ausgewählte Platzierung **[!UICONTROL E-Mail (Umgebung - Empfänger)]**:

![Abschnitt zur Angebotsauswahl eines Versands, bei dem das Feld „Platzierung“ auf „E-Mail“ gesetzt ist (Umgebung - Empfänger).](assets/Interaction-best-practices-offer-space-selected.png)

Wenn für die Platzierung, die Sie im Versand auswählen, keine HTML-Rendering-Funktion eingerichtet ist, wird sie nicht im Versandmenü angezeigt und kann nicht ausgewählt werden. Dies ist unabhängig von der Platzierung, die in der Aktivität **Anreicherung** ausgewählt wurde.

Im folgenden Beispiel ist die HTML-Rendering-Funktion in der Dropdown-Liste verfügbar, da die im Versand ausgewählte Platzierung eine Rendering-Funktion hat:

![Personalization-Feldmenü mit hervorgehobenen Vorschlägen, Vorschlägen und der HTML-Rendering-Option.](assets/Interaction-best-practices-HTML-rendering.png)

Diese Funktion fügt Code wie folgt ein: `<%@ include proposition="targetData.proposition" view="rendering/html" %>`.

Wenn Sie den Vorschlag auswählen, lautet der Wert des Attributs **[!UICONTROL view]** wie folgt:
* &quot;rendering/html&quot;: html rendering. Die HTML-Rendering-Funktion wird verwendet.
* &quot;offer/view/html&quot;: html content. Die HTML-Rendering-Funktion wird nicht verwendet. Lediglich das HTML-Feld ist enthalten.

Wenn Sie komplexe Platzierungen in einem einzelnen E-Mail-Versand einschließen und einige von ihnen Rendering-Funktionen aufweisen und andere nicht, müssen Sie sich merken, welche Angebote welche Platzierungen verwenden und welche Platzierungen über Rendering-Funktionen verfügen.

Um Probleme zu vermeiden, wird daher empfohlen, für alle Platzierungen eine HTML-Rendering-Funktion zu definieren, auch wenn für Ihre Platzierung nur HTML-Inhalte erforderlich sind.

### Festlegen des Rangs in der Vorschlagsprotokolltabelle {#rank-proposition-log-table}

Platzierungen können Daten in der Vorschlagstabelle speichern, wenn Vorschläge generiert oder akzeptiert werden:

![Registerkarte „Speicherung“ einer Platzierung mit Ausdrücken für „Ein Vorschlag“ und „Bei Akzeptanzstatus“ und „Speicherpfad“.](assets/Interaction-best-practices-offer-space-storage.png)

Dies gilt jedoch nur für eingehende Interaktionen.

Zudem ist es möglich, zusätzliche Daten in der Vorschlagstabelle zu speichern, wenn ausgehende Interaktionen bzw. wenn ausgehende Angebote ohne das Interaction-Modul verwendet werden.

Jedes Feld aus der temporären Workflow-Tabelle, dessen Name mit einem Feldnamen in der Vorschlagstabelle übereinstimmt, wird in dasselbe Feld der Vorschlagstabelle kopiert.

Wenn zum Beispiel in einer Workflow-Aktivität **Anreicherung** ein Angebot manuell (ohne Interaction) ausgewählt wird, sind die standardmäßigen Felder wie folgt definiert:

![Ausgabespalten einer Anreicherungsaktivität mit den Standardfeldern für ein manuell ausgewähltes Angebot.](assets/Interaction-best-practices-manual-offer-std-fields.png)

Zusätzliche Felder können hinzugefügt werden, z. B. ein Feld `@rank`:

![Ausgabespalten einer Anreicherungsaktivität mit hinzugefügtem Ranking-Feld für den Vorschlag.](assets/Interaction-best-practices-manual-offer-add-fields.png)

Da sich in der Vorschlagstabelle ein Feld namens `@rank` befindet, wird der Wert in der temporären Workflow-Tabelle kopiert.

Weitere Informationen zum Speichern zusätzlicher Felder in der Vorschlagstabelle finden Sie unter [Speichern von Ranking und Gewichtung von Angeboten](interaction-send-offers.md#storing-offer-rankings-and-weights).

Bei ausgehenden Angeboten mit Interaction ist dies nützlich, wenn mehrere Angebote ausgewählt sind und Sie ermitteln möchten, in welcher Reihenfolge sie in einer E-Mail angezeigt werden sollen.

Sie können auch zusätzliche Metadaten direkt in der Vorschlagstabelle speichern, z. B. die aktuelle Ausgabenebene, um historische Aufzeichnungen über die Ausgaben zu speichern, die zum Zeitpunkt der Erstellung der Angebote vorgenommen wurden.

Bei Verwendung einer ausgehenden Interaktion kann das Feld `@rank` hinzugefügt werden (wie im Beispiel oben); dessen Wert wird jedoch auf Basis der von Interaction zurückgegebenen Reihenfolge automatisch festgelegt. Wenn Sie beispielsweise mit Interaction drei Angebote auswählen, werden im Feld `@rank` die Werte 1, 2 und 3 zurückgegeben.

Bei Verwendung von Interaction und manueller Auswahl von Angeboten können beide Ansätze kombiniert werden. Beispielsweise kann der Benutzer das Feld `@rank` für das manuell ausgewählte Angebot manuell auf &quot;1&quot; setzen und einen Ausdruck wie `"1 + @rank"` für die von Interaction zurückgegebenen Angebote verwenden. Wenn Interaction drei Angebote auswählt, werden die von beiden Ansätzen zurückgegebenen Angebote nach 1-4 bewertet:

![Ausgabespalten, die Angebotsinteraktion mit einem Ausdruck für 1 + Rangfolge kombinieren, um den Rang manuell festzulegen.](assets/Interaction-best-practices-manual-offer-combined.png)

### Erweitern des nms:offer-Schemas {#extending-nms-offer-schema}

Achten Sie bei der Erweiterung des nms:offer-Schemas darauf, die bereits eingerichtete vordefinierte Struktur zu befolgen:
* Definieren Sie ein neues Feld für die Inhaltsspeicherung unter `<element name="view">`.
* Jedes neue Feld muss zweimal definiert werden: einmal als normales XML-Feld und einmal als CDATA-XML-Feld mit „_jst“ an den Namen angehängt. Beispiel:

  ```xml
  <element label="Price" name="price" type="long" xml="true"/>
  <element advanced="true" label="Script price" name="price_jst" type="CDATA" xml="true"/>
  ```

* Alle Felder, die zu verfolgende URLs enthalten, müssen unter `<element name="trackedUrls">` platziert werden (zu finden unter `<element name="view" >`).
