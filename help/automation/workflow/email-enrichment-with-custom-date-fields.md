---
product: campaign
title: E-Mail-Anreicherung mit benutzerdefinierten Datumsfeldern
description: Erfahren Sie, wie Sie E-Mails mit benutzerdefinierten Datumsfeldern anreichern.
feature: Workflows
role: User, Developer
version: Campaign v8, Campaign Classic v7
exl-id: 2bb3443c-37d8-4d49-9be1-81217f56823c
TQID: 'https://experienceleague.adobe.com/Mgo8JMtAXLW86GgkEsoVTtMSfUUKPsp-G9lL0p9JBg8'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '924'
ht-degree: 66%
---
# E-Mail-Anreicherung mit benutzerdefinierten Datumsfeldern{#email-enrichment-with-custom-date-fields}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Empfänger mit einer Aufspaltungsaktivität ansprechen, benutzerdefinierte Datumsfelder mit der Anreicherungsaktivität hinzufügen und einen E-Mail-Versand so gestalten können, dass Sie sie als Gültigkeitsdaten in der E-Mail für ein spezielles Angebot verwenden können.

>[!ENDSHADEBOX]

In diesem Beispiel möchten wir Empfangenden, die im aktuellen Monat Geburtstag haben, eine E-Mail mit benutzerdefinierten Datenfeldern senden. Die E-Mail enthält einen Coupon, der eine Woche vor und nach dem Geburtstag gültig ist.

Wir müssen mit einer Aktivität **[!UICONTROL Aufspaltung]** Empfangende aus einer Liste ansprechen, die diesen Monat Geburtstag haben. Danach wird mit der Aktivität **[!UICONTROL Anreicherung]** das benutzerdefinierte Datenfeld zur Angabe des Gültigkeitsdatums in der Angebots-E-Mail verwendet.

![Workflow: Liste lesen, mit Teilmenge aufteilen, um Anreicherung, dann E-Mail-Versand, und Ergänzung zum Ende.](assets/uc_enrichment.png)

Gehen Sie wie folgt vor:

1. Fügen Sie im Tab **[!UICONTROL Zielgruppenbestimmungen und Workflows]** Ihrer Kampagne per Drag &amp; Drop die Aktivität **[!UICONTROL Liste lesen]** hinzu, um Ihre Empfängerliste auszuwählen.
1. Die zu verarbeitende Liste kann explizit angegeben, von einem Script berechnet oder dynamisch abgerufen werden. Dies hängt von den hier aktivierten Optionen oder angegebenen Parametern ab.

   ![Aktivität „Liste lesen“ mit der explizit angegebenen Liste und dem Abschnitt &quot;Source-Filterung“.](assets/uc_enrichment_1.png)

1. Fügen Sie die Aktivität **[!UICONTROL Aufspaltung]** hinzu, um die Empfänger, die im aktuellen Monat Geburtstag haben, von den restlichen Empfängern zu trennen.
1. Um Ihre Liste aufzuspalten, wählen Sie in der Kategorie **[!UICONTROL Filterung der Datensätze]** die Option **[!UICONTROL Filterbedingung für die Eingangspopulation hinzufügen]** aus. Klicken Sie danach auf **[!UICONTROL Bearbeiten]**.

   ![Registerkarte „Teilmengen aufteilen“ mit hervorgehobener Filterbedingung für eingehende Populationen hinzufügen und Link bearbeiten.](assets/uc_enrichment_2.png)

1. Wählen Sie **[!UICONTROL Filterbedingungen]** aus und danach die Schaltfläche **[!UICONTROL Ausdruck bearbeiten]**, um nach dem Geburtstagsmonat zu filtern.

   ![Fenster des Zielelements mit hervorgehobener Schaltfläche „Ausdruck bearbeiten“ neben dem Feld „Ausdruck“.](assets/uc_enrichment_3.png)

