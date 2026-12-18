---
product: campaign
title: Genehmigen und Aktivieren eines Angebots
description: Genehmigen und Aktivieren eines Angebots
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
audience: interaction
content-type: reference
topic-tags: managing-an-offer-catalog
exl-id: cf7649fe-f62a-4dfa-a19e-9c1ca545e3e3
TQID: 'https://experienceleague.adobe.com/f0zYxpc5-71Ci-4Q485v4rRdD1xHs6tKLkl7vrITMP0'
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
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '917'
ht-degree: 71%
---
# Genehmigen und Aktivieren eines Angebots{#approving-and-activating-an-offer}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Angebotsinhalte und -eignungen genehmigen, Genehmigungen verfolgen und ein Angebot veröffentlichen können, damit es in die Live-Umgebung dupliziert und bereitgestellt werden kann.

>[!ENDSHADEBOX]

Nach Erstellung des Angebotsinhalts müssen Sie ihn validieren, damit er in die Live-Umgebung dupliziert und bereitgestellt werden kann. Die Validierung betrifft den Angebotsinhalt und seine Eignung.

Ein Banner im Dashboard zeigt den Validierungsstatus an.

![Banner des Angebots-Dashboards, das angibt, dass die Genehmigung für das Angebot aussteht, mit der Schaltfläche „Genehmigung“.](assets/offer_validate_001.png)

## Angebotsinhalte validieren {#approving-offer-content}

Die Validierung des Angebotsinhalts besteht darin, die Darstellung(en) des Angebots auszuwählen, die in der Live-Umgebung zur Verfügung gestellt werden sollen.

Der Inhalt eines Angebots hat eine Darstellung pro Platzierung. Da jede Platzierung ihre eigene Struktur und eigene Rendering-Funktionen aufweist, kann die Darstellung eines Angebots je nach Platzierung variieren.

Sie haben daher die Möglichkeit, den Inhalt eines Angebots für gewisse Platzierungen zu validieren, ihn für andere jedoch abzulehnen.

>[!IMPORTANT]
>
>Sobald Inhalt und Eignung eines Angebots validiert wurden, startet automatisch der Veröffentlichungs-Workflow (Angebotsbenachrichtigung), welcher das Angebot in die Live-Umgebung dupliziert und für die aktivierten Platzierungen verfügbar macht.

Gehen Sie wie folgt vor, um den Inhalt eines Angebots zu validieren:

1. Klicken Sie auf die Schaltfläche **[!UICONTROL Genehmigung]** und wählen Sie **[!UICONTROL Inhalt genehmigen]** im Popup.

   ![Genehmigungsmenü mit ausgewähltem Inhalt genehmigen, wodurch die Aktion im Angebotsdialogfeld geöffnet wird.](assets/offer_validate_002.png)

1. Geben Sie für jede Angebotsdarstellung mithilfe der Dropdown-Liste an, ob sie in der Live-Umgebung veröffentlicht oder in der Design-Umgebung in Bearbeitung gelassen werden soll. Bestätigen Sie Ihre Wahl durch Klick auf die Schaltfläche **[!UICONTROL Inhaltsvalidierung]**.

   ![Aktion im Angebotsdialogfeld: Wählen Sie „Bearbeitung fortsetzen“ oder „Aktivieren“, fügen Sie einen Kommentar hinzu und klicken Sie auf „Inhaltsvalidierung“.](assets/offer_validate_003.png)

   Nach erfolgter Validierung werden die Informationen im Angebots-Dashboard aktualisiert.

   ![Das Angebots-Dashboard nach der Genehmigung: Die Darstellung zeigt Aktiviert an, und der Abschnitt Genehmigungen zeigt genehmigte Inhalte.](assets/offer_validate_004.png)

   >[!NOTE]
   >
   >Die Kennzeichnung **[!UICONTROL Inhalt validiert]** bedeutet nicht, dass alle Angebotsdarstellungen aktiviert und validiert wurden. Sie gibt an, dass der Inhaltsvalidierungsprozess abgeschlossen ist, unabhängig davon, ob alle Angebote aktiviert/validiert wurden oder nicht.

## Angebotseignungen validieren {#approving-offer-eligibility}

Die Eignungsvalidierung umfasst die Prüfung der Gewichtung sowie der im Angebot konfigurierten oder aus der übergeordneten Kategorie resultierenden Eignungsregeln.

>[!IMPORTANT]
>
>Sobald Inhalt und Eignung eines Angebots validiert wurden, startet automatisch der Veröffentlichungs-Workflow (Angebotsbenachrichtigung), welcher das Angebot in die Live-Umgebung dupliziert und für die aktivierten Platzierungen verfügbar macht.

* Um eine Übersicht aller konfigurierten Regeln zu erhalten, klicken Sie auf **[!UICONTROL Planung und Eignungsregeln des Angebots]**.

  ![Liste der Zeitplan- und Eignungsregeln mit Gewichtungen und Datumsbereichen, geöffnet über das Genehmigungsdialogfeld.](assets/offer_validate_005.png)

* Falls Sie die Eignungsregeln ändern möchten, müssen Sie die Eignung zunächst **[!UICONTROL Ablehnen]**. Bestätigen Sie Ihre Wahl durch Klick auf die Schaltfläche **[!UICONTROL Eignungsvalidierung]**.

  ![Dialogfeld für die Eignungsvalidierung mit ausgewählter Option „Ablehnen“, Kommentar und Schaltfläche für die Eignungsvalidierung.](assets/offer_validate_007.png)

  Die diversen Status werden im Angebots-Dashboard aktualisiert.

  ![Dashboard nach Ablehnung: Eignungsvalidierung wurde abgelehnt Banner, Schaltfläche „Berechtigung übermitteln“, Eignungsvalidierung abgelehnt.](assets/offer_validate_006.png)

