---
product: campaign
title: Versand bearbeiten
description: Erfahren Sie mehr über die Workflow-Aktivität "Versand bearbeiten".
feature: Workflows
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 09fe638d-5e1c-49d1-9196-6300c1e56703
TQID: 'https://experienceleague.adobe.com/C-BZfQ-iFGx5GJu1iEfUci-IJa6zBHQYkQe0Rii4agw'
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
source-wordcount: '231'
ht-degree: 77%
---
# Versand bearbeiten{#delivery-control}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie einen Versand starten, anhalten oder stoppen und eine ausgehende Transition erzeugen können, damit Sie beim Starten nicht die Schritte wiederholen müssen, die bereits von einer vorherigen Workflow-Aktivität ausgeführt wurden.

>[!ENDSHADEBOX]

Die Aktivität **Versand bearbeiten** ermöglicht es, einen Versand zu starten, zu stoppen oder anzuhalten.

Hierbei kann es sich um einen durch die eingehende Transition bezeichneten, einen explizit angegebenen oder einen durch ein Script berechneten Versand handeln. Weitere Informationen hierzu finden Sie im Abschnitt [Versand](delivery.md).

![Aktivität der Versandsteuerung mit in der Transition, Aktion „Starten“ und „Ausgehende Transition erzeugen“ angegebenem Versand](assets/edit_diffusion_act.png)

Wenn Sie **[!UICONTROL Starten]** auswählen, führt die Aktivität alle zum Starten des Versands erforderlichen Schritte aus (Zielgruppenberechnung, Inhaltsvorbereitung, Versand). Wenn einige dieser Schritte bereits von einer vorherigen Workflow-Aktivität ausgeführt wurden, werden sie nicht erneut ausgeführt. Wenn zum Beispiel die Zielgruppenschätzung bereits von einer Aktivität vom Typ **[!UICONTROL Versand]** durchgeführt wurde (siehe [Versand](delivery.md)), startet die Aktivität **[!UICONTROL Mit Versand arbeiten]** die verbleibenden Schritte (Inhaltsvorbereitung und Versand).

Folgende Optionen stehen zur Verfügung:

* **[!UICONTROL Ausgehende Transition erzeugen]**

  Erstellt eine ausgehende Transition, die am Ende der Ausführung aktiviert wird. Sie können die Zielgruppe des ausgehenden Versands entweder abrufen oder auch nicht.

* **[!UICONTROL Fehler verarbeiten]**

  Siehe [Fehler verarbeiten](monitor-workflow-execution.md#processing-errors).

## Eingabeparameter {#input-parameters}

* deliveryId

  Kennung des Versands, wenn die Option **[!UICONTROL Wird durch die Transition angegeben]** ausgewählt wurde.
