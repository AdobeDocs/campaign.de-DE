---
title: SMS-Testversand
description: Erfahren Sie, wie Sie einen SMS-Testversand durchführen.
feature: SMS
role: User
level: Beginner, Intermediate
version: Campaign v8, Campaign Classic v7
exl-id: d2ec4d92-7f00-47c8-98e6-0613d6387de0
TQID: 'https://experienceleague.adobe.com/mAVky406-MXlkv76bqxfmolzhemVCUYKhQF1ESceRdE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '377'
ht-degree: 69%
---
# Durchführen eines SMS-Testversands {#sms-proof}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie einen Testversand eines SMS-Versands mit einer bestimmten Testversand-Zielgruppe, Adressersetzung oder Testadressen durchführen und die Analyse durchführen können, um sicherzustellen, dass Ihr Inhalt genehmigt wurde, bevor er an Ihre Zielgruppe gesendet wird.

>[!ENDSHADEBOX]

Adobe empfiehlt ausdrücklich, einen Validierungszyklus für Sendungen einzurichten. Vergewissern Sie sich, dass Ihr Inhalt genehmigt wurde, bevor dieser an Ihre Zielgruppe gesendet wird.

Sie können einen Testversand für Ihren SMS-Versand durchführen, um ihn zu validieren:

1. Klicken Sie dazu auf die Schaltfläche **[!UICONTROL Testversand erzeugen]**. Daraufhin wird das folgende Fenster geöffnet:

   ![Testversand-Dialogfeld mit der Liste für den Targeting-Modus senden: spezifische Testversand-Zielgruppe, Adressersetzung, Testadressen oder beides](assets/proof_targeting.png){zoomable="yes"}

   Es stehen mehrere Modi für einen Testversand zur Verfügung:

   * **[!UICONTROL Bestimmung einer speziellen Testversand-Zielgruppe]**: Ermöglicht Abfragen, die die Adressen in der Datenbank als Testversand-Zielgruppe filtern.
   * **[!UICONTROL Adressersetzung]**: Ermöglicht die Eingabe von Testadressen und Validierung des Inhalts mithilfe der Zielgruppen-Empfängerdaten. Die Ersatzadressen können manuell eingegeben oder aus der Dropdown-Liste ausgewählt werden. Die zugehörige [Auflistung](../../config/enumerations.md) ist **[!UICONTROL Ersatzadresse (rcpAddress)]**.
     Standardmäßig wird die Ersetzung nach dem Zufallsprinzip durchgeführt. Sie können jedoch über das **[!UICONTROL Detail]**-Symbol eine bestimmte Empfängerin oder einen bestimmten Empfänger aus der Hauptzielgruppe auswählen.
   * **[!UICONTROL Testadressen]**: dient dem Zugriff auf Testadressen als Testversand-Zielgruppe. Diese Adressen können aus einer Datei importiert oder manuell eingegeben werden.
   * **[!UICONTROL Spezifische Zielgruppe und Testadressen]**: Ermöglicht die Kombination von Testadressen und Adressen von Empfängerinnen und Empfängern.

1. Fügen Sie nach Auswahl des gewünschten **[!UICONTROL Zielgruppenbestimmungsmodus]** Ihre Testadressen entsprechend hinzu.

   Im folgenden Beispiel wird **[!UICONTROL Bestimmung einer speziellen Testversand-Zielgruppe]** ausgewählt und eine Empfängerin bzw. ein Empfänger hinzugefügt:

   ![Senden eines Testversand-Dialogfelds im Modus Definition einer bestimmten Testversand-Zielgruppe mit einem hinzugefügten Empfänger und der Schaltfläche Analysieren](assets/proof_recipient.png){zoomable="yes"}

1. Wählen Sie die Schaltfläche **[!UICONTROL Analysieren]** aus.
Adobe Campaign führt die gesamte Kontrolle aus, bevor der Testversand validiert wird. Am Ende der Analyse kann auf die Schaltfläche **[!UICONTROL Absendung bestätigen]** geklickt werden.

   ![Dialogfeld „Testversand nach der Analyse durchführen“: Vorbereitung abgeschlossen, 1 zu sendende Nachricht, Analyseprotokoll und Schaltfläche „Versand bestätigen“](assets/proof_analyze.png){zoomable="yes"}

1. Um den SMS-Testversand durchzuführen, klicken Sie auf die Schaltfläche **[!UICONTROL Absendung bestätigen]**.

Wenn alles in Ordnung ist, können Sie fortfahren und [den SMS-Versand an die Zielgruppe durchführen](sms-audience.md).
