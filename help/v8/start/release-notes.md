---
title: Versionshinweise zu Campaign v8
description: Neueste Version von Campaign v8
feature: Release Notes
exl-id: 7cf8111d-9f3a-46a4-813a-d4e43a1d1471
TQID: 'https://experienceleague.adobe.com/Zdo52RLQFbxlRNgE54yLDn3yAMmmOqxKyRhnCJa0Xwg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 756c44a41a1e0020f33ea6690189d5b91140e861
workflow-type: tm+mt
source-wordcount: '220'
ht-degree: 23%
---
# Neueste Versionen {#latest-release}

Auf dieser Seite werden neue Funktionen, Verbesserungen und Fehlerbehebungen der **neuesten Campaign v8-Versionen** (Konsole) aufgelistet. Weitere Informationen zu Campaign-Versionen und -Upgrades finden Sie auf [dieser Seite](upgrades.md). Weitere Versionen sind im Abschnitt „Frühere Versionen“ dieser Dokumentation aufgeführt.

## Version 8.10.1 {#release-8-10-1}

>[!NOTE]
>
>Version 8.10.1 ist eine Version mit begrenzter Verfügbarkeit (Limited Availability, LA).

_26. November 2026_

### Funktionen {#features-8-10-1}

<!--
* **Secure storage of encryption keys**: The XtkKey and XtkSecretKey encryption keys are now moved out of the Campaign database to a dedicated secure key store, separating encryption keys from the data they protect. Compatibility with existing encrypted data is preserved. This feature is disabled by default. Contact Adobe to enable it. (NEO-98166)
* **Encryption of stored personal data (PII)**: This release adds encryption for supported delivery-related PII, including preparation data, quarantines and real-time event data, across FFDA Marketing, Mid-sourcing and Message Center instances. It uses securely managed encryption keys and works with the encryption you already use for the tables you own. This opt-in feature is disabled by default. Contact Adobe to enable it. It is currently not supported on non-FFDA instances or instances with Dynamic Reporting enabled. (NEO-97802)
-->
* **Lesefilter für verknüpfte Schemata**: Lesebeschränkungen auf Schemaebene gelten jetzt auch für Daten, auf die über verknüpfte Schemata zugegriffen wird, einschließlich Workflow-Abfragen und Anreicherungen. Zuvor wurden diese Filter nur angewendet, wenn das geschützte Schema die Hauptabfragedimension war. Diese Funktion ist standardmäßig deaktiviert. Um sie in einer Instanz zu aktivieren, erstellen Sie die Option **FeatureFlag_XtkQuery_ApplySysFilterOnLinks** mit dem Wert 1. (NEO-86385)

### Verbesserungen {#improvements-8-10-1}

* Die Speichernutzung für Amazon S3-Uploads wurde reduziert. Mehrteilige Upload-Daten werden jetzt direkt von der Festplatte gestreamt, anstatt im Speicher gepuffert zu werden, was verhindert, dass die Speichernutzung mit der Größe der exportierten Datei zunimmt. (NEO-96666)
* Die Kampagnenausführung wurde verbessert. Kontinuierliche Sendungen, die bereits gestartet wurden, erneut versucht wurden, pausiert wurden oder abgebrochen wurden, werden nicht mehr als laufende Aufträge gezählt, wodurch unnötige Verzögerungen bei der Kampagnenausführung vermieden werden. (NEO-98699)

### Fehlerbehebungen {#fixes-8-10-1}

* Es wurde ein Problem behoben, bei dem Überlagerungen im Klickbericht für Links mit HTML-Dezimalzeichenverweisen fehlten. Das tatsächliche Klick-Tracking und die Zählung waren davon nicht betroffen. (NEO-95898)
