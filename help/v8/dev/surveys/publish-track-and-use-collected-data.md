---
product: campaign
title: Erfasste Daten veröffentlichen, tracken und verwenden
description: Erfahren Sie, wie Sie in einer Umfrage erfasste Daten veröffentlichen, tracken und verwenden.
feature: Surveys
version: Campaign v8, Campaign Classic v7
exl-id: 3cf3c486-6640-4d67-95cf-50d5767deb60
TQID: 'https://experienceleague.adobe.com/5faTMQayKA-bxeGrKlNlk7fxZUV2-TO-eVCSe3iRrgA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: 71b1c383-45b9-57e0-b8cd-ea2e98a01a26
    internal-label: Surveys
subfeature_v2:
  - id: ed29abcd-b6a8-4d4b-ab8b-b7e746973281
    internal-label: Web Forms
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1220'
ht-degree: 69%
---
# Erfasste Daten veröffentlichen, tracken und verwenden{#publish-track-and-use-collected-data}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie das Umfrage-Dashboard verwenden, Antworten in Protokollen und Berichten verfolgen und Antworten exportieren können, damit Sie sie später verarbeiten und die erfassten Daten in einem Zielgruppenbestimmungs-Workflow wiederherstellen können.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Für [Campaign FFDA-Bereitstellungen](../../architecture/enterprise-deployment.md) sind keine Umfragen verfügbar.



Nachdem das Formular erstellt, konfiguriert und veröffentlicht wurde, können Sie den Link für Ihre Audience freigeben und die Antworten verfolgen.

>[!NOTE]
>
>Der Lebenszyklus einer Umfrage in Adobe Campaign sowie die Veröffentlichungs- und Bereitstellungsmodi ähneln denen von Web-Formularen: Diese werden in [Erste Schritte mit Web-Formularen](../web/about-web-forms.md) beschrieben.

## Umfrage-Dashboard {#survey-dashboard}

