---
title: Erstellen von Profil-Zielgruppen in Campaign
description: Erfahren Sie, wie Sie Listen und eine Zielgruppe erstellen
feature: Audiences, Profiles
role: User
level: Beginner
exl-id: 6fbe5616-7b8b-4504-988b-2bbbfd062548
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/FOcEqR6kXaTUyLHSjaxXk2AhErFunD7JNokBzNiOJVY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
subfeature_v2:
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '1119'
ht-degree: 74%
---
# Erstellen einer Zielgruppe in einer Liste {#create-segments}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie eine Liste von Kontakten erstellen, gefilterte Kontakte in eine Liste konvertieren und eine Liste mit einem Workflow erstellen, damit Sie einen statischen Satz von Kontakten erstellen können, die in Versandaktionen als Ziel dienen sollen.

>[!ENDSHADEBOX]

Verwenden Sie Campaign-Listen, um Zielgruppen zu erstellen und zu ordnen.

Eine Liste ist ein statischer Satz von Kontakten, die in Versandaktionen als Zielkontakte dienen oder beim Importieren bzw. bei einer Workflow-Ausführung aktualisiert werden können. So kann beispielsweise eine Population, die über eine Abfrage aus der Datenbank extrahiert wurde, als Liste gespeichert werden.

Listen werden über den Link **[!UICONTROL Listen]** im Tab **[!UICONTROL Profile und Zielgruppen]** erstellt und verwaltet. Diese Listen basieren auf der standardmäßigen Adobe Campaign-Profiltabelle (nms:recipient). [Weitere Informationen](../dev/datamodel.md#ootb-profiles)

![Listenseite unter Profile und Zielgruppen mit vorhandenen Listen und Schaltfläche „Erstellen“](assets/list-dashboard.png)

Sie können eine Liste mithilfe der Aktivität **Liste aktualisieren** in einem Workflow erstellen. Diese Aktivität speichert die resultierende Population in eine Liste. Verwenden Sie sie, um eine neue Liste zu erstellen oder eine vorhandene Liste zu aktualisieren. Um Listen zu erstellen, die andere Datentypen als die integrierte Profiltabelle enthalten, müssen Sie einen Workflow ausführen. Wenn Sie beispielsweise eine Abfrage in der Besuchertabelle verwenden und die Liste dann aktualisieren, können Sie eine Besucherliste erstellen. [Weitere Informationen](#create-a-list-wf).

In diesem Video erfahren Sie mehr über die Verwaltung von Listen in Adobe Campaign.

>[!VIDEO](https://video.tv.adobe.com/v/3426457?captions=ger&quality=12)


## Erstellen einer Liste von Kontakten {#create-a-list-of-contacts}

Gehen Sie wie folgt vor, um eine Liste von Kontakten zu erstellen:

1. Verwenden Sie die Schaltfläche **[!UICONTROL Erstellen]** und wählen Sie **[!UICONTROL Neue Liste]** aus.

   ![Erstellen eines Menüs auf der Seite „Listen“ mit der Option „Neue Liste“](assets/new-list.png)

1. Erfassen Sie im Tab **[!UICONTROL Bearbeiten]** des Listenfensters alle nötigen Informationen.

   ![Registerkarte „Bearbeiten“ des Listenerstellungsfensters mit den Feldern „Bezeichnung“, „Interner Name“, „Listentyp“, „Schema“ und „Ordner“](assets/list-details.png)

   * Geben Sie im Feld **[!UICONTROL Titel]** den Namen der Liste an und ändern Sie ggf. den internen Namen.
   * Sie haben die Möglichkeit, eine Beschreibung in Bezug auf die Liste zu erfassen.
   * Des Weiteren können Sie ein Ablaufdatum angeben. Bei Erreichen des Datums wird die Liste automatisch gelöscht.


1. Setzen Sie im Tab **[!UICONTROL Inhalt]** durch Klick auf die Schaltfläche **[!UICONTROL Hinzufügen]** Profile auf die Liste.

   ![Empfänger zum Listendialogfeld hinzufügen, wobei mehrere Empfänger aus dem Datensatzordner ausgewählt sind](assets/add-profiles-to-a-list.png)

   Sie können ein neues Profil erstellen und es direkt aus diesem Fenster in die Liste einfügen, indem Sie das Symbol **[!UICONTROL Erstellen]** verwenden. Das Profil wird der Datenbank hinzugefügt.

1. Klicken Sie auf **[!UICONTROL Speichern]**, um die Liste zu speichern. Sie wird dann der Listenübersicht hinzugefügt.


## Konvertieren gefilterter Kontakte in Listen {#convert-data-to-a-list}

Sie können Profile auswählen und sie zu einer Liste hinzufügen. Gehen Sie dazu wie folgt vor:

1. Wählen Sie im Campaign Explorer Profile aus und klicken Sie mit der rechten Maustaste darauf.

   Diese Profile können gefiltert werden, um bestimmte Kriterien zu erfüllen.

1. Wählen Sie nun > **[!UICONTROL Aktionen > Auswahl einer Liste zuordnen...]**.

   ![Aktionsmenü mit der Option Auswahl einer Liste zuordnen für ausgewählte Empfänger](assets/add-selection-to-a-list.png)

1. Wählen Sie eine vorhandene Liste aus oder erstellen Sie eine neue Liste und klicken Sie auf **[!UICONTROL Weiter]**.

   ![Schritt &quot;Select-Liste“ des Assistenten „Empfänger und Listen“ mit ausgewählter Liste und der Schaltfläche Weiter](assets/select-the-list.png)

1. Klicken Sie auf die Schaltfläche **[!UICONTROL Starten]**.

   ![Aufzeichnen in einem Listenschritt des Assistenten mit der Option Liste neu erstellen und der Schaltfläche Starten](assets/record-a-list.png)

Wählen Sie die Option **[!UICONTROL Liste neu erstellen]** aus, um die existierenden Inhalte aus der Liste zu löschen und die Listenerstellung zu optimieren (es ist keine Abfrage erforderlich, um zu überprüfen, ob die Profile bereits mit der Liste verknüpft sind).

Wenn Sie die Option **[!UICONTROL Auftrag nicht in der Datenbank protokollieren]** abwählen, ist die Auswahl oder Erstellung eines Ausführungsordners erforderlich, in dem die den Auftrag betreffenden Protokollnachrichten gespeichert werden.

Im oberen Bereich des Fensters können Sie die Ausführung überwachen. Mit der Schaltfläche **[!UICONTROL Anhalten]** können Sie den Vorgang stoppen. Bereits verarbeitete Kontakte werden mit der Liste verknüpft.

Nachdem die Ausführung abgeschlossen ist, öffnen Sie das Menü **[!UICONTROL Profile und Zielgruppen > Listen]** und wählen Sie die Liste aus: die Registerkarte **[!UICONTROL Inhalte]** zeigt die mit der Liste verknüpften Profile an.


## Erstellen einer Liste mit einem Workflow  {#create-a-list-wf}

Sie können die Aktivität **[!UICONTROL Listen-Update]** verwenden, um eine Liste zu erstellen oder eine Population zu einer Empfängerliste hinzuzufügen.

Im folgenden Beispiel wird eine Liste aller Empfänger zwischen 25 und 40 erstellt.

1. Wählen Sie **[!UICONTROL Profile und Zielgruppen]** und **[!UICONTROL Zielgruppen-Workflows]** aus, erstellen Sie dann über den Button **[!UICONTROL Erstellen]** einen neuen Workflow.
1. Geben Sie einen Titel für diesen Workflow ein, z. B. &quot;Kontakte von 25–40&quot;, fügen Sie eine Beschreibung hinzu und klicken Sie auf **[!UICONTROL Weiter]**.

   ![Dialogfeld „Neuer Workflow“ in Zielgruppen-Workflows mit Titel und Beschreibung für 25-40 Kontakte ausgefüllt](assets/targeting-wf-sample.png)

1. Fügen Sie die Aktivität **[!UICONTROL Abfrage]** ein, um die Zielpopulation zu definieren, und bearbeiten Sie die Abfrage.

   ![Abfrageaktivität mit dem Link Abfrage bearbeiten und dem Schritt der Zielgruppen- und Filterdimension mit Filterbedingungen](assets/targeting-wf-edit-query.png)

1. Definieren Sie die Filterbedingungen wie folgt:

   ![Filterschritt der Abfrage mit einem Alter größer oder gleich 25 und kleiner oder gleich 40](assets/targeting-wf-age-filter.png)

   In [diesem Abschnitt](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html?lang=de){target="_blank"} erfahren Sie, wie Sie eine Abfrage in einem Workflow erstellen.

1. Geben Sie dieser Abfrage einen Titel und speichern Sie die Änderungen.
1. Fügen Sie die Aktivität **[!UICONTROL Listen-Update]** hinzu und bearbeiten Sie sie.

   ![Aktivitätseinstellungen für Listen-Updates im Workflow mit Optionen für die Listenerstellung und den Ordner und der Schaltfläche „OK“](assets/list-update-activity.png)

1. Geben Sie der Aktivität einen Titel.
1. Wählen Sie die Option **[!UICONTROL Wenn nötig Liste erstellen (Titel berechnet)]**, damit die Liste beim ersten Ausführen des Workflows erstellt und bei späteren Ausführungen aktualisiert wird.
1. Wählen Sie einen Ordner aus und geben Sie einen Titel für die Liste ein.
1. Wählen Sie die **[!UICONTROL Datenbank der Zielgruppendimension]** aus, um die Tabelle zu speichern.
1. Lassen Sie die Option **[!UICONTROL Wenn sie existiert, Liste leeren (andernfalls zur Liste hinzufügen)]** aktiv, damit die Empfänger, die nicht den Targeting-Kriterien entsprechen, gelöscht und die neuen Empfänger eingefügt werden.
1. Lassen Sie die Option **[!UICONTROL Liste mit eigener Tabelle erstellen oder verwenden]** ebenfalls aktiv.
1. Lassen Sie die Option **[!UICONTROL Ausgehende Transition erzeugen]** deaktiviert.
1. Klicken Sie auf **[!UICONTROL Ok]** und speichern Sie den Workflow.
1. Starten Sie den Workflow.

   Danach wird eine Liste mit übereinstimmenden Empfängern erstellt. Über den Eintrag **[!UICONTROL Listen]** der Startseite können Sie auf diese Liste zugreifen.

   ![Listenseite, auf der die neuen 25-40 Kontaktlisten oben aufgeführt sind, die über den Eintrag „Listen“ erreicht wurden](assets/access-new-list.png)

   Sie können diesen Workflow wiederkehrend machen, indem Sie ihm eine Planung hinzufügen. [Weitere Informationen](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/flow-control-activities/scheduler.html?lang=de){target="_blank"}.

## Entfernen eines Profils aus einer Liste {#remove-a-profile-from-a-list}

Um ein Profil aus einer Liste zu entfernen, bearbeiten Sie die Liste, wählen Sie das Profil in der Registerkarte **[!UICONTROL Inhalte]** aus und klicken Sie auf das Symbol **[!UICONTROL Löschen]**.

## Löschen einer Profilliste {#delete-a-list-of-profiles}

Um eine Liste zu löschen, gehen Sie im Campaign Explorer zur entsprechenden Liste, wählen Sie sie aus und klicken Sie mit der rechten Maustaste darauf. Klicken Sie auf **[!UICONTROL Löschen]**. In einer Warnmeldung werden Sie aufgefordert, den Löschvorgang zu bestätigen.

>[!NOTE]
>
>Die Löschung einer Liste hat außer der Aktualisierung der Profildaten keinen Einfluss auf die der Liste zugeordneten Profile.
