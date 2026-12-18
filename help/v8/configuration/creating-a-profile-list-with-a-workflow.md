---
product: campaign
title: Erstellen einer Profilliste mit einem Workflow
description: Erfahren Sie, wie Sie in einem Workflow eine Profilliste erstellen
feature: Workflows, Profiles
version: Campaign v8, Campaign Classic v7
role: User
exl-id: 6b308299-4d07-4c9e-bd2f-a0860c41cf02
TQID: 'https://experienceleague.adobe.com/km2D2qnUAdgDCauLUYcWSC-J567twPEyvaZBsLDAOKA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '242'
ht-degree: 11%
---
# Erstellen einer Profilliste mit einem Workflow{#creating-a-profile-list-with-a-workflow}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie einen Zielgruppen-Workflow mit einer Abfrage -Aktivität und einer Listen-Update-Aktivität erstellen und ihn dann ausführen, damit Sie anhand der neuen Empfängertabelle eine Liste vom Typ „Liste“ erstellen können.

>[!ENDSHADEBOX]

Um eine Liste vom Typ **[!UICONTROL Liste]** basierend auf der neuen Empfängertabelle zu erstellen, muss ein Zielgruppen-Workflow erstellt werden, der die Liste erzeugt.

Weitere Informationen zu Listen in Campaign finden Sie in [diesem Abschnitt](../audiences/create-audiences.md#create-a-list-of-contacts).

![](assets/how-to-video.png) [Entdecken Sie diese Funktion im Video](../audiences/create-audiences.md#create-a-list-wf)

Gehen Sie wie folgt vor, um einen Zielgruppen-Workflow zu erstellen und die Empfänger in einer benutzerdefinierten Empfängertabelle zu aktualisieren:

1. Wechseln Sie zum Knoten **[!UICONTROL Profile und Zielgruppen > Vorgänge > Zielgruppen-Workflows]** des Explorers.
1. Erstellen Sie einen neuen Zielgruppen-Workflow.
1. Platzieren Sie eine **Abfrage**-Aktivität gefolgt von einer **Listen-Update**-Aktivität.

   ![](assets/mapping_create_list_workflow01.png)

1. Doppelklicken Sie auf die Aktivität **Abfrage** und dann auf **[!UICONTROL Abfrage bearbeiten]**, um eine Zielgruppendimension basierend auf dem Schema der neuen Empfängertabelle auszuwählen (in unserem Beispiel: **Individuell**). Klicken Sie zur Bestätigung auf **[!UICONTROL Beenden]**.

   ![](assets/mapping_create_list_workflow03.png)

1. Doppelklicken Sie auf die Aktivität **Listen-Update** und wählen Sie dann das Optionsfeld **[!UICONTROL Liste bei Bedarf erstellen (Titel berechnet)]** aus.

   ![](assets/mapping_create_list_workflow02.png)

1. Erstellungsordner für die neue Liste in Select.
1. Führen Sie den Workflow aus, um die Liste zu erstellen.
1. Ergebnis im Knoten der Baumstruktur anzeigen, den Sie während der Aktivität **[!UICONTROL Listen-Update]** ausgewählt haben.

   Das Dashboard gibt das Schema an, auf dem die Liste basiert, wie unten dargestellt:

   ![](assets/mapping_list_view.png)