Jede Umfrage verfügt über ein eigenes Dashboard, in dem Status, Beschreibung, öffentliche URL und Verfügbarkeitszeitplan angezeigt werden. Außerdem können Sie dort die verfügbaren Berichte anzeigen. [Weitere Informationen](#reports-on-surveys).

Die öffentliche URL der Umfrage wird im Dashboard angezeigt:

![Umfrage-Dashboard mit Status Online und einem Pfeil, der auf die öffentliche URL verweist, die für den Zugriff auf die Umfrage verwendet wurde](assets/survey_public_url.png)

## Antworten tracken {#response-tracking}

Sie können die Antworten auf die Umfrage in Logs und Berichten verfolgen.

### Umfrage-Logs {#survey-logs}

Sie können die Antworten für jede bereitgestellte Umfrage in der Registerkarte **[!UICONTROL Protokolle]** nachverfolgen. In dieser Registerkarte wird die Liste der Benutzenden, die die Umfrage ausgefüllt haben, und ihre Herkunft angezeigt.

Registerkarte ![Antworten der Umfrage mit Datum, Empfänger und Herkunft jeder Antwort](assets/s_ncs_admin_survey_logs.png)

Doppelklicken Sie auf eine Zeile, um das Umfrageformular so anzuzeigen, wie es von der befragten Person ausgefüllt wurde. Sie können die gesamte Umfrage durchsuchen und auf die vollständigen Antworten zugreifen. Diese können in eine externe Datei exportiert werden. Weitere Informationen finden Sie unter [Antworten exportieren](#exporting-answers).

Die Herkunft wird in der Umfrage-URL durch Hinzufügen folgender Buchstaben gekennzeichnet:

```text
?origin=xxx
```

Während der Bearbeitung der Umfrage enthält die URL den Parameter **[!UICONTROL __uuid]**, der darauf hinweist, dass sich die Umfrage in einer Testphase befindet und noch nicht online ist. Wenn Sie über diese URL auf die Umfrage zugreifen, werden die erstellten Einträge in den Tracking-Berichten nicht berücksichtigt. Für die Herkunft wird der Wert **[!UICONTROL Adobe Campaign]** übernommen.

Weitere Informationen zu URL-Parametern finden Sie unter [Formular-URL-Parameter](../web/defining-web-forms-properties.md#form-url-parameters).

### Berichte zu Umfragen {#reports-on-surveys}

Über die Registerkarte „Dashboard“ können Sie auf Umfrageberichte zugreifen. Klicken Sie auf einen Berichtsnamen, um ihn anzuzeigen.

![Berichtsansicht des Umfrage-Dashboards mit Aufschlüsselung der Antworten, allgemeinen, Dokumentations- und Microsites-Analyseberichten](assets/s_ncs_admin_survey_report_doc.png)

Im Bericht **[!UICONTROL Dokumentation]** wird die Struktur der Umfrage dargestellt.

Im Tab **[!UICONTROL Berichte]** sind zwei weitere Berichte zu Webumfragen verfügbar: **[!UICONTROL Allgemein]** und **[!UICONTROL Aufschlüsselung der Antworten]**.

* Allgemein

  Dieser Bericht enthält allgemeine Informationen zur Umfrage: die Veränderung der Anzahl der Antworten im Zeitverlauf und die Verteilung nach Herkunft und Sprache.

  Beispiel für einen allgemeinen Bericht:

  ![Allgemeiner Bericht mit Startdatum, Anzahl der Antworten und einem Diagramm der Antworten im Zeitverlauf](assets/s_ncs_admin_survey_report_0.png)

* Aufschlüsselung der Antworten

  Dieser Bericht zeigt die Antwortenaufschlüsselung für jede Frage. Diese Aufschlüsselung ist nur für Antworten auf Felder verfügbar, die in Containern vom Typ **[!UICONTROL Frage]** gespeichert sind. Sie gilt nur für Auswahldialoge (beispielsweise keine Aufschlüsselung für Textfelder).

  ![Aufschlüsselung der Antwortberichte mit der Anzahl und dem Prozentsatz jeder Antwort auf eine Frage](assets/s_ncs_admin_survey_report_2.png)

## Antworten exportieren {#exporting-answers}

Antworten auf Umfragen können zur späteren Verarbeitung in eine externe Datei exportiert werden. Dafür gibt es zwei Möglichkeiten:

1. Berichtsdaten exportieren

   Um Berichtsdaten zu exportieren, wählen Sie die Schaltfläche **[!UICONTROL Exportieren]** und danach das Exportformat aus.

   Weitere Informationen zum Exportieren von Berichtsdaten finden Sie unter [Exportieren eines Berichts](../../reporting/actions-on-reports.md#exporting-a-report).

1. Antworten exportieren

   Um Antworten zu exportieren, wählen Sie in der Umfrage die Registerkarte **[!UICONTROL Antworten]** aus und rechtsklicken Sie darauf. Wählen Sie dann **[!UICONTROL Exportieren...]** aus.

   ![Registerkarte „Antworten“ mit allen ausgewählten Antworten und dem Kontextmenü, das die Exportoption anzeigt](assets/s_ncs_admin_survey_logs_export_menu.png)

   Geben Sie anschließend die Informationen ein, die Sie exportieren möchten, sowie die Speicherdatei.

   Sie können den Inhalt und das Format der Ausgabedatei im Export-Assistenten konfigurieren.

   Sie können beispielsweise:

   * Spalten zur Ausgabedatei hinzufügen und Informationen über den Empfänger abrufen (die in der Datenbank gespeichert sind);
   * die exportierte Datei formatieren;
   * das Codierungsformat für die Daten in der Datei auswählen.

   Wenn die zu exportierende Umfrage mehrere Felder mit **[!UICONTROL mehrzeiligem Text]** oder **[!UICONTROL HTML-Text]** enthält, muss sie im **[!UICONTROL XML]**-Format exportiert werden. Wählen Sie dazu dieses Format aus der Dropdown-Liste im Feld **[!UICONTROL Ausgabeformat]** wie unten dargestellt aus:

   ![Export-Listen-Assistent mit geöffneter Dropdown-Liste „Ausgabeformat“ und ausgewählter XML-Datei](assets/s_ncs_admin_survey_logs_export_xml.png)

   Klicken Sie auf **[!UICONTROL Starten]**, um mit dem Export zu beginnen.

   >[!NOTE]
   >
   >Datenexporte und die Schritte ihrer Konfiguration werden in [diesem Abschnitt](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} (Dokumentation zu Campaign v8) beschrieben.

## Die erfassten Daten nutzen {#using-the-collected-data}

Die durch Online-Umfragen gesammelten Daten können im Rahmen eines Zielgruppen-Workflows abgerufen werden. Verwenden Sie zu diesem Zweck die Box **[!UICONTROL Umfrageantworten]**.

Im folgenden Beispiel möchten wir fünf Empfangenden mit mindestens zwei Kindern und der höchsten Punktzahl in einer Online-Umfrage ein spezielles Web-Angebot unterbreiten. Die Antworten auf diese Umfrage lauten:

![Registerkarte „Antworten“ einer Umfrage, auf der jeder Teilnehmer mit Punktzahl, Anzahl der untergeordneten Elemente und Kontakttyp aufgelistet ist](assets/s_ncs_admin_survey_responses_wf_box_4.png)

Im Zielgruppen-Workflow werden die **[!UICONTROL Umfrageantworten]** folgendermaßen konfiguriert:

![Feld mit den Umfrageantworten in einem Zielgruppen-Workflow, wobei die Umfrage ausgewählt ist und der Link zur Auswahl der zu extrahierenden Spalten](assets/s_ncs_admin_survey_responses_wf_box_1.png)

Wählen Sie zunächst die entsprechende Umfrage und dann die zu extrahierenden Daten im mittleren Abschnitt des Fensters aus. In diesem Fall muss zumindest die Spalte mit der Punktzahl extrahiert werden, da sie im Aufspaltungsfeld zum Abrufen der fünf höchsten Punktzahlen verwendet wird.

Geben Sie die Filterbedingungen für Antworten ein, indem Sie den Link **[!UICONTROL Abfrage bearbeiten...]** auswählen.

![Feld mit den Umfrageantworten mit einer Abfrage, die die Antworten nach der Anzahl der untergeordneten Elemente filtert und einen Score von mehr als 50 aufweist](assets/s_ncs_admin_survey_responses_wf_box_2.png)

Starten Sie den Zielgruppenbestimmungs-Workflow. Die Abfrage ruft 8 Empfangende ab.

![Kontextmenü für die Workflow-Ergebnisübergabe mit hervorgehobener Option „Zielgruppe anzeigen“](assets/s_ncs_admin_survey_responses_wf_box_5.png)

Um sie anzuzeigen, rechtsklicken Sie auf die ausgehende Transition der Sammlungsbox.

![Populationsfenster mit den 8 von der Abfrage zu Umfrageantworten zurückgegebenen Empfängern und ihren Bewertungen anzeigen](assets/s_ncs_admin_survey_responses_wf_box_6.png)

Platzieren Sie dann eine Aufspaltungsbox in den Workflow, um die fünf Empfänger mit den meisten Punkten abzurufen.

Bearbeiten Sie die Aufspaltungsbox, um sie zu konfigurieren:

* Wählen Sie zunächst im Tab **[!UICONTROL Allgemein]** das entsprechende Schema aus und konfigurieren Sie dann die Untereinheit:

  ![Registerkarte „Allgemein“ des Teilungsfelds mit der Option „Nur zusätzliche Daten verwenden“ nach dem Feld „Umfrageantworten“](assets/s_ncs_admin_survey_responses_wf_box_6b.png)

* Gehen Sie zum Tab **[!UICONTROL Teilmengen]** und wählen Sie die Option **[!UICONTROL Anzahl von Datensätzen begrenzen]** und danach den Link **[!UICONTROL Bearbeiten...]** aus.

  ![Registerkarte „Teilmengen aufteilen“ mit der Option „Ausgewählte Datensätze begrenzen“ und dem Link „Bearbeiten“](assets/s_ncs_admin_survey_responses_wf_box_7.png)

* Wählen Sie die Option **[!UICONTROL Die ersten aus einer Sortierung hervorgehenden Elemente beibehalten]** und dann die Spalte, nach der sortiert werden soll, aus. Aktivieren Sie die Option **[!UICONTROL Absteigende Sortierung]**.

  Assistent zur Begrenzung der Datensatzanzahl mit Beibehalten der ersten Datensätze nach dem Sortieren und absteigender Sortierung nach der Bewertung![&#128279;](assets/s_ncs_admin_survey_responses_wf_box_8.png)

* Wählen Sie die Schaltfläche **[!UICONTROL Weiter]** aus und beschränken Sie die Anzahl der Datensätze auf fünf.

  ![Schritt zur Begrenzung der Datensatzanzahl mit einer maximalen Größe von 5 und der Schaltfläche „Beenden“](assets/s_ncs_admin_survey_responses_wf_box_9.png)

* Wählen Sie **[!UICONTROL Beenden]** aus und starten Sie dann den Workflow neu, um die Zielgruppenbestimmung zu validieren.

## Daten vereinheitlichen {#standardizing-data}

Es ist möglich, in Adobe Campaign Standardisierungsprozesse für mithilfe von Aliassen erfasste Daten einzurichten. Damit können Sie die in der Datenbank gespeicherten Daten standardisieren. Definieren Sie dazu Aliasse in den Auflistungen, die die entsprechenden Informationen enthalten. Weitere Informationen zum **Arbeiten mit Aufzählungen** finden Sie in der [Dokumentation zu Adobe Campaign v8 (Konsole)](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/config/settings/enumerations){target=_blank}.