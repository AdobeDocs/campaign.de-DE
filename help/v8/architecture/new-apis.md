---
title: Neue APIs in Campaign v8
description: Neue APIs in Campaign v8
feature: Architecture, API, FFDA
role: Developer
level: Intermediate
exl-id: dd822f88-b27d-4944-879c-087f68e79825
TQID: 'https://experienceleague.adobe.com/QH0Vnh9hi9bHuaY16UTn26NkuIIsb04dyNMhzkrpVdQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
  - id: bae31391-3416-5fbd-bc4b-2cdcae2922db
    internal-label: Architecture
  - id: 702a1f63-4da5-5981-83b3-4d5b14e90420
    internal-label: FFDA
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '535'
ht-degree: 57%
---
# Spezifische FFDA-Kampagnen-APIs{#gs-new-api}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die APIs xtk.session.ingest und xtk.session.ingestExt in einem Workflow- oder SOAP-Aufruf zum Einfügen, Aktualisieren oder Löschen von Daten verwenden können, damit Sie Daten zwischen der lokalen Campaign-Datenbank und der Cloud-Datenbank in einer Enterprise (FFDA)-Bereitstellung verwalten können.

>[!ENDSHADEBOX]

Im Kontext einer [Enterprise (FFDA)-Bereitstellung](enterprise-deployment.md) verfügt Campaign v8 über zwei konkrete APIs zum Verwalten von Daten zwischen der lokalen Campaign-Datenbank und der Cloud-Datenbank. Voraussetzungen für ihre Verwendung sind die Aktivierung des Staging-Mechanismus im Schema. [Weitere Informationen](staging.md)

