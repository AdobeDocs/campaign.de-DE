---
title: Ordner und Ansichten
description: Erfahren Sie, wie Sie in Campaign Explorer Ordner und Ansichten verwalten.
feature: Audiences, Profiles, Application Settings
role: User
level: Beginner, Intermediate
exl-id: 762dcacc-4aeb-4990-af01-7f793bd69170
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/JeoAcZo-o2JlrbFAHdwYfOS4Ij-HjZW3x9171G9g5fc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: b5852c32-876b-41ae-92a7-9f588865ae52
    internal-label: Best practices
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '863'
ht-degree: 73%
---
# Verwalten von Ordnern und Ansichten {#folders-and-views}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Best Practices auf Ordner anwenden, einen Ordner erstellen und einen Ordner in eine Ansicht umwandeln können, damit Sie Daten anzeigen können, die physisch in anderen Ordnern desselben Typs gespeichert sind.

>[!ENDSHADEBOX]

Campaign-Ordner sind Knoten in der Explorer-Baumstruktur. Je nach Typ enthalten sie bestimmte Datentypen.

Eine Ansicht ist ein spezieller Ordner, der keine Daten enthält, aber Daten anzeigt, die physisch in anderen Ordnern desselben Typs gespeichert sind. Wenn Sie beispielsweise einen Versandordner in eine Ansicht umwandeln, werden in diesem Ordner alle Sendungen angezeigt. Diese Daten können dann gefiltert werden.


>[!NOTE]
>
>Um Ansichten von Standardordnern zu unterscheiden, wird ihr Name in hellblau anstelle von schwarz angezeigt.