1. Wählen Sie **[!UICONTROL Erweiterte Auswahl]** und danach **[!UICONTROL Formel von einem Ausdruck ausgehend erstellen]** aus und fügen Sie den folgenden Ausdruck hinzu: Month(@birthDate).
1. Wählen Sie in der Spalte **[!UICONTROL Operator]** die Option **[!UICONTROL gleich]** aus.
1. Filtern Sie Ihre Bedingung weiter, indem Sie für den Monat den **[!UICONTROL Wert]** des aktuellen Datums hinzufügen: Month(GetDate()).

   Dadurch werden Empfänger abgefragt, deren Geburtsmonat mit dem aktuellen Monat übereinstimmt.

   ![Bedingung des Zielelements: Geburtsmonat gleich dem aktuellen Datum plus 14 Tage.](assets/uc_enrichment_4.png)

1. Klicken Sie auf **[!UICONTROL Beenden]**. Wählen Sie dann im Tab **[!UICONTROL Allgemein]** der Aktivität **[!UICONTROL Aufspaltung]** in der Kategorie **[!UICONTROL Ergebnisse]** die Option **[!UICONTROL Komplement erzeugen]** aus.

   Mit dem Ergebnis von **[!UICONTROL Komplement]** können Sie eine Versandaktivität hinzufügen oder eine Liste aktualisieren. In unserem Beispiel haben wir einfach die Aktivität **[!UICONTROL Ende]** hinzugefügt.

   ![Registerkarte „Allgemein“ aufteilen, wobei die Option „Komplement erzeugen“ im Abschnitt „Ergebnisse“ aktiviert ist.](assets/uc_enrichment_6.png)

Konfigurieren Sie anschließend die Aktivität **[!UICONTROL Anreicherung]**:

1. Fügen Sie die Aktivität **[!UICONTROL Anreicherung]** nach Ihrer Teilmenge ein, um Ihre benutzerdefinierten Datumsfelder hinzuzufügen.

   ![Workflow mit einer Anreicherungsaktivität wurde zur Transition der Teilmenge der Aufspaltungsaktivität hinzugefügt.](assets/uc_enrichment_7.png)

1. Öffnen Sie die Aktivität **[!UICONTROL Anreicherung]**. Wählen Sie in der Kategorie **[!UICONTROL Zusatzinformationen]** die Option **[!UICONTROL Daten hinzufügen]** aus.

   ![Aktivität „Anreicherung“ mit hervorgehobenem Link „Daten hinzufügen“ im Abschnitt mit ergänzenden Informationen.](assets/uc_enrichment_8.png)

1. Wählen Sie zuerst **[!UICONTROL Daten in Relation mit der Filterdimension]** und danach **[!UICONTROL Daten der Filterdimension]** aus.
1. Klicken Sie auf die Schaltfläche **[!UICONTROL Hinzufügen]**.

   ![Daten zum Hinzufügen eines Fensters mit hervorgehobener Schaltfläche „Hinzufügen“ neben der Liste der Ausgabespalten.](assets/uc_enrichment_9.png)

1. Fügen Sie einen **[!UICONTROL Titel]** hinzu. Wählen Sie dann in der Spalte **[!UICONTROL Ausdruck]** die Option **[!UICONTROL Ausdruck bearbeiten]** aus.

   ![Ausgabespalten, wobei die Beschriftung „Geburtsdatum“ und die Schaltfläche „Ausdruck bearbeiten“ in der Spalte „Ausdruck“ hervorgehoben sind.](assets/uc_enrichment_10.png)

1. Zuerst muss die Woche vor dem Geburtstag als das **Gültigkeitsstartdatum** mit dem folgenden **[!UICONTROL Ausdruck]** ausgewählt werden: `SubDays([target/@birthDate], 7)`.

   ![Ausgabespalten mit der Beschriftung „Geburtsdatum“ und dem Ausdruck „Geburtsdatum“ (Ziel/@birthDate).](assets/uc_enrichment_11.png)

1. Um danach das benutzerdefinierte Datumsfeld **Gültigkeitsenddatum** zu erstellen, mit dem die Woche nach dem Geburtstag ausgewählt wird, muss dieser **[!UICONTROL Ausdruck]** hinzugefügt werden: `AddDays([target/@birthDate], 7)`.

   Sie können Ihren Ausdruck mit einem Titel kennzeichnen.

   ![Ausgabespalten, in denen das Geburtsdatum und die Spalte für das Gültigkeitsstartdatum mit Ausdruck und Alias aufgelistet sind.](assets/uc_enrichment_12.png)

