---
product: campaign
title: Testen
description: Erfahren Sie mehr über die Workflow-Aktivität "Test".
feature: Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 0d4d13f6-7128-44d3-ad5c-4ed02257ee64
TQID: 'https://experienceleague.adobe.com/dXkGOQ-OD-KUwWx29DcE7FqYzbDSF-M6ox8-8cTurjA'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '248'
ht-degree: 74%
---
# Testen{#test}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Bedingungen als JavaScript-Ausdrücke in einer Testaktivität definieren und ein Ergebnis im Initialisierungsskript berechnen, damit Sie das Ergebnis unter verschiedenen Bedingungen wiederverwenden können.

>[!ENDSHADEBOX]

Mit einer Aktivität des Typs **Test** wird die erste Transition aktiviert, die die damit verknüpfte Bedingung erfüllt. Wenn keine Bedingung erfüllt ist und die Option **[!UICONTROL Standardtransition verwenden]** aktiviert ist, wird die Standardtransition aktiviert.

Eine Bedingung ist ein JavaScript-Ausdruck, der als &#39;true&#39; oder &#39;false&#39; ausgewertet werden muss. Um den Ausdruck einzugeben, klicken Sie auf das Symbol rechts neben dem Namen der Bedingung und wählen Sie **[!UICONTROL Bearbeiten…]**.

![Tabelle mit Bedingungen für Aktivitäten testen, wobei das Personalisierungsmenü auf der Option „Bearbeiten“ geöffnet ist, und das Feld „Standardverbindung verwenden“](assets/edit_test.png)

Weitere Informationen zu allen zusätzlichen JavaScript-Funktionen und SOAP-Methoden des über Workflow-JavaScript zugänglichen Applikationsservers finden Sie in der [JSAPI-Dokumentation](https://experienceleague.adobe.com/de/tools/campaign-api){target="_blank"}.

Im Editor können auch direkt Variablen eingegeben werden. Weitere Informationen zum Arbeiten mit Variablen finden Sie unter [Variablen](javascript-scripts-and-templates.md#variables).

Bedingungen können im Bearbeitungsfenster der Aktivitätseigenschaften hinzugefügt, gelöscht oder geordnet oder über die Transition geändert werden.

Wenn ein Berechnungsergebnis in verschiedenen Bedingungen verwendet werden soll, kann die Berechnung im Initialisierungsskript der Aktivität erfolgen. Das Ergebnis muss dann in einer Variablen der Aufgabe gespeichert werden, damit es für die Bedingungsskripts verfügbar ist (task.vars.xxx).
