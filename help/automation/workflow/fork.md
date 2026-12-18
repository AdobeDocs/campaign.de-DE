---
product: campaign
title: Verzweigung
description: Erfahren Sie mehr über die Workflow-Aktivität "Verzweigung"
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 7b94776c-2478-4e12-82a6-c94be12e7e22
TQID: 'https://experienceleague.adobe.com/QdPwfYOVGD1YUdYSyTNHzvbTcg6WRwEprcYGjTXU-ls'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '423'
ht-degree: 87%
---
# Verzweigung{#fork}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die Aktivität Verzweigung konfigurieren, ihre ausgehenden Transitionen mit einer UND-Verknüpfung verbinden und ein Abfrageergebnis segmentieren, sodass Sie innerhalb desselben Workflows mehrere Aktivitäten unabhängig voneinander ausführen können.

>[!ENDSHADEBOX]

Sie können die Aktivität **[!UICONTROL Verzweigung]** verwenden, um mehrere ausgehende Transitionen zu erstellen und innerhalb desselben Workflows mehrere Aktivitäten unabhängig voneinander auszuführen.

>[!IMPORTANT]
>
>Die ausgehenden Transitionen, die Sie nach einer Aktivität **[!UICONTROL Verzweigung]** hinzufügen, werden nicht gleichzeitig ausgeführt. Dieses Verhalten kann sich auf die Workflow-Performance auswirken. Verwenden Sie die Aktivität **[!UICONTROL Verzweigung]**, wenn Sie mehrere Aktivitäten unabhängig voneinander ausführen müssen. Optional können Sie die ausgehenden Aktivitäten vor dem folgenden Teil des Workflows verbinden.

Gehen Sie wie folgt vor, um eine Aktivität **[!UICONTROL Verzweigung]** und die zugehörigen Aktivitäten zu konfigurieren:

1. Öffnen Sie die Aktivität **[!UICONTROL Verzweigung]** und definieren Sie den Namen und den Titel der ausgehenden Transitionen.

   ![Aktivität Verzweigung mit vier Transitionen und dem Transitionsfenster, das zum Bearbeiten des Namens und der Beschriftung der Transition verwendet wird 4.](assets/s_user_segmentation_fork.png)

1. Öffnen Sie jede ausgehende Transition und konfigurieren Sie sie.
1. Um ausgehende Transitionen miteinander zu verbinden, fügen Sie optional eine UND-Verknüpfung hinzu. [Weitere Informationen](and-join.md).

   Der nachfolgende Teil des Workflows wird erst nach Abschluss der verbundenen ausgehenden Transitionen ausgeführt.

## Beispiel: Segmentierung

In diesem Beispiel werden verschiedene E-Mails an verschiedene Populationen gesendet. Eine Aktivität **[!UICONTROL Verzweigung]** wird nach einer Abfrage verwendet, um zwei parallele Aktionen durchzuführen:

* Speichern des Abfrageergebnisses
* Segmentieren des Ergebnisses zum Senden mehrerer Sendungen

  ![Die Verzweigung folgt der Schnittmenge aus zwei Abfragen und vorangehenden Aktivitäten zur Listen-Update- und Aufspaltungsaktivität.](assets/wkf_fork_example.png)

Der Workflow umfasst die folgenden Aktivitäten:

1. Aktivität **[!UICONTROL Abfrage]**

   Zwei Populationsgruppen werden ausgewählt: Frauen und Pariser.

1. Aktivität **[!UICONTROL Schnittmenge]**

   Die Schnittmenge der Abfrageergebnisse, also Pariser Frauen, wird ausgewählt.

1. Aktivität **[!UICONTROL Verzweigung]**

   Die berechnete Population wird gespeichert und parallel dazu in zwei Gruppen unterteilt:

   1. Pariser Frauen im Alter zwischen 18 und 40 Jahren
   1. Pariser Frauen über 40

1. Aktivität **[!UICONTROL Versand]**

   Jede Populationsgruppe erhält eine andere E-Mail.

## Anwendungsfall: Geburtstags-E-Mail senden

Eine wiederkehrende E-Mail wird zum Geburtstag an eine Empfängerliste gesendet. Die Aktivität **[!UICONTROL Verzweigung]** wird verwendet, um Empfänger einzuschließen, die am 29. Februar in einem Schaltjahr Geburtstag haben. [Weitere Informationen](send-a-birthday-email.md) zu diesem Anwendungsbeispiel.

![Die Verzweigung folgt einer Testaktivität und geht zwei Abfrageaktivitäten voraus.](assets/birthday-workflow_usecase_1.png)

## Anwendungsfall: Automatisieren von Inhalten mit einem Workflow


Anschließend können Sie die einzelnen ausgehenden Transitionen konfigurieren und dann gegebenenfalls mithilfe der Aktivität [Und-Verknüpfung](and-join.md) verknüpfen. Auf diese Weise wird der Rest des Workflows erst ausgeführt, nachdem die ausgehenden Transitionen der **[!UICONTROL Verzweigungsaktivität]** abgeschlossen sind.

## Verwandte Themen

* [Aktivität &quot;UND-Verknüpfung&quot;](and-join.md)
* [Anwendungsfall: Geburtstags-E-Mail](send-a-birthday-email.md)
