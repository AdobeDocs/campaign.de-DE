---
product: campaign
title: Audit-Protokoll
description: Erfahren Sie, wie Sie Ihre Instanz mit dem Audit-Protokoll von Campaign überwachen.
feature: Audit Trail, Monitoring, Workflows
version: Campaign v8, Campaign Classic v7
exl-id: 6a937575-42d4-4dc5-8168-43c25bb2cde6
TQID: 'https://experienceleague.adobe.com/0a5LrtW8EomSlw-mLwLTplBpEPovWLC-sXFdoSQYhV0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: cebd7cfa-b9fa-4d9f-a2ab-fce31f32c4a3
    internal-label: Audit trail
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '748'
ht-degree: 80%
---
# Audit-Protokoll{#audit-trail}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie auf das Audit-Protokoll zugreifen, die letzten Änderungen an Ihren Entitäten überprüfen und es für eine bestimmte Aktivität aktivieren oder deaktivieren können, um Speicherplatz in der Datenbank zu sparen.

>[!ENDSHADEBOX]

Die Funktion **[!UICONTROL Audit-Protokoll]** in Adobe Campaign bietet eine detaillierte Aufzeichnung aller Änderungen, die an wichtigen Entitäten in Ihrer Instanz vorgenommen wurden. Dies sind typischerweise Änderungen, die den reibungslosen Betrieb der Instanz wesentlich beeinflussen. Es dient als Echtzeit-Protokoll und erfasst eine detaillierte Liste von Aktionen und Ereignissen, sobald sie auftreten.

>[!NOTE]
>
>Adobe Campaign prüft keine Änderungen an Benutzerrechten, Vorlagen, Personalisierungen oder Kampagnen.\
>Das Audit-Protokoll kann nur von Admins der Instanz verwaltet werden.

+++ Weitere Informationen über die verfügbaren Entitäten im Audit-Protokoll

* **Schema-Audit-Protokoll**: ermöglicht es Ihnen, die Änderungen an Ihren Schemata zu untersuchen und zu identifizieren, wer diese Änderungen vorgenommen hat und wann sie vorgenommen wurden.

  Detaillierte Informationen zu Schemata finden Sie auf dieser [Seite](../dev/schemas.md).

* Das **Workflow-Audit-Protokoll** verfolgt alle Aktionen im Zusammenhang mit Ihren Workflows, einschließlich:

  * Starten
  * Aussetzen
  * Stoppen
  * Neu starten
  * Bereinigung, die der Aktion Löschverlauf entspricht
  * Simulieren, was der Aktion entspricht Starten im Simulationsmodus
  * Wake up entspricht der Aktion Ausstehende Aufgaben jetzt ausführen
  * Unbedingter Stopp

  Weiterführende Informationen zu Workflows finden Sie auf [dieser Seite](../../automation/workflow/about-workflows.md).

  Weiterführende Informationen zur Überwachung von Workflows finden Sie im [entsprechenden Abschnitt](../../automation/workflow/monitor-workflow-execution.md).

