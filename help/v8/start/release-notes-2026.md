---
title: Versionshinweise zu Campaign v8 (Konsole) 2026
description: Liste der Funktionen und Verbesserungen in Campaign v8-Versionen 2026
feature: Release Notes
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: bf97c196-a4d1-4fa3-a151-e68a114c8ac0
    internal-label: REST API
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 5f5bb97143689534c5f15c4e02981ee48b7742bc
workflow-type: tm+mt
source-wordcount: '2465'
ht-degree: 10%
---
# Versionshinweise für 2026 {#2026-rn}

Auf dieser Seite werden neue Funktionen, Verbesserungen und Fehlerbehebungen der **Campaign v8-Versionen 2026** aufgelistet. Die neueste Version finden Sie auf [dieser Seite](release-notes.md).

Für jede neue Implementierung oder jedes Upgrade auf eine vorhandene Umgebung installieren Sie [die neueste Version](release-notes.md).

## Version 8.9.4 {#release-8-9-4}

_15. Oktober 2026_

### Verbesserungen {#improvements-8-9-4}

* Designs der Client-Konsolen-Benutzeroberfläche können jetzt gespeichert und für Benutzende freigegeben werden. (NEO-96823)

### Fehlerbehebungen {#fixes-8-9-4}

* Es wurde ein Problem behoben, bei dem bestimmte Bounce-Feedback-Nachrichten dazu führen konnten, dass die Aktualisierungen des Versandstatus verzögert wurden, sodass die betroffenen Sendungen im Status „Vom Dienstleister berücksichtigt“ blieben. (NEO-98183)
* Fehlerkorrektur - Versandwarnungen für Sendungen, die in einem ausstehenden Langstartstatus stecken, werden jetzt aufgrund eines Schwellenwertberechnungsfehlers nicht mehr korrekt Trigger. (NEO-93434)
* Es wurde ein Problem behoben, bei dem das Senden von Textinhalten dazu führen konnte, dass der Mid-Sourcing-Server-Prozess abstürzte. (NEO-95122)
* Es wurde ein Problem behoben, bei dem die Workflow-Aktivität **Gruppe lesen** ungültige SQL für Felder mit berechneten Ausdrücken generieren konnte. (NEO-95233)
* Fehlerkorrektur - Die für FFDA-Mid-Sourcing-Sendungen generierten Versandteil-IDs kollidieren jetzt. (NEO-95777)
* Es wurde ein Problem behoben, bei dem bestimmte Zeichen in eingebetteten Browser-Navigations-URLs zum Absturz der Client-Konsole führen konnten. (NEO-96267)
* Fehlerkorrektur - SMS-Sendungen werden in dynamischen Berichten jetzt zuverlässig gemeldet. (NEO-96401)
* Fehlerkorrektur - Die Versandvorbereitung für Snowflake- oder FFDA-Ziele für externe Dateien, die keine Profilzuordnung verwenden, schlägt jetzt nicht mehr fehl. (NEO-96507)
* Es wurde ein Problem behoben, bei dem Workflows, die mehrere Abfragen enthalten, die mit verschiedenen FDA-Quellen verknüpft sind, fehlschlagen konnten. (NEO-97249)
* Fehlerkorrektur - Workflows mit der nahezu Echtzeitanreicherung schlagen jetzt nicht mehr mit SQL-Fehlern fehl, wenn die Verarbeitung von Ereignissen zeitnah ausgelöst wird. (NEO-97557)
* Es wurde ein Problem behoben, bei dem ein interner Sperrmechanismus eine Wiederholungsschleife starten und eine hohe CPU-Auslastung auf dem Server verursachen konnte. (NEO-94845)
* Fehlerkorrektur - Die Versandvorbereitung schlägt jetzt nicht mehr mit einem SQL-Fehler fehl, wenn Testadressen zusammen mit einem benutzerdefinierten Zielgruppen-Mapping verwendet werden. (NEO-94966)
* Fehlerkorrektur - FDA-Workflows schlagen beim Laden von Daten in Redshift nicht mehr mit einem Spaltenüberlauf-Fehler fehl. (NEO-96125)
* Es wurde ein Problem behoben, bei dem das externe Analytics-Konto möglicherweise mit dem Fehler „Entfernt“ (410) fehlschlug. (NEO-99019)
* Es wurde ein Problem behoben, bei dem einige Sendungen im Status „Personalisierung ausstehend“ möglicherweise hängen blieben, obwohl die entsprechenden Nachrichten erfolgreich gesendet wurden. (NEO-94471)

