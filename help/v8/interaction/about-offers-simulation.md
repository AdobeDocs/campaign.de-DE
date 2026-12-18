---
product: campaign
title: Über die Angebotssimulation
description: Über die Angebotssimulation
feature: Interaction, Offers
version: Campaign v8, Campaign Classic v7
exl-id: facaa88e-1fa2-4189-9d8f-348aaef3e235
TQID: 'https://experienceleague.adobe.com/034-CFbQIFVm9QiSpDyRHlVsIrF46NSqKMwp-Gm3-mc'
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '411'
ht-degree: 68%
---
# Über die Angebotssimulation{#about-offers-simulation}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Simulation mit Ausführungseinstellungen, einem Umfang und Berichtsachsen erstellen, damit Sie Angebotsvorschläge testen und verfeinern können, ohne eine Zielgruppe zu oft oder zu wenig anzusprechen.

>[!ENDSHADEBOX]

Mithilfe von **Simulationen** können Sie die Verteilung der Angebote einer Kategorie oder einer Umgebung evaluieren, bevor Sie den Vorschlag den Empfängern unterbreiten.

Bei einer Simulation werden die Kontexte und Eignungsregeln berücksichtigt, die zuvor auf Angebote angewendet wurden (siehe [Angebotskatalog – Überblick](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/offers/interaction-offer-catalog){target="_blank"} (Dokumentation zu Campaign v8)), sowie deren Unterbreitungsregeln (siehe [Verwalten einer Angebotsunterbreitung](managing-offer-presentation.md)). Auf diese Weise können Sie verschiedene Versionen Ihres Angebotsvorschlags testen und verfeinern, ohne tatsächlich ein Angebot zu verwenden oder eine Zielgruppe zu häufig oder zu wenig anzusprechen, da die Simulation keine Auswirkungen auf die Zielgruppenempfänger hat.

Um zu erfahren, wie Sie ein Angebot simulieren können, lesen Sie die folgenden Schritte.

![Video abspielen](assets/how-to-video.png) Sie können sich auch dieses [Video ansehen](https://helpx.adobe.com/campaign/classic/how-to/simulate-offer-in-acv6.html?playlist=/ccx/v1/collection/product/campaign/classic/segment/digital-marketers/explevel/intermediate/applaunch/introduction/collection.ccx.js&ref=helpx.adobe.com).

## Simulationen erstellen {#main-steps-for-creating-a-simulation}

Gehen Sie wie folgt vor, um eine Angebotssimulation zu erstellen:

1. Klicken Sie im Tab **[!UICONTROL Profile und Zielgruppen]** auf die Schaltfläche **[!UICONTROL Simulationen]** und anschließend auf **[!UICONTROL Erstellen]**.

   ![Simulationsliste mit der Schaltfläche Erstellen, die das Dialogfeld „Neue Angebotssimulation“ mit Vorlage, Titel und Ordner öffnet](assets/offer_simulation_001.png)

1. Wählen Sie eine Vorlage aus, benennen Sie die Simulation und speichern Sie sie.
1. Gehen Sie nun in den Tab **[!UICONTROL Bearbeiten]** und konfigurieren Sie die Ausführungsparameter.

   Weiterführende Informationen hierzu finden Sie unter [Ausführungsparameter](execution-settings.md).

   ![Registerkarte „Allgemein“ der Simulation, Ausführungseinstellungen: Planung niedriger Aktivitäten, SQL-Protokollierung und Prioritätenliste](assets/offer_simulation_003.png)

   >[!NOTE]
   >
   >Die Ausführungsparameter stehen nur zur Verfügung, wenn Sie Interaction in Verbindung mit Campaign benutzen.

1. Bestimmen Sie den Simulationsperimeter.

   Weitere Informationen hierzu finden Sie unter [Perimeter konfigurieren](simulation-scope.md#definition-of-the-scope).

   ![Registerkarte „Simulationsumfang“ mit Umgebung, Platzierung, Kontaktdatum, Vorschlägen und dem Ordner, auf den sich die großen Reisenden beziehen](assets/offer_simulation_004.png)

1. Fügen Sie gegebenenfalls Berichtsachsen hinzu, um den Bericht **[!UICONTROL Angebotsverteilung nach Ranking]** anzureichern (optional).

   Weitere Informationen hierzu finden Sie unter [Berichtsachsen hinzufügen](simulation-scope.md#adding-reporting-axes).

   ![Registerkarte „Simulationsberechnungen“ mit Berichtsachsen zur Zielgruppe und zu den Angeboten sowie Schaltfläche „Hinzufügen“](assets/offer_simulation_005.png)

1. Klicken Sie zum Aufzeichnen der Simulationseinstellungen auf **[!UICONTROL Speichern]**.
1. Gehen Sie in das Dashboard, um die Simulation zu starten.

   ![Simulations-Dashboard mit hervorgehobener Schaltfläche „Simulation starten“](assets/offer_simulation_006.png)

1. Sobald die Simulation abgeschlossen ist, können Sie das Ergebnis und den Bericht zur Simulation anzeigen.

   Weitere Informationen hierzu finden Sie im Abschnitt [Simulationsverfolgung](simulation-tracking.md).

   ![Registerkarte „Ergebnisse“ und Aufschlüsselung der Angebote nach Ranking-Bericht mit Ranking-Tabelle und Tortendiagramm](assets/offer_simulation_007.png)
