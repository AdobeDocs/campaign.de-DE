---
product: campaign
title: Verwalten der Angebotsunterbreitung
description: Verwalten der Angebotsunterbreitung
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
audience: interaction
content-type: reference
topic-tags: managing-an-offer-catalog
exl-id: 6158ffaa-cb08-4f77-82b8-b3e5e1bf7fd7
TQID: 'https://experienceleague.adobe.com/IhxfOIyBotVBe0e1tulwq73uI6uw6Es9rBXxwSnrric'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b6fcaf36-3bc4-4604-94f3-81b5d3f41ecf
    internal-label: Offer Management
  - id: 65702805-0026-5ca1-843a-144fa79f0883
    internal-label: Interaction
  - id: ea08db70-4682-59a2-9408-9aedd9548e07
    internal-label: Offers
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '1326'
ht-degree: 82%
---
# Verwalten der Angebotsunterbreitung{#managing-offer-presentation}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Regel zur Angebotsunterbreitung erstellen und referenzieren und die Anwendungskriterien, den Zeitraum und die Vorschläge so festlegen, dass sie gezählt werden, damit Sie Angebote auf der Grundlage des Verlaufs der bereits unterbreiteten Vorschläge ausschließen können.

>[!ENDSHADEBOX]

## Unterbreitungsregeln – Überblick {#presentation-rules-overview}

Interaction ermöglicht die Steuerung des Flusses der Angebotsvorschläge anhand von Unterbreitungsregeln. Diese Regeln, die speziell für Interaction gelten, heißen Typologieregeln. Sie ermöglichen den Ausschluss von Angeboten, die auf dem Verlauf der einem bestimmten Empfänger zuvor unterbreiteten Vorschläge basieren. Diese werden in der Umgebung referenziert.

## Unterbreitungsregeln erstellen und zuweisen {#creating-and-referencing-an-offer-presentation-rule}

1. Gehen Sie in den Knoten **[!UICONTROL Administration]** > **[!UICONTROL Kampagnen]** > **[!UICONTROL Typologieverwaltung]** > **[!UICONTROL Typologieregeln]**.
1. Erstellen Sie eine neue Typologieregel und wählen Sie den Typ **[!UICONTROL Angebotsunterbreitung]**.

   ![Knoten für Typologieregeln mit einem neuen Regelformular und Regeltypliste, die die Angebotsunterbreitung anzeigt](assets/offer_typology_001.png)

1. Geben Sie gegebenenfalls den Kanal an, auf den die Regel angewendet werden soll.

   ![Kanalliste der Typologieregel mit hervorgehobener Option „Alle Kanäle“](assets/offer_typology_002.png)