Beachten Sie, dass Sie Ordnern Berechtigungen zuweisen können, um den Zugriff auf bestimmte Daten zu beschränken. [Weitere Informationen](#restrict-access-to-a-folder)

## Best Practices beim Arbeiten mit Ordnern{#best-practices-folders}

* **Verwenden Sie integrierte Ordner**, um es allen am Projekt beteiligten Personen zu erleichtern, die Anwendung zu verwenden, zu warten und Fehler zu beheben. Sie sollten keine benutzerdefinierten Ordnerstrukturen für Empfänger, Listen, Sendungen usw. erstellen, sondern Standardordner wie etwa **Administration**, **Profile und Zielgruppen** und **Kampagnenverwaltung** verwenden.

* **Erstellen Sie Unterordner**, speichern Sie beispielsweise technische Workflows im integrierten Ordner: **[!UICONTROL Administration > Produktion > Technische Workflows]**, und erstellen Sie für jeden Workflow-Typ Unterordner.

* **Definieren und verwenden Sie eine Namenskonvention**. Sie können beispielsweise die Workflows in alphabetischer Reihenfolge benennen, sodass sie in der Ausführungsreihenfolge sortiert werden, z. B.:

  A1 - Empfänger importieren, beginnt um 10:00 Uhr;
  A2 - Tickets importieren, beginnt um 11:00 Uhr.

## Erstellen von Ordnern{#create-a-folder}

Klicken Sie zum Erstellen eines Ordners mit der rechten Maustaste auf einen vorhandenen Ordner und verwenden Sie das Kontextmenü.

Um denselben Ordnertyp wie den ausgewählten zu erstellen, wählen Sie die erste Option im Kontextmenü aus. Wählen Sie beispielsweise im Ordner &quot;Empfänger&quot; die Option **[!UICONTROL Neuen Ordner &#39;Empfänger&#39; erstellen]**.

![Kontextmenü des Ordners „Empfänger“ mit hervorgehobener Option „Neuen Ordner „Empfänger“ erstellen“](assets/create-recipient-folder.png)

Sie können den neuen Ordner per Drag-and-drop verschieben, um die Campaign Explorer-Baumstruktur nach Bedarf zu ordnen.

Um einen anderen Ordnertyp zu erstellen, klicken Sie mit der rechten Maustaste auf einen vorhandenen Ordner und wählen Sie **[!UICONTROL Neuen Ordner hinzufügen]**. Je nach den zu speichernden Daten können Sie alle Ordnertypen erstellen.

![Menü „Neuen Ordner hinzufügen“ mit ausgewähltem Ordnertyp „Listen“ und ausgewähltem Untermenü „Datenbank“](assets/add-new-folder.png)

>[!CAUTION]
>
>Diese Änderungen gelten für alle Campaign-Benutzer.

## Umwandeln eines Ordners in eine Ansicht{#turn-a-folder-to-a-view}

Eine Ansicht ist ein spezieller Ordner, der keine Daten enthält, aber Daten anzeigt, die physisch in anderen Ordnern desselben Typs gespeichert sind.

Sie können jeden Ordner in eine Ansicht umwandeln, der Ordner muss jedoch leer sein. Alle im Ordner gespeicherten Daten werden gelöscht, wenn Sie den Ordner in eine Ansicht umwandeln.

>[!IMPORTANT]
>
>Vorkonfigurierte Ordner sollten nicht in eine Ansicht umgewandelt werden.


>[!CAUTION]
>
>In einer Ansicht werden Daten angezeigt und der Zugriff darauf wird ermöglicht, selbst wenn die Daten nicht physisch im Ansichtsordner gespeichert sind. Um Zugriff auf die Inhalte zu erhalten, muss der Benutzer über die entsprechenden Berechtigungen in den Quellordnern verfügen, zumindest über Lesezugriff.
>
>Um Zugriff auf eine Ansicht zu gewähren, ohne Zugriff auf den Quellordner zu gewähren, darf kein Lesezugriff auf den übergeordneten Knoten des Quellordners gewährt werden.

Im folgenden Beispiel erstellen wir einen neuen Ordner, in dem nur US-Sendungen basierend auf ihrem internen Namen angezeigt werden.

1. Erstellen Sie einen **[!UICONTROL Versand]**-Ordner und benennen Sie ihn **US-Sendungen**.
1. Klicken Sie mit der rechten Maustaste auf diesen Ordner und wählen Sie **[!UICONTROL Eigenschaften...]** aus.
1. Wählen Sie in der Registerkarte **[!UICONTROL Einschränkung]** die Option **[!UICONTROL Dieser Ordner ist eine Ansicht]** aus. Daraufhin werden alle Sendungen in der Datenbank angezeigt.

   ![Ordnereigenschaften von US-Sendungen mit diesem Ordner ist eine auf der Registerkarte „Einschränkung“ ausgewählte Ansichtsoption](assets/this-folder-is-a-view.png)

1. Definieren Sie im mittleren Bereich des Fensters im Abfrage-Editor die Filterkriterien: Nur die dem Filter entsprechenden Sendungen werden im Ordner angezeigt.

   ![Filterbedingungen für die Registerkarte „Einschränkung“, die die Ansicht als internen Namen definieren, beginnen mit US](assets/filter-view.png)

   >[!NOTE]
   >
   >Erfahren Sie in [Erweiterten Filtern](create-filters.md#advanced-filters), wie Sie Abfragen erstellen.


>[!CAUTION]
>
>Bei der Verwaltung von Ereignissen des Typs [Transaktionsnachrichten](../send/transactional.md) dürfen die Ordner **[!UICONTROL Echtzeitereignisse]** oder **[!UICONTROL Batch-Ereignisse]** auf den Ausführungsinstanzen nicht als Ansichten festgelegt werden, da dies zu Problemen mit den Zugriffsrechten führen kann.

## Organisieren von Ordnern{#organize-your-folders}

Standardmäßig wird ein neuer Ordner oben in der Hierarchie hinzugefügt.

Durchsuchen Sie die Registerkarte **Unterordner** der Ordnereigenschaften, um die Unterordner zu organisieren.

Sie können die Ordner mit den Pfeilen auf der rechten Seite verschieben oder die Option **[!UICONTROL Sortieren der Unterordner in alphabetischer Reihenfolge]** auswählen, um sie automatisch zu sortieren.

Registerkarte ![Unterordner der Ordnereigenschaften mit dem Pfeil nach unten und der alphabetischen Sortieroption](assets/sort-folders.png)


## Filtern von Daten in einem Ordner{#filter-data-in-a-folder}

Um in einem Ordner gespeicherte Daten zu filtern, greifen Sie auf die Ordnereigenschaften zu und wählen Sie die Registerkarte Einschränkung aus.

Der folgende Ordner enthält beispielsweise nur Kontakte mit einer E-Mail-Adresse, deren Ursprung nicht als &quot;extern&quot; gekennzeichnet oder leer ist.

![Registerkarte „Einschränkung“ der Eigenschaften des Ordners „US-Sendungen“, gefiltert nach internem Namen, beginnt mit „US“](assets/add-a-filter-to-a-folder.png)


## Beschränken des Zugriffs auf einen Ordner{#restrict-access-to-a-folder}

Verwenden Sie Berechtigungen für Ordner, um den Zugriff auf Campaign-Daten zu organisieren und zu steuern. Weitere Informationen zu Berechtigungen für Ordner finden Sie unter [Gewähren und Beschränken von Berechtigungen für Campaign-Ordner](../start/folder-permissions.md).
