---
product: campaign
title: Konfigurieren der Druckregeln
description: Erfahren Sie, wie Sie Druckregeln konfigurieren
feature: Fatigue Management, Typology Rules
version: Campaign v8, Campaign Classic v7
exl-id: d234db0e-936a-48db-b697-11c6b40bc3ab
TQID: 'https://experienceleague.adobe.com/HBf2YMR-DobvQCsVSJC-cCSpwL8IbBH9cAbOPS9V5zk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
subfeature_v2:
  - id: 3367e176-3f60-522b-8bf4-33c305430239
    internal-label: Fatigue Management
  - id: e5fb657f-3c0a-4fcc-9980-3589a23ab4de
    internal-label: Typology rules
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '3787'
ht-degree: 86%
---
# Druckregeln{#pressure-rules}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Druckregel erstellen, Schwellenwerte und Gewichtungen definieren und den Zeitraum so festlegen, dass Sie eine Überforderung der Population in der Datenbank, auch als Marketing-Müdigkeit bezeichnet, vermeiden können.

>[!ENDSHADEBOX]

Durch die Implementierung des Werbedruck-Managements können Sie eine Überfrachtung der Datenbankpopulation vermeiden, die zur sogenannten Marketing-Müdigkeit führen würde. Zu diesem Zweck können Sie eine maximale Anzahl von Nachrichten pro Empfängerin bzw. Empfänger definieren. Außerdem können Sie zwischen Kampagnen Schlichtungsregeln implementieren, um die beste Nachricht an die ausgewählte Zielgruppe zu senden.

**Druckregeln** können beispielsweise dazu beitragen, der Marketing-Ermüdung entgegenzusteuern, indem die Zahl der an eine Zielpopulation versendeten Newsletter auf zwei begrenzt wird; unter den zur Auswahl stehenden Nachrichten diejenigen ausgewählt werden, die den Interessen der Abonnentengruppe bestmöglich entsprechen; keine Angebote per SMS an einen unzufriedenen Kunden gesendet werden etc.

Die Kampagnen werden entsprechend der festgelegten Schwellen und des jeweiligen Gewichts jeder Nachricht ausgewählt.

