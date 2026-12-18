---
title: Merkmale des SMS-Kanals
description: Erfahren Sie mehr über die Merkmale des SMS-Kanals.
feature: SMS
role: User
level: Intermediate
exl-id: abab6f15-43ea-42fc-817b-8dbd88df82f7
TQID: 'https://experienceleague.adobe.com/yFJm9nmEmvFg0UD9QwAo7wYMtO0-BNLmXsSfQqZ5YsA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1389'
ht-degree: 85%
---
# Merkmale des SMS-Kanals {#sms-channel}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, was SMS-MT, -MO und -SR sind, welche Informationen eine SMS enthält und wie Textkodierung und mehrteilige SMS funktionieren, damit Sie Fehler beheben können, indem Sie Bestätigungen von SR unterscheiden.

>[!ENDSHADEBOX]

## SMS-Typen {#sms-types}

Beim Senden von SMS über einen SMS-Provider kommen drei verschiedene Arten von SMS-Nachrichten vor:

* **SMS MT (Mobile Terminated)**: Hierbei handelt es sich um eine SMS, die von Adobe Campaign über den SMPP-Provider an Mobiltelefone versendet wird.
* **SMS MO (Mobile Originated)**: Hierbei handelt es sich um eine SMS, die von einem Mobilgerät über den SMPP-Provider an Adobe Campaign gesendet wird.
* **SMS SR (Status Report) oder DR bzw. DLR (Delivery Receipt)**: Hierbei handelt es sich um eine vom Mobilgerät über den SMPP-Provider an Adobe Campaign gesendete Rückbestätigung, die angibt, dass die SMS erfolgreich empfangen wurde. Adobe Campaign erhält möglicherweise auch einen SR, der angibt, dass die Nachricht nicht zugestellt werden konnte, oft mit einer Fehlerbeschreibung.

Sie müssen zwischen Quittierungen (RESP-PDU, Teil des SMPP-Protokolls) und SR unterscheiden. Ein SR ist eine Art SMS, die durchgängig über das Netzwerk gesendet wird, während eine Bestätigung nur eine Bestätigung ist, dass eine Übertragung erfolgreich war.

Sowohl Quittierungen als auch SR können Fehler auslösen, wobei es bei der Fehlerbehebung hilft, zwischen den beiden zu unterscheiden.

### Von einer SMS übertragene Informationen  {#sms-info}

Eine SMS enthält mehr Informationen als Text. Im Folgenden finden Sie eine Liste der Funktionen, die Sie in einer SMS erwarten können:

