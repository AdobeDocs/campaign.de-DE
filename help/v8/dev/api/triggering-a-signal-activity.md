---
title: Auslösen einer Signalaktivität
description: Erfahren Sie, wie Sie mit APIs eine Signalaktivität auslösen können.
audience: developing
content-type: reference
topic-tags: campaign-standard-apis
role: Developer
level: Experienced
exl-id: 9f94e98f-fe04-4369-8946-1380e02cdece
TQID: 'https://experienceleague.adobe.com/dBlJVUgC7x6qy7aztj9BLEL9aHnPsLlODzIwI0Ao8QE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '360'
ht-degree: 75%
---
# Auslösen einer Signalaktivität {#triggering-a-signal-activity}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine GET-Anfrage zum Abrufen der Trigger-URL und einer POST-Anfrage mit den Quell- und Parameterattributen ausführen, damit Sie Ihre Campaign-Automatisierungen einfach in Ihr externes System integrieren können.

>[!ENDSHADEBOX]

In einem Adobe Campaign Standard-Workflow kann es eine oder mehrere **externe Signalaktivitäten** geben. Bei diesen Aktivitäten handelt es sich um &quot;Listener&quot;, die auf ihre Auslösung warten.

Mit Campaign Standard-APIs können Sie eine **externe Signalaktivität** auslösen, um einen Workflow aufzurufen. Der API-Aufruf kann Parameter enthalten, die in die Ereignisvariablen des Workflows aufgenommen werden (einen Zielgruppennamen, einen zu importierenden Dateinamen, einen Teil des Nachrichteninhalts usw.). Auf diese Weise lassen sich Ihre automatisch durchgeführten Campaign-Prozesse einfach mit einem externen Datensystem integrieren.

>[!NOTE]
>
>Externe Signalaktivitäten können nicht öfter als alle 10 Minuten ausgelöst werden, und der Ziel-Workflow muss bereits ausgeführt werden.

Gehen Sie zur Auslösung eines Workflows wie folgt vor:

1. Führen Sie für den Workflow eine **GET**-Anfrage aus, um die URL des Auslösers für eine externe Signalaktivität abzurufen.

   `GET https://mc.adobe.io/<ORGANIZATION>/campaign/workflow/execution/<workflowID>`

1. Führen Sie eine **POST**-Anfrage für die zurückgegebene URL aus, um die Signalaktivität auszulösen, wobei der Parameter **&quot;Quelle&quot;** in der Payload enthalten ist. Dieses Attribut ist obligatorisch. Sie können damit die auslösende Anfragequelle angeben.

Wenn Sie den Workflow mit Parametern aufrufen möchten, fügen Sie sie mit dem Attribut **&quot;Parameter&quot;** in die Payload ein. Die Syntax besteht aus dem Namen des Parameters gefolgt von seinem Wert (folgende Typen werden unterstützt: **Zeichenfolge**, **Zahl**, **Boolescher Wert** und **Datum/Uhrzeit**).

```bash
  -X POST <TRIGGER_URL>
  -H 'Authorization: Bearer <ACCESS_TOKEN>' \
  -H 'Cache-Control: no-cache' \
  -H 'X-Api-Key: <API_KEY>' \
  -H 'Content-Type: application/json;charset=utf-8' \
  -H 'Content-Length:79' \
  -i
  -d {
  -d    "source":"<SOURCE>",
  -d    "parameters":{
  -d      "<PARAMETER_NAME":"<PARAMETER_VALUE>",
  -d      "<PARAMETER_NAME":"<PARAMETER_VALUE>",
  -d      "<PARAMETER_NAME":"<PARAMETER_VALUE>",  
  -d      "<PARAMETER_NAME":"<PARAMETER_VALUE>"
  -d    }
  -d }
```

>[!NOTE]
>
>Stellen Sie beim Hinzufügen eines Parameters zur Payload sicher, dass die Werte **Name** und **Typ** mit den in der externen Signalaktivität deklarierten Daten übereinstimmen. Darüber hinaus darf die Payload-Größe 64 KB nicht überschreiten.

<br/>

***Beispielanfrage***

Führen Sie eine GET-Anfrage für den Workflow durch.

```bash
-X GET https://mc.adobe.io/<ORGANIZATION>/campaign/workflow/execution/<workflowID> \
-H 'Content-Type: application/json' \
-H 'Authorization: Bearer <ACCESS_TOKEN>' \
-H 'Cache-Control: no-cache' \
-H 'X-Api-Key: <API_KEY>'
```

Es werden die Signalaktivität des Workflows und die zugehörige Auslöser-URL zurückgegeben.

```json
{
"PKey": "<PKEY>",
"activities": {
  "activity": {
    "signal1": {
      ...
      "trigger": {
        "href": "https://mc.adobe.io/<ORGANIZATION>/campaign/workflow/execution/<PKEY>/activities/activity/<PKEY>/trigger/"
        },
        ...
      }
    }
  }
}
```

Um eine Signalaktivität auszulösen, führen Sie eine POST-Anfrage für die Auslöser-URL mit der &quot;Quelle&quot; aus. Fügen Sie die Attribute für &quot;Parameter&quot; hinzu, wenn Sie den Workflow mit Parametern aufrufen möchten.

```bash
-X POST https://mc.adobe.io/<ORGANIZATION>/campaign/workflow/execution/<PKEY>/activities/activity/<PKEY>/trigger \
-H 'Content-Type: application/json' \
-H 'Authorization: Bearer <ACCESS_TOKEN>' \
-H 'Cache-Control: no-cache' \
-H 'X-Api-Key: <API_KEY>' \
-i
-d '{
-d "source":"API",
-d "parameters":{
-d    "audience":"audience",
-d    "email":"anna.varney@mail.com",
-d    "template":"05",
-d    "contentURL":"http://www.adobe.com/de",
-d    "test":"true",
-d    "segmentCode":"my segment",
-d    "attribute":"2019-04-03 08:17:19.100Z"}
-d  }'
```

<!-- + réponse -->

Wenn einer der Parameter nicht in der externen Signalaktivität deklariert ist, gibt die POST-Anfrage den folgenden Fehler zurück; dabei wird angegeben, welcher Parameter fehlt.

```text
RST-360011 An error has occurred - please contact your administrator.
'contentURL' parameter isn't defined in signal activity.
XTK-170006 Unable to parse expression 'HandleTrigger(@name, $(source), $({parameters}))'.
RST-360000 Error while assessing 'HandleTrigger(@name, $(source), $({parameters}))' expression ('xtk:workflow:execution/activities/signal/trigger' resource)
```