* Ein Schwellenwert ist die höchste Anzahl von Sendungen, die für eine bestimmte Empfängerin oder einen bestimmten Empfänger innerhalb eines bestimmten Zeitraums zulässig ist. Er kann entweder fest oder variabel sein. Er wird in den Einstellungen der Typologieregel festgelegt oder berechnet. [Weitere Informationen](#maximum-number-of-messages).
* Die Versandgewichtung ermöglicht die Identifizierung von Sendungen mit der höchsten Priorität im Rahmen der Druckverwaltung. Nachrichten mit der höchsten Gewichtung haben Priorität. [Weitere Informationen](#message-weight).

Die Schlichtung besteht darin, sicherzustellen, dass geplante Kampagnen mit einer höheren Gewichtung als laufende Kampagnen kein übermäßiges Werben eines Profils auslösen: Ist dies der Fall, wird das Profil von der Versandaktion ausgeschlossen.

Die Schlichtungskriterien (Nachrichtengewichtung und/oder Schwelle der Nachrichtenanzahl) können nach zwei Informationstypen variieren:

* den Präferenzen der Empfänger, die deklarativen Informationen entsprechen: Newsletter-Abonnements, Empfängerstatus (Kunde oder potenzieller Kunde);
* dem Verhalten der Empfänger: Einkäufe, besuchte Links usw.

Die Schlichtungsregel zur Bestimmung der geeigneten Nachrichten wird in der Analyseetappe angewandt. Die Nachricht wird für jede Empfängerin und jeden Empfänger und den betroffenen Zeitraum versandt, wenn folgende Formel wahr ist: **(Anzahl gesendeter Nachrichten) + (Anzahl der Nachrichten mit einer größeren Gewichtung) &lt; Schwelle**

Andernfalls ist die Empfängerin bzw. der Empfänger **[!UICONTROL Ausgeschlossen nach Schlichtung]**. [Weitere Informationen](#exclusion-after-arbitration).

## Erstellen einer Druckregel {#create-a-pressure-rule}

Um eine Schlichtung zwischen Adobe Campaign-Kampagnen einzurichten, müssen zunächst Kampagnentypologien erstellt und die damit verbundenen Typologieregeln definiert werden.**&#x200B;**

>[!NOTE]
>
>Damit eine Druckregel korrekt angewendet werden kann, muss die Zielgruppendimension der Regel mit der Zielgruppendimension des Versand-Mappings übereinstimmen.

Um eine Typologieregel vom Typ **[!UICONTROL Druck]** zu erstellen und zu konfigurieren, durchlaufen Sie folgende Etappen:

1. Klicken Sie in der Liste der Kampagnentypologieregeln auf das Symbol **[!UICONTROL Neu]** oberhalb der Liste.

   ![Liste der Typologieregeln im Administrationsordner mit hervorgehobenem Symbol „Neu“ oberhalb der Liste.](assets/campaign_opt_create_a_rule_01.png)

1. Wählen Sie auf der Registerkarte **[!UICONTROL Allgemein]** der neuen Regel den Regeltyp **Druck** aus und geben Sie einen Namen sowie eine Beschreibung ein.

   ![Neue Typologieregel, Registerkarte „Allgemein“, mit ausgewähltem Druck in der Liste „Regeltyp“.](assets/campaign_opt_create_a_rule_02.png)

1. Sie können die Ausführungsreihenfolge nach Bedarf ändern. Wenn mehrere Typologieregeln in Form eines Sets von **[!UICONTROL Typologien]** angewendet werden, werden die Regeln mit der niedrigeren Reihenfolge zuerst angewendet. [Weitere Informationen](apply-rules.md#execution-order).
1. Definieren Sie im Bereich **[!UICONTROL Berechnungsparameter]** eine Frequenz, wenn Sie die Zielgruppenbestimmung über die nächste tägliche Neuschlichtung hinaus speichern möchten. [Weitere Informationen](apply-rules.md#adjust-calculation-frequency).
1. Gehen Sie in den Tab **[!UICONTROL Druck]** und wählen Sie den Zeitraum im Kalender aus, während dessen die Regel angewandt werden soll.

   ![Registerkarte „Druck“ mit dem Abschnitt „Gleitender Zeitraum“ und der Liste „Periodentyp“, die die Gruppierungsoptionen anzeigt.](assets/campaign_opt_create_a_rule_03.png)

   Die Regel wird auf Sendungen angewandt, deren Kontaktdatum im betroffenen Zeitraum liegt.

   >[!NOTE]
   >
   >Im Kontext einer [Enterprise-Bereitstellung (FFDA)](../../v8/architecture/enterprise-deployment.md) von Campaign werden geplante Sendungen nicht berücksichtigt.

1. Geben Sie den Berechnungsmodus der maximalen Nachrichtenanzahl an.

   Die Schwelle stellt die maximale Anzahl der Nachrichten dar, die an einen Empfänger im betreffenden Zeitraum geschickt werden können.

   Die Schwelle ist standardmäßig konstant. Die von der Regel erlaubte maximale Nachrichtenanzahl muss festgelegt werden.

   ![Registerkarte „Druck“ mit einem auf „Konstant“ gesetzten Schwellenwert und einer Menge von 4.](assets/campaign_opt_create_a_rule_03b.png)

   Um eine variable Schwelle anzugeben, wählen Sie den Wert **[!UICONTROL Empfängerabhängig]** im Feld **[!UICONTROL Schwellentyp]** und öffnen Sie den Ausdruckseditor über das rechts vom Feld gelegene Symbol.

   ![Liste des Schwellenwerttyps, die „Konstante“ anzeigt und vom Empfänger abhängt.](assets/campaign_opt_create_a_rule_04.png)

   Weitere Informationen hierzu finden Sie unter [Maximale Nachrichtenanzahl](#maximum-number-of-messages).

1. Geben Sie den Berechnungsmodus der Versandgewichtung an.

   Jeder Versand verfügt über eine Gewichtung, d. h. einen Wert, der die Prioritätsstufe angibt. Dies ermöglicht eine Schlichtung zwischen Kampagnen. Die Gewichtung wird anhand der Formel berechnet, die in der Typologieregel und/oder in ihren Eigenschaften definiert ist. [Weitere Informationen](#message-weight).

1. Standardmäßig werden bei der Schwellenberechnung alle Nachrichten berücksichtigt. Auf der Registerkarte **[!UICONTROL Einschränkung]** können Sie die von der Typologieregel betroffenen Nachrichten filtern:

   * Im oberen Bereich können die betroffenen Empfänger begrenzt werden.
   * Im unteren Bereich dieses Tabs können die zu zählenden Nachrichten gefiltert werden.

     Im folgenden Beispiel werden nur die im Ordner **NewContacts** gespeicherten Empfänger berücksichtigt und nur Sendungen, die mit **Newsletter** beginnen, sind betroffen.

   ![Der Abschnitt Zu zählende Nachrichten enthält eine Ordnerabfrage für NewRecipients und eine Versandabfrage für Kennzeichnungen, die mit Newsletter beginnen.](assets/campaign_opt_create_a_rule_05.png)

1. In der Registerkarte **[!UICONTROL Typologien]** können die Kampagnentypologien eingesehen werden, die diese Typologieregel anwenden. Zudem kann die Regel an dieser Stelle mit einer oder mehreren existierenden Typologien verknüpft werden. [Weitere Informationen](campaign-typologies.md#apply-typologies).

## Definieren von Schwellenwerten und Gewichtungen {#define-thresholds-and-weights}

### Maximale Nachrichtenanzahl {#maximum-number-of-messages}

In jeder Druckregel wird eine Schwelle definiert, also eine maximale Nachrichtenanzahl, die in einem gewissen Zeitraum an ein Profil gesendet werden kann. Sobald diese Schwelle erreicht ist, können keine Sendungen mehr durchgeführt werden, bis der Zeitraum abgelaufen ist. Durch dieses Verfahren kann eine Empfängerin bzw. ein Empfänger automatisch aus einem Versand ausgeschlossen werden, wenn eine Nachricht die festgelegte Schwelle übersteigt. Dadurch wird verhindert, dass ein Profil zu oft angesprochen wird.

Schwellenwerte können entweder konstant sein oder durch eine Formel mit Variablen berechnet werden. Das bedeutet, dass unterschiedliche Profile in einem bestimmten Zeitraum unterschiedliche Schwellen aufweisen können oder Schwellen sogar innerhalb desselben Profils variieren können.

![Bereich „Maximale Nachrichtenanzahl“ der Registerkarte „Druck“, hervorgehoben, mit einem konstanten Schwellenwert von 1.](assets/campaign_opt_create_a_rule_threshold.png)

>[!CAUTION]
>
>Eine Schwelle von **0** verhindert jeglichen Versand an die Zielpopulation während des betroffenen Zeitraums.

**Beispiel:**

Sie können die Anzahl der genehmigten Nachrichten entsprechend dem Segment indexieren, zu dem die Empfängerin oder der Empfänger gehört. Dies bedeutet, dass eine Person, die zum Segment „Web“ gehört, mehr Nachrichten erhalten kann als andere Personen. Mit einer Formel vom Typ **[!UICONTROL Iif (@origin=&#39;Web&#39;, 5, 3)]** wäre etwa der Versand von 5 Nachrichten an diese Empfangenden zulässig, für die Empfangende aus anderen Segmenten dagegen nur 3. Die Konfiguration ist wie folgt:

![Schwellenwerttyp Hängt vom Empfänger mit der Formel Iif(Herkunft gleich &#39;Web&#39;, 5, 3) ab.](assets/campaign_opt_pressure_sample.png)

Um den Schwellenwert festzulegen, können Sie eine Dimension verwenden, die mit der Zielgruppendimension verknüpft ist: So können Sie beispielsweise Nachrichten einbeziehen, die an die in der [Besuchertabelle](../../v8/audiences/target-mappings.md) gespeicherten Empfängerprofile gesendet werden. Oder Sie können verhindern, dass mehr als eine Nachricht pro Woche an ein und denselben Haushalt (der sich auf mehrere E-Mail-Adressen beziehen kann) gesendet wird, der durch eine mit den Empfängern verknüpfte Dimension identifiziert wird.

Wählen Sie hierfür die Option **[!UICONTROL Nachrichten einer verknüpften Dimension zählen]**. Wählen Sie danach den Besucher oder die Kontakttabelle aus.

### Nachrichtengewichtung {#message-weight}

Jeder Versand verfügt über eine Gewichtung, die die jeweilige Priorität darstellt. Standardmäßig ist die Versandgewichtung auf den Wert 5 festgelegt. Mit Druckregeln können Sie die Gewichtung der Sendungen festlegen, auf die sie angewendet werden.

Die Gewichtung kann konstant sein oder mithilfe einer Formel empfängerabhängig berechnet werden. Beispielsweise kann die Gewichtung eines Versands den Interessen einer Empfängerin bzw. eines Empfängers entsprechend bestimmt werden.

>[!CAUTION]
>
>Die in einer Regel festgelegte Gewichtung kann für jeden einzelnen Versand über den Tab **[!UICONTROL Eigenschaften]** des jeweiligen Versands überschrieben werden. Klicken Sie auf den **[!UICONTROL Typologie]**-Tab, um die Kampagnentypologie auszuwählen und bei Bedarf die anzuwendende Gewichtung anzugeben.\
>Eine in einer Typologieregel A festgelegte Gewichtung wird jedoch nicht in den Berechnungen einer Typologieregel B berücksichtigt: Die Gewichtung betrifft jeweils nur die Sendungen, die die Regel A anwenden.

**Beispiel:**

Im folgenden Beispiel wird die Gewichtung von Musik-Newslettern abhängig von der Tendenzbewertung der Empfangenden diesbezüglich berechnet. Gehen Sie dazu wie folgt vor:

1. Erstellen Sie ein neues Feld, um die für die Neigung der Empfangenden ermittelten Werte festzuhalten. Dieses Feld, hier **@Music**, kann mit Antworten auf Online-Erhebungen und -Umfragen, erfassten Trackingdaten etc. angereichert werden.
1. Erstellen Sie eine Typologieregel, um die Nachrichtengewichtung auf diesem Feld basierend zu berechnen.

   ![Select hat ein Ausdrucksdialogfeld aus der Gewichtungsformel geöffnet, wobei das Feld „Musik“ in den verfügbaren Feldern ausgewählt wurde.](assets/campaign_opt_pressure_weight_sample.png)

1. Wenden Sie diese Regel auf Nachrichten wie Newsletter, Sonderangebote etc. an. Die Gewichtung dieser Sendungen, also ihre Priorität, hängt folglich von den Neigungswerten des einzelnen Empfängers ab.

## Festlegen des Zeitraums {#setting-the-period}

Die Druckregeln werden für bewegliche Zeiträume von **n** Tagen bestimmt.

Der Zeitraum wird auf der Registerkarte **[!UICONTROL Druck]** der Regel konfiguriert. Sie können die Anzahl der Tage und bei Bedarf den anzuwendenden Gruppierungstyp auswählen (nach Kalendertag, -woche; -monat etc.).

Der Gruppierungstyp ermöglicht die Erweiterung des Werts im Feld **[!UICONTROL Betroffener Zeitraum]** auf den ganzen Tag, die Kalenderwoche, den Kalendermonat oder das Kalenderjahr des jeweiligen Zeitraums.

Beispiel: Eine Druckregel, die eine Schwelle von 2 Nachrichten pro Woche und eine Gruppierung nach Kalendermonaten berechnet, verhindert den Versand von mehr als zwei Sendungen in derselben Woche UND im selben Kalendermonat für den gesamten betroffenen Zeitraum. Achtung: Wenn der Zeitraum in zwei Monate hineinreicht, berücksichtigt die Schwellenberechnung alle Sendungen beider Kalendermonate. Dadurch könnten alle neuen Sendungen während des zweiten Monats verhindert werden.

>[!CAUTION]
>
>Bei der Berechnung des Schwellenwerts werden nur bereits durchgeführte Sendungen berücksichtigt.

Um die berücksichtigten Sendungen auf einen Zeitraum von 2 Wochen zu beschränken, geben Sie **15d** in das Feld **[!UICONTROL Betroffener Zeitraum]** ein. Dadurch werden Sendungen, die bis zu 15 Tage vor dem Datum des Versands gesendet wurden, auf den die Regel angewendet wird, bei der Berechnung berücksichtigt.

Das Startdatum des Zeitraums hängt von der Konfiguration der Datenbank ab.

Wenn Sie beispielsweise eine 15-Tage-Druckregel ohne Gruppierung auf einen Versand vom 12.11. anwenden, werden Sendungen zwischen dem 27.11. und dem 12.12. berücksichtigt. Berücksichtigt die Druckregel die Sendungen im Planungskalender, werden alle geplanten Sendungen zwischen 27.11. und 27.12. berücksichtigt. Wenn Sie schließlich in der Regel eine Gruppierung nach Kalendermonat festlegen, werden bei der Schwellenberechnung alle Sendungen der Monate November und Dezember einbezogen (vom 1.11. bis zum 31.12.).


**Häufiger Fall**

Um nur Sendungen der laufenden und keine der vorhergehenden Kalenderwoche in der Schwellenberechnung zu berücksichtigen, tragen Sie &#39;0&#39; in das Feld **[!UICONTROL Betroffener Zeitraum]** ein und wählen Sie den **[!UICONTROL Gruppierungstypen]** &#39;nach Kalenderwoche&#39;.

Wenn ein Zeitraum größer als 0 ist (z. B. 1), kann der Berechnungsschwellenwert die Sendungen des Vortages berücksichtigen. Wenn der vorhergehende Tag zugleich der vorhergehenden Woche angehört und es sich beim gewählten Gruppierungstypen um „nach Kalenderwoche“ handelt, wird bei der Schwellenberechnung die gesamte vorhergehende Woche berücksichtigt.

**Beispiel:**

In diesem Beispiel wird eine Druckregel erstellt, die die Kundenansprache auf drei Nachrichten über einen Zeitraum von 15 Tagen hinweg begrenzt, mit einer Gruppierung nach Kalendermonat.

![Registerkarte „Druck“ mit einem Zeitraum von 15 Tagen, einer Gruppierung nach Kalendermonat und einem konstanten Schwellenwert von 3 Nachrichten.](assets/campaign_opt_pressure_period_sample_1a.png)

Nehmen wir an, es sind sechs Newsletter gleicher Gewichtung für die Daten 30.4., 3.5., 8.5., 12.5., 22.5. und 30.5. geplant.

![Zwei Kalender für November 2016; der zweite zeigt das 3., 8., 12., 22. und 30. Lieferdatum.](assets/campaign_opt_pressure_period_sample_0.png)

Die für den 12. und 30.5. geplanten Sendungen werden nicht verschickt: Die Sendung vom 12.5. würde die erlaubte Schwelle von drei Nachrichten in 15 Tagen überschreiten und die Sendung vom 30. würde die Schwelle der pro Monat erlaubten Nachrichten überschreiten.

![Versandliste mit den Status „Ausstehend“, „Fehlgeschlagen“ und „In Bearbeitung“ sowie mit der Anzahl der Zielgruppen und zu versendenden Nachrichten.](assets/campaign_opt_pressure_period_sample_1.png)

Alle Empfänger dieser Sendungen werden durch die Schlichtung während der Analysephase ausgeschlossen:

![Ausschlusslogs eines Versands, in dem Empfänger nach Schlichtung mit dem Grund ausgeschlossen werden.](assets/campaign_opt_pressure_period_sample_2.png)

Gruppiert man für die gleiche Regel die Sendungen pro Quartal, werden die Empfänger des **5. Newsletters** ebenfalls ausgeschlossen und der Newsletter wird nicht versendet.

Wenn keine Gruppierung ausgewählt wird, wird nur der **4. Newsletter** nicht versendet, da er in den gleichen zwei Wochen geplant ist wie die ersten drei.

>[!NOTE]
>
>Bei Änderung der Definition einer Typologieregel können Sie eine **Simulation** erstellen, um ihren Einfluss auf die Sendungen, bei denen sie angewendet wird, zu kontrollieren, und die Auswirkungen der Sendungen untereinander zu beobachten. [Weitere Informationen](campaign-simulations.md).

## Ausschließen nach Schlichtung {#exclusion-after-arbitration}

Die Schlichtung wird jede Nacht durch den technischen Workflow **[!UICONTROL Planungen]** und den Workflow **[!UICONTROL Kampagnenaufträge]** erneut durchgeführt.

Der Workflow **[!UICONTROL Planungen]** berechnet die Daten über die (seit dem Startdatum bis zum jetzigen Zeitpunkt) verstrichene Zeitspanne, die zur Anwendung der Typologieregeln während der Analyse notwendig sind. Außerdem werden die Ausschlusszähler für die Schlichtung jede Nacht neu berechnet.

Adobe Campaign stellt so für jeden Empfänger sicher, dass die Anzahl der zu sendenden Nachrichten die Schwelle nicht überschreitet, unter Berücksichtigung der Anzahl der bereits im betroffenen Zeitraum gesendeten Nachrichten. Diese Informationen sind nur **Indikatoren**, da die Berechnungen zum Zeitpunkt des Versands aktualisiert werden.

Bei Überschreiten der Schwelle werden die in der Kampagnentypologie bestimmten Schlichtungsregeln angewandt und die Empfänger werden durch die Schlichtung von Kampagnen mit geringerer Gewichtung ausgeschlossen.

![Versandzusammenfassung mit 12 Zielgruppen- und 9 Versandlogs sowie Ausschlusslogs, die nach der Schlichtung ausgeschlossen werden.](assets/campaign_opt_pressure_exclusion.png)

>[!NOTE]
>
>Wenn mehrere Sendungen die gleiche Gewichtung aufweisen, wird die zeitlich nächstgelegene Kampagne geschickt.

## Anwendungsbeispiele für Druckregeln {#use-cases-on-pressure-rules}

### Anpassen des Schwellenwerts auf Basis von Kriterien {#adapt-the-threshold-based-on-criterion}

Das vorliegende Beispiel zeigt eine Typologieregel, die die Anzahl der wöchentlich gesendeten Nachrichten an Kunden auf vier und an Interessenten auf zwei begrenzt.

Zur Identifikation von Kunden und Interessenten wird das Feld **[!UICONTROL Status]** verwendet, das den Wert 0 für Interessenten und den Wert 1 für bereits bestehende Kunden enthält.

Befolgen Sie die nachstehenden Schritte, um die Regel zu konfigurieren:

1. Erstellen Sie eine neue Typologieregel vom Typ **Druck**.
1. Gehen Sie in den Tab **[!UICONTROL Druck]**, um im Abschnitt **[!UICONTROL Maximale Nachrichtenanzahl]** die Formel zur empfängerabhängigen Schwellenberechnung zu definieren. Wählen Sie daher in der Dropdown-Liste **[!UICONTROL Schwellentyp]** die Option **[!UICONTROL Empfängerabhängig]** aus und klicken Sie anschließend auf das Symbol **[!UICONTROL Ausdruck bearbeiten]**, das sich rechts vom Feld **[!UICONTROL Formel]** befindet.

   Klicken Sie auf die Schaltfläche **[!UICONTROL Erweiterte Auswahl]**, um die Formel zu erstellen.

   ![Select Ein Ausdrucksdialogfeld wurde über das Formelfeld geöffnet, wobei das Statusfeld ausgewählt war.](assets/campaign_opt_pressure_sample_1_1.png)

1. Wählen Sie die Option **[!UICONTROL Formel von einem Ausdruck ausgehend erstellen]** aus und klicken Sie auf **[!UICONTROL Weiter]**.

   Schritt vom Typ ![Formel mit ausgewählter Option Formel mit Ausdruck bearbeiten.](assets/campaign_opt_pressure_sample_1_2.png)

1. Wählen Sie in der Funktionsliste im Knoten **[!UICONTROL Sonstige]** mit einem Doppelklick die Funktion **Iif** aus.

   Wählen Sie anschließend den **Status** des Empfängers im Abschnitt **[!UICONTROL Verfügbare Felder]** aus.

   ![Bearbeiten Sie das Ausdrucksdialogfeld mit der Iif-Funktion aus „Sonstige“ und das Feld „Status“ in der Formel.](assets/campaign_opt_pressure_sample_1_3.png)

   Geben Sie die folgende Formel ein: **Iif(@status=0,2,4)**

   ![Ausdrucksdialogfeld mit der abgeschlossenen Formel Iif(@status=0,2,4) bearbeiten.](assets/campaign_opt_pressure_sample_1_4.png)

   Diese Formel ordnet einem Status gleich 0 den Wert 2 und jedem anderen Status den Wert 4 zu.

   Klicken Sie auf die Schaltfläche **[!UICONTROL Beenden]**, um die Formel zu bestätigen.

1. Geben Sie den Anwendungszeitraum der Regel an, hier 7 Tage.

   ![Registerkarte „Druck“ mit der Liste „Periodentyp“ und einer Formel, die vom Empfängerstatus abhängt.](assets/campaign_opt_pressure_sample_1_5.png)

1. Speichern Sie die Regel, um ihre Erstellung zu bestätigen.

Verknüpfen Sie nun die eben erstellte Regel mit einer Typologie, um sie bei Sendungen anwenden zu können. Gehen Sie dazu wie folgt vor:

1. Erstellen Sie eine Kampagnentypologie.
1. Klicken Sie im Tab **[!UICONTROL Regeln]** auf die Schaltfläche **[!UICONTROL Hinzufügen]** und wählen Sie die zuvor erstellte Regel aus.

   Registerkarte ![Regeln einer neuen Typologie mit dem Dialogfeld Regeln hinzufügen , in dem die auszuwählenden Typologieregeln aufgelistet sind.](assets/campaign_opt_pressure_sample_1_6.png)

1. Speichern Sie die Typologie, um sie der Liste der bereits vorhandenen Typologien hinzuzufügen.

Um diese Typologie in Ihren Sendungen verwenden zu können, wählen Sie sie wie nachfolgend beschrieben im Tab **[!UICONTROL Typologie]** der jeweiligen Versandeigenschaften aus:

![Versandeigenschaften, Registerkarte „Typologie“, auf der die Drucktypologie „Kunden/Interessenten“ in der Typologieliste ausgewählt ist.](assets/campaign_opt_pressure_sample_1_7.png)

>[!NOTE]
>
>Die Typologie kann auf Ebene der Versandvorlage festgelegt werden, um sie automatisch auf alle mit der jeweiligen Vorlage erstellten Sendungen anzuwenden.

Bei der Versandanalyse werden Empfangende ausgeschlossen, wenn sie bereits eine bestimmte Anzahl an Sendungen erhalten haben. Um diese Informationen anzuzeigen, haben Sie folgende Möglichkeiten:

* das Ergebnis der Analyse ansehen:

  ![Fenster zur Versandanalyse mit Hervorhebung des abgeschlossenen Vorbereitungsprotokolls und der Regel zum Ausschließen von Adressen.](assets/campaign_opt_pressure_sample_1_8.png)

* den Versand öffnen und auf den Tab **[!UICONTROL Sendungen]** sowie den Untertab **[!UICONTROL Ausschlüsse]** klicken:

  ![Registerkarte „Versand“, Unterregisterkarte „Ausschlüsse“, auf der die Ausschlusslogs nach der Schlichtung ausgeschlossen werden.](assets/campaign_opt_pressure_sample_1_9.png)

* auf den Tab **[!UICONTROL Verfolgung]** und anschließend den Untertab **[!UICONTROL Ausschlussgründe]** klicken, um die Anzahl der Ausschlüsse und die angewandten Typologieregeln anzeigen zu lassen:

  ![Registerkarte „Audit“, Unterregisterkarte „Ausschlussgründe“, mit dem Volumen der Ausschlüsse pro Typologieregel.](assets/campaign_opt_pressure_sample_1_10.png)

### Berechnen der Versandgewichtung basierend auf dem Empfängerverhalten {#calculate-the-delivery-weight-based-on-behavior}

Je nach Empfängerverhalten können Druckregeln definiert werden. So kann die Versandgewichtung an Kriterien angepasst werden, die je nach Empfängerin bzw. Empfänger variieren. Der Versand einer bestimmten Nachricht kann beispielsweise bevorzugt werden, je nachdem, ob eine Person Ihre Seite besucht, in eine bestimmte Rubrik des letzten Newsletters geklickt oder einen Informationsdienst abonniert hat oder nicht. Auch Antworten auf Umfragen oder Online-Spiele etc. können berücksichtigt werden.

Im folgenden Beispiel möchten wir einen Versand mit der Gewichtung 5 erstellen. Dieser Gewichtung werden Neigungswerte entsprechend dem Empfängerverhalten hinzugefügt: Eine Person, die bereits eine Bestellung auf der Website aufgegeben hat, erhält einen Neigungswert von 5, während einer Person, die noch nie online bestellt hat, ein Neigungswert von 4 zugeordnet wird.

Um diesen Konfigurationstyp durchzuführen, müssen Sie eine Formel verwenden, in der die Nachrichtengewichtung definiert wird. Informationen zu Tendenzbewertungen und Umfrageantworten müssen im Datenmodell verfügbar sein. Im vorliegenden Beispiel wurde das Feld **Neigungen** hinzugefügt.

Befolgen Sie zur Konfiguration die nachstehenden Etappen:

1. Erstellen Sie eine neue Typologieregel vom Typ **Druck**.
1. Bearbeiten Sie die Registerkarte **[!UICONTROL Druck]**. Wir wollen eine empfängerabhängige Formel zur Schwellenwertberechnung erstellen, die auf jeder einzelnen Empfängerin bzw. jedem einzelnen Empfänger basiert: Klicken Sie auf das Symbol **[!UICONTROL Ausdruck bearbeiten]** rechts vom Feld **[!UICONTROL Gewichtungsformel]**.

   ![Registerkarte „Druck“ mit hervorgehobenem Symbol „Ausdruck bearbeiten“ neben dem Feld der Gewichtungsformel.](assets/campaign_opt_pressure_sample_2_1.png)

1. Im oberen Abschnitt des Ausdruckeditors wird standardmäßig der Wert **5** angegeben. Dieser Gewichtung soll nun der empfängerabhängige Neigungswert hinzugefügt werden. Positionieren Sie dafür den Zeiger der Maus rechts von der Ziffer 5, geben Sie das Zeichen **+** ein und wählen Sie das Feld **Neigungen** aus.

   ![Bearbeiten Sie das Dialogfeld „Ausdruck“ mit der Gewichtungsformel 5+@Affinity und dem ausgewählten Affinitätsfeld.](assets/campaign_opt_pressure_sample_2_2.png)

1. Fügen Sie dann einen höheren Wert für Empfängerinnen und Empfänger hinzu, die bereits einen Kauf getätigt haben. Für diese muss die Versandgewichtung um 5, für die anderen nur um 4 erhöht werden.

   ![Bearbeiten Sie das Dialogfeld „Ausdruck“ mit einer Gewichtungsformel, die ein Feld und eine Iif-Bedingung für Interesse hinzufügt.](assets/campaign_opt_pressure_sample_2_3.png)

1. Klicken Sie auf die Schaltfläche **[!UICONTROL Beenden]** und speichern Sie die Regel.
1. Fügen Sie die erstellte Regel einer Kampagnentypologie hinzu und verweisen Sie in einem Versand auf die jeweilige Typologie, um ihre Funktionsweise zu überprüfen.

### Senden der Nachrichten mit der höchsten Gewichtung {#send-only-the-highest-weighted-messages}

Angenommen, Sie möchten an jeden Ihrer Empfänger pro Woche höchstens zwei Nachrichten senden, wobei pro Tag höchstens zwei Nachrichten verschickt werden sollen. Außerdem sollen nur höher gewichtete Nachrichten gesendet werden.

Zu diesem Zweck müssen Sie für denselben Empfänger mehrere Sendungen mit unterschiedlichen Gewichtungen festlegen und eine Druckregel definieren, um Sendungen mit niedrigerer Gewichtung auszuschließen.

Konfigurieren Sie zuerst die Druckregel.

1. Erstellen Sie eine Druckregel. [Weitere Informationen](#create-a-pressure-rule).
1. Wählen Sie im Tab **[!UICONTROL Allgemein]** die Option **[!UICONTROL Zu Beginn der Personalisierung Regel erneut anwenden]** aus.

   ![Registerkarte „Allgemein“ einer Druckregel, auf der die Option Regel zu Beginn der Personalisierung erneut anwenden ausgewählt ist.](assets/campaign_opt_pressure_example_5.png)

   Diese Option überschreibt den im Feld **[!UICONTROL Frequenz]** definierten Wert und wendet die Regel während der Personalisierung automatisch an. [Weitere Informationen](apply-rules.md#adjust-calculation-frequency).

1. Wählen Sie im Tab **[!UICONTROL Druck]** die Option **[!UICONTROL 7T]** als **[!UICONTROL Betroffener Zeitraum]** und **[!UICONTROL Nach Kalendertag]** als **[!UICONTROL Gruppierungstyp]** aus.
1. Verknüpfen Sie diese Regel im Tab **[!UICONTROL Typologien]** mit einer Kampagnen-Typologie.
1. Speichern Sie Ihre Änderungen.

Erstellen und konfigurieren Sie jetzt einen Workflow für jeden Versand, auf den die Druckregel angewendet werden soll.

1. Kampagne erstellen. [Weitere Informationen](../campaigns/marketing-campaign-create.md#create-a-campaign).
1. Fügen Sie auf der Registerkarte **[!UICONTROL Zielgruppenbestimmungen und Workflows]** Ihrer Kampagne eine **Abfrage-** Aktivität zu Ihrem Workflow hinzu. Weiterführende Informationen zur Verwendung dieser Aktivität finden Sie in [diesem Abschnitt](../workflow/query.md).
1. Fügen Sie zum Workflow die Aktivität **[!UICONTROL E-Mail-Versand]** hinzu und öffnen Sie ihn. Weiterführende Informationen zur Verwendung dieser Aktivität finden Sie in [diesem Abschnitt](../workflow/delivery.md).
1. Gehen Sie zum Tab **[!UICONTROL Validierungen]** der **[!UICONTROL Versandeigenschaften]** und deaktivieren Sie alle Validierungen.

   ![Versandeigenschaften, Registerkarte „Validierungen“, auf der alle Validierungsoptionen und Versandbestätigungen gelöscht sind.](assets/campaign_opt_pressure_example_2.png)

1. Wählen Sie in der Registerkarte **[!UICONTROL Typologie]** der **[!UICONTROL Versandeigenschaften]** die Kampagnentypologie aus, auf die die Regel angewendet werden soll. Definieren Sie eine Versandgewichtung.

   ![Versandeigenschaften, Registerkarte „Typologie“, wobei das Feld „Typologie“ und die Versandgewichtung 10 hervorgehoben sind.](assets/campaign_opt_pressure_example_3.png)

1. Wählen Sie im Versand die Option **[!UICONTROL Planung]** aus und danach **[!UICONTROL Versand planen (automatische Ausführung am geplanten Datum)]**. In unserem Beispiel müssen Sie die Option **[!UICONTROL Formel verwenden]** auswählen.
1. Legen Sie das Extraktionsdatum mit 10 Minuten fest (aktuelles Datum + 10 Minuten).
1. Legen Sie das Kontaktdatum mit dem nächsten Tag fest (aktueller Tag + 1 Tag).

   ![Dialogfeld „Planung“ mit Extraktion auf aktuelles Datum + 10 Minuten und Kontaktdatum auf aktuelles Datum + 1 Tag eingestellt.](assets/campaign_opt_pressure_example_4.png)

   Damit die Ausschlüsse für die Druckregel erfolgreich implementiert werden können, legen Sie das Extraktionszeitpunkt vor dem Kontaktzeitpunkt sowie vor der erneuten Durchführung der nächtlichen Schlichtung fest. [Weitere Informationen](#exclusion-after-arbitration).

1. Deselektieren Sie die Option **[!UICONTROL Vor dem Start Versand bestätigen]** und speichern Sie Ihre Änderungen.
1. Gehen Sie für alle anderen Sendungen analog vor. Legen Sie dabei für jeden Versand die gewünschte Gewichtung fest.
1. Führen Sie die entsprechenden Workflows zur Vorbereitung und zum Versand der Nachrichten aus.

Wenn die nächtliche Schlichtung angewendet wird, werden die Sendungen mit der niedrigeren Gewichtung für dieselbe Person ausgeschlossen. Nur die Sendungen mit der höchsten Gewichtung werden berücksichtigt. [Weitere Informationen](#message-weight).

Angenommen, Anfang der Woche wurde den jeweiligen Empfängern schon eine E-Mail gesendet. In der unten stehenden Tabelle finden Sie ein Beispiel für die Konfiguration für zwei weitere Sendungen.

<table> 
 <thead> 
  <tr> 
   <th> Versand<br /> </th> 
   <th> Validierungen<br /> </th> 
   <th> Gewichtung<br /> </th> 
   <th> Extraktionszeitpunkt<br /> </th> 
   <th> Kontaktdatum<br /> </th> 
   <th> Startdatum/-uhrzeit des Versands<br /> </th> 
   <th> Zeitpunkt der Ausführung des Schlichtungs-Workflows<br /> </th> 
   <th> Versandstatus<br /> </th> 
   <th> Versandzeitpunkt<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> Versand 1<br /> </td> 
   <td> Deaktiviert<br /> </td> 
   <td> 5<br /> </td> 
   <td> 15 Uhr<br /> </td> 
   <td> 8 Uhr (nächster Tag)<br /> </td> 
   <td> 14 Uhr<br /> </td> 
   <td> Nachts<br /> </td> 
   <td> Ausgeschlossen<br /> </td> 
   <td> Ausgeschlossen<br /> </td> 
  </tr> 
  <tr> 
   <td> Versand 2<br /> </td> 
   <td> Deaktiviert<br /> </td> 
   <td> 10<br /> </td> 
   <td> 16 Uhr<br /> </td> 
   <td> 9 Uhr (nächster Tag)<br /> </td> 
   <td> 14 Uhr<br /> </td> 
   <td> Nachts<br /> </td> 
   <td> Gesendet<br /> </td> 
   <td> 9 Uhr (nächster Tag)<br /> </td> 
  </tr> 
 </tbody> 
</table>

Nachdem das Extraktionsdatum für die beiden Sendungen überschritten ist, wird die nächtliche Schlichtung vor den Kontaktdaten beider Sendungen erneut angewendet. Dies ermöglicht die Ermittlung aller bereits durchgeführten Sendungen (Empfangende, für die ein Versand verarbeitet und in den Broadlogs aufgezeichnet wurde) sowie der geplanten Sendungen (Empfangende, die für den Empfang einer Nachricht qualifiziert und in den Planungslogs aufgeführt sind).

Nachdem alle durchgeführten und geplanten Sendungen für den in der Druckregel definierten Zeitraum aufgelistet sind, werden sie von Adobe Campaign nach Gewichtung sortiert, wobei der am höchsten gewichtete Versand zuerst kommt. Wenn die in der Druckregel definierte Schwelle erreicht ist (in unserem Beispiel maximal zwei E-Mails pro Woche), werden die Empfangenden vom Versand ausgeschlossen.