* Das **Audit-Protokoll für Optionen** ermöglicht Ihnen die Überprüfung der Aktivitäten und der letzten Änderungen an Ihren Optionen.

  Weiterführende Informationen zu Optionen finden Sie auf [dieser Seite](https://experienceleague.adobe.com/de/docs/campaign-classic/using/installing-campaign-classic/appendices/configuring-campaign-options).

* Das **Audit-Protokoll für den Versand** ermöglicht Ihnen die Überprüfung der Aktivitäten und der letzten Änderungen an Ihren Sendungen.

  Weiterführende Informationen zu Sendungen finden Sie auf [dieser Seite](../start/create-message.md).

* **Externes Konto** ermöglicht Ihnen die Überprüfung von Änderungen an externen Konten, die von technischen Prozessen wie technischen Workflows oder Kampagnen-Workflows verwendet werden.

  Weitere Informationen zu externen Konten finden Sie auf dieser [Seite](../config/external-accounts.md).

* **Versand-Mapping** ermöglicht es Ihnen, Aktivitäten und kürzlich an Ihren Versand-Mappings vorgenommene Änderungen zu überwachen.

  Weiterführende Informationen zu „Versand-Mapping“ finden Sie auf [dieser Seite](../audiences/target-mappings.md).

* **Web-Anwendung** ermöglicht Ihnen das Überprüfen von Änderungen an Web-Formularen in Campaign V8, die zum Erstellen von Seiten mit Eingabe- und Auswahlfeldern verwendet werden und die Daten aus der Datenbank enthalten können.

  Weitere Informationen zu Web-Anwendungen finden Sie auf dieser [Seite](../dev/webapps.md).

* **Angebot** ermöglicht es Ihnen, die Aktivitäten und letzten Änderungen an Ihren Angeboten zu überprüfen.

  Weiterführende Informationen zu Angeboten finden Sie auf [dieser Seite](../interaction/interaction.md).

* **Operator** ermöglicht es Ihnen, Aktivitäten und Änderungen zu überwachen, die vor Kurzem an Ihren Operatoren vorgenommen wurden.

  Weiterführende Informationen zu Benutzerinnen und Benutzern finden Sie auf [dieser Seite](../interaction/interaction-operators.md).

+++

## Zugriff auf das Audit-Protokoll {#accessing-audit-trail}

So greifen auf das **[!UICONTROL Audit-Protokoll]** Ihrer Instanz zu:

1. Greifen Sie auf das Menü **[!UICONTROL Explorer]** Ihrer Instanz zu.

1. Wählen Sie unter dem Menü **[!UICONTROL Administration]** die Option **[!UICONTROL Audit]** und dann **[!UICONTROL Audit-Protokoll]** aus.

   ![Explorer-Baumstruktur mit Administration, Audit, ausgewähltem Audit-Protokoll und der Liste der geprüften Entitäten](assets/audit-trail-1.png)

1. Das Fenster **[!UICONTROL Audit-Protokoll]** wird mit der Liste Ihrer Entitäten geöffnet. Adobe Campaign prüft die Aktionen zum Erstellen, Bearbeiten und Löschen für Ihre unterschiedlichen Entitäten.

   Wählen Sie eine der Entitäten aus, um mehr über die letzten Änderungen zu erfahren.

1. Im Fenster **[!UICONTROL Audit-Entität]** erhalten Sie detailliertere Informationen zu der ausgewählten Entität, z. B.:

   * **[!UICONTROL Typ]**: Workflow, Optionen, Sendungen oder Schemata.
   * **[!UICONTROL Entität]**: Interner Name Ihrer Aktivitäten.
   * **[!UICONTROL Geändert von]**: Benutzername der Person, die diese Entität zuletzt geändert hat.
   * **[!UICONTROL Aktion]**: Letzte Aktion, die für diese Entität ausgeführt wurde, entweder „Erstellt“, „Geändert“ oder „Gelöscht“.
   * **[!UICONTROL Änderungsdatum]**: Datum der letzten Aktion, die an dieser Entität durchgeführt wurde.

   ![Details der Audit-Entität anzeigen: Typ, Entität, Geändert von, Aktion und Änderungsdatum](assets/audit-trail-2.png)

>[!NOTE]
>
>Standardmäßig ist der Aufbewahrungszeitraum für **[!UICONTROL Auditprotokolle]** auf 180 Tage festgelegt. Dieser Wert kann im Bereitstellungsassistenten geändert werden.

## Aktivieren/Deaktivieren des Audit-Protokolls {#enable-disable-audit-trail}

Das Audit-Protokoll kann für eine bestimmte Aktivität einfach aktiviert oder deaktiviert werden, beispielsweise wenn Sie Speicherplatz in der Datenbank sparen möchten.

Gehen Sie dabei folgendermaßen vor:

1. Greifen Sie auf das Menü **[!UICONTROL Explorer]** Ihrer Instanz zu.

1. Wählen Sie unter dem Menü **[!UICONTROL Administration]** die Option **[!UICONTROL Plattform]** und dann **[!UICONTROL Optionen]** aus.

1. Wählen Sie je nach zu aktivierender/deaktivierender Entität eine der folgenden Optionen aus:

   * Für Workflow: **[!UICONTROL XtkAudit_Workflows]**
   * Für Schemata: **[!UICONTROL XtkAudit_DataSchema]**
   * Für Optionen: **[!UICONTROL XtkAudit_Option]**
   * Für Sendungen: **[!UICONTROL XtkAudit_Delivery]**
   * Für externes Konto: **[!UICONTROL XtkAudit_ExtAccount]**
   * Für Versand-Mapping: **[!UICONTROL XtkAudit_DeliveryMapping]**
   * Für Web-Anwendung: **[!UICONTROL XtkAudit_WebApp]**
   * Für Angebot: **[!UICONTROL XtkAudit_Offer]**
   * Für Operator: **[!UICONTROL XtkAudit_Operator]**
   * Für jede Entität: **[!UICONTROL XtkAudit_Enable_All]**

   ![Optionsliste unter „Administration“, Plattform nach XtkAudit_ gefiltert, mit ausgewählter Option XtkAudit_Delivery](assets/audit-trail-3.png)

1. Ändern Sie den **[!UICONTROL Wert]** in „1“, wenn Sie die Entität aktivieren möchten, oder in „0“, wenn Sie sie deaktivieren möchten.

   ![XtkAudit_Delivery-Option mit dem Feld Wert (Ganzzahl) auf 1 gesetzt, um das Audit-Protokoll zu aktivieren](assets/audit-trail-4.png)

1. Klicken Sie auf **[!UICONTROL Speichern]**.