* Aufnahme-API: **xtk.session.ingest**

  Diese API ist nur für die Dateneinfügung geeignet. [Weitere Informationen](#data-insert-api)

* Datenaktualisierungs-/Löschungs-API: **xtk.session.ingestExt**

  Mit dieser API können Daten aktualisiert oder gelöscht werden. [Weitere Informationen](#data-update-api)

Ein dedizierter integrierter Workflow synchronisiert die Daten in der Cloud-Datenbank.

## Einfügen von Daten{#data-insert-api}

Die API **xtk.session.ingest** ist nur für die Dateneinfügung vorgesehen. Keine Aktualisierung/Löschung.

### Einfügen ohne Abstimmung{#insert-no-reconciliation}

**In einem Workflow**

Verwenden Sie den folgenden Code in einer **JavaScript-Code**-Aktivität, um Daten ohne Abstimmung in die Cloud-Datenbank einzufügen:

```javascript
var xmlStagingSampleTable = <sampleTableStg
                                testcol1="testValue1"
                                testcol2="testValue2"
                                xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;
strUuid = xtk.session.Ingest(xmlStagingSampleTable);
logInfo(strUuid);
```

Nach Ausführung des Workflows wird die Staging-Tabelle erwartungsgemäß befüllt.

**Von einem SOAP-Aufruf**

1. Fordern Sie den Authentifizierungs-Token an.
1. Lösen Sie die API aus. Die Payload ist:

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
       <urn:Ingest>
           <urn:sessiontoken>___xxxxxxx-xxxx-xxx-xxx-xxxxxxxxxxx</urn:sessiontoken>
           <urn:domDoc>
               <sampleTableStg
                   testcol1="Test Value 1 (from SOAP)"
                   testcol2="Test Value 2 (from SOAP)"
                   xtkschema="dem:sampleTableStg">
               </sampleTableStg>
           </urn:domDoc>
       </urn:Ingest>
   </soapenv:Body>
   </soapenv:Envelope>
   ```

1. Die UUID wird in der SOAP-Antwort zurückgesendet:

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default">
           <pstrSUuids xsi:type="xsd:string">e1e7c8b3-6f79-44da-a72d-49ed0f73db2c</pstrSUuids>
       </IngestResponse>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

Daher wird die Staging-Tabelle erwartungsgemäß befüllt.

![Inhalt der Staging-Schema-Beispieltabelle (Staging), in der vier Datensätze mit den Werten „Testspalte 1“ und „Testspalte 2“ aufgelistet sind](assets/no-reconciliation.png)

### Einfügen mit Abstimmung

**In einem Workflow**

Verwenden Sie den folgenden Code in einer **JavaScript-Code**-Aktivität, um Daten mit Abstimmung in die Cloud-Datenbank einzufügen:

```javascript
var xmlStagingSampleTable = <sampleTableStg  _key="@id" id="ABC12345"
                              testcol1="testValue1"
                              testcol2="testValue2"
                              xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;         
strUuid = xtk.session.Ingest(xmlStagingSampleTable);
logInfo(strUuid);
```

Nach Ausführung des Workflows wird die Staging-Tabelle erwartungsgemäß befüllt.

![Inhalt der Staging-Schema-Beispieltabelle (Staging) listet jetzt sechs Datensätze auf, einschließlich ABC12345 und ABDCD321](assets/with-reconciliation.png)


**Von einem SOAP-Aufruf**

1. Fordern Sie den Authentifizierungs-Token an.
1. Lösen Sie die API aus. Die Payload ist:

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
     <urn:Ingest>
        <urn:sessiontoken>___5e71f4bf-d38a-4ba8-ac15-35a958f7f138</urn:sessiontoken>
        <urn:domDoc>
           <sampleTableStg  _key="@id" id="ABDCD321"
                testcol1="Test Value 1 (from SOAP)"
                testcol2="Test Value 2 (from SOAP)"
                xtkschema="dem:sampleTableStg">
            </sampleTableStg>
        </urn:domDoc>
     </urn:Ingest>
    </soapenv:Body>
   </soapenv:Envelope>
   ```

1. In diesem Fall wird die UUID nicht an die Antwort zurückgegeben, da sie in der Payload bereitgestellt wurde. Die Antwort lautet:

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default">
           <pstrSUuids xsi:type="xsd:string"/>
       </IngestResponse>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

Daher wird die Staging-Tabelle erwartungsgemäß befüllt.

## Aktualisieren oder Löschen von Daten{#data-update-api}

Die API **xtk.session.IngestExt** ist für die Aktualisierung/Löschung von Daten optimiert. Zum Einfügen verwenden Sie **xtk.session.ingest**. Das Einfügen funktioniert, wenn sich der Datensatzschlüssel nicht in der Staging-Tabelle befindet.

### Einfügen/Aktualisieren

**In einem Workflow**

Verwenden Sie den folgenden Code in einer **JavaScript-Code**-Aktivität, um Daten in der Cloud-Datenbank zu aktualisieren:

```javascript
var xmlStagingRecipient = <sampleTableStg  _key="@id" id="ABC12345"
                              testcol1="testValue A (updated)"
                              testcol2="testValue B (updated)"
                              xtkschema="dem:sampleTableStg">
                            </sampleTableStg>;
xtk.session.IngestExt(xmlStagingRecipient);
```

Nach Ausführung des Workflows wird die Staging-Tabelle erwartungsgemäß aktualisiert.

![Staging-Tabelleninhalte, bei denen der Datensatz 12345ABC) jetzt testValue A (aktualisiert) und testValue B (aktualisiert) anzeigt](assets/updated-data.png)

**Von einem SOAP-Aufruf**

1. Fordern Sie den Authentifizierungs-Token an.
1. Lösen Sie die API aus. Die Payload ist:

   ```xml
   <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:xtk:session">
   <soapenv:Header/>
   <soapenv:Body>
       <urn:IngestExt>
           <urn:sessiontoken>___444cd168-a1e2-4fb6-a2a8-73be9f133489</urn:sessiontoken>
           <urn:domDoc>
           <sampleTableStg  _key="@id" id="ABDCD321"
                   testcol1="Test Value E (from SOAP)"
                   testcol2="Test Value F (from SOAP)"
                   xtkschema="dem:sampleTableStg">
               </sampleTableStg>
           </urn:domDoc>
       </urn:IngestExt>
   </soapenv:Body>
   </soapenv:Envelope>
   ```

1. Die SOAP-Antwort lautet:

   ```xml
   <SOAP-ENV:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:ns="urn:wpp:default" xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">
   <SOAP-ENV:Body>
       <IngestExtResponse SOAP-ENV:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/" xmlns="urn:wpp:default"/>
   </SOAP-ENV:Body>
   </SOAP-ENV:Envelope>
   ```

Als Ergebnis wird die Staging-Tabelle erwartungsgemäß aktualisiert.

## Abonnementverwaltung {#sub-apis}

Die Abonnementverwaltung in Campaign wird unter [Abonnements und Abmeldungen in Campaign verwalten](../start/subscriptions.md) beschrieben.

Die Eingabe von An- und Abmeldedaten beruht auf dem [Staging-Mechanismus](staging.md) in der lokalen Campaign-Datenbank. Abonnenteninformationen werden vorübergehend in Staging-Tabellen in der lokalen Datenbank gespeichert, und der Synchronisations-Workflow sendet diese Daten von der lokalen Datenbank an die Cloud-Datenbank. Aus diesem Grund sind die An- und Abmeldevorgänge **asynchron**. Opt-in- und Opt-out-Anfragen werden stündlich über einen bestimmten technischen Workflow verarbeitet. [Weitere Informationen](replication.md#workflows)


**Verwandte Themen**

* [Campaign JSAPI](https://experienceleague.adobe.com/de/tools/campaign-api){target="_blank"}
