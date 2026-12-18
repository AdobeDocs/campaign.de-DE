---
title: Integrierte Berichte in Adobe Campaign
description: Integrierte Berichte
feature: Reporting
role: User
level: Beginner
exl-id: b63e6905-3bd4-4de4-9e7e-7638e5fc1192
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/RhCg7xBGV7zT23x2WGHFHDPhk3mYF9YB8GPqWLI5Hcs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1361'
ht-degree: 76%
---
# Integrierte Berichte in Adobe Campaign {#ootb-reports}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie integrierte Berichte über die Campaign-Startseite und die Registerkarte „Berichte“ öffnen und die Datenfrische und die E-Mail-Versandraten verstehen können, damit Sie schnell auf Versanddaten zugreifen können.

>[!ENDSHADEBOX]

Auf dieser Seite finden Sie eine Liste der in Adobe Campaign integrierten Berichte, ihren Inhalt und den Kontext dieser Berichte. Adobe Campaign bietet eine Reihe integrierter Berichte, auf die über die Client-Konsole oder einen Internet-Browser zugegriffen werden kann.

Folgende Berichttypen stehen zur Verfügung:

* Berichte über die gesamte Plattform. [Weitere Informationen](global-reports.md).
* Versandberichte. [Weitere Informationen](delivery-reports.md).

Der Zugriff auf integrierte Berichte erfolgt über die Campaign-Startseite, das dedizierte Berichte-Dashboard oder die Versandliste. Wie der Bericht in der Benutzeroberfläche angezeigt wird, hängt vom Kontext ab.

Auf der Startseite steht eine Liste wichtiger Berichte zur Verfügung, mit denen Sie schnell auf die Versanddaten zugreifen können. Diese Liste kann Ihren Bedürfnissen entsprechend geändert werden. Außerdem erfahren Sie, wie Sie Ihre eigenen Berichte zur Registerkarte **[!UICONTROL Berichte]** hinzufügen.

Weitere Informationen zu diesen benutzerdefinierten Konfigurationen finden Sie unter [Zugriff auf den Bericht konfigurieren](configuring-access-to-the-report.md). Weitere mögliche Aktionen für einen bearbeiteten Bericht finden Sie unter [Aktionen für Berichte](actions-on-reports.md).


## Zugriff auf native Berichte {#access-ootb-reports}

Zugriff auf native Campaign-Berichte:

1. Wählen Sie in der Benutzeroberfläche von Adobe Campaign den Tab **[!UICONTROL Berichte]** aus.

   ![Die Registerkarte „Berichte“ ist auf der Campaign-Startseite hervorgehoben und zeigt die Liste Globale Berichte mit integrierten Berichten an.](assets/reporting-access-from-home.png)

1. Mithilfe des Suchfelds können die angezeigten Berichte gefiltert werden.

1. Durch Klick auf einen Bericht wird dieser geöffnet.

   ![Globale Berichtsliste, die mit dem Suchfeld nach Budget gefiltert wurde und die passenden zu öffnenden Berichte anzeigt.](assets/edit-a-report.png)

1. Klicken Sie auf den Link **[!UICONTROL Zurück]** oben im Bildschirm, um zur Liste der Berichte zurückzukehren.

   ![Kostenanalysebericht mit hervorgehobener Schaltfläche „Zurück“ oben rechts, um zur Berichtsliste zurückzukehren.](assets/back-button.png)

Kampagnen- oder versandspezifische Berichte können über die jeweiligen Dashboards eingesehen werden.

![Versand-Dashboard mit hervorgehobenem Link „Berichte“, in dem die Versandberichte aufgeführt sind.](assets/reporting-on-delivery.png)

Der Zugriff auf Berichte über Listen, Dienste, Angebote etc. erfolgt auf die gleiche Weise:

![Listen-Dashboard mit hervorgehobenem Link „Berichte“, um auf die Listenberichte zuzugreifen.](assets/reporting-on-offer.png)


## Datenfrische und E-Mail-Versandraten {#data-freshness}

Versandberichte basieren auf den Versandlogs und -zählern, die nicht gleichzeitig aktualisiert werden:

