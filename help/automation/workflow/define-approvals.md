---
product: campaign
title: Definieren von Validierungen
description: Validierungen ermöglichen Benutzern, in Bezug auf einen Workflow Entscheidungen zu treffen oder seine Ausführung zu bestätigen.
feature: Approvals
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8ac159c1-fd2e-4fb9-8275-18154f6f210c
TQID: 'https://experienceleague.adobe.com/D-Yo0xuEnL3MSX6VWZqAVKpF3XSIzdf--0qQlZbB5mg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
  - id: ce296ecd-3d06-45ab-83c3-37214e8ce31c
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 88%
---
# Definieren von Validierungen {#defining-approvals}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie auf Validierungen per E-Mail oder in der Konsole reagieren, Benutzergruppen zuweisen und deren Gültigkeit festlegen können, damit die Benutzer Entscheidungen über einen Workflow treffen oder dessen Ausführung bestätigen können.

>[!ENDSHADEBOX]

Validierungen bieten Benutzern die Gelegenheit, an bestimmten Etappen des Workflows Entscheidungen zu treffen oder einen Vorgang zur Ausführung freizugeben.

Eine Nachricht wird an eine Benutzergruppe gesendet und der Workflow wartet auf eine Antwort, bevor er fortgesetzt wird. Der Workflow wird nicht gestoppt und andere Vorgänge können ausgeführt werden. Beispielsweise stehen möglicherweise mehrere gleichzeitige Validierungen aus.

Eine Validierung kann mehrere Optionen zur Auswahl für die Benutzerin bzw. den Benutzer enthalten. Es ist jedoch möglich die Anzahl der Optionen auf eine einzuschränken, um eine Aufgabe zur Durchführung an eine Benutzerin bzw. einen Benutzer weiterzuleiten, wie beispielsweise das Durchführen einer Zielgruppenbestimmung. Die Benutzerin bzw. der Benutzer kann dann nach Durchführung der Aufgabe reagieren (der Prozess wird dann fortgesetzt). Das folgende Beispiel veranschaulicht diese Arten von Validierungen:

![Workflow mit einer Validierung des Versands, die zum Senden, Benachrichtigen der Ablehnung und Benachrichtigen der Änderungsanforderung führt](assets/validation-1.png)

In Kampagnen ist der Validierungsablauf für alle Aktivitäten identisch.

![Versand-Block für Kampagnen mit dem Menü „Validierung“, das „Inhalt validieren“ und „Zielgruppe validieren“ anzeigt, beide mit ausstehender Validierung](assets/validation-1-in-op.png)

Zur Validierung können Benutzer entweder den Webzugriff mithilfe des in der Benachrichtigung enthaltenen Links nutzen oder aber die Clientkonsole.

>[!NOTE]
>
>Nach Speicherung der Antwort kann diese nicht mehr geändert werden.

## Validierungen per E-Mail {#sending-emails}

Es ist möglich, eine Validierungsnachricht mit einem Link zu einer Web-Seite zu erhalten, über die reagiert werden kann. Damit die entsprechende Benutzerin bzw. der entsprechende Benutzer eine Validierungs-E-Mail erhält, muss die Benutzer-E-Mail-Adresse vollständig sein. Ist dies nicht der Fall, muss der Benutzer die Konsole als Antwort verwenden.

Validierungs-E-Mails werden kontinuierlich gesendet. Die Standardvorlage heißt **[!UICONTROL notifyAssignee]** und ist im Knoten **[!UICONTROL Administration > Kampagnenverwaltung > Vorlagen technischer Sendungen]** zugänglich. Es wird empfohlen, die Vorlage nicht zu ändern, sondern sie zu duplizieren und für jede Aktivität eine gesonderte Benachrichtigungsvorlage zu erstellen.

Auf der genannten Vorlage basierende Sendungen werden im Knoten **[!UICONTROL Administration > Betreibung > Automatisch erstellte Objekte > Technische Sendungen > Workflow-Benachrichtigungen]** gespeichert.

## Validierungen in der Client-Konsole {#approval-via-the-console}

In Kampagnen sind die ausstehenden Validierungen im Dashboard ersichtlich.

Bei technischen Workflows können Benutzer auf zu validierenden Aufgaben im Knoten **[!UICONTROL Administration > Betreibung > Automatisch erstellte Objekte > Ausstehende Validierungen]** zugreifen.

![Explorer-Baumstruktur mit Administration > Produktion > Automatisch erstellte Objekte > Ausstehende Genehmigungen ausgewählt](assets/validation-node.png)

## Gruppen {#groups}

Validierungen können einem einzelnen Benutzer, einer Benutzergruppe oder verschiedenen, durch eine Filterbedingung ermittelten Benutzern zugewiesen werden.

