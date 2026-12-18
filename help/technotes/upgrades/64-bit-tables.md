---
title: 64-Bit-Schemata
description: Erfahren Sie mehr über 64-Bit-Schemata in Adobe Campaign v8 für migrierte Campaign Standard-Kunden
feature: Technote
role: Admin
exl-id: ab5f01fd-4ad5-46e9-b132-011fe0f7bbd2
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: ab81f6c3-9317-564f-af92-6670a8784294
    internal-label: Technote
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '216'
ht-degree: 14%
---
# 64-Bit-Schemata {#sixty-four-bit-tables}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, welche Einschränkungen für die 64-Bit-Schemata gelten und welche Schemata und Attribute von 32 auf 64 Bit geändert wurden, damit Sie feststellen können, welche Tabellen sich beim Übergang von Campaign Standard zu Campaign v8 geändert haben.

>[!ENDSHADEBOX]

Um den Übergang von Campaign Standard zu Campaign v8 zu erleichtern, wurden mehrere Tabellen von 32 auf 64 Bit geändert. Campaign Standard unterstützt 64-Bit-PK in mehreren vordefinierten Schemata, während Campaign v8 in den meisten Schemata 32-Bit-PK unterstützt.

## Einschränkungen

* Diese technische Änderung gilt nur für Kunden, die von Campaign Standard migrieren.
* Schema- und Broadlog-Erweiterung werden in 64 Bit nicht unterstützt. Es bleibt in 32 Bit.
* Protokolle zu Sendungen an technische Benutzende sind in Campaign v8 nicht verfügbar.
* Es wird nur PostgreSQL unterstützt.

## Geänderte Schemata

Im Folgenden finden Sie die Liste der Schemata, die auf 64 Bit geändert wurden, und ihrer geänderten Attribute.

| Schemaname | Name des Attributs |
|--- |--- |
| nms:broadLogRcp | ID |
| nms:trackingLogRcp | ID |
| nms:excludeLogRcp | ID |
| nms:broadLogVisitor | ID |
| nms:trackingLogVisitor | ID |
| nms:propositionRcp | interactionId |
| nms:propositionVisitor | interactionId |
| nms:webTrackingLog | ID |
| nms:tmpBroadcast | message-id |
| nms:tmpMarketingPressure | message-id |
| nms:tmpBroadcastExclusion | message-id |
| nms:tmpBroadcastPaper | message-id |
| nms:broadLogAppSubRcp | ID |
| nms:trackingLogAppSubRcp | ID |
| nms:excludeLogAppSubRcp | ID |
| nms:webEvent | broadLogSrc-id, broadLogRemote-id |
| nms:broadLogMid | mktBroadLogId |
| nms:mirrorPageSearch | remoteMessageId |
