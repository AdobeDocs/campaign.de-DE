---
title: Nachverfolgen von personalisierten Links
description: Erfahren Sie, wie Sie personalisierte Links in E-Mails verfolgen
feature: Personalization
role: User
level: Beginner
exl-id: d0e00b40-e7dd-4484-b37c-fd3f3ac70fda
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/db52FJQfk-8DNGpeaGfqvs-SSXNbgngxpqUNzWqNfrc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 13af5358-448e-5a4a-850b-0db592bb0f8f
    internal-label: Personalization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '676'
ht-degree: 46%
---
# Nachverfolgen von personalisierten Links {#tracking-personalized-links}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Anweisungen zur Vorab-Bearbeitung schreiben, die URL-Erkennung verstehen, URL-Parameter kodieren und mit foreach schleifen können, damit Sie die Links verfolgen können, die Personalisierung in Ihrem E-Mail-Inhalt enthalten.

>[!ENDSHADEBOX]

Die Links in E-Mail-Inhalten, die eine Personalisierung enthalten, benötigen eine bestimmte Syntax, um nachverfolgt zu werden.

Durch die Verwendung von JavaScript in E-Mail-Inhalten (HTML oder Text) können Sie dynamische Inhalte mit zwei Einschränkungen generieren und an die Empfänger senden:

* Das Skript kann nicht direkt auf die Datenbank zugreifen (SQL-Funktionen und API-Funktionen sind nicht verfügbar),
* Adobe Campaign muss in der Lage sein, URLs zu erkennen, damit Links verfolgt werden können.

## Anweisungen zur Vorab-Bearbeitung {#pre-processing-instructions}

Sie können spezifische Anweisungen zur Vorab-Bearbeitung hinzufügen, um die URL zu skripten und zu tracken. Diese Anweisungen müssen in JavaScript geschrieben werden und mit `<%@` beginnen.

Beispiel:

```html
<%@ value object="myObject" xpath="@myField" %>
```

Diese Anweisung ruft den Wert des Felds `myField` aus dem Objekt `myObject` ab.

## URL-Erkennung {#url-detection}

