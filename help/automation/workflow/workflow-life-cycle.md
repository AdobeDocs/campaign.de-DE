---
product: campaign
title: Lebenszyklus eines Workflows
description: Erfahren Sie mehr über den Lebenszyklus eines Workflows
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 4356b90c-9d7c-49ef-88cd-716b2ccdb7f0
TQID: 'https://experienceleague.adobe.com/lrXuOzmsLhy3AfYLPzKfLd1-IVfB5r9xZZqoMdihYus'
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
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '314'
ht-degree: 79%
---
# Lebenszyklus eines Workflows {#workflow-life-cycle}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, was die Status „In Bearbeitung“, „Gestartet“ und „Abgeschlossen“ bedeuten und wie Sie die Workflow-Anzeige lesen können, damit Sie feststellen können, welche Aktivitäten ausgeführt wurden und welche in Bearbeitung sind.

>[!ENDSHADEBOX]

Der Lebenszyklus eines Workflows gestaltet sich in drei Hauptetappen:

* **In Bearbeitung**

  Hierbei handelt es sich um die Phase der Erstellung. Wenn ein Workflow neu erstellt wird, ist er im Bearbeitungsstatus. Ein solcher Workflow wurde noch nicht vom Server übernommen und kann daher problemlos geändert werden.

* **Gestartet**

  Nach Abschluss der Erstellungsphase kann der Workflow gestartet werden. In dieser Phase wird die Instanz vom Server verarbeitet und die einzelnen Aufgaben werden ausgeführt. Der Workflow kann – mit bestimmten Vorsichtsmaßnahmen – immer noch geändert werden.

* **Abgeschlossen**

  Ein Workflow ist abgeschlossen, wenn keine Aufgaben mehr zur Verarbeitung anstehen, oder wenn ein Benutzer die Workflow-Instanz ausdrücklich angehalten hat.

Beispielsweise sind im unten stehenden Workflow die Aktivitäten **Beginn** und **Versand** umrandet und die Aktivität **Validierung** blinkt.

![Workflow mit umrissenen Start- und Versandaktivitäten, laufender Validierungsaktivität und nachfolgender Versandkontrolle und Ende](assets/new-workflow-6.png)

Dies bedeutet, dass die ersten beiden Aktivitäten erfolgreich ausgeführt wurden und dass die Validierungsaktivität in Gang ist, d. h. sie wurde erstellt, ist aber noch nicht abgeschlossen.

Oberhalb der Transition nach der Aktivität **Versand** werden die Zeichen **574 - OK** angezeigt. Daran ist erkennbar, dass bei der Versandvorbereitung 574 Empfängerinnen und Empfänger ausgewählt wurden und dass der Vorgang korrekt abgeschlossen wurde. Diese Informationen, die den Transitionen bei ihrer Ausführung hinzugefügt werden, werden von den Aktivitäten berechnet, die Daten verarbeiten.

Der Workflow wartet also auf die Entscheidung eines Benutzers, der der Gruppe angehört, welche in der **Validierung**-Aktivität ausgewählt wurde. Gruppenmitglieder, deren E-Mail-Adresse oder Mobiltelefonnummer in ihrem Profil gespeichert sind, werden über die entsprechenden Kanäle benachrichtigt.

Weitere Informationen zur Überwachung Ihrer Workflows finden Sie unter [Überwachen der Workflow-Ausführung](monitor-workflow-execution.md).
