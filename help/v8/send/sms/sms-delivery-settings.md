---
title: SMS-Versandeinstellungen
description: Erfahren Sie, wie Sie einen SMS-Versand einrichten.
feature: SMS
role: User
level: Beginner, Intermediate
exl-id: c4d500ef-2339-491f-9ae2-9bfaf72088a9
TQID: 'https://experienceleague.adobe.com/SUOihPjlej-JYbpNBWLCIhWhM2NrUpz0pMuO3NAaCWM'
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
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '851'
ht-degree: 86%
---
# SMS-Versandeinstellungen {#sms-settings}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die Felder der Registerkarte „SMS“ in einer Versandvorlage konfigurieren, z. B. die Absenderadresse, den Übertragungsmodus und die maximale Anzahl von SMS pro Nachricht, um zu vermeiden, dass die Einstellungen für jeden SMS-Versand wiederholt werden.

>[!ENDSHADEBOX]

Die für einen SMS-Versand erforderlichen technischen Einstellungen sind:

* Das externe SMPP-Konto für das Nachrichten-Routing. [Weitere Informationen](smpp-external-account.md#smpp-connection-settings)
* Das Konfigurieren der Registerkarte „SMS“. [Weitere Informationen](#sms-tab)

Sie können alle diese Optionen in einer Versandvorlage einrichten, um zu vermeiden, dass Sie die Einstellungen für jede SMS-Versanderstellung vornehmen müssen.

## Konfigurieren der Registerkarte „SMS“ {#sms-tab}

Registerkarte ![SMS der Versandeigenschaften mit allgemeinen Parametern und der Tabelle der optionalen SMPP-Parameter (TLV)](assets/send_settings.png){zoomable="yes"}

Hier finden Sie die Informationen, die Sie zum Ausfüllen dieses Formulars benötigen. Jedes Feld wird nachfolgend erläutert:

* **[!UICONTROL Absenderadresse]**

  Dieses Feld ist optional. Es ermöglicht das Überschreiben der Absenderadresse (oADC). Der Inhalt dieses Felds wird im Feld *source_addr* der SUBMIT_SM-PDU eingefügt.

  Das Feld ist durch die SMPP-Spezifikation auf 21 Zeichen begrenzt, einige Provider können jedoch längere Werte zulassen. Beachten Sie auch, dass in einigen Ländern sehr strenge Einschränkungen gelten können (Länge, Inhalt, zulässige Zeichen usw.), sodass Sie möglicherweise nochmals prüfen müssen, ob der von Ihnen hier platzierte Inhalt legal ist. Seien Sie besonders vorsichtig bei der Verwendung personalisierter Felder.

  Bleibt das entsprechende Feld leer, wird stattdessen der im externen Konto festgelegte Wert des Felds „Anrufernummer“ verwendet. Wenn beide Werte leer sind, bleibt das Feld *source_addr* leer.

* **[!UICONTROL Dienst- oder Programm-ID]**

  >[!NOTE]
  >
  >Von der Verwendung dieser Funktion wird abgeraten. Optionale SMPP-Parameter bieten eine wesentlich flexiblere Implementierung.
  >
  >Die beiden Funktionen können nicht gleichzeitig verwendet werden.

  Ermöglicht in Kombination mit der entsprechenden Einstellung des externen Kontos das Senden eines optionalen Parameters mit jedem MT. Dieses Feld definiert den Werteteil des TLV.

* **[!UICONTROL Übermittlungsmodus]**

  Dieses Feld gibt die Art der SMS an, die Sie übertragen möchten: Normale oder Flash-Nachrichten, Speicherung auf dem Mobilgerät oder der SIM-Karte. Diese Einstellung wird im optionalen Feld „dest_addr_subunit“ in der SUBMIT_SM-PDU übertragen.

  * **Flash** setzt den Wert auf 1. Es wird eine Flash-Nachricht gesendet, die auf dem Mobiltelefon angezeigt und nicht im Speicher abgelegt wird.
  * **Normal** setzt den Wert auf 0. Es wird eine normale Nachricht gesendet.
  * **Auf Mobilgerät speichern** setzt den Wert auf 2. Das Telefon wird angewiesen, die SMS im internen Speicher abzulegen.
  * **Auf Gerät speichern** setzt den Wert auf 3. Das Telefon wird angewiesen, die SMS auf der SIM-Karte zu speichern.

* **[!UICONTROL Priorität, Kommunikationstyp]**

  Diese Felder werden vom erweiterten SMPP-Connector ignoriert.

* **[!UICONTROL Maximale Anzahl an SMS pro Nachricht]**

  Diese Einstellung funktioniert nur, wenn die Einstellung „Nachrichten-Payload“ deaktiviert ist (weitere Informationen finden Sie in den Einstellungen für das externe Konto). Wenn die Nachricht mehr SMS als diesen Wert erfordert, wird ein Fehler ausgelöst.

  Das SMS-Protokoll begrenzt SMS auf 255 Teile. Allerdings haben einige Mobiltelefone Probleme, lange Nachrichten mit mehr als zehn Teilen zusammenzustellen (die Begrenzung hängt vom genauen Modell ab). Wenn Sie sicher gehen möchten, überschreiten Sie nicht fünf Teile pro Nachricht.

  Aufgrund der Funktionsweise personalisierter Nachrichten in Adobe Campaign können die Nachrichtengrößen variieren. Daher kann eine Vielzahl sehr langer Nachrichten die Versandkosten erheblich erhöhen: Durch die Festlegung eines angemessenen Werts können diese Kosten gesenkt werden.

  Wenn Sie den Wert 0 angeben, wird der Grenzwert deaktiviert.

* **[!UICONTROL Optionale SMPP-Parameter (TLV)]**
Sie können zusätzliche Felder als optionale SMPP-Parameter (TLV) angeben. Diese zusätzlichen Felder werden mit jedem MT gesendet und personalisierte Felder ermöglichen es, unterschiedliche Werte für jeden MT zu haben.
Die Tabelle enthält optionale Parameter, die mit jeder Nachricht gesendet werden können. Spalten enthalten die folgenden Informationen:
  * **Titel**: Dies ist ein optionaler, frei formulierter Titel. Er wird nicht an den Provider übermittelt. Sie können eine Textbeschreibung des Parameters angeben.
  * **Tag**: der Tag-Wert im Dezimalformat (z. B. 12345) oder im Hexadezimalformat mit 0x-Präfix (z. B. 0x12ab). Tags können zwischen 0 und 65535 liegen. Fragen Sie den SMPP-Dienstleister, welche Tags unterstützt werden
  * **Wert**: Der Wert, der im optionalen Parameter gesendet werden soll. Dies ist ein personalisiertes Feld.
  * **Format**: Für den Parameter verwendete Codierung. Sie können eine beliebige unterstützte Textcodierung oder die gängigsten Binärformate auswählen. Erfragen Sie das benötigte Format beim SMPP-Dienstleister.
  * **Maximale Länge**: Die maximale Anzahl an Bytes für diesen Parameter. Diese wird bei binären Feldern ignoriert, da binäre Felder eine feste Größe haben.

* **[!UICONTROL Verwenden von Binärformaten für TLV]**

  Campaign unterstützt das Senden von TLV im Binärformat. Die Binärdatei ist auf das Senden von Nummern beschränkt.

  Da bei personalisierten Feldern immer Text ausgegeben wird, muss das personalisierte Feld eine Dezimaldarstellung der Zahl enthalten (eine beliebige Zeichenfolge ist zulässig, solange sie nur Ziffern enthält). Die Werte können sowohl signiert als auch nicht signiert sein. Die Personalisierungs-Engine konvertiert sie einfach in die richtige binäre Darstellung.

  Bei Verwendung von Binärformaten deaktivieren die Sonderwerte „(leere Zeichenfolge)“, „null“ und „undefined“ das Feld vollständig, ohne einen Fehler auszulösen. In diesen 3 Sonderfällen wird das Tag überhaupt nicht übergeben. Dies ermöglicht die Übergabe eines bestimmten TLV nur für einige Nachrichten, wenn sorgfältig erstelltes JavaScript im Personalisierungsfeld verwendet wird.

  >[!NOTE]
  >
  >Binärformate werden immer in Big-Endian-Form codiert.