* Die Versandlogs werden stündlich von der Mid-Sourcing-Instanz in die Marketing-Instanz kopiert, und die Zähler werden alle 10 Minuten aktualisiert. Die in einem Bericht angezeigten Daten können daher je nach Quelle leicht verzögert sein.
* Wenn E-Mail-Feedback vom [E-Mail-Feedback-Service (EFS)](../send/send.md#email-feedback-service) verarbeitet wird, beginnt die **[!UICONTROL Erfolgs]**-Rate eines E-Mail-Versands bei 0 % und kann zunächst ausgeblendet werden. Sie erhöht sich, wenn der E-Mail-Dienstanbieter den Status der Nachrichten meldet. Ein Hardbounce ändert die Rate nicht sofort (das Protokoll ist **Fehlgeschlagen**), ein temporärer Bounce ändert sie auch nicht und ein erfolgreicher erneuter Versuch erhöht sie (das Protokoll ist **Gesendet**).

## Versandberichte {#reports-on-deliveries}

Die nativen Berichte von Adobe Campaign werden in der folgenden Tabelle aufgelistet.

Weitere Informationen zum Inhalt dieser Berichte finden Sie unter [Integrierte Versandberichte in Adobe Campaign](delivery-reports.md).

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Titel und interner Name</strong><br /> </td> 
   <td> <strong>Beschreibung</strong><br /> </td> 
   <td> <strong>Schema</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Nutzer-Aktivitäten (recipientActivity)<br /> </td> 
   <td> Aufschlüsselung der Öffnungen, Klicks und Transaktionen der Nutzer nach Zeitspanne<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Versanddurchsatz (throughput)<br /> </td> 
   <td> Grafiken zum Versanddurchsatz in Nachrichten/Stunde und Bits/Sekunde<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Fehler und Bounces (errors)<br /> </td> 
   <td> Verteilung von unzustellbaren Nachrichten und Bounces nach Ursache und Domain<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Trackingindikatoren (deliveryFeedback)<br /> </td> 
   <td> Zusammenfassung der Schlüsselindikatoren, die die Verfolgung des Empfängerverhaltens ermöglichen<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Trackingindikatoren (mobileAppDeliveryFeedback)<br /> </td> 
   <td> Trackingindikatoren eines Mobile-App-Versands<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Browser (browserStatistics)<br /> </td> 
   <td> Statistiken bezüglich der von den Empfängern, die in die Nachrichten geklickt haben, benutzten Browser<br /> </td> 
   <td> xtk:none<br /> </td> 
  </tr> 
  <tr> 
   <td> Teilen über soziale Netzwerke (deliveryForward)<br /> </td> 
   <td> Statistiken über Teilungen und Öffnungen<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Klickposition (hoturls)<br /> </td> 
   <td> Zeigt den Nachrichteninhalt mit dem prozentualen Klickanteil für jeden Link<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Hypothesenbericht (deliveryHypothesis)<br /> </td> 
   <td> Fasst die Berechnungen der Versandhypothesen zusammen<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Versandstatistiken (statisticsPerDelivery)<br /> </td> 
   <td> Statistiken (verarbeitete Nachrichten, zugestellte Nachrichten, Hardbounces, Softbounces, Öffnungen, Klicks, Abmeldungen) nach E-Mail-Domain<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Statistiken zu Teilungsaktivitäten (forwardActivities)<br /> </td> 
   <td> Zeitliche Entwicklung von Teilungen, Öffnungen und Anmeldungen<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Trackingstatistiken (trackingStatistics)<br /> </td> 
   <td> Statistiken über Öffnungen, Klicks und Transaktionen über einen Zeitraum hinweg<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Versandzusammenfassung (deliverySending)<br /> </td> 
   <td> Zusammenfassung der Versandindikatoren: Zielgruppe, Ausschlüsse und versandte Nachrichten<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Versandzusammenfassung (deliveryStatistics)<br /> </td> 
   <td> Zusammenfassung der ausgewählten Sendungen: Zielgruppe, Ausschlüsse und versandte Nachrichten<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> Betriebssysteme (osStatistics)<br /> </td> 
   <td> Statistiken bezüglich der von den Empfängern, die in die Nachrichten geklickt haben, benutzten Betriebssysteme<br /> </td> 
   <td> xtk:none<br /> </td> 
  </tr> 
  <tr> 
   <td> Reaktionsrate (deliveryFeedbackSocial)<br /> </td> 
   <td> Feedback-Rate eines Versands und Feedback-Aufschlüsselung<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
  <tr> 
   <td> URLs und Clickstreams (topUrlDelivery)<br /> </td> 
   <td> Reaktionsstärkste URLs und entsprechende Clickstreams<br /> </td> 
   <td> nms:delivery<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Kampagnenberichte {#reports-on-campaigns}

Berichte zu Kampagnen beziehen sich auf die Daten in der Tabelle **nms:operation**.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Titel und interner Name</strong><br /> </td> 
   <td> <strong>Beschreibung</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Nutzer-Aktivitäten (operationRecipientActivity)<br /> </td> 
   <td> Aufschlüsselung der Öffnungen, Klicks und Transaktionen der Nutzer nach Zeitspanne; abhängig von Campaign<br /> </td> 
  </tr> 
  <tr> 
   <td> Versanddurchsatz (operationThroughput)<br /> </td> 
   <td> Grafiken zum Versanddurchsatz in Nachrichten/Stunde und Bits/Sekunde; abhängig von Campaign<br /> </td> 
  </tr> 
  <tr> 
   <td> Kampagnenausgaben (budgetOperationExpenses)<br /> </td> 
   <td> Detailanzeige der der Kampagne zugeordneten Ausgaben; abhängig von Campaign<br /> </td> 
  </tr> 
  <tr> 
   <td> Fehler und Bounces (operationErrors)<br /> </td> 
   <td> Verteilung von unzustellbaren Nachrichten und Bounces nach Ursache und Domain; abhängig von Campaign<br /> </td> 
  </tr> 
  <tr> 
   <td> Kostenzeilenanalyse (budgetExplorerOperation)<br /> </td> 
   <td> Deskriptive Kostenzeilenanalyse; abhängig von MRM<br /> </td> 
  </tr> 
  <tr> 
   <td> Trackingindikatoren (operationFeedback)<br /> </td> 
   <td> Zusammenfassung der wichtigsten Trackingindikatoren: Öffnungen, Klicks und Transaktionen; abhängig von Campaign<br /> </td> 
  </tr> 
  <tr> 
   <td> Teilen über soziale Netzwerke (operationForward)<br /> </td> 
   <td> Statistiken über Teilungen und Öffnungen; abhängig von Campaign<br /> </td> 
  </tr> 
  <tr> 
   <td> Hypothesenbericht (operationHypothesis)<br /> </td> 
   <td> Fasst die Berechnungen der Hypothesen über Versandkampagnen zusammen; abhängig von Campaign<br /> </td> 
  </tr> 
  <tr> 
   <td> Statistiken zu Teilungsaktivitäten (forwardActivityOpt)<br /> </td> 
   <td> Analyse von Teilungen, Öffnungen und Abonnements nach Zeiträumen; abhängig von Campaign<br /> </td> 
  </tr> 
  <tr> 
   <td> Versandzusammenfassung (operationStatistics)<br /> </td> 
   <td> Zusammenfassende Übersicht bezüglich der Kampagnensendungen: Zielgruppe, Ausschlüsse und versandte Nachrichten<br /> </td> 
  </tr> 
  <tr> 
   <td> URLs und Clickstreams (operationTopUrlDelivery)<br /> </td> 
   <td> Reaktionsstärkste URLs und entsprechende Clickstreams; abhängig von Campaign<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Dienstberichte {#reports-on-services}

Berichte zu Services beziehen sich auf die Daten in der Tabelle **nms:service**.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Titel und interner Name</strong><br /> </td> 
   <td> <strong>Beschreibung</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Fan-Akquise (socialAcquisitionsByWebapp)<br /> </td> 
   <td> Webanwendungen, über die Interessenten akquiriert wurden Hängt vom Social Marketing-Add-on ab.<br /> </td> 
  </tr> 
  <tr> 
   <td> Abonnement-Aufschlüsselung (mobileAppDistribution)<br /> </td> 
   <td> Aufschlüsselung der aktiven Abonnements pro Mobile App; abhängig vom Mobile-App-Kanal-Add-on<br /> </td> 
  </tr> 
  <tr> 
   <td> Abonnement-Verfolgung (subscriptionsProgress)<br /> </td> 
   <td> Entwicklung der Dienst-Anmeldungen<br /> </td> 
  </tr> 
  <tr> 
   <td> Reaktionsrate (socialReactionRate)<br /> </td> 
   <td> Reaktionsraten der letzten Sendungen Hängt vom Social Marketing-Add-on ab.<br /> </td> 
  </tr> 
  <tr> 
   <td> Reaktionsrate (mobileAppReactivityRate)<br /> </td> 
   <td> Reaktionsrate der letzten Sendungen; abhängig vom Mobile-App-Kanal-Add-on<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Budgetberichte {#budget-reports}

Die nativen Berichte von Adobe Campaign werden in der folgenden Tabelle aufgelistet.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Titel und interner Name</strong><br /> </td> 
   <td> <strong>Beschreibung</strong><br /> </td> 
   <td> <strong>Schema</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Programmen zugeordnete Kosten (budgetProgramCost)<br /> </td> 
   <td> Aufschlüsselung der Programmkosten.<br /> </td> 
   <td> nms:program<br /> </td> 
  </tr> 
  <tr> 
   <td> Budget-Entwicklung (budgetEvolution)<br /> </td> 
   <td> Kostenentwicklung nach Verbindlichkeitsniveau<br /> </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
  <tr> 
   <td> Kumulierte Entwicklung des Budgets (budgetCumulativeEvolution)<br /> </td> 
   <td> Entwicklung der kumulierten Haushaltskosten, aufgeschlüsselt nach Mittelbindungen. </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
  <tr> 
   <td> Kostenzeilenanalyse (budgetExplorerBudget)<br /> </td> 
   <td> Deskriptive Kostenzeilenanalyse<br /> </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
  <tr> 
   <td> Kostenzeilenanalyse (budgetExplorer)<br /> </td> 
   <td> Deskriptive Kostenzeilenanalyse<br /> </td> 
   <td> nms:costLine<br /> </td> 
  </tr> 
  <tr> 
   <td> Kostenzeilenanalyse (budgetExplorerPlan)<br /> </td> 
   <td> Deskriptive Kostenzeilenanalyse<br /> </td> 
   <td> nms:plan<br /> </td> 
  </tr> 
  <tr> 
   <td> Kostenzeilenanalyse (budgetExplorerProgram)<br /> </td> 
   <td> Deskriptive Kostenzeilenanalyse<br /> </td> 
   <td> nms:program<br /> </td> 
  </tr> 
  <tr> 
   <td> Budget-Zusammenfassung (budget)<br /> </td> 
   <td> Sofortübersicht der wichtigsten Kosten, Ausgabenkategorien und Budgets<br /> </td> 
   <td> nms:budget<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Simulationsberichte {#reports-on-simulations}

Berichte zu Simulationen beziehen sich auf die Daten in der Tabelle **nms:simulation**.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Titel und interner Name</strong><br /> </td> 
   <td> <strong>Beschreibung</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Detail der Simulationsausschlüsse (dlvSimuLossesDetail)<br /> </td> 
   <td> Detaillierte Tabelle aller Ausschlussgründe<br /> </td> 
  </tr> 
  <tr> 
   <td> Angebotsaufschlüsselung nach Rang (offerSimulationRanking)<br /> </td> 
   <td> Aufschlüsselung der simulierten Angebote nach Rang<br /> </td> 
  </tr> 
  <tr> 
   <td> Simulationszusammenfassung (dlvSimuLossesSummary)<br /> </td> 
   <td> Zusammenfassung Simulationsgesamtzahl und -ausschlüsse<br /> </td> 
  </tr> 
  <tr> 
   <td> Überschneidungsstatistiken (dlvSimuOverlapping)<br /> </td> 
   <td> Versandzielgruppenüberschneidungen<br /> </td> 
  </tr> 
  <tr> 
   <td> Zusammenfassung der simulationsbedingten Ausschlüsse (dlvSimuLossesSimu)<br /> </td> 
   <td> Tabelle der simulationsbedingten Ausschlüsse<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Berichte über Web-Anwendungen {#reports-on-web-applications}

Berichte zu Web-Anwendungen beziehen sich auf die Daten in der Tabelle **nms:WebApp**.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Titel und interner Name</strong><br /> </td> 
   <td> <strong>Beschreibung</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Dokumentation (surveyDictionary)<br /> </td> 
   <td> Beschreibung der Umfragestruktur; abhängig vom Survey-Manager-Add-on<br /> </td> 
  </tr> 
  <tr> 
   <td> Allgemein (surveyProperties)<br /> </td> 
   <td> Eigenschaften der Umfrage<br /> </td> 
  </tr> 
  <tr> 
   <td> Aufschlüsselung der Antworten (surveyDistribution)<br /> </td> 
   <td> Aufschlüsselung der Umfrageantworten<br /> </td> 
  </tr> 
 </tbody> 
</table>

## Andere Standardberichte {#other-ootb-reports}

Die folgenden Berichte sind ebenfalls integriert. Weitere Informationen erhalten Sie im Handbuch der zugehörigen Anwendung.

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Titel und interner Name</strong><br /> </td> 
   <td> <strong>Beschreibung</strong><br /> </td> 
   <td> <strong>Schema</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Angebotsanalyse (offerAnalysis)<br /> </td> 
   <td> Angebotsanalyse nach Datum und Kanal; abhängig vom Interaction-Add-on<br /> </td> 
   <td> nms:offer<br /> </td> 
  </tr> 
  <tr> 
   <td> Remarketing-Effizienz (remarketingEffect)<br /> </td> 
   <td> Messung der Remarketing-Effizienz<br /> </td> 
   <td> nms:webEvent<br /> </td> 
  </tr> 
  <tr> 
   <td> Verlauf der Akquise aus sozialen Netzwerken (socialVisitorStatistics)<br /> </td> 
   <td> Verlauf der Akquise aus X (ehemals Twitter) und Facebook, abhängig vom Social-Media-Marketing-Add-on.<br /> </td> 
   <td> nms:visitor<br /> </td> 
  </tr> 
  <tr> 
   <td> Verfolgung kürzlicher Vorschläge (recentPropositions)<br /> </td> 
   <td> Echtzeitverfolgung der Vorschläge<br /> </td> 
   <td> nms:propositionRcp<br /> </td> 
  </tr> 
 </tbody> 
</table>
