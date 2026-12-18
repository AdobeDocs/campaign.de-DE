---
title: Versandstatus
description: Erfahren Sie mehr über die Status, die in Ihrem Versand-Dashboard verfügbar sind
feature: Monitoring, Deliverability
role: User
level: Beginner
version: Campaign v8, Campaign Classic v7
exl-id: 90f2b7b2-db9e-42aa-aef2-e90aee5d208e
TQID: 'https://experienceleague.adobe.com/raVVeGP6V9mukXOtwg84UsZWpPpQsP3v9jpluSpQ6ZY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: 63876777-85c3-57e1-a2da-81f02956c63c
    internal-label: Deliverability
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '610'
ht-degree: 46%
---
# Versandstatus {#delivery-statuses}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die Versandstatus lesen und herausfinden können, warum ein Versand im Status „Ausstehend“ verbleibt, damit Sie überwachen können, ob der Versand erfolgreich war.

>[!ENDSHADEBOX]

Nachdem ein Versand ausgeführt wurde, zeigt das Versand-Dashboard einen Status an, mit dem Sie überwachen können, ob der Versand erfolgreich war. Die möglichen Status werden im folgenden Abschnitt beschrieben.

![Zusammenfassung des Versand-Dashboards mit hervorgehobenem Feld „Status“, Anzeige von „Abgeschlossen“ und Enddatum](assets/delivery-status.png)

Weitere Informationen zu den verschiedenen fehlgeschlagenen Sendungen und deren Behebung finden Sie unter [Fehlgeschlagene Sendungen analysieren](delivery-failures.md).

**Verwandte Themen:**

* [Senden und Überwachen Ihrer E-Mails](send.md)
* [Ursachen für das Fehlschlagen von Sendungen](delivery-failures.md)
* [Erste Schritte mit der Zustellbarkeit](about-deliverability.md)

## Liste der Versandstatus {#list-delivery-statuses}

<table> 
 <thead> 
  <tr> 
   <th> Status<br /> </th> 
   <th> Definitionen und Lösungen<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> Gesendet<br /> </td> 
   <td> Gesendet: Der Versand wurde korrekt an den E-Mail-Provider durchgeführt (aber der Empfänger hat sie nicht unbedingt erhalten).<br /> </td> 
  </tr> 
  <tr> 
   <td> Ignoriert<br /> </td> 
   <td> Der Versand wurde aufgrund eines Fehlers in der Adresse des Empfängers nicht an diesen geschickt. Sie war entweder auf der Blockierungsliste, unter Quarantäne gestellt, nicht angegeben oder ein Duplikat. <br /> </td> 
  </tr> 
  <tr> 
   <td> Fehlgeschlagen<br /> </td> 
   <td> Der Versand konnte den Empfänger nicht erreichen, z. B. aufgrund einer ungültigen Adresse oder eines vollen Posteingangs. Dies kann auch mit einem Problem mit Gestaltungsbausteinen verknüpft werden, da diese Fehler verursachen können, wenn die Schemata nicht mit dem Versand-Mapping übereinstimmen. Weitere Informationen finden Sie unter <a href="delivery-failures.md" target="_blank">Ursachen von fehlgeschlagenen Sendungen</a><br /> </td> 
  </tr>
  <tr> 
   <td> Ausstehend<br /> </td> 
   <td> Die Nachrichten sind versandbereit und werden vom Versand-Server (MTA) verarbeitet. Siehe <a href="#pending-status" target="_blank">Status „Ausstehend“</a>.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nicht anwendbar<br /> </td> 
   <td> Der Versandserver (MTA) hat den Versand zwar berücksichtigt, aber nicht verarbeitet.<br /> </td> 
  </tr>  
  <tr> 
   <td> Versand abgebrochen<br /> </td> 
   <td> Ein Benutzer hat den Vorgang abgebrochen.<br /> </td> 
  </tr> 
  <tr> 
   <td> Vom Dienstleister berücksichtigt<br /> </td> 
   <td> Für SMS-Sendungen erhielt der SMS-Dienstleister den Versand.<br /> Bei E-Mail-Sendungen wurde die Nachricht erfolgreich von Campaign an den MTA (Mail Transfer Agent) weitergeleitet.</td> 
  </tr> 
  <tr> 
   <td> Auf Mobiltelefon erhalten<br /> </td> 
   <td> Der Empfänger hat die SMS auf seinem Mobilgerät erhalten.<br /> </td> 
  </tr>
  <tr> 
   <td> Dem Dienstleister übermittelt<br /> </td> 
   <td> Der Versand wurde an den SMS-Dienstleister gesendet, aber noch nicht empfangen.<br />
   </td> 
  </tr> 
  <tr> 
   <td> Vorbereitet<br /> </td> 
   <td> Hierbei handelt es sich um einen Zwischenstatus, der ausschließlich für externe Connectoren (z. B. Mobile-Kanal) verwendet wird. Er folgt dem Status 'Ausstehend' und ist der externe Connector, der den folgenden Status bestimmt.<br /> </td> 
  </tr> 
 </tbody> 
</table>

Informationen zur Optimierung der Zustellbarkeit Ihrer Adobe Campaign-E-Mails finden Sie unter [Erste Schritte mit der Zustellbarkeit in Campaign](about-deliverability.md). Weitere Informationen zur Zustellbarkeit finden Sie im [Adobe-Handbuch mit den Best Practices zur Zustellbarkeit](https://experienceleague.adobe.com/docs/deliverability-learn/deliverability-best-practice-guide/introduction.html?lang=de).

## Status &quot;Ausstehend&quot; {#pending-status}

Nachdem Sie den Versand bestätigt haben, können Sie sehen, dass der Status Ihres Versands **[!UICONTROL Ausstehend]** ist. Dieser Status bedeutet, dass der Ausführungsprozess auf die Verfügbarkeit einiger Ressourcen wartet.

Der Status **[!UICONTROL Ausstehend]** kann bedeuten, dass der Versand terminiert wurde und bis zum entsprechenden Datum in der Warteschlange bleibt. Weitere Informationen hierzu finden Sie im Abschnitt [Versand planen](configure-and-send.md#schedule-delivery-sending).

Wenn der Versand nicht durchgeführt wird und sein Status **[!UICONTROL Ausstehend]** bleibt, kann dies folgende Gründe haben:

* **Zu viele Kampagnen gleichzeitig**

  Der Grenzwert für gleichzeitige Kampagnen wird in der Option **[!UICONTROL NmsOperation_LimitConcurrency]** definiert. Der Standardwert ist 10.

  Als Managed Cloud Services-Anwender können Sie mit Adobe zusammenarbeiten, um dieses Limit bei Bedarf anzupassen. Weitere Informationen zu Optionen finden Sie in der Dokumentation zu [Campaign Classic v7](https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options.html?lang=de){target="_blank"}.

* **Probleme mit der Ressourcenverfügbarkeit**

  Möglicherweise wartet der MTA (Message Transfer Agent) darauf, dass Ressourcen verfügbar werden, bevor die Verarbeitung Ihres Versands beginnt.

>[!NOTE]
>
>Als Managed Cloud Services-Anwender von Campaign v8 wird die MTA-Infrastruktur von Adobe überwacht und verwaltet. Wenn Sie anhaltende Probleme mit ausstehenden Sendungen haben, wenden Sie sich an die Adobe-Kundenunterstützung.

**Verwandte Themen:**

* [Senden und Überwachen Ihrer E-Mails](send.md#email-monitoring)
* [Ursachen für das Fehlschlagen von Sendungen](delivery-failures.md)
* [Campaign-Umgebung überwachen](../start/monitor.md#monitor-deliveries)
