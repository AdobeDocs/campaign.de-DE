---
product: campaign
title: Durchführen der Aggregat-Berechnung
description: Erfahren Sie, wie Sie Aggregate in Abfragen berechnen
feature: Workflows
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 00e564b5-3c8e-45d4-b240-c872a8b8ccb6
TQID: 'https://experienceleague.adobe.com/ubtfw1irqKiD8mrRqD2L3UI-kGwhdBiSmBTjIfp-4NE'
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '331'
ht-degree: 74%
---
# Durchführen der Aggregat-Berechnung {#performing-aggregate-computing}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Zählung und eine Gruppierung in den zu extrahierenden Daten definieren, die Daten nach einer Bedingung filtern und eine Vorschau der Ergebnisse anzeigen können, damit Sie Empfänger anhand eines Felds wie dem Geschlecht zählen können.

>[!ENDSHADEBOX]

In diesem Beispiel wird die Anzahl der Empfänger gesucht, die in Berlin wohnen, geordnet nach Geschlecht.

* Welche Tabelle soll ausgewählt werden?

  Die Empfängertabelle (**nms:recipient**)

* Welche Felder sollen in der Ausgabespalte ausgewählt werden?

  Primärschlüssel (mit Zählung) und Geschlecht

* Nach welchen Kriterien sind die Empfänger zu filtern?

  Empfänger, die in Berlin wohnhaft sind

Gehen Sie wie folgt vor:

1. Konfigurieren Sie im Fenster **[!UICONTROL Zu extrahierende Daten]** wie im vorangehenden Beispiel eine Primärschlüssel-Zählung. Fügen Sie das Feld **[!UICONTROL Geschlecht]** zu den Ausgabespalten hinzu. Kreuzen Sie die Option **[!UICONTROL Gruppieren]** der Spalte **[!UICONTROL Geschlecht]** an. Auf diese Weise werden die Empfänger nach Geschlecht angeordnet.

   ![Zu extrahierende Daten mit den Spalten „count“ (Primärschlüssel) und „gender“ und Gruppe mit „Yes“ für „Gender“.](assets/query_editor_nveau_27.png)

1. In diesem Beispiel ist keine **[!UICONTROL Sortierung]** erforderlich. Sie können somit direkt auf **[!UICONTROL Weiter]** klicken.
1. Konfigurieren Sie einen Datenfilter. Hier soll die Auswahl auf Empfangende beschränkt werden, die in London wohnen.

   ![Filter des Zielelements: Stadt (Standort/@city) ist gleich London, wobei die Abfragezusammenfassung hervorgehoben ist.](assets/query_editor_22.png)

   >[!NOTE]
   >
   >Bei den Werten wird zwischen Groß- und Kleinschreibung unterschieden. Wenn Sie z. B. „london“ in der Bedingung angeben, die Stadt London in der Empfängerliste jedoch großgeschrieben ist, gibt die Abfrage keine Ergebnisse aus.

1. Auch im Fenster **[!UICONTROL Datenformatierung]** können Sie direkt auf **[!UICONTROL Weiter]** klicken.
1. Klicken Sie anschließend auf **[!UICONTROL Datenvorschau starten]**.

   Bei einer Sortierung nach Geschlecht sind drei verschiedene Werte möglich: **2** für weiblich, **1** für männlich und **0**, wenn das Geschlecht nicht angegeben wurde. In diesem Beispiel enthält die Liste 10 Frauen, 16 Männer und 2 Personen, deren Geschlecht nicht bekannt ist.

   ![Datenvorschau mit den Zahlen 10, 16 und 2 für die Geschlechterwerte 2, 1 und 0.](assets/query_editor_agregat_04.png)