1. Bei der einfachsten Form der Validierung ist die Aufgabe abgeschlossen, sobald eine Benutzerin bzw. ein Benutzer reagiert. Alle anderen Benutzenden, die reagieren möchten, werden benachrichtigt, dass dies schon von einer anderen Person erledigt wurde.
1. Für mehrfache Validierungen siehe Abschnitt [Mehrfach-Validierungen](#multiple-approval).

Die Benutzergruppen für Validierungen sollten als Rollen oder Funktionen und nicht als benannte Einzelpersonen designiert sein. Beispielsweise ist eine Gruppe namens „Kampagnenbudget“ besser geeignet als eine namens „Harry-Gruppe“. Es wird empfohlen, dass Gruppen mindestens zwei Personen enthalten, die eine Aufgabe validieren können. Auf diese Weise kann bei Abwesenheit einer Person die zweite reagieren.

## Gültigkeit {#expirations}

Ein Ablauf ist eine spezifische Transition, die für verschiedene Aktivitätstypen (insbesondere Genehmigungen) verwendet wird. Über einen Ablauf können Sie bestimmen, dass nach dem Verstreichen einer bestimmen Zeit, in der keine Antwort eingeht, eine Aktion ausgelöst wird. So können sie mit seiner Hilfe beispielsweise auch den Workflow durchführen oder einer anderen Gruppe eine Genehmigung zuweisen.

Auf der zweiten Registerkarte der Validierungseigenschaften der Aktivität können Sie eine oder mehrere Ablauffristen definieren. Tatsächlich können Sie mehrere Ablaufsarten definieren.

![Registerkarte „Gültigkeit der Genehmigung“ mit einem Fenster mit Details zur Gültigkeit und der Liste der Verzugsoptionen vom Typ „Gültigkeit“](assets/expiration.png)

Um eine neue Ablauffrist hinzuzufügen, klicken Sie auf **[!UICONTROL Hinzufügen]**. Jeder der erstellten Ablauffristen wird eine Transition hinzugefügt. Sie haben folgende Möglichkeiten:

* die vorgeschlagenen Parameter direkt in der Liste zu ändern, indem Sie in die entsprechende Zelle klicken,
* oder das Ablauffenster zu öffnen, indem Sie auf die Schaltfläche **[!UICONTROL Detail...]** klicken.

>[!NOTE]
>
>Es ist nicht notwendig, die Ablauffristen zu ordnen, sie werden automatisch in chronologischer Reihenfolge verarbeitet.

Durch die Option **[!UICONTROL Aufgabe nicht beenden]** bleibt die Validierung aktiv, wenn die Verzögerung überzogen wird. Dieser Modus ermöglicht die Verwaltung von Erinnerungen, während die Validierung aktiv bleibt, d. h. Benutzende können weiterhin reagieren. Diese Option ist standardmäßig deaktiviert, was bedeutet, dass die Aufgabe nach Ablauf als abgeschlossen gilt und die Benutzenden möglicherweise nicht mehr reagieren.

Vier verschiedene Arten der Berechnung der Ablauffrist stehen zur Auswahl:

* **Nach Beginn der Aufgabe** - die Ablauffrist wird ausgehend vom Aktivierungsdatum der Validierung unter Hinzufügung der angegebenen Dauer berechnet;
* **Nach einem bestimmten Datum** - die Ablauffrist wird ausgehend vom angegebenen Datum unter Hinzufügung der angegebenen Dauer berechnet;
* **Vor einem bestimmten Datum** - die Ablauffrist wird ausgehend vom angegebenen Datum unter Abzug der angegebenen Dauer berechnet;
* **Durch ein Script berechnet** - die Ablauffrist wird mithilfe eines JavaScripts berechnet.

  Das folgende Script berechnet eine Ablauffrist von 24 Stunden vor Start eines Versands (identifiziert durch **vars.deliveryId**):

  ```
  var delivery = nms.delivery.get(vars.deliveryId)
  var expiration = delivery.scheduling.contactDate
  var oneDay = 1000*60*60*24
  expiration.setTime(expiration.getTime() - oneDay)
  return expiration
  ```

## Mehrfach-Validierungen {#multiple-approval}

Bei einer mehrfachen Validierung können alle Validierungsverantwortlichen antworten. Für jede Antwort wird eine Transition aktiviert.

Mehrfache Validierungen sind für Abstimmungs- oder Umfragemechanismen nützlich. Es besteht die Möglichkeit, die Antworten zu zählen und nach der definierten Ablauffrist das Ergebnis weiterzuverwenden.

## Erforderliche Berechtigungen {#required-rights}

Um auf eine Validierungsanfrage antworten zu können, müssen Benutzer mindestens über die folgenden Berechtigungen verfügen:

* Lesen von Workflows,
* Lesen und Schreiben im Ordner der zu validierenden Aufgaben.

Die Gruppe „Workflow-Ausführung“ hat diese Rechte. Damit eine Person Validierungen vornehmen kann, reicht es somit aus, sie dieser Gruppe hinzuzufügen.
