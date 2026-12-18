---
product: campaign
title: SMS-Empfang
description: Erfahren Sie mehr über die Workflow-Aktivität "SMS-Empfang".
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 2c12c45b-4429-4e60-bc96-ff70a95d4c9e
TQID: 'https://experienceleague.adobe.com/ZZcWkqyokq5qWLAHGLW7TNJimNc5a9MUEQkSr0fgKgc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '192'
ht-degree: 62%
---
# SMS-Empfang{#inbound-sms}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie das externe Konto für das SMS-Routing auswählen und die Registerkarten „Skript“, „Zeitplan“ und „Gültigkeit“ festlegen, damit Sie Textnachrichten von einem externen Konto herunterladen und verarbeiten können.

>[!ENDSHADEBOX]

Die Aktivität **SMS-Empfang** ermöglicht den Abruf und die Verarbeitung von SMS über ein externes Konto.

## Eigenschaften {#properties}

![Eingehende SMS-Aktivität mit dem Feld „Externes Konto“, dem Link „Zu verarbeitende Nachrichten filtern“ und einem Script-Bereich.](assets/sms_rec_edit.png)

Auf der ersten Registerkarte der Aktivität **SMS-Empfang** können Sie die Routing-Parameter für SMS-Nachrichten sowie das für jede empfangene Nachricht auszuführende Skript eingeben. Auf der zweiten Registerkarte können Sie der Aktivität einen Zeitplan zuweisen und auf der dritten Registerkarte die Ablaufbedingungen der Aktivität definieren.

1. **[!UICONTROL SMS-Routing]**: Wählen Sie das für den SMS-Empfang zu verwendende externe Konto aus. Externe Konten werden im Knoten **[!UICONTROL Administration > Platform >Externe Konten]** der Baumstruktur konfiguriert. [Weitere Informationen](../../v8/config/external-accounts.md)
1. **[!UICONTROL Script]**
1. **[!UICONTROL Planung]**

   ![Registerkarte „Zeitplan für eingehende SMS“ mit aktiviertem Ausführungsplan und angehaltenem Zeitplan, sobald eine SMS empfangen wurde.](assets/sms_rec_edit_2.png)

1. **[!UICONTROL Ablauf]**

Die Tabs **[!UICONTROL Script]**, **[!UICONTROL Planung]** und **[!UICONTROL Ablauf]** werden im Abschnitt [Eingehende E-Mails](inbound-emails.md) erläutert.