* Um die Eignung eines Angebots zu akzeptieren, klicken Sie auf die Schaltfläche **[!UICONTROL Eignung validieren]**.

  ![Schaltfläche „Berechtigung übermitteln“, mit der die Aktion im Angebotsdialogfeld mit den Optionen „Genehmigen“ und „Ablehnen“ geöffnet wird.](assets/offer_validate_008.png)

  Kreuzen Sie die Option Akzeptieren an, geben Sie gegebenenfalls einen Kommentar ein und klicken Sie zur Bestätigung auf **[!UICONTROL Eignungsvalidierung]**.

  ![Dialogfeld für die Eignungsvalidierung mit ausgewählter Option „Genehmigen“, eingegebenem Kommentar und Schaltfläche für die Eignungsvalidierung.](assets/offer_validate_009.png)

  Die diversen Status werden im Angebots-Dashboard aktualisiert.

  ![Dashboard, das die Bereitstellung des Angebots in der Live-Umgebung anzeigt, mit genehmigter Eignung und genehmigtem Inhalt.](assets/offer_validate_010.png)

## Validierungs-Tracking {#approval-tracking}

Der Validierungsverlauf kann im Dashboard nachvollzogen werden. Klicken Sie hierfür auf den Link **[!UICONTROL Protokoll anzeigen/ausblenden]**.

![Angebots-Dashboard mit den angezeigten Validierungsprotokollen, nachdem auf „Protokolle ausblenden/anzeigen“ geklickt wurde, Listenaktion, Typ und genehmigende Person.](assets/offer_validate_012.png)

>[!NOTE]
>
>Auf den Verlauf kann auch im Tab **[!UICONTROL Verfolgung]** des Angebots zugegriffen werden. Hier werden zusätzlich die Kommentare der validierenden Benutzer angezeigt.

## Validierungen zurücksetzen {#restart-the-approval}

Nach der Veröffentlichung des Angebots kann es erneut veröffentlicht werden. Gehen Sie dazu wie folgt vor:

1. Klicken Sie im Dashboard auf den Link **[!UICONTROL Inhalt validiert]**.
1. Markieren Sie im sich öffnenden **[!UICONTROL Bearbeiten]**-Fenster die Validierung, die rückgängig gemacht werden soll, und klicken Sie auf den Link **[!UICONTROL Validierung zurücksetzen, um sie erneut durchzuführen]**.
1. Klicken Sie zur Bestätigung der Zurücksetzung auf **[!UICONTROL OK]**.

![Validierungsjournal im Bearbeitungsfenster mit dem Link Genehmigung erneut initialisieren, um sie erneut zu senden.](assets/offer_validate_013.png)

## Angebote veröffentlichen {#publishing-the-offer}

Sobald Inhalt und Eignung eines Angebots validiert wurden, wird das Angebot durch einen Workflow veröffentlicht, der automatisch für jedes Angebot ausgeführt wird, dessen Validierungszyklus abgeschlossen ist. Der Workflow **[!UICONTROL Angebotsbenachrichtigung]** startet darüber hinaus stündlich, um die Platzierungen und im Angebotskatalog enthaltene Kategorien der Design-Umgebung mit denen der Live-Umgebung zu synchronisieren.

Das Angebots-Dashboard in der Design-Umgebung enthält alle Informationen bezüglich seiner Veröffentlichung in der Live-Umgebung, insbesondere den dortigen Angebotstitel.

![Dashboard des Angebots entwerfen: Bereitstellungsdatumsbanner, Online-Link für Angebote mit dem Status „Veröffentlicht“, Live-Darstellung online.](assets/offer_golive_001.png)

Bei freigegebenen Angeboten werden Sie durch Klick auf den Angebotstitel in die Live-Umgebung weitergeleitet. Das dort angezeigte Dashboard enthält alle relevanten Informationen.

![Link zum Dashboard des Live-Angebots, das den Online-Status, die Umgebung, den Zeitplan und die Eignungsregeln anzeigt.](assets/offer_golive_002.png)

## Angebote deaktivieren {#disabling-an-offer}

Es besteht die Möglichkeit, bereits validierte Angebote zu deaktivieren.

Klicken Sie hierfür im Dashboard des entsprechenden Angebots auf die Schaltfläche **[!UICONTROL Angebot deaktivieren]**.

Sie können darüber hinaus auch ganze Angebotskategorien deaktivieren. Gehen Sie hierfür auf Kategorieebene in den Tab **[!UICONTROL Eignung]** und entfernen Sie das Kreuz im Feld **[!UICONTROL Aktiviert]**.

>[!NOTE]
>
>Wenn Sie ein freigegebenes Angebot löschen, wird es in der verknüpften Live-Umgebung automatisch deaktiviert. Nach Ablauf der Aufbewahrungsdauer für Vorschläge werden die deaktivierten Angebote aus der Live-Umgebung gelöscht.

![Bereitstellung des Angebots-Dashboards steht aus, wobei die Schaltfläche „Angebot deaktivieren“ verwendet wird, um das Angebot zu deaktivieren.](assets/offer_preview_deactivate.png)
