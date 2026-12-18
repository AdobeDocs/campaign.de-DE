---
product: campaign
title: Konfigurieren von Filterregeln
description: Erfahren Sie, wie Sie Filterregeln konfigurieren
feature: Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: 17507cdf-211f-4fa2-abb9-33d4f6dc47bb
TQID: 'https://experienceleague.adobe.com/4dOJKJq9bGT93592ugAfrbQU27OBBpUp25QRpzDqtW0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: aac46a68179f8261bd6a985beee8eb9853e5ebca
workflow-type: tm+mt
source-wordcount: '721'
ht-degree: 74%
---
# Filterregeln{#filtering-rules}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Filterregel erstellen, um Nachrichten basierend auf in einer Abfrage definierten Kriterien auszuschließen, sie für den verknüpften Versand oder Versandentwurf zu konditionieren und eine Filtertypologie zu verwenden.

>[!ENDSHADEBOX]

Verwenden Sie Filterregeln, um auszuschließende Nachrichten anhand von in einer Abfrage definierten Kriterien auszuwählen. Diese Regeln sind mit einer Zielgruppendimension verknüpft.

Filterregeln können mit anderen Regeltypen (Kontrollregeln, Druckregeln usw.) in Typologien verknüpft oder in einer dedizierten **Filtertypologie** gruppiert werden. [Weitere Informationen](#create-and-use-a-filtering-typology).

## Erstellen einer Filterregel {#create-a-filtering-rule}

Sie können beispielsweise die Abonnenten Ihrer Newsletter filtern, um keine Nachrichten an minderjährige Empfänger zu senden.

Gehen Sie wie folgt vor:

1. Navigieren Sie zum Ordner **[!UICONTROL Administration > Kampagnenverwaltung > Typologieverwaltung > Typologieregeln]** des Campaign-Explorers und klicken Sie auf das Symbol **Neu**, um eine Typologieregel zu erstellen.
1. Erstellen Sie eine Typologieregel **[!UICONTROL Filterung]**, die für alle Kanäle gilt.

   ![Neue Typologieregel mit Filterung als Regeltyp und der in der Kanalliste ausgewählten Option „Alle Kanäle“.](assets/campaign_opt_create_filter_01.png)

1. Ändern Sie auf der Registerkarte **Filter** die Standard-Zieldimension in **Abonnements** (**nms:subscription**).

   ![Registerkarte „Filter“ mit dem Schema „Abonnements (nms)“ als Zielgruppendimension ausgewählt.](assets/campaign_opt_create_filter_02.png)

1. Erstellen Sie den Filter über den Link **[!UICONTROL Abfrage von der Zielgruppendimension ausgehend bearbeiten]**.

   ![Dialogfeld „Filterabfrage bearbeiten“, Schritt „Zieltyp“, mit ausgewählten Filterbedingungen.](assets/campaign_opt_create_filter_03.png)

1. Filtern Sie nach Alter der Empfänger und speichern Sie die Filterbedingung.

   ![Dialogfeld zum Bearbeiten der Filterabfrage mit der Bedingung „Alter (Empfänger/@age) größer als 18.](assets/campaign_opt_create_filter_03b.png)&quot;

1. Verknüpfen Sie auf der Registerkarte **Typologien** diese Regel mit einer Kampagnentypologie und speichern Sie sie.

   Registerkarte ![Typologien der Filterregel mit dem Dialogfeld Typologien hinzufügen und der ausgewählten Newsletter-Typologie.](assets/campaign_opt_create_filter_04.png)

Wenn diese Regel in einem Versand verwendet wird, werden minderjährige Abonnenten automatisch ausgeschlossen. Eine spezifische Nachricht gibt an, wann die Regel angewendet wird:

![Versandanalyseprotokoll mit einem Pfeil auf den Zeilen, auf die die Regeln „Adressen ausschließen“ und „Domains ausschließen“ angewendet werden.](assets/campaign_opt_create_filter_05.png)

## Erstellen von Bedingungen für eine Filterregel {#condition-a-filtering-rule}

Die Anwendungskriterien einer Filterregel können dem verknüpften Versand oder Versandentwurf entsprechend eingeschränkt werden.

Gehen Sie dazu auf die Registerkarte **[!UICONTROL Allgemein]** der Typologieregel, wählen Sie die Art der anzuwendenden Beschränkung und erstellen Sie den Filter.
<!--
![](assets/campaign_opt_create_filter_06.png)
-->


In diesem Fall wird die Regel nur auf die Sendungen angewandt, die den Kriterien des Filters entsprechen, auch wenn die Regel mit allen Sendungen verbunden ist.

>[!NOTE]
>
>Typologien und Filterregeln können in einem Workflow über die Aktivität **[!UICONTROL Versandentwurf]** verwendet werden. [Weitere Informationen](../workflow/delivery-outline.md).

## Erstellen und Verwenden einer Filtertypologie {#create-and-use-a-filtering-typology}

Sie haben die Möglichkeit, Typologien zu erstellen, die nur Filterregeln enthalten.**&#x200B;**

![Typologie, bei der die Typenliste auf „Filtern“ gesetzt ist, und die Registerkarte „Regeln“, auf der die anzuwendenden Filterregeln aufgeführt sind.](assets/campaign_opt_create_typo_filtering.png)

Diese **[!UICONTROL Filtertypologien]** können bei der Zielgruppenbestimmung einem Versand zugeordnet werden: Klicken Sie im Versandassistent auf den Link **[!UICONTROL An]**, dann auf den Tab .

![Dialogfeld &quot;Select-Ziel“, Registerkarte „Ausschlüsse“, mit dem Link Filterregel hinzufügen unter „Filterregeln“.](assets/campaign_opt_apply_typo_filtering.png)

Wählen Sie dann die Filtertypologie aus, die auf den Versand angewendet werden soll. Klicken Sie dazu auf die Schaltfläche **[!UICONTROL Hinzufügen]** und wählen Sie die Typologien aus, die angewendet werden sollen.

Sie können Filterregeln auch direkt über diese Registerkarte verknüpfen, ohne dass sie in eine Typologie gruppiert werden. Verwenden Sie dazu den unteren Abschnitt des Fensters.

![Registerkarte „Ausschlüsse“ mit einer Filtertypologie und einer über die beiden Schaltflächen zum Hinzufügen hinzugefügten Filterregel.](assets/campaign_opt_select_typo_filtering.png)

>[!NOTE]
>
>In diesem Auswahlfenster sind nur Filtertypologien und -regeln verfügbar.
>
>Diese Konfigurationen können in Versandvorlagen vorgenommen werden, um sie automatisch bei jedem mithilfe dieser Vorlagen erstellten Versand anzuwenden.
>

## Standardmäßige Ausschlussregeln für Zustellbarkeit {#default-deliverability-exclusion-rules}

Standardmäßig sind zwei Filterregeln verfügbar: **[!UICONTROL Adressen ausschließen]** (**[!UICONTROL addressExclusions]**) und **[!UICONTROL Domains ausschließen]** (**[!UICONTROL domainExclusions]**). Während der E-Mail-Analyse vergleichen diese Regeln die E-Mail-Adressen der Empfänger mit den unzulässigen Adressen oder Domain-Namen aus einer verschlüsselten globalen Unterdrückungsliste, die in der Zustellbarkeitsinstanz verwaltet wird. Im Falle einer Übereinstimmung wird die Nachricht nicht an den jeweiligen Empfänger gesendet.

Auf diese Weise soll das Hinzufügen zur Blockierungsliste aufgrund von schädlichen Aktivitäten, insbesondere durch die Verwendung von Spamtraps, vermieden werden. Wenn beispielsweise für die Anmeldung über ein Web-Formular eine Spamtrap verwendet wird, wird automatisch eine Bestätigungs-E-Mail an diese Spamtrap gesendet. Als Folge davon wird Ihre Adresse automatisch auf die Blockierungsliste gesetzt.

>[!NOTE]
>
>Die Adressen und Domain-Namen in der globalen Unterdrückungsliste sind verborgen. In den Versandanalyse-Logs wird nur die Anzahl der ausgeschlossen Empfänger angegeben.