## Version 8.9.3 {#release-8-9-3}

_11. August 2026_

### Sicherheitsverbesserungen {#security-8-9-3}

Diese Version enthält Sicherheitskorrekturen, die den Sicherheitszustand Ihrer Campaign-Umgebung insgesamt verbessern. Als gehosteter Kunde werden diese Fehlerbehebungen von Adobe im Rahmen des Upgrades angewendet, ohne dass Maßnahmen Ihrerseits erforderlich sind.

### Aktualisierung der Zulassungsliste für externe URLs {#url-allow-list-update-8-9-3}

Diese Version enthält eine Aktualisierung der Zulassungsliste für externe URLs, die für Versandinhalte und -anhänge verwendet wird. Stellen Sie sicher, dass alle Domains, auf die Sie derzeit verweisen, der genehmigten Zulassungsliste Ihrer Instanz hinzugefügt werden.

Verwenden Sie als Campaign-Admin das Control Panel, um der Zulassungsliste externe URLs hinzuzufügen, die derzeit in Ihren Sendungen verwendet werden. Gehen Sie zukünftig für alle neuen externen URLs gleichermaßen vor. Schließen Sie diese Aktivität bis zum 5. September 2026 ab, um Auswirkungen auf betroffene Sendungen zu vermeiden. Entsprechende Schritte finden Sie unter [Hinzufügen von URL-Berechtigungen](https://experienceleague.adobe.com/de/docs/control-panel/using/instances-settings/url-permissions){target="_blank"}.

### Adobe Analytics-Connector auf Analytics 2.0-API aktualisiert {#analytics-2-0-8-9-3}

Adobe Analytics 1.4-APIs erreichen das Ende des Lebenszyklus [&#128279;](https://developer.adobe.com/analytics-apis/docs/1.4/guides/eol){target="_blank"}. Daher wurde der [Web Analytics-Connector](../connect/ac-aa.md) im Rahmen dieser Version auf die Analytics 2.0-API aktualisiert. Als gehosteter Kunde übernimmt Adobe diese Migration für Sie - es ist keine Konfiguration auf Ihrer Seite erforderlich.

+++ Weitere Informationen zum Upgrade auf Analytics 2.0

Der [Web Analytics-Connector](../connect/ac-aa.md) sendet Ihre Kampagnenindikatoren und Klassifizierungsdaten an Adobe Analytics, unterstützt den Remarketing-Ablauf und wird zum Konfigurieren neuer Report Suites verwendet. Beim Upgrade werden die integrierten technischen Workflows, die den Connector unterstützen (**[!UICONTROL webAnalyticsSendMetrics]** und **[!UICONTROL webAnalyticsGetWebEvents]**), erneut importiert und die integrierten Analytics-JavaScript-Dateien aktualisiert. Wenn Sie also einen dieser Workflows oder benutzerdefinierte Workflows erstellt haben, die auf diese Dateien verweisen, wenden Sie diese Anpassung nach dem Upgrade erneut an und passen Sie sie an, da sie andernfalls überschrieben oder unterbrochen wird. Es empfiehlt sich, die integrierten Workflows nicht direkt zu ändern. Erstellen Sie stattdessen Ihre Anpassung in einem separaten benutzerdefinierten Workflow, damit sie bei zukünftigen Upgrades nicht überschrieben werden. Validieren Sie nach Abschluss des Upgrades die Adobe Analytics-Anwendungsfälle, auf die Sie sich verlassen (Metriken, Export von Klassifizierungen, ggf. Remarketing), um zu bestätigen, dass die Daten weiterhin wie erwartet fließen.

+++

## Version 8.9.2 {#release-8-9-2}

>[!CAUTION]
>
> Die Aktualisierung der Client-Konsole ist obligatorisch. Auf dieser [Seite](../start/connect.md#upgrade-ac-console) erfahren Sie, wie Sie Ihre Client-Konsole aktualisieren.

_3. Mai 2026_

### Verbesserungen bezüglich der Sicherheit {#security-8-9-2}

* Um optimale Sicherheit, Stabilität und Compliance zu gewährleisten, wurden alle Instanzen auf Debian 13 und PostgreSQL 17 aktualisiert.

### Fehlerbehebungen {#fixes-8-9-2}

>[!NOTE]
>
> Die unten aufgeführten Fehlerbehebungen wurden schrittweise in allen aufeinander folgenden 8.9.2-Builds implementiert. Navigieren Sie zum **[!UICONTROL Hilfemenü > Über…]** [Menü](upgrades.md#version), um zu überprüfen, ob Sie den neuesten 8.9.2 (11d1c68)-Build haben. Weitere Informationen erhalten Sie von Ihrer Adobe-Support-Kontaktperson.

* Es wurde ein Problem behoben, bei dem Ereignisdaten in Transaktionsereignissen aufgrund eines Datentypkonvertierungsproblems falsch festgelegt wurden, was zu falschen Datumsangaben in dynamischen Berichten führte. (NEO-93923)
* Fehlerkorrektur - Stille Push-Benachrichtigungen in Android und iOS funktionieren jetzt während der Versandvorbereitung, wenn die Titel- und Textfelder leer sind. (NEO-93739)
* Fehlerkorrektur - Das Sprachfeld wird jetzt für Android-App-Registrierungs-Token erfasst, da die Abstimmschlüssel falsch sind. (NEO-93100)
* Fehlerkorrektur - Die Versandvorbereitung schlägt jetzt nicht mehr fehl, wenn benutzerdefinierte Typologieregeln mit Druckregeln angewendet werden. (NEO-94457)
* Es wurde ein Problem behoben, bei dem in der Client-Konsole Fehler bei der Verarbeitung von HTTP-Anfragen auftreten konnten. (NEO-94071)
* Die FDA-Überwachung ist jetzt standardmäßig deaktiviert, um Fehler beim Einfügen des Verbindungsprotokolls zu vermeiden. (NEO-94841)
* Es wurde ein Problem behoben, bei dem Interaction SOAP-Aufrufe, die für die Angebotseinlösung verwendet werden, mit einem Namespace-Auflösungsfehler fehlschlagen konnten. (NEO-94787)
* Es wurde ein Problem behoben, bei dem Zeichenfolgenfelder mit der Länge 1 zu SQL-Fehlern in temporären Workflow-Tabellen in PostgreSQL 17 führen konnten. (NEO-94487)
* Es wurde ein Problem behoben, bei dem die Option **Mirrorseite anzeigen** in der Client-Konsole und der Web-Benutzeroberfläche den Fehler „Fehlerhafte Mirrorseite“ zurückgeben konnte. (NEO-93303)
* Es wurde ein Problem behoben, bei dem der vordefinierte technische Workflow **Tracking** nach der Installation eines Multivarianz-Pakets in FFDA-Bereitstellungen fehlschlug. (NEO-94972)
* Fehlerkorrektur - Bei der Versandvorbereitung können keine Empfänger zur Zielgruppe hinzugefügt werden, wenn die Versandvorlage eine Gewichtungsformel verwendet, die auf den aktuellen Versand verweist. (NEO-94892)
* Fehlerkorrektur - Workflow-Anreicherungen mit Joins über zwei aufeinander folgende 1-N-Links hinweg schlagen nach einem Upgrade nicht mehr mit SQL-Fehlern fehl. (NEO-94893)
* Fehlerkorrektur - In der E-Mail-Pipeline wird jetzt nicht mehr viel Arbeitsspeicher belegt. (NEO-95088)
* Es wurde ein Problem behoben, bei dem die E-Mail-Typologieregel in Konflikt stehende Empfänger fälschlicherweise von einer Versandzielgruppe ausschließen konnte, wenn Seed- oder Testversand-Adressen verwendet wurden. (NEO-95026)
* Es wurde ein Problem behoben, bei dem der vorkonfigurierte technische Workflow **Angebotsbenachrichtigung** nach einem Upgrade fehlschlug. (NEO-95064)
* Der Multivarianz-Paketinstallationsprozess wurde verbessert, um Tracking-Workflow-Fehler während Build-Upgrades zu verhindern. (NEO-95018)
* Fehlerkorrektur - Der Server stürzt jetzt nicht mehr wiederholt ab, was zu Instanzausfällen führen kann. (NEO-95304)
* Es wurde ein Problem behoben, bei dem Tracking- und Mirrorseiten-Links Sendungen nicht laden konnten. (NEO-95239)
* Fehlerkorrektur - Beim Anmelden bei Campaign-Web-Anwendungen, die durch das einmalige Anmelden von IMS geschützt sind, kommt es jetzt nicht mehr zu einer Umleitungsschleife. (NEO-95188)
* Fehlerkorrektur - Nach dem Speichern des Versands fehlt jetzt das Erstellungsdatum des Versands in den Extraktionsdateien des Versands. (NEO-95010)
* Es wurde ein Problem behoben, bei dem untergeordnete Workflows, die in großen Mengen erzeugt wurden, im Status **In Bearbeitung** bleiben konnten, wodurch die Kapazität des Transaktions-Workflows reduziert wurde. (NEO-95131)
* Es wurde ein Problem behoben, bei dem die Aktivität **Liste lesen** vordefinierte Listenvorlagen mit Workflow-generierten Listenstrukturen überschreiben konnte, was zu Fehlern in nachgelagerten Workflows führte. (NEO-95103)
* Es wurde ein Problem behoben, bei dem die Verarbeitung von Feedback zu Push-Benachrichtigungen dazu führen konnte, dass der Server bei der Verarbeitung von Sendungen mit hohem Volumen abstürzte. (NEO-95150)
* Es wurde ein Problem behoben, bei dem beim Öffnen der Registerkarte **Daten** im Schema `xtk:workflow` im Schema-Explorer eine Fehlermeldung Trigger werden konnte. (NEO-94923)
* Es wurde ein Problem behoben, bei dem die Aktivität **Anreicherung** keine Ausgabeattribute mehr aus Upstream-**Unter-Workflow**-Aktivitäten abrufen konnte, wodurch Workflows fehlschlugen. (NEO-95151)
* Fehlerkorrektur - Die Aufnahme von Tracking-Daten funktioniert jetzt problemlos, wenn der Versandstatus nicht mehr aktualisiert werden kann und die nachgelagerte Nachrichtenverarbeitung blockiert wird. (NEO-94666)
* Es wurde ein Problem behoben, bei dem durch bestimmte Aktionen der Client-Konsole im Zusammenhang mit Angebotsvorschlägen lange laufende Abfragen in Snowflake-Datenbanken Trigger wurden, was zu Sperren und Langsamkeit führte. (NEO-92936)
* Es wurde ein Problem behoben, bei dem benutzerdefinierte Optionen zum Speichern verschlüsselter Schlüssel nicht für externe Snowflake-Konten konfiguriert werden konnten. (NEO-93302)

## Version 8.9.1 {#release-8-9-1}

_27. Januar 2026_

>[!CAUTION]
>
> Die Aktualisierung der Client-Konsole ist obligatorisch. Auf dieser [Seite](../start/connect.md#upgrade-ac-console) erfahren Sie, wie Sie Ihre Client-Konsole aktualisieren.

### Verbesserungen bezüglich der Sicherheit {#security-8-9-1}

* Externe Snowflake-Konten unterstützen jetzt die OAuth2-Authentifizierung und bieten moderne und sichere Authentifizierungsmethoden für Federated Data Access-Verbindungen. (NEO-87013) [Externes Snowflake-Konto](../config/external-accounts.md#snowflake-external-accounts)
* Externe Databricks-Konten unterstützen jetzt die OAuth2-Authentifizierung über den Service-Prinzipal (nicht interaktiver Fluss der Client-Anmeldeinformationen) und bieten sichere Authentifizierungsmethoden für Federated Data Access-Verbindungen. Die interaktive OAuth2-Authentifizierung wird in einer zukünftigen Version verfügbar sein. (NEO-87422) [Externes Databricks-Konto](../config/external-accounts.md#databricks-external-accounts)
* Fehlerkorrektur - Der Zugriff auf Workflow-Dateien erfolgt jetzt fehlerfrei, indem Vorgänge auf autorisierte Verzeichnisse beschränkt werden. Dadurch wird ein nicht autorisierter Zugriff und eine potenzielle Ausführung von Remote-Code verhindert. (NEO-88460)
* Es wurden Steuerelemente zur FTP-URL-Zulassungsauflistung zu Workflow-JavaScript-Code-Aktivitäten hinzugefügt, wodurch ausgehende FTP-Verbindungen auf autorisierte Adressen beschränkt werden. (NEO-89083)
* Es wurde ein Sicherheitsproblem behoben, das zu einer Diensteverweigerung führen konnte. (NEO-89984)

### Neue Funktionen {#new-8-9-1}

Der **neue SMS-Versand-Connector** ist jetzt für alle Kunden (GA) verfügbar. Weiterführende Informationen finden Sie im [entsprechenden Handbuch](../send/sms/sms.md).

Diese Version enthält eine Reihe von Funktionen, die in der Web-Benutzeroberfläche von Campaign verfügbar sind:

* [Mehrsprachige Versandfunktionen (GA)](https://experienceleague.adobe.com/docs/campaign-web/v8/msg/multilingual.html?lang=de){target="_blank"}
* [Profilanreicherung in Transaktionsnachrichten (GA)](https://experienceleague.adobe.com/docs/campaign-web/v8/msg/transactional-messages/profile-enrichment.html?lang=de){target="_blank"}
* [Adobe Experience Manager Live Copies und Sprachkopien](https://experienceleague.adobe.com/docs/campaign-web/v8/integrations/aem-multilingual.html?lang=de){target="_blank"}
* [Inhaltsexperimente – A/B-Tests](https://experienceleague.adobe.com/docs/campaign-web/v8/msg/email/ab-testing.html?lang=de){target="_blank"}
* [Aktivität „Versand (fortlaufend)“](https://experienceleague.adobe.com/docs/campaign-web/v8/wf/design-workflows/continuous-delivery.html?lang=de){target="_blank"}
* [Verwaltung der Kampagnenvalidierung](https://experienceleague.adobe.com/docs/campaign-web/v8/campaigns/campaign-approvals.html?lang=de){target="_blank"}

Siehe Versionshinweise für die Campaign-Web-Benutzeroberfläche [&#128279;](https://experienceleague.adobe.com/docs/campaign-web/v8/release-notes/release-notes.html?lang=de){target="_blank"}

### Sonstige Änderungen {#changes-8-9-1}

* Verbessertes Container-Speichermanagement durch Implementierung automatischer Workflow-Einschränkungen unter Bedingungen mit hohem Arbeitsspeicher sowie intelligente Workflow-Neustart-Funktionen und Speicher-Leitplanken für unkritische Prozesse. (NEO-89041)
* Unterstützung für asymmetrische Verschlüsselungs- und Entschlüsselungsfunktionen in Campaign-Workflows hinzugefügt. (NEO-80257)
* Verbesserte Leistung des Replikationsagenten und verbesserte Speicherresilienz für große Datenuploads in FFDA-Bereitstellungen. (NEO-88430)
* Die Workflow-Aktivitäten **[!UICONTROL SQL-Code]** und **[!UICONTROL SQL-Daten-Management]** wurden verbessert, um PostgreSQL-Datenbanken besser zu schützen und dafür zu sorgen, dass Ihre Workflows reibungslos ausgeführt werden, wenn benutzerdefinierte SQL von Campaign aus ausgeführt wird. Weitere Informationen und Best Practices finden Sie unter [SQL-Daten-Management](../../automation/workflow/sql-data-management.md#important-notes) und [SQL-Code](../../automation/workflow/sql-code-and-javascript-code.md#important-notes). (NEO-86540)

### Fehlerbehebungen {#fixes-8-9-1}

* Es wurde ein Problem behoben, bei dem die Datenbankstruktur nach sysFilter-Änderungen nicht aktualisiert werden konnte. (NEO-93306)
* Es wurde ein Problem behoben, bei dem dynamische Berichtsdaten nach der Migration fehlten. (NEO-92962)
* Fehlerkorrektur - Der Versandstatus wird jetzt korrekt aktualisiert. (NEO-92908)
* Es wurde ein Problem im Zusammenhang mit der Databricks-FDA-Nutzungskatalogbeschränkung behoben. (NEO-92900)
* Fehlerkorrektur - HTML-Layout-Fehler auf dem Windows-Desktop von Outlook treten jetzt nicht mehr auf. (NEO-92611)
* Fehlerkorrektur - Die Datenintegrität funktioniert jetzt einwandfrei, wenn nach einem Upgrade Bereitstellungs-Primärschlüssel auf der Mid-Instanz dupliziert werden. (NEO-92424)
* Fehlerkorrektur - Links können jetzt im Dialogfeld Tracking &amp; Bilder in einem Versand deaktiviert werden. (NEO-92381)
* Es wurde ein Problem behoben, bei dem die Funktion nms.subscription.RecipientSubscribe() bei Massenabonnements nicht funktionierte. (NEO-92308)
* Fehlerkorrektur - Versandfehler treten jetzt nicht mehr auf, wenn Versandteile nach einem Upgrade fehlen. (NEO-92278)
* Fehlerkorrektur - Im Tracking-Workflow werden Tracking-Indikatoren jetzt zuverlässig aktualisiert, wenn doppelte Statusfehler und SQL-Syntaxfehler vorhanden sind. (NEO-92239)
* Es wurde ein Problem behoben, bei dem Auflistungsfeldbeschriftungen in über einen Workflow erstellten Listen fehlten oder falsch angezeigt wurden, wenn dbEnum-Felder verwendet wurden. (NEO-91158)
* Es wurde ein Problem behoben, bei dem das Dialogfeld zum Veröffentlichen/Rückgängigmachen der Veröffentlichung nicht geschlossen und eingefroren wurde. (NEO-91038)
* Fehlerkorrektur - Empfänger mit dem Status „Vom Dienstleister berücksichtigt“ haben jetzt keine Probleme mehr. (NEO-90927)
* Es wurde ein Problem behoben, bei dem die (Abmelde-)Herkunft für Opt-out-Links fehlte. (NEO-90714)
* Fehlerkorrektur - Beim Hinzufügen von Coupons ist die Versandvorbereitung nicht mehr fehlgeschlagen. (NEO-90547)
* Es wurde ein Problem behoben, bei dem die Anzahl der Einfüge-Zurückweisungen nicht korrekt auf der Registerkarte Audit angezeigt wurde. (NEO-90318)
* Es wurde ein Problem behoben, bei dem die heruntergeladene PDF des Hotclick-Berichts fehlerhaft war. (NEO-89954)
* Es wurde ein SSL-Fehler behoben, der nach einem Upgrade auftrat und beim Lesen von Fehlern zu einem unerwarteten ENOF führte. (NEO-89108)
* Es wurde ein Problem behoben, bei dem nach einem Upgrade keine Daten in einem Datenschema abgefragt werden konnten. (NEO-88663)
* Fehlerkorrektur - Beim Verketten eines „char“-Felds in PostgreSQL 15 tritt jetzt kein Fehler mehr auf. (NEO-88028)
* Fehlerkorrektur - Beim Speichern oder Duplizieren der Vorlage ändert sich jetzt nicht mehr die Reihenfolge der Versandvorlagenvariablen. (NEO-87845)
* Es wurde ein Problem behoben, bei dem das Erstellen eines neuen Datenbibliotheksschemas zum Absturz der Web-Schnittstelle führte. (NEO-87816)
* Es wurde ein Problem behoben, bei dem Segment-Codes für Komplement-Sets in der Deduplizierungsaktivität nicht korrekt funktionierten. (NEO-87711)
* Es wurde eine Installationspaketoption hinzugefügt, für die die X11-Abhängigkeit nicht erforderlich ist. (NEO-87471)
* Es wurde ein Problem behoben, bei dem Segment-Codes nicht in dynamischen Berichten verwendet werden konnten. (NEO-87276)
* Es wurde ein Problem behoben, bei dem Workflows in der Aktivität Daten-Update hängen blieben. (NEO-87252)
* Es wurde ein Problem behoben, bei dem BigQuery eine falsche Zeitzone verwendete. (NEO-86622)
* Fehlerkorrektur - Bei der Auswertung des Skripts „mcSynch_mcExec1/jsReplicateUrl“ tritt jetzt kein JavaScript-Fehler mehr auf. (NEO-86553)
* Es wurde ein Problem behoben, bei dem aufgrund einer falschen Kennungsberechnungsmethode doppelte Ereignisse in der eventHistory-Tabelle auftraten. (NEO-86544)
* Es wurde ein Problem behoben, bei dem die Registerkarte Erweitert beim Kopieren für iOS Push nicht angezeigt wurde. (NEO-86231)
* Es wurde ein Problem behoben, bei dem der Workflow Referenztabellen replizieren beim Replizieren des nms:delivery-Schemas fehlgeschlagen ist. (NEO-85884)
* Fehlerkorrektur - Beim Senden von Sendungen treten jetzt keine Domain-Fehler mehr auf, die den MXIP-Adressen entsprechen. (NEO-85238)
* Es wurde ein Problem behoben, bei dem technische Versandvorlagen nach Änderungen an Optionen nicht aktualisiert wurden. (NEO-84149)
* Fehlerkorrektur - Im vordefinierten Workflow Abrechnung tritt jetzt kein Fehler mehr auf. (NEO-83624)
* Es wurde ein Problem behoben, bei dem Duplikate nur anhand des Primärschlüssels der Zieldatensätze ausgeschlossen wurden. (NEO-82910)
* Es wurden Diskrepanzen in den Berichten der Web-Benutzeroberfläche von Campaign behoben, bei denen Tracking-Statistiken im Vergleich zur Client-Konsole andere Werte angezeigt haben. (NEO-82339)
* Es wurde ein Problem behoben, bei dem sich das Datum der letzten Änderung auch dann änderte, wenn der Datensatz in der Aktivität Daten-Update nicht aktualisiert werden sollte. (NEO-82002)
* Es wurde ein Problem behoben, bei dem das Hinzufügen neuer Attribute zu einer Liste dazu führte, dass Workflows, die die Liste lesen, fehlschlugen. (NEO-80258)
* Es wurde ein Problem behoben, bei dem der Bericht Tracking-Indikatoren falsche Werte für einzelne Öffnungen anzeigte. (NEO-79466)