Zur Tracking-Erkennung bettet Adobe Campaign [Tidy](https://www.html-tidy.org/) ein, um die HTML-Quelle zu analysieren und das Muster zu erkennen. Es werden alle URLs des Inhalts aufgelistet, damit sie einzeln verfolgt werden können. Adobe Campaign verwendet wiederum Tidy, um die URL (`http://myurl.com`) durch eine URL zu ersetzen, die auf den Weiterleitungs-Server von Adobe Campaign verweist.

Zum Beispiel wird im ursprünglichen Inhalt `http://myurl.com/a.php?name=<%=escapeUrl(recipient.lastName)%>` für einen bestimmten Empfänger durch `http://emailing.customer.com/r/?id=h617791,71ffa3,71ffa8&p1=CustomerName` ersetzt.

Wobei:

* &quot;h&quot; bedeutet HTML-Inhalt (oder &quot;t&quot; für Textinhalte).
* 617791 ist die Nachrichtenkennung/BroadLog-Kennung (hexadezimal).
* 71ffa3 ist die NmsDelivery-Kennung (hexadezimal).
* 71ffa8 ist die NmsTrackingUrl-Kennung (hexadezimal).
* p1, p2 usw. sind alle Parameter, die in der URL ersetzt werden sollen.

### Beispiel einer Nichterkennung {#non-detection-example}

`<%= getURL("http://mynewsletter.com") %>` funktioniert und sendet den eigentlichen Inhalt der Web-Seite per E-Mail an die Empfänger. Es wird jedoch keiner der Links verfolgt. Der Grund dafür ist, dass der MTA `"<%=getURL(..."` für jede E-Mail vor dem Senden ausführt. Dies kann für jeden Empfänger unterschiedlich sein, weswegen Adobe Campaign die zu verfolgenden URLs nicht kennt und ihnen eine Tag-ID zuweist.

Wenn die herunterzuladende Seite für alle Empfängerinnen und Empfänger identisch ist, empfiehlt es sich, Folgendes zu verwenden:

```html
<%@ include url="http://mynewsletter.com" %>
```

In diesem Fall wird die Seite während der Analyse vor der Tracking-Erkennung heruntergeladen. Dadurch kann Adobe Campaign die Links ermitteln, eine Tag-ID zuweisen und sie verfolgen.

### Empfohlenes Muster {#recommended-pattern}

Nach der Verarbeitung von `<%@` Anweisungen sollte die zu verfolgende URL die folgende Syntax aufweisen:

```xml
<a href="http://myurl.com/a.php?param1=aaa&param2=<%=escapeUrl(recipient.xxx)%>&param3=<%=escapeUrl(recipient.xxx)%>">
```

>[!IMPORTANT]
>
>Alle anderen Muster werden von Adobe nicht unterstützt und sollten vermieden werden, um potenzielle Sicherheitslücken zu verhindern.

## URL-Parameter {#url-parameters}

Um sicherzustellen, dass personalisierte URLs korrekt verfolgt werden, müssen Sie die Funktion `escapeUrl()` oder die entsprechende Kodierungsmethode für die Parameter in Ihren URLs verwenden.

**Beispiel:**

```xml
<a href="http://myurl.com/a.php?name=<%=escapeUrl(recipient.lastName)%>">Click here</a>
```

Dadurch wird sichergestellt, dass der personalisierte Parameter von Adobe Campaign korrekt codiert und verfolgt wird.

## Schleife mit `<%@ foreach %>` {#foreach}

Mit der Anweisung `<%@ foreach %>` können Sie Arrays von Objekten durchlaufen, die in den Versand geladen wurden, um einzelne Links zu den Objekten zu verfolgen.

### Syntax

```html
<%@ foreach object="myObject" xpath="myLink" index="3" item="myItem" %>
  <!-- Content to repeat -->
<%@ end %>
```

**Parameter:**

* **`object`**: Name des Objekts, von dem aus gestartet werden soll (normalerweise ein zusätzliches Scriptobjekt, es kann sich jedoch auch um einen Versand handeln)
* **`xpath`** (optional): XPath der Sammlung, die durchlaufen werden soll. Der Standardwert ist &quot;.“, was bedeutet, dass das Objekt das Array ist, in dem eine Schleife erzeugt werden soll
* **`index`** (optional): Wenn xpath nicht &quot;.“ ist und Objekt ist ein Array selbst, Elementindex des Objekts (beginnt bei 0)
* **`item`** (optional): Name eines neuen Objekts, auf das über `<%@ value %>` in der foreach-Schleife zugegriffen werden kann. Standard ist der Name der Relation im Schema

### Beispiel

Laden Sie in den Versandeigenschaften/der Versandpersonalisierung ein Array von Artikeln und eine Beziehungstabelle zwischen Empfänger und Artikeln.

Sie können Links zu diesen Artikeln mit individuellem Tracking anzeigen:

```html
<%@ foreach object="articleList" item="article" %>
  <a href="http://example.com/article.jsp?id=<%@ value object="article" xpath="@id" %>">
    <%@ value object="article" xpath="@title" %>
  </a>
<%@ end %>
```

Auf diese Weise kann Adobe Campaign verfolgen, auf welchen Artikel die einzelnen Empfänger geklickt haben, anstatt nur zu verfolgen, dass auf einen Artikellink geklickt wurde.

## Best Practices {#best-practices}

* Verwenden Sie immer die Funktion `escapeUrl()` für dynamische URL-Parameter
* Verwenden Sie `<%@ foreach %>`, wenn Sie einzelne Elemente in Sammlungen verfolgen müssen
* Testen des Trackings vor dem Versand, um sicherzustellen, dass alle Links ordnungsgemäß funktionieren
* Überprüfen, ob personalisierte Links im Versandinhalt korrekt formatiert sind
* Überprüfen Sie die Trackinglogs, um sicherzustellen, dass personalisierte Parameter korrekt erfasst werden

## Verwandte Themen {#related-topics}

* [Erfahren Sie, wie Sie verfolgte Links konfigurieren](tracked-links.md)
* [Erfahren Sie, wie Sie URL-Tracking-Optionen konfigurieren](url-tracking.md)
* [Erfahren Sie, wie Sie Personalisierungsfelder hinzufügen](personalization-fields.md)