* Der Text, der auf 140 Byte begrenzt ist, was je nach Kodierung zwischen 70 und 160 Zeichen bedeutet. Details und Einschränkungen finden Sie unter [SMS-Textkodierung](#sms-text-encoding) weiter unten.
* Eine Empfängeradresse, auch als ADC oder MSISDN bezeichnet (der technische Name für „Telefonnummer“). Das ist die Nummer des Mobiltelefons, das die SMS erhält.
* Eine Absenderadresse, die auch als oADC oder Sender ID bezeichnet wird. Dabei kann es sich um eine Telefonnummer (im täglichen Gebrauch) handeln, um eine Kurzwahlnummer (wenn diese über einen Provider gesendet wird) oder um einen Namen (dies ist eine optionale Funktion; in diesem Fall können Sie nicht auf die SMS antworten).
* Ein Flag, das angibt, ob es sich bei der Nachricht um eine Flash-Nachricht handelt (eine Flash-Nachricht ist ein Popup, das nicht im Speicher abgelegt wird).
* Eine Markierung, die angibt, ob ein SR erwartet wird oder nicht.
* Ein Gültigkeitsdatum, nach dem von den Netzwerkgeräten keine neuen Versuche mehr angestellt werden dürfen (nicht immer vorhanden oder berücksichtigt).
* Ein Feld „data_coding“, das die Codierung des Textes angibt.

## SMS-Textkodierung {#sms-text-encoding}

>[!IMPORTANT]
>
>Die Codierung von SMS ist ein riesiges, komplexes Themengebiet mit vielen Fallen und nicht konformen Implementierungen.

Die wichtigste Regel: **Wenden Sie sich bei Codierungsproblemen immer an den SMPP-Provider**. Nur sie verfügen über genaue Kenntnisse der unterstützten Kodierung und spezielle Regeln, die aufgrund von Einschränkungen in ihrer technischen Plattform gelten können. Lassen Sie den Provider prüfen, was zwischen Ihnen und dem Provider verschickt wird. Nur so ist eine erfolgreiche und stabile Verbindung möglich.

SMS-Nachrichten verwenden eine spezielle 7-Bit-Codierung, die häufig als GSM7-Kodierung bezeichnet wird.  Auf Wikipedia gibt es [einen guten Artikel dazu (GSM 03.38)](https://de.wikipedia.org/wiki/GSM_03.38).

Im SMPP-Protokoll wird der GSM7-Text auf 8 Bit pro Zeichen erweitert, um die Fehlerbehebung zu erleichtern. Das SMSC packt ihn in 7 Bit pro Zeichen, bevor er an das Mobilgerät gesendet wird. Das bedeutet, dass das Feld „short_message“ der SMS im SMPP-Frame bis zu 160 Byte lang sein kann, während es beim Senden im Mobilfunknetz auf 140 Byte begrenzt ist (das höchstwertige Bit wird einfach verworfen).

Bei Kodierungsproblemen sollten Sie Folgendes überprüfen:
* Zunächst sollten Sie wissen, welche Zeichen zu welcher Codierung gehören. GSM7 ist berüchtigt wegen seiner teilweisen Unterstützung diakritischer Zeichen (Akzente). Besonders im Französischen, wo é und è zu GSM7 gehören, ê, â oder ï aber nicht. Dasselbe gilt für Spanisch.
* Das C mit Unterhäkchen (ç) ist im GSM7-Alphabet nur in Großbuchstaben vorhanden, einige Telefone rendern es jedoch in Kleinbuchstaben oder „intelligenter“ Groß-/Kleinschreibung: Die allgemeine Empfehlung lautet, dies vollständig zu vermeiden und das Unterhäkchen zu entfernen (auf Französisch nach wie vor gut lesbar) oder auf UCS-2 umzusteigen.
* **ASCII nicht in SMS verwenden!** sofern nicht ausdrücklich vom SMPP-Provider angefordert: Diese Kodierung verschwendet Speicherplatz, da sie 8-Bit-Zeichen und eine geringere Abdeckung als GSM7 hat. Diese Codierung kann für (in Nordamerika verwendete) CDMA-Netzwerke erforderlich sein.
* Latein-1 wird nicht immer unterstützt. Überprüfen Sie die Kompatibilität mit Ihrem SMPP-Provider, bevor Sie versuchen, Latin-1 zu verwenden.
* Nationale Sprachverschiebungstabellen werden vom Adobe Campaign-Connector nicht unterstützt. Sie müssen stattdessen UCS-2 oder ein anderes data_coding verwenden.
* UCS-2 und UTF-16 werden oft per Telefon gemischt. Dies ist ein Problem, wenn Emojis und andere selten verwendete Zeichen versendet werden, die nicht in UCS-2 vorhanden sind.
* Einige ältere Handys haben keine Schriftzeichen für alle UCS-2-Zeichen. Die neuesten Smartphones können seltene Zeichen in der Regel recht einfach anzeigen, ältere Smartphones haben aber häufig keine Emojis, und sehr alte Feature-Phones haben in der Regel nur eine begrenzte Unterstützung für die Zeichen, die in der Muttersprache des Landes, in dem sie gekauft wurden, nützlich sind. Wenn Sie Emoji- oder ASCII-Grafiken irgendeiner Art verwenden möchten, testen Sie sie vor dem Versand auf einer Vielzahl von Telefonen. Die Campaign-Vorschau simuliert keine fehlenden Glyphen und zeigt alle Symbole an, die im Webbrowser verfügbar sind, der die Vorschau anzeigt.

Das Feld *data_coding* gibt an, welche Codierung verwendet wird. Ein Hauptproblem besteht darin, dass der Wert 0 die *standardmäßige SMSC-Codierung* in der Spezifikation bedeutet. Dies bedeutet im Allgemeinen GSM7, aber das ist nicht immer der Fall. Erkundigen Sie sich beim SMPP-Provider, welche Kodierung mit data_coding = 0 verknüpft ist. Andere data_coding-Werte folgen in der Regel der Spezifikation. Sie müssen dies aber vom SMPP-Provider bestätigen lassen.

Die maximale Größe einer Nachricht hängt von ihrer Kodierung ab. In dieser Tabelle sind alle relevanten Informationen zusammengefasst:

| Kodierung | Übliche Datenkodierung (data_coding) | Nachrichtengröße (Zeichen) | Größe der Teile für mehrteilige SMS | Verfügbare Zeichen |
|:-:|:-:|:-:|:-:|:-:|
| GSM7 | 0 | 160 | 152 | GSM7-Standardzeichensatz + Erweiterung (erweiterte Zeichen benötigen 2 Zeichen) |
| Latin-1 | 3 | 140 | 134 | ISO-8859-1 |
| UCS-2 UTF-16 | 8 | 70 | 67 | Unicode (variiert von Telefon zu Telefon) |

## Mehrteilige SMS (lange SMS) {#multipart-sms}

Mehrteilige SMS (häufig als lange SMS bezeichnet) sind SMS, die in mehreren Teilen gesendet werden. Aufgrund technischer Einschränkungen im Mobilnetzprotokoll kann eine SMS nicht größer als 140 Byte sein (die Anzahl der Zeichen, die in eine SMS passen können, finden Sie im Abschnitt SMS-Textkodierung unten), sodass längere Nachrichten aufgeteilt werden müssen.

Jeder Teil einer langen Nachricht ist eine individuelle SMS. Diese Teile bewegen sich unabhängig voneinander durch das Netzwerk und werden vom empfangenden Mobiltelefon zusammengesetzt. Um weitere Zustellversuche und Verbindungsprobleme ordnungsgemäß zu handhaben, sendet Campaign Teile in umgekehrter Reihenfolge und fragt nur für den ersten Teil der Nachricht (der zuletzt gesendet wird) nach einem SR. Da das Mobiltelefon nur eine Nachricht anzeigt, wenn es den ersten Teil empfangen hat, führen erneute Zustellversuche für weitere Teile nicht zu Duplikaten auf dem Mobiltelefon.

Die maximale Anzahl an SMS pro Nachricht kann pro Versand mithilfe der Einstellung „Maximale Anzahl an SMS pro Nachricht“ in der Versandvorlage eingestellt werden. Nachrichten, die dieses Limit überschreiten, schlagen beim Versand mit einer SMS mit zu langer Fehlerursache fehl.

Es gibt zwei Möglichkeiten, lange SMS zu senden:

* UDH
* message_payload

UDH: die standardmäßige und empfohlene Methode zum Senden langer Nachrichten. In diesem Modus teilt der Connector die Nachricht in mehrere SUBMIT_SM-PDUs mit UDH-Informationen auf. Dieses Protokoll wird von Mobiltelefonen selbst verwendet, was bedeutet, dass Campaign die meiste Kontrolle über die Nachrichtengenerierung hat und somit genau berechnen kann, wie viele Teile gesendet und wie sie aufgeteilt wurden.

*message_payload*: Möglichkeit, die gesamte lange Nachricht in einer einzigen SUBMIT_SM-PDU zu senden. Der Provider muss sie aufteilen, was bedeutet, dass Campaign nicht genau wissen kann, wie viele Teile gesendet wurden. Einige Provider erfordern diesen Modus. Verwenden Sie ihn nur, wenn sie UDH nicht unterstützen.

Weitere Informationen zum Protokoll und den Formaten finden Sie in der Beschreibung der Felder esm_class, short_message und message_payload der SUBMIT_SM-PDU.

>[!NOTE]
>
>Adobe Campaign unterstützt zwar UDH und message_payload zum Senden, aber für eingehende SMS (MO) wird nur message_payload unterstützt.
