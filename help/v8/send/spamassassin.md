---
product: campaign
title: SpamAssassin
description: Erfahren Sie, wie Sie mit SpamAssassin die Erkennung von Spam-E-Mails einrichten
feature: Email, Deliverability
role: User
version: Campaign v8, Campaign Classic v7
exl-id: 8be6836d-f7dc-4199-b2b2-b6a9cac9d162
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: 63876777-85c3-57e1-a2da-81f02956c63c
    internal-label: Deliverability
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '365'
ht-degree: 69%
---
# SpamAssassin{#spamassassin}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie einen Empfänger auf der Registerkarte „Vorschau“ auswählen und den Abschnitt Punkte / Regel / Beschreibung lesen können, damit Sie E-Mails bewerten und feststellen können, ob eine Nachricht möglicherweise als Spam eingestuft wird.

>[!ENDSHADEBOX]

Adobe Campaign kann für die Verwendung mit [SpamAssassin](https://spamassassin.apache.org){target="_blank"} konfiguriert werden, einem Drittanbieterdienst zum Filtern von E-Mail-Spam. Damit können Sie bei E-Mails bewerten, ob für eine Nachricht das Risiko besteht, dass sie von Anti-Spam-Tools der Empfangenden als Spam eingestuft wird.

SpamAssassin nutzt eine Vielzahl von Spam-Erkennungs-Methoden, darunter:

* Spam-Erkennung auf der Basis des DNS und der unscharfen Prüfsumme
* Bayes&#39;sche Filtertechnologie
* Externe Programme
* Blockierungslisten
* Online-Datenbanken

>[!NOTE]
>
>SpamAssassin muss auf dem Adobe Campaign-Anwendungs-Server installiert und konfiguriert werden. Weitere Informationen erhalten Sie von Ihrem Adobe-Support-Mitarbeiter.
>
>Die Regeln, mit denen bestimmt wird, ob ein Element Spam ist oder nicht, werden über SpamAssassin verwaltet und können von einem Administrator mit den entsprechenden Berechtigungen bearbeitet werden.

## Verwenden von SpamAssassin in Campaign {#using-spamassassin}

Nachdem Sie Ihren E-Mail-Versand erstellt und seinen Inhalt definiert haben, folgen Sie den unten stehenden Schritten, um die Risiken auszuwerten.

Weiterführende Informationen zur Erstellung und Erstellung von Sendungen finden Sie auf dieser [Seite](defining-the-email-content.md).


1. Gehen Sie zum Tab **[!UICONTROL Vorschau]**.
1. Wählen Sie einen Empfänger aus, um Ihren Versand in der Vorschau zu betrachten.

   ![Registerkarte „Versandvorschau“ mit geöffneter Empfängerliste zur Auswahl eines Empfängers für die Anti-Spam-Prüfung](assets/s_tn_del_preview_spamassassin_recipient.png)

   >[!NOTE]
   >
   >Wenn Sie keinen Empfänger auswählen, kann die Anti-Spam-Prüfung nicht durchgeführt werden.

1. Eine Warnmeldung gibt Auskunft über das Ergebnis des Tests. Wenn ein hohes Risiko erkannt wird, wird die folgende Warnmeldung angezeigt:

   ![Warnung zur Registerkarte „Vorschau“: Die Anti-Spam-Überprüfung hat mit dem Link Mehr ein hohes Risiko für diese E-Mail erkannt](assets/s_tn_del_preview_spamassassin_ko.png)

1. Wählen Sie den Link **[!UICONTROL Details...]** neben dem Warnhinweis aus.
1. Wählen Sie den Tab **[!UICONTROL Anti-Spam-Prüfung]** aus.
1. Gehen Sie zum Bereich **[!UICONTROL Punktzahl/Regel/Beschreibung]**, um sich die Gründe für das Risiko anzusehen.

   ![Registerkarte für die Anti-Spam-Überprüfung mit Spam-Punktzahl, maximaler zulässiger Punktzahl und der Liste Punkte / Regel / Beschreibung](assets/s_tn_del_msg_spamassassin_ko.png)

>[!NOTE]
>
>Jedes Mal, wenn Sie **[!UICONTROL Anti-Spam-Prüfung]** auswählen, wird der SpamAssassin-Dienst aufgerufen und die Nachricht wird erneut analysiert. Stellen Sie sicher, dass Sie Ihren Inhalt geändert haben, bevor Sie die Anti-Spam-Analyse erneut ausführen.
