---
product: campaign
title: Berichteigenschaften
description: Weiterführende Informationen zu den Einstellungen der Berichteigenschaften
feature: Reporting, Monitoring
version: Campaign v8, Campaign Classic v7
exl-id: dfa9d329-1086-4f6d-9d03-df159cad5495
TQID: 'https://experienceleague.adobe.com/NAcXKBNoDJRopQf-QpqnFhwxFRvvScp7xShJotE0s1A'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: cfda811a-e413-43a4-adf0-7370888f5cfc
    internal-label: Customize reports
  - id: afe938ea-bc18-44a4-a3fb-03e1031466cb
    internal-label: Cubes and multidimensional analysis
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '518'
ht-degree: 90%
---
# Berichteigenschaften{#properties-of-the-report}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die allgemeinen Eigenschaften bearbeiten, den Zugriff steuern, den Bericht übersetzen sowie das HTML-Rendering und die Fehlerseite personalisieren können, um den Bericht an Ihre Anforderungen anzupassen.

>[!ENDSHADEBOX]

Sie können Ihren Bericht ganz nach Bedarf personalisieren und konfigurieren. Bearbeiten Sie dazu seine Eigenschaften. Auf Berichteigenschaften können Sie mit der Schaltfläche **[!UICONTROL Eigenschaften]** über dem Diagramm für Aktivitätsabfolgen zugreifen.

![](assets/s_ncs_advuser_report_properties_01.png)

Allgemeine Eigenschaften werden nachfolgend beschrieben. Erweiterte Funktionen, die sich auf den Tabs **[!UICONTROL Parameter]**, **[!UICONTROL Variablen]** und **[!UICONTROL Scripts]** konfigurieren lassen, werden [in diesem Abschnitt](advanced-functionalities.md) beschrieben.

## Allgemeine Eigenschaften {#overall-properties}

Auf dem Tab **[!UICONTROL Allgemein]** der Berichteigenschaften können Sie die folgenden Einstellungen bearbeiten:

* Titel und interner Berichtsname. Der **[!UICONTROL interne Name]** wird in der endgültigen URL des Berichts verwendet. Er sollte nach der Berichterstellung nicht mehr geändert werden.

* Der **Ordner** des Berichts wird bei der Berichterstellung ausgewählt. Es empfiehlt sich, für benutzerspezifische Berichte einen eigenen Ordner zu erstellen, damit diese nicht mit [integrierten Berichten](built-in-reports.md) vermischt werden.

* Die **Speicherung** wird beim Erstellen des Berichts ausgewählt. Um die Datentabelle des Berichts zu ändern, klicken Sie auf das Symbol **[!UICONTROL Verknüpftes Element auswählen]** rechts neben dem Feld **[!UICONTROL Dokumenttyp]**.

  ![](assets/s_ncs_advuser_report_properties_02.png)

* Die Parameter der **Zugriffskontrolle**. Diese Einstellungen werden nachfolgend beschrieben.

## Kontrollieren des Zugriffs auf den Bericht {#report-accessibility}

Auf einen Bericht kann über die Adobe Campaign-Konsole oder einen Webbrowser zugegriffen werden. In dem Fall kann es erforderlich sein, wie unten dargestellt die Zugriffskontrolle für den Bericht zu konfigurieren.

![](assets/s_ncs_advuser_report_properties_02b.png)

Mögliche Optionen sind:

* **[!UICONTROL Anonymer Zugriff]**: Diese Option bietet uneingeschränkten Zugriff auf den Bericht. Eine Bearbeitung ist jedoch nicht möglich.

  Die Anzeige der Berichtelemente hängt von den Berechtigungen des technischen &quot;webapp&quot;-Benutzers ab. Weiterführende Informationen finden Sie [in diesem Abschnitt](https://experienceleague.adobe.com/en/docs/campaign-classic/using/getting-started/permissions/native/access-management-operators){target="_blank"}.

* **[!UICONTROL Zugriffskontrolle]**: Diese Option bietet Adobe Campaign-Benutzern nach der Anmeldung Zugriff auf den Bericht.
* **[!UICONTROL Spezifisches Konto nutzen]**: Diese Option ermöglicht die Ausführung des Berichts mit den Berechtigungen des im Feld **[!UICONTROL Benutzer]** ausgewählten Benutzers.

## Übersetzen des Berichts {#report-localization}

Die Sprachen, in die der Bericht übersetzt werden soll, können konfiguriert werden. Klicken Sie hierzu auf den Tab **[!UICONTROL Lokalisierung]**.

![](assets/s_ncs_advuser_report_properties_06.png)

Die Bearbeitungssprache ist die Sprache, in der Sie schreiben. Beim Hinzufügen einer Sprache erscheint eine Unterregisterkarte in der Bearbeitungsseite des Berichts.

![](assets/s_ncs_advuser_report_properties_05a.png)

>[!NOTE]
>
>Weitere Informationen zur Lokalisierung von Web-Seiten in Campaign finden Sie in [diesem Abschnitt](https://experienceleague.adobe.com/de/docs/campaign/campaign-v8/content/web-forms/translating-a-web-form){target="_blank"} (Dokumentation zu Campaign v8).

## Personalisieren des HTML-Renderings {#personalizing-html-rendering}

In der Registerkarte **[!UICONTROL Rendering]** können Sie den Anzeigemodus der Daten auf der Seite anpassen. Sie können Folgendes auswählen:

* Die Navigation im Bericht: über Schaltflächen oder Links.
* Die Standardposition der Titel der Berichtelemente. Die Position kann für jedes Element überschrieben werden.
* Die Vorlage oder das Thema, das zur Erzeugung der Berichtseiten verwendet wird.

![](assets/s_ncs_advuser_report_properties_08.png)

## Fehlerseite anpassen {#personalizing-the-error-page}

Im Tab **[!UICONTROL Fehlerseite]** können Sie die Nachricht anpassen, die im Falle eines Fehlers bei der Berichtanzeige erscheint.

Sie können Texte verfassen und diesen Kennungen zuordnen, die für die Berichtlokalisierung erforderlich sind. Weitere Informationen hierzu finden Sie unter [Header und Footer hinzufügen](element-layout.md#adding-a-header-and-a-footer).

![](assets/s_ncs_advuser_report_properties_11.png)
