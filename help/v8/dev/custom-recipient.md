---
title: Ändern der standardmäßigen Empfängertabelle
description: Erfahren Sie, wie Sie mit einer benutzerdefinierten Empfängertabelle arbeiten.
feature: Custom Resources, Profiles, Configuration
version: Campaign v8, Campaign Classic v7
role: User, Developer
level: Intermediate, Experienced
exl-id: 0b71c76b-03d9-4023-84fc-3ecc0df9261b
TQID: 'https://experienceleague.adobe.com/W67Z2xVEBDpju5xlL2WiE5ZTzvrFmhuByMvfPb4x6nM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: a2002dba-5e37-4dff-8e04-1cc3ec73558c
    internal-label: Custom resources
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '698'
ht-degree: 10%
---
# Verwenden einer benutzerdefinierten Empfängertabelle{#gs-ac-custom-recipient}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wann Sie eine benutzerdefinierte Empfängertabelle verwenden sollten, um Aktualisierungen an und aus der Campaign-Datenbank zu vermeiden, wie Sie Ihre Instanz konfigurieren und welche Empfehlungen und Einschränkungen gelten.

>[!ENDSHADEBOX]

Adobe Campaign umfasst eine integrierte Profitabelle: **nmsRecipient**. Diese Tabelle beinhaltet eine Reihe vordefinierter Felder und Tabellen, die sich leicht erweitern lassen. Weitere Informationen zu dieser Tabelle finden Sie in [Integrierte Profiltabelle](datamodel.md#ootb-profiles).

Die integrierte Tabellenerweiterung bietet Flexibilität, ermöglicht jedoch nicht das Entfernen einiger nicht verwendeter Felder oder Links. Wenn Ihr Datenmodell deutlich von der in Campaign integrierten Empfängertabellenstruktur abweicht oder Sie über eine große Anzahl von Profilen verfügen, kann daher die Verwendung einer benutzerdefinierten Empfängertabelle sinnvoll sein.  Bei ihrer Implementierung ist allerdings gewisse Vorsicht geboten.

Mithilfe einer benutzerdefinierten (oder externen) Empfängertabelle kann Campaign Daten aus einer externen Datenbank als Satz von Profilen für Sendungen verarbeiten. Damit können Sie:

* Vermeidung von Aktualisierungsströmen in die und aus der Campaign-Datenbank: Die Daten dieser Tabelle können direkt über die Datenbank-Engine aktualisiert werden, die sie hostet.
* Lassen Sie die Prozesse, die in der vorhandenen Datenbank ausgeführt werden, unverändert.
* Verwenden Sie eine Profildatenbank mit einer nicht standardmäßigen Struktur und senden Sie sie an Profile, die in verschiedenen Tabellen mit verschiedenen Strukturen gespeichert sind, indem Sie eine einzige Instanz verwenden.
* Vermeiden Sie Änderungen oder Wartungsarbeiten beim Aktualisieren der Campaign-Datenbank.
* Vermeiden Sie die integrierte Empfängertabelle, wenn Sie die meisten ihrer Felder nicht benötigen oder wenn Ihr Datenbankmodell nicht auf die Empfänger zentriert ist. Bei einer großen Anzahl von Profilen ist eine Tabelle mit wenigen Feldern ebenfalls effizienter.

Um das in diesem Abschnitt vorgestellte Material zu verstehen, sind gute Kenntnisse der Prinzipien des Bildschirm- und Schemaentwurfs erforderlich.

## Konfigurieren Ihrer Instanz {#configure-custom-recipient}

Auf den folgenden Seiten werden die wichtigsten Punkte bei der Zuordnung Ihrer Tabellen in Campaign, die Konfiguration für die Ausführung von Sendungen anhand einer beliebigen Tabelle und die Anleitung für Benutzerinnen und Benutzer, die Schnittstellen abfragen, beschrieben, die genauso praktisch sind wie die mit der integrierten Empfängertabelle verfügbaren:

* [Schemamerkmale](../configuration/schema-characteristics.md)
* [Zielgruppen-Mapping](../configuration/target-mapping.md)
* [Konfigurieren der Benutzeroberfläche](../configuration/configuring-the-interface.md)
* [Testadressen](../configuration/seed-addresses.md)
* [Erstellen von Filtern](../configuration/creating-filters.md)
* [Erstellen einer Profilliste mit einem Workflow](../configuration/creating-a-profile-list-with-a-workflow.md)
* [Workflows verwalten](../configuration/managing-workflows.md)
* [Verwalten von Berichten](../configuration/managing-reports.md)

## Empfehlungen und Einschränkungen {#recommendations-and-limitations}

Die Verwendung einer benutzerdefinierten Empfängertabelle weist die folgenden Einschränkungen auf:

* Campaign unterstützt nicht mehrere Empfängerschemata, so genannte Zielgruppenschemata, die mit demselben Broadlog- und/oder Trackinglog-Schema verknüpft sind. Dies kann ansonsten zu Anomalien bei der späteren Datenabstimmung führen.

  Die folgende Grafik zeigt die erforderliche relationale Struktur für jedes benutzerdefinierte Empfängerschema:

  ![](assets/custom_recipient_limitation.png)

  Wir empfehlen:

  * Die **[!UICONTROL nms:BroadLogRcp]**- und **[!UICONTROL nms:TrackingLogRcp]**-Schemata werden den vorkonfigurierten **[!UICONTROL nms:Recipientschema]** zugewiesen. Diese beiden Protokolltabellen sollten nicht mit einer zusätzlichen benutzerdefinierten Empfängertabelle verknüpft werden.
  * Definieren von dedizierten benutzerdefinierten Broadlog- und Trackinglog-Schemata für jedes neue benutzerdefinierte Empfängerschema. Dies kann automatisch erfolgen, wenn Sie das Zielgruppen-Mapping einrichten. Siehe [Zielgruppen-Mapping](../configuration/target-mapping.md).

* Die im Produkt angebotenen Standard-**[!UICONTROL Services und Abonnements]** können nicht verwendet werden. Der in [diesem Abschnitt](../start/subscriptions.md) beschriebene Vorgang ist daher nicht anwendbar.

* Die Verknüpfung mit der Tabelle **[!UICONTROL Besucher]** funktioniert nicht. Um das Modul **[!UICONTROL Social-Media-Marketing]** verwenden zu können, müssen Sie den Speicherschritt so konfigurieren, dass er auf die richtige Tabelle verweist. Ebenso müssen Sie bei Verwendung von Verweisfunktionen die standardmäßige Vorlage für die erste Nachrichtenübertragung anpassen.

* Profile können nicht manuell zu einer Liste hinzugefügt werden. Das in [diesem Abschnitt](../audiences/create-audiences.md) beschriebene Verfahren ist daher ohne eine zusätzliche Konfiguration nicht anwendbar.

  >[!NOTE]
  >
  >Empfängerlisten können weiterhin mithilfe von Workflows erstellt werden. Siehe [Profilliste mit einem Workflow erstellen](../configuration/creating-a-profile-list-with-a-workflow.md).

Überprüfen Sie auch die in den verschiedenen vordefinierten Konfigurationen verwendeten Standardwerte: Je nach den von Ihnen verwendeten Funktionen müssen mehrere Anpassungen vorgenommen werden. Beispiel:

* Bestimmte Standardberichte, insbesondere die von **Interaction** und den **Mobile Apps**, müssen neu entwickelt werden. Siehe [Berichte verwalten](../configuration/managing-reports.md).
* Die Standardkonfigurationen bestimmter Workflow-Aktivitäten verweisen auf die Standard-Empfängertabelle (**[!UICONTROL nms:recipient]**). Ändern Sie diese Konfigurationen, wenn Sie eine externe Empfängertabelle verwenden. Siehe [Workflows verwalten](../configuration/managing-workflows.md).
* Der standardmäßige Abmelde-Link **[!UICONTROL Personalisierungsblock]** muss angepasst werden.
* Das Zielgruppen-Mapping der Standard-Versandvorlagen muss geändert werden.
* V4-Formulare sind nicht mit einer externen Empfängertabelle kompatibel: Sie müssen Web-Anwendungen verwenden.