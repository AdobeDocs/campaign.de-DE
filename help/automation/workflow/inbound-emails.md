---
product: campaign
title: E-Mail-Empfang
description: Erfahren Sie mehr über die Workflow-Aktivität "E-Mail-Empfang".
feature: Workflows, Channels Activity
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 6cc2c415-1886-4f31-8020-dbaf97a3cc43
TQID: 'https://experienceleague.adobe.com/5Kmhzi-ZkvEhkzJr6LGk-wPo8EPWsbUOjHwPymcNGtA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
  - id: bce277d1-7efa-48d8-9a1b-b588bb45ba1c
    internal-label: Channels Activity
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '449'
ht-degree: 82%
---
# E-Mail-Empfang{#inbound-emails}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die POP3-Server-Parameter eingeben, die Verarbeitung jeder Nachricht skripten und einen Zeitplan und eine Gültigkeit festlegen, damit Sie E-Mail-Nachrichten von einem POP3-E-Mail-Server herunterladen und verarbeiten können.

>[!ENDSHADEBOX]

Die Aktivität **E-Mail-Empfang** ermöglicht den Abruf und die Verarbeitung von E-Mails aus Mailboxen, die über POP3 abgefragt werden können.

![Aktivitätsdialog „Eingehende E-Mails“ mit den Feldern „POP3-Server“, „Externes Konto“ und „Skript“](assets/email_rec_edit_1.png)

In der ersten Registerkarte der Aktivität **Eingehende E-Mails** können Sie die POP3-Parameter sowie das bei Empfang jeder Nachricht auszuführende Skript angeben. In der zweiten Registerkarte können Sie der Aktivität einen Zeitplan zuweisen und in der dritten Registerkarte die Ablaufbedingungen der Aktivität definieren.

1. **[!UICONTROL E-Mail-Empfang]**

   * **[!UICONTROL Externes Konto verwenden]**

     Wenn diese Option aktiviert wird, können Sie direkt ein externes POP3-Konto auswählen, anstatt die Verbindungsparameter anzugeben. Im Feld **[!UICONTROL Externes Konto]** wird das zu verwendende POP3-Konto angegeben, das für die Verbindung zum E-Mail-Dienst genutzt werden soll. Dieses Feld ist nur sichtbar, wenn die Option „Externes Konto verwenden&quot;aktiviert ist.

     Wenn die zuvor beschriebene Option nicht aktiviert wurde, sind folgende Parameter anzugeben:

     ![POP3-Serverabschnitt mit den Feldern „POP3-Server“, „POP3-Konto“, „Kennwort“ und „Port“](assets/email_rec_edit_1b.png)

     * **[!UICONTROL POP3-Server]**

       Name des POP3-Servers.

     * **[!UICONTROL POP3-Konto]**

       Name des Benutzers.

     * **[!UICONTROL Passwort]**

       Passwort des Benutzerkontos.

     * **[!UICONTROL Port]**

       Port-Nummer der POP3-Verbindung. Der Standard-Port ist 110.

   * **[!UICONTROL Stoppen, sobald eine E-Mail verarbeitet wurde]**

     Mit dieser Option können Sie E-Mails einzeln verarbeiten. Die Transition der Aktivität wird nur einmal aktiviert. Alle nicht verarbeiteten Nachrichten bleiben auf dem Server.

1. **[!UICONTROL Script]**

   Die Angabe eines Skripts ermöglicht die Verarbeitung der Nachricht und die Ausführung von verschiedenen Vorgängen, je nach Nachrichteninhalt. Das Skript wird auf jede Nachricht angewendet und entscheidet, welcher Vorgang auszuführen ist (Nachricht in der Mailbox belassen oder löschen) und ob die ausgehende Transition zu aktivieren ist.

   Der Rückgabe-Code muss einem der folgenden Werte entsprechen:

   * 1 - Löscht die Nachricht auf dem Server und aktiviert die ausgehende Transition.
   * 2 - Lässt die Nachricht auf dem Server und aktiviert die ausgehende Transition.
   * 3 - Löscht die Nachricht auf dem Server.
   * 4 - Lässt die Nachricht auf dem Server.

   Auf den Inhalt der Nachricht kann über die allgemeine Variable **[!UICONTROL mailMessage]** zugegriffen werden.

1. **[!UICONTROL Planung]**

   Gehen Sie in den **[!UICONTROL Planung]**-Tab und kreuzen Sie die Option **[!UICONTROL Ausführung planen an]**. Klicken Sie anschließend auf die Schaltfläche **[!UICONTROL Ändern]**, um den Ausführungsrhythmus der Aktivität zu konfigurieren.

   Die Konfiguration erfolgt analog zum Planungsassistenten. Siehe [Planung](scheduler.md).

1. **[!UICONTROL Ablauf]**

   Im **[!UICONTROL Ablauf]**-Tab können Ablauffristen für die Aktivität definiert werden.

   ![Registerkarte für die Gültigkeit eingehender E-Mails mit der Liste für den Ablauftyp mit den Versand- und Ablaufoptionen](assets/email_rec_edit_3.png)

   Die Konfiguration erfolgt analog zum Planungsassistenten. Siehe [Timeouts](define-approvals.md).