1. Konfigurieren Sie die Anwendungskriterien der Regel. Weitere Informationen hierzu finden Sie unter [Parameter der Unterbreitungsregeln](#presentation-rule-settings).
1. Gehen Sie in den Knoten **[!UICONTROL Administration]** > **[!UICONTROL Kampagnen]** > **[!UICONTROL Typologieverwaltung]** > **[!UICONTROL Typologien]** und erstellen Sie eine Typologie, um alle Regeln des Typs **[!UICONTROL Angebotsunterbreitung]** zusammenzufassen.

   ![Knoten „Typologien“, auf dem die Typologie „Angebote“ ausgewählt und die Registerkarte „Allgemein“ angezeigt wird](assets/offer_typology_003.png)

1. Kehren Sie nun zurück zu den Regeln und ordnen Sie sie der zuvor erstellten Typologie zu.

   ![Registerkarte „Typologien“ der Regel mit dem Dialogfeld „Typologien hinzufügen“, in dem die ausgewählte Typologie „Angebote“ aufgeführt ist](assets/offer_typology_004.png)

1. Weisen Sie abschließend auf Ebene der Angebotsumgebung die Typologie zu.

   ![Registerkarte „Eignung“ der Umgebung - Besucherangebotsumgebung, Typologieliste der Angebotsunterbreitung mit Angeboten](assets/offer_typology_005.png)

## Parameter der Unterbreitungsregeln {#presentation-rule-settings}

### Anwendungskriterien {#application-criteria-}

Über die in der Registerkarte **[!UICONTROL Allgemein]** verfügbaren Anwendungskriterien können Sie die Angebote angeben, für die die Unterbreitungsregel gilt. Dazu müssen Sie wie unten beschrieben eine Abfrage erstellen und die betroffenen Angebote auswählen.

1. Klicken Sie auf den Link **[!UICONTROL Anwendungskriterien der Regel bearbeiten...]**.

   ![Registerkarte „Allgemein“ einer Typologieregel mit hervorgehobenem Link „Bedingungen für die Regelanwendung bearbeiten“](assets/offer_typology_006.png)

1. Konfigurieren Sie im Abfragefenster den Filter, dem die von der Typologieregel betroffenen Angebote entsprechen müssen.

   Dieser kann beispielsweise eine Angebotskategorie betreffen.

   ![Abfrage bezüglich der Kategorie, die einer ausgewählten Angebotskategorie in der Angebotsstruktur entspricht](assets/offer_typology_008.png)

### Angebotsdimensionen {#offer-dimensions}

Die im Tab **[!UICONTROL Angebotsunterbreitung]** konfigurierten Dimensionen für die Unterbreitungsregel müssen mit denen auf Umgebungsebene übereinstimmen.

Die **[!UICONTROL Zielgruppendimension]** entspricht der Tabelle (standardmäßig: `nms:recipients`) mit den Empfängern , die die Angebotsvorschläge erhalten. Die **[!UICONTROL Speicherdimension]** entspricht der Tabelle (standardmäßig: `nms:propositionRcp`), die den mit der Zielgruppendimension verknüpften Vorschlagsverlauf enthält.

![Registerkarte „Angebotsunterbreitung“ mit hervorgehobenen Feldern für Zielgruppendimension und Speicherdimension](assets/offer_typology_009.png)

>[!NOTE]
>
>Sie können auch nicht-standardmäßige Tabellen verwenden. Zur Nutzung einer bestimmten Zielgruppendimension ist die Erstellung von entsprechenden Tabellen und einer dedizierten Umgebung mit dem passenden Ziel-Mapping erforderlich. Weitere Informationen hierzu finden Sie unter [Erstellen einer Angebotsumgebung](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/offers/interaction-settings/interaction-env#create-an-offer-environment){target="_blank"} (Dokumentation zu Campaign v8).

### Zeitraum {#period}

Dies ist ein gleitender Zeitraum, der am Tag der Angebotsunterbreitung beginnt. Er legt eine Frist für die Gültigkeit von Angebotsvorschlägen fest. Die Regel gilt nicht für Angebotsvorschläge, die nach diesem Zeitraum unterbreitet werden.

Der Zeitraum beginnt **X** Tage vor und endet **X** Tage nach der Unterbreitung, wobei **X** dem im Feld **[!UICONTROL Betroffener Zeitraum]** angegebenen Wert entspricht:

* Bei Platzierungen vom Typ &quot;eingehend&quot; entspricht das Vorschlagsdatum dem Unterbreitungsdatum.
* Bei Platzierungen vom Typ &quot;ausgehend&quot; entspricht das Vorschlagsdatum dem Kontaktdatum des Versands (z. B. das in einem Zielgruppen-Workflow angegebene Versanddatum).

Verwenden Sie die Pfeile des Felds, um die Anzahl an Tagen zu ändern, oder geben Sie direkt die gewünschte Dauer ein (z. B. &quot;2T 6h&quot;).

![Registerkarte „Angebotsunterbreitung“ mit hervorgehobenem Feld „Gleitender Zeitraum“ und „Betroffener Zeitraum“](assets/offer_typology_010.png)

### Anzahl der Vorschläge {#number-of-propositions}

An dieser Stelle können Sie angeben, wie oft die Angebote maximal vorgeschlagen werden dürfen, bevor sie ausgeschlossen werden.

Verwenden Sie die Pfeile des Felds, um die Anzahl zu ändern, oder geben Sie direkt die gewünschte Zahl ein.

![Registerkarte „Angebotsunterbreitung“ mit hervorgehobener Höchstzahl an Vorschlägen und hervorgehobenem Feld „Menge“](assets/offer_typology_011.png)

## Vorschläge und Empfänger konfigurieren {#defining-propositions-and-recipients}

Im Bereich **[!UICONTROL Zu zählende Vorschläge]** können Sie die Angebote und die Empfänger angeben, die zu einem Ausschluss der im **[!UICONTROL Allgemein]**-Tab definierten Angebote führen, wenn Sie im Vorschlagsverlauf mit einer ausreichenden Häufigkeit vorkommen.

### Vorschläge filtern {#filtering-propositions}

Standardmäßig kann nach Kanal, betroffenen Angeboten und Vorschlagstatus gefiltert werden.

![Zu zählende Vorschläge mit hervorgehobenen Filtern für Angebote und Vorschlagsstatus, die sich nur auf demselben Kanal befinden](assets/offer_typology_014.png)

Hierbei handelt es sich um die gängigsten Anwendungen für Unterbreitungsregeln. Wenn Sie andere Kriterien verwenden möchten, haben Sie die Möglichkeit, mithilfe des Links **[!UICONTROL Vorschläge begrenzen...]** eine Abfrage zu konfigurieren. Lesen Sie diesbezüglich auch den Abschnitt [Abfrage bezüglich der Vorschläge erstellen](#creating-a-query-on-propositions).

* **Kanalfilter**

  **[!UICONTROL Nur denselben Kanal betreffend]**: ermöglicht den Ausschluss der Vorschläge, die den im **[!UICONTROL Allgemein]**-Tab angegebenen Kanal betreffen.

  Beispielsweise ist der für die Regel auf der Registerkarte **[!UICONTROL Allgemein]** angegebene Kanal E-Mail. Wenn die von der Regel betroffenen Angebote bisher nur über den Web-Kanal unterbreitet wurden, kann das Interaktionsmodul die Angebote für einen E-Mail-Versand auswählen. Sobald die Angebote jedoch per E-Mail unterbreitet wurden, wählt das Interaktionsmodul einen anderen Kanal für die Angebote aus.

  >[!NOTE]
  >
  >Es handelt sich hier um den Kanal, nicht um die Platzierung. Wenn die Regel beispielsweise den Ausschluss eines Angebots über den Web-Kanal vorsieht, wird ein Angebot, das auf einer Website in zwei Platzierungen (z. B. in einem Banner und im Textkörper der Seite) unterbreitet werden soll, nicht auf der Site angezeigt, wenn es zuvor schon unterbreitet wurde.
  >
  >Im Falle eines Workflows, der eine Angebotsunterbreitung enthält, können Regeln nur korrekt berücksichtigt werden, wenn der Parameter **[!UICONTROL Alle Kanäle]** ausgewählt wurde.

* **Angebotsfilter**

  Dieses Feld ermöglicht es, die Zählung der Angebote auf gewisse Angebotsgruppen zu beschränken.

  **[!UICONTROL Alle Angebote]**: Standardwert. Die Angebote werden nicht gefiltert.

  **[!UICONTROL Nur das aktuell unterbreitete Angebot]**: Das im **[!UICONTROL Allgemein]**-Tab angegebene Angebot wird ausgeschlossen, wenn es zuvor bereits unterbreitet wurde.

  **[!UICONTROL Angebote derselben Kategorie]**: Ein Angebot wird ausgeschlossen, wenn bereits ein anderes Angebot derselben Kategorie unterbreitet wurde.

  **[!UICONTROL Angebote, für die die Regel Anwendung findet]**: Wenn im **[!UICONTROL Allgemein]**-Tab mehrere Angebote angegeben wurden, wird jeder einzelne Vorschlag dieser Angebotsgruppe gezählt und bei Erreichen der maximalen Vorschlagsanzahl werden alle angegebenen Angebote ausgeschlossen.

  Zum Beispiel werden die Angebote 2, 3 und 5 auf der Registerkarte **[!UICONTROL Allgemein]** definiert. Die maximale Anzahl von Vorschlägen ist auf 2 festgelegt. Wenn Angebot 2 und 5 jeweils einmal unterbreitet werden, beträgt die Anzahl der Vorschläge 2. Daher wird Angebot 3 nie unterbreitet.

* **Vorschlagsstatusfilter**

  Dieses Feld ermöglicht die direkte Auswahl der gängigsten Vorschlagsstatus, die zu berücksichtigen sind, wenn sie im Verlauf erscheinen.

  **[!UICONTROL Unabhängig vom Vorschlagsstatus]**: Standardwert. Der Vorschlagsstatus wird nicht gefiltert.

  **[!UICONTROL Angenommene oder abgelehnte Vorschläge]**: ermöglicht den Ausschluss von bereits vorgeschlagenen Angeboten, die angenommen oder abgelehnt wurden.

  **[!UICONTROL Angenommene Vorschläge]**: ermöglicht den Ausschluss von bereits vorgeschlagenen Angeboten, die akzeptiert wurden.

  **[!UICONTROL Abgelehnte Vorschläge]**: ermöglicht den Ausschluss von bereits vorgeschlagenen Angeboten, die abgelehnt wurden.

### Empfänger definieren {#defining-recipients}

Klicken Sie auf den Link **[!UICONTROL Abfrage von der Zielgruppendimension ausgehend bearbeiten...]** und wählen Sie die von der Regel betroffenen Empfänger aus.

![Filterabfrage bearbeiten-Assistent zur Auswahl von in einem Ordner enthaltenen Empfängern als Zielgruppenbestimmungsabfrage](assets/offer_typology_012.png)

### Abfrage bezüglich der Vorschläge erstellen {#creating-a-query-on-propositions}

Um die zu zählenden Vorschläge über eine Abfrage zu definieren, klicken Sie auf den Link **[!UICONTROL Vorschläge begrenzen...]** und geben Sie die Bedingungen für die Berücksichtigung an.

In unten stehendem Beispiel werden ab der zweiten Unterbreitung die Angebote der Kategorie **Spezialangebote** in der Platzierung **Callcenter** mit einer Gewichtung von unter **20** gezählt.

![Abfrage zur Gewichtung, Platzierung und Gewichtung der Vorschläge auf unter 20 begrenzen](assets/offer_typology_013.png)