1. Klicken Sie auf **[!UICONTROL OK]**. Ihre Anreicherung ist nun fertig.

Nach der Aktivität **[!UICONTROL Anreicherung]** können Sie einen Versand hinzufügen. In unserem Fall haben wir einen E-Mail-Versand hinzugefügt, mit dem Empfangende, die im aktuellen Monat Geburtstag haben, ein spezielles Angebot mit Gültigkeitsdaten erhalten.

1. Fügen Sie die Aktivität **[!UICONTROL E-Mail-Versand]** per Drag &amp; Drop nach der Aktivität **[!UICONTROL Anreicherung]** ein.

   ![Workflow mit einer E-Mail-Versandaktivität wurde nach der Anreicherungsaktivität hinzugefügt.](assets/uc_enrichment_15.png)

1. Doppelklicken Sie auf die Aktivität **[!UICONTROL E-Mail-Versand]**, um Ihren Versand zu personalisieren.
1. Fügen Sie zu Ihrem Versand einen **[!UICONTROL Titel]** hinzu und wählen Sie dann **[!UICONTROL Fortfahren]** aus.
1. Bestätigen Sie die Erstellung des E-Mail-Versands mithilfe der **[!UICONTROL Speichern]**-Schaltfläche.
1. Vergewissern Sie sich im Tab **[!UICONTROL Validierung]** in den **[!UICONTROL Versandeigenschaften]** der E-Mail, dass die Option **[!UICONTROL Vor dem Start Versand bestätigen]** aktiviert ist.

   Starten Sie dann den Workflow, um Ihre ausgehende Transition mit den ausgewählten Daten anzureichern.

   ![Registerkarte „Validierungen“ der Versandeigenschaften mit der Option Versand vor Versand bestätigen.](assets/uc_enrichment_18.png)

Sie können jetzt Ihre E-Mail-Nachricht mit den benutzerdefinierten Feldern gestalten, die Sie in der Aktivität **[!UICONTROL Anreicherung]** erstellt haben.

1. Doppelklicken Sie auf die Aktivität **[!UICONTROL E-Mail-Versand]**.
1. Fügen Sie Ihrer E-Mail die Zielgruppenerweiterungen zu hinzu. Diese sollten sich innerhalb des folgenden Ausdrucks befinden, damit Sie das Format der Gültigkeitsdaten konfigurieren können.

   ```
   <%=
           formatDate(targetData.alias of your expression,"%2D.%2M")  %>
   ```

1. Klicken Sie auf die Schaltfläche in der Personalization-Symbolleiste mit einem Dropdown-Pfeil.![&#128279;](assets/uc_enrichment_16.png). Select **[!UICONTROL Erweiterung des Zieldatensatzes]** führte anschließend die zuvor erstellten benutzerdefinierten Gültigkeitsdaten mit der Aktivität **[!UICONTROL Anreicherung]** durch, um Ihre Erweiterung zum formatDate-Ausdruck hinzuzufügen.

   ![Untermenü-Erweiterung der Personalization-Menüs: Gültigkeitsstartdatum und Gültigkeitsenddatum der Liste.](assets/uc_enrichment_19.png)

1. Konfigurieren Sie Ihren E-Mail-Inhalt nach Bedarf.

   ![Senden Sie E-Mails an HTML-Inhalte mit formatDate-Ausdrücken, indem Sie targetData-Felder für die Gültigkeitsdaten verwenden.](assets/uc_enrichment_17.png)

1. Sehen Sie sich Ihre E-Mail in der Vorschau an, um zu überprüfen, ob die benutzerdefinierten Datumsfelder korrekt konfiguriert wurden.

   ![Registerkarte „E-Mail-Vorschau“, auf der die Geburtstagsnachricht mit den ausgefüllten Gültigkeitsdaten 12/20 bis 01/03 angezeigt wird.](assets/uc_enrichment_20.png)

Ihre E-Mail ist jetzt bereit. Sie können mit dem Ausführen Ihrer Testsendungen beginnen und den Versand Ihrer Geburtstags-E-Mails bestätigen.
