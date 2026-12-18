---
title: Arbeiten mit Filtern in Adobe Campaign
description: Erfahren Sie, wie Sie Ihre Daten filtern und Filter in Campaign speichern können.
feature: Audiences, Profiles
role: User
level: Beginner
exl-id: 873578f6-6af9-4d0c-8df3-cce320fc6a4e
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ZhEye69T-u--8tgV8ONBX9nRkdJFUSvx8RIKqq0bFsI'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2532'
ht-degree: 68%
---
# Arbeiten mit Filtern{#create-filters}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie vordefinierte Filter, Schnellfilter und erweiterte Filter verwenden können, um schnell auf eine definierte Untergruppe zuzugreifen, benutzerdefinierte Filter für bestimmte Felder zu erstellen und erweiterte Filter zu speichern und für andere Campaign-Benutzer freizugeben.

>[!ENDSHADEBOX]

Beim Filtern von Daten wird ein Datensatz so eingegrenzt, dass er nur noch Einträge enthält, die bestimmten Kriterien entsprechen. Diese Teilmenge kann dann für zielgerichtete Aktionen (wie Aktualisierungen oder Zielgruppenerstellung) oder für Analysen verwendet werden.

Beim Durchsuchen von Campaign werden die Daten in Listen angezeigt. Sie können integrierte Filter anwenden, um schnell auf eine definierte Teilmenge zuzugreifen, z. B. Adressen in Quarantäne, nicht kontaktierte Empfängerinnen und Empfänger oder Einträge, die in einem bestimmten Altersbereich liegen oder ein bestimmtes Erstellungsdatum haben.

Sie können auch benutzerdefinierte Filter erstellen, diese zur späteren Verwendung speichern und für andere Campaign-Benutzende freigeben.

Filter werden **dynamisch angewendet**: Wenn sich die Daten ändern, werden die gefilterten Ergebnisse automatisch aktualisiert.

>[!NOTE]
>
>Die Konfigurationseinstellungen der Benutzeroberfläche werden lokal auf Geräteebene definiert. Manchmal kann es notwendig sein, diese Daten zu bereinigen, insbesondere wenn Probleme beim Aktualisieren von Daten auftreten. Verwenden Sie dazu das Menü **[!UICONTROL Datei > Lokalen Cache löschen]**.

Die folgenden Filtertypen sind in Adobe Campaign verfügbar:

* [Vordefinierte Filter](#predefined-filters)
* [Schnellfilter](#quick-filters)
* [Erweiterte benutzerdefinierte Filter](#advanced-filters)

## Vordefinierte Filter{#predefined-filters}

### Vordefinierte Filter in den Dashboards

Standardmäßig zeigt Adobe Campaign alle Datenbankdatensätze an, die der Benutzer lesen darf. Sie können diese Daten mithilfe der Optionen filtern, die im oberen Abschnitt des Browser-Fensters verfügbar sind.

![Empfänger-Dashboard mit hervorgehobenem Filterbereich: Ordnersymbol, Schnellsuchfeld und Sortierliste](assets/filter_web_zone.png)

Es gibt unterschiedliche Möglichkeiten, die angezeigten Daten zu filtern und zu anzuzeigen. Bei Bedarf können diese zusammen verwendet werden. Auf den folgenden Registerkarten erfahren Sie mehr über Filteroptionen.


>[!BEGINTABS]

>[!TAB Nach Ordner filtern]

Um Daten nach ihrem Ordner zu filtern, klicken Sie auf das Symbol **[!UICONTROL Ordner]** und wählen Sie den Ordner aus, der die anzuzeigenden Daten enthält.

![Ordnermenü wurde von Profilen und Zielgruppen auf Empfänger, Clients und Neu erweitert](assets/filter_web_select_folder.png)

Nur die Profile im Ordner werden angezeigt:

![Empfängerliste gefiltert nach Profilen und Zielgruppen > Empfänger > Clients > Neuer Ordner](assets/filter_web_folder_display.png)

Über das rechts von der Zeile der Ordnerauswahl gelegene Kreuz kann der Standard-Anzeigemodus wieder aktiviert werden.

>[!TAB Nach Status filtern]

Je nach Typ der angezeigten Informationen können Sie einen Filter nach Status oder Zustand anwenden.

Sie können beispielsweise für Sendungen festlegen, dass nur abgeschlossene Sendungen angezeigt werden sollen, wie unten dargestellt:

![Dropdown-Liste mit dem Status des Versand-Dashboards, in der alle Status, „In Bearbeitung“, „Beendet“ und andere Status aufgelistet sind](assets/filter_delivery.png)

>[!TAB Sortieren nach]

Über die Dropdown-Liste rechts neben dem Filterfeld „nach Ordner“ können Sie die Sortierreihenfolge der angezeigten Daten auswählen. Der Inhalt dieses Felds hängt vom Typ der Daten auf der Seite ab.

Sie können Aufgaben beispielsweise nach Priorität, Erstellungsdatum oder alphabetischer Reihenfolge sortieren.

![Aufgaben-Dashboard sortieren nach Dropdown-Liste mit Titel von A bis Z, „Neueste zuerst“, „Älteste zuerst“ und „Nach Priorität“](assets/order_data_sample.png)

>[!TAB Schnellsuche]

Verwenden Sie das Suchfeld, um schnell auf ein bestimmtes Element zuzugreifen: Geben Sie im Titel oder im internen Namen des Elements enthaltene Zeichen ein und bestätigen Sie die Eingabe, um die Daten auf der Seite automatisch zu filtern.

![Versand-Dashboard gefiltert, indem Nachrichten in das Suchfeld eingegeben werden](assets/filter_search.png)

Klicken Sie auf das Kreuz, um den Inhalt des Suchfelds zu löschen und erneut alle vorhandenen Elemente anzuzeigen.

>[!ENDTABS]

### Vordefinierte Filter im Explorer

Vordefinierte Filter sind über den Button **Filter** oberhalb jeder Liste verfügbar.

Für die Profile sind beispielsweise die folgenden integrierten Filter verfügbar:

![Dropdown-Liste „Filter“ der Empfängerliste mit integrierten Filtern wie Geöffnet, aber nicht angeklickt](assets/built-in-filters.png)

Sie können im Knoten **[!UICONTROL Profile und Zielgruppen > Vordefinierte Filter]** des Explorers auf die Filterdetails zugreifen.

>[!NOTE]
>
>Für alle anderen Datenlisten werden vordefinierte Filter im Knoten **[!UICONTROL Administration > Konfiguration > Vordefinierte Filter]** gespeichert.

Wählen Sie einen Filter aus, um dessen Definition anzuzeigen.

![Knoten „Vordefinierte Filter“ im Explorer, wobei der Filter „Geöffnet“ ausgewählt und seine Filterbedingungen angezeigt werden](assets/predefined-filter-list.png)

Verwenden Sie die letzte Registerkarte, um die gefilterten Daten in der Vorschau anzuzeigen.

![Registerkarte „Vorschau“ des vordefinierten Filters „Nach Altersbereich“, mit Mindestalter 25 und Höchstalter 45 und übereinstimmenden Empfängern](assets/built-in-filter-preview.png)


+++  Integrierte vordefinierte Filter für Profile

<table> 
 <tbody> 
  <tr> 
   <td> <strong>Titel</strong><br /> </td> 
   <td> <strong>Abfrage</strong><br /> </td> 
  </tr> 
  <tr> 
   <td> Haben geöffnet<br /> </td> 
   <td> Auswahl der Empfänger, die einen Versand geöffnet haben.<br /> </td> 
  </tr> 
  <tr> 
   <td> Haben geöffnet aber nicht geklickt<br /> </td> 
   <td> Auswahl der Empfänger, die den angegebenen Versand geöffnet, aber keinen Link angeklickt haben.<br /> </td> 
  </tr> 
  <tr> 
   <td> Inaktive Empfänger<br /> </td> 
   <td> Auswahl der Empfänger, die seit der angegebenen Anzahl an Monaten keinen Versand geöffnet haben.<br /> </td> 
  </tr> 
  <tr> 
   <td> Letzte Aktivität nach Gerätetyp<br /> </td> 
   <td> Auswahl der Empfänger, die unter Verwendung eines Geräts vom Typ X den Versand Y in den letzten Z Tagen angeklickt oder geöffnet haben.<br /> </td> 
  </tr> 
  <tr> 
   <td> Letzte Aktivität nach Gerätetyp (Tracking)<br /> </td> 
   <td> Auswahl der Empfänger, die unter Verwendung eines Geräts vom Typ X den Versand Y in den letzten Z Tagen angeklickt oder geöffnet haben.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nicht kontaktierte Empfänger<br /> </td> 
   <td> Auswahl der Empfänger, die seit X Monaten nicht über den Kanal Y kontaktiert wurden.<br /> </td> 
  </tr> 
  <tr> 
   <td> Sehr aktive Empfänger<br /> </td> 
   <td> Auswahl der Empfänger, die in den letzten X Monaten mindestens Y Mal geklickt haben.<br /> </td> 
  </tr> 
  <tr> 
 <td> E-Mail-Adresse, die auf die Blockierungsliste gesetzt wurde<br /> </td> 
    <td> Wählt Empfänger aus, deren E-Mail-Adresse sich auf der Blockierungsliste befindet.<br/> </td>
  </tr> 
  <tr> 
   <td> E-Mail-Adresse in Quarantäne<br /> </td> 
   <td> Auswahl der Empfänger, deren E-Mail-Adresse in Quarantäne ist.<br /> </td> 
  </tr> 
  <tr> 
   <td> Im Ordner mehrfach enthaltene E-Mail-Adressen<br /> </td> 
   <td> Auswahl der Empfänger, deren E-Mail-Adresse mehrfach im zugrunde liegenden Ordner enthalten ist.<br /> </td> 
  </tr> 
  <tr> 
   <td> Haben weder geöffnet noch geklickt<br /> </td> 
   <td> Auswahl der Empfänger, die den angegebenen Versand weder geöffnet noch darin auf einen Link geklickt haben.<br /> </td> 
  </tr> 
  <tr> 
   <td> Neue Empfänger (Tage)<br /> </td> 
   <td> Auswahl der Empfänger, die in den letzten X Tagen erstellt wurden.<br /> </td> 
  </tr> 
  <tr> 
   <td> Neue Empfänger (Minuten)<br /> </td> 
   <td> Auswahl der Empfänger, die in den letzten X Minuten erstellt wurden.<br /> </td> 
  </tr> 
  <tr> 
   <td> Neue Empfänger (Monate)<br /> </td> 
   <td> Auswahl der Empfänger, die in den letzten X Monaten erstellt wurden.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nach Abonnement<br /> </td> 
   <td> Auswahl der Empfänger, die den angegebenen Dienst abonniert haben.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nach Klicks auf eine spezifische URL<br /> </td> 
   <td> Auswahl der Empfänger, die im Versand X auf die URL Y geklickt haben.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nach Verhalten im Anschluss an einen Versand<br /> </td> 
   <td> Auswahl der Empfänger, die nach Erhalt des Versands X mit dem Verhalten Y reagiert haben.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nach Erstellungsdatum<br /> </td> 
   <td> Auswahl der Empfänger, die im Zeitraum von vor X bis Y Monaten (jeweils aktuelles Datum abzüglich n Monate) erstellt wurden.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nach Liste<br /> </td> 
   <td> Auswahl der Empfänger, die der angegebenen Liste angehören.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nach Anzahl an Klicks<br /> </td> 
   <td> Auswahl der Empfänger, die in den letzten X Monaten zwischen Y und Z Mal in Sendungen geklickt haben.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nach Anzahl an empfangenen Nachrichten<br /> </td> 
   <td> Auswahl der Empfänger, die über den angegebenen Kanal in den letzten X Monaten zwischen Y und Z Nachrichten erhalten haben.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nach Anzahl an Öffnungen<br /> </td> 
   <td> Auswahl der Empfänger, die in den letzten X Monaten zwischen Y und Z Sendungen geöffnet haben.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nach Name oder E-Mail<br /> </td> 
   <td> Auswahl der Empfänger nach Nachname oder E-Mail-Adresse.<br /> </td> 
  </tr> 
  <tr> 
   <td> Nach Altersgruppen<br /> </td> 
   <td> Auswahl der Empfänger im Alter von X bis Y Jahren.<br /> </td> 
  </tr> 
 </tbody> 
</table>

+++

#### Standardfilter{#default-filters}

In den Feldern oberhalb jeder Liste können Sie den **vordefinierten Standardfilter** für diese Liste verwenden. Für die Empfängerliste können Sie standardmäßig nach dem Namen und der E-Mail-Adresse filtern.

![Empfängerliste, die mit Lucas im Feld „Standardnachname“ gefiltert wurde und zwei Profile zurückgibt](assets/filter-recipient-name.png)


>[!NOTE]
>
>Das Zeichen **%** ersetzt alle Zeichenfolgen. Geben Sie beispielsweise `%@gmail.com` im E-Mail-Feld ein, um alle Profile mit einer Gmail-Adresse anzuzeigen. Geben Sie `%@L` im Nachnamenfeld ein, um alle Profile mit „L“ im Nachnamen anzuzeigen.

Um den Standardfilter für eine Empfängerliste zu ändern, gehen Sie zum Knoten **[!UICONTROL Profile und Zielgruppen > Vordefinierte Filter]**.

Standardfilter für andere Datentypen werden im Verzeichnisknoten **[!UICONTROL Administration > Konfigurationen > Vordefinierte Filter]** konfiguriert.

Gehen Sie wie folgt vor:

1. Wählen Sie den Filter aus, der als Standardfilter dienen soll.
1. Klicken Sie auf den Tab **[!UICONTROL Parameter]** und kreuzen Sie die Option **[!UICONTROL Standardfilter für den verbundenen Dokumenttyp]** an.

   Registerkarte ![Parameter eines vordefinierten Filters mit Standardfilter für den verknüpften Dokumenttyp ausgewählt](assets/change-default-filter.png)

1. Deaktivieren Sie diese Option für den aktuellen vordefinierten Filter.
1. Klicken Sie auf die Schaltfläche **[!UICONTROL Speichern]**, um den Filter anzuwenden.
1. Gehen Sie zum Ordner &quot;Empfänger&quot; und klicken Sie auf den Button **[!UICONTROL Diesen Filter entfernen]** rechts neben dem aktuellen Filter: Der neue Standardfilter ist verfügbar.
   ![Empfängerliste mit dem Standardfilter für Abonnements und der Dropdown-Liste „Service“](assets/updated-default-filter.png)


## Schnellfilter{#quick-filters}

Sie können **Schnellfilter** festlegen und kombinieren, um benutzerdefinierte Filter für bestimmte Felder zu erstellen.

Nach dem Hinzufügen werden die Schnellfilterfelder nacheinander über der Datenliste angezeigt. Sie können unabhängig voneinander gelöscht werden.

Schnellfilter sind für jeden Benutzer und jede Benutzerin spezifisch und werden bei jeder Cache-Leerung der Client-Konsole erneut initialisiert.

Wenn Sie einen Filter wiederverwenden müssen, erstellen Sie einen **erweiterten Filter** und speichern Sie ihn. [Weitere Informationen](#advanced-filters).

Gehen Sie wie folgt vor, um einen **Schnellfilter** zu erstellen:

1. Klicken Sie mit der rechten Maustaste auf das Feld, nach dem Sie die Daten filtern möchten, und wählen Sie die Option **[!UICONTROL Nach diesem Feld filtern]** aus.

   ![Rechtsklick auf das Menü im Feld „Sprache“ mit hervorgehobenem Filter für dieses Feld](assets/quick-filter-on-this-field.png)

   Die Standard-Filterfelder werden oberhalb der Liste angezeigt.

   ![Empfängerliste mit einer Sprache gleich Englisch über der Liste hinzugefügt](assets/quick-filter-above-list.png)

1. Wählen Sie die Filteroptionen aus.
1. Verwenden Sie bei Bedarf das graue Symbol rechts neben einem Filter, um ihn zu entfernen.
1. Sie können Filter kombinieren, um Ihre Suche weiter einzuengen.

   ![Sprachfilter und E-Mail-Schnellfilter wurden oberhalb der Liste kombiniert, wobei die Dropdown-Liste E-Mail-Operator geöffnet wurde](assets/add-filter-above-the-list.png)


Wenn Sie nach einem Feld filtern müssen, das im Formular nicht verfügbar ist, sich aber in den Spalten befindet, filtern Sie nach dieser Spalte. Gehen Sie dazu wie folgt vor,

1. Klicken Sie auf das Symbol **[!UICONTROL Liste konfigurieren]**.

   ![Empfängerliste mit dem Symbol Liste konfigurieren unten rechts in der Liste](assets/configure-list.png)

1. Wählen Sie die anzuzeigende Spalte aus, z. B. das Alter der Empfänger, und klicken Sie auf **Ok**.

   ![Dialogfeld zur Listenkonfiguration mit dem Feld „Alter“ wurde den Ausgabespalten hinzugefügt](assets/add-age-column.png)

1. Klicken Sie anschließend mit der rechten Maustaste in der Empfängerliste auf die Spalte **Alter** und wählen Sie **[!UICONTROL Nach dieser Spalte filtern]** aus.

   ![Rechtsklick auf das Menü in der Empfängerliste, mit hervorgehobener Option „Filter für diese Spalte“, angezeigte Spalte „Alter“](assets/age-filter-on-this-column.png)

   Nun können Sie die Filteroptionen bezüglich des Alters auswählen. Fügen Sie einen weiteren Altersfilter hinzu, um einen Bereich zu definieren.

   ![Zwei Altersfilter, größer als 20 und kleiner als 30, geben vier Empfänger zurück](assets/filter-on-age.png)

## Erweiterte Filter{#advanced-filters}

Kombinieren Sie in benutzerdefinierten **erweiterten Filtern** komplexe Kriterien. Verwenden Sie diese Filter, um eine komplexe Abfrage oder eine Kombination von Abfragen Ihrer Daten zu erstellen. Diese Filter können gespeichert und für andere Campaign-Benutzer freigegeben werden.

### Erstellen eines erweiterten Filters{#create-adv-filters}

Um einen **erweiterten Filter** zu erstellen, klicken Sie auf den Button **[!UICONTROL Filter]** und wählen Sie **[!UICONTROL Erweiterte Filter...]** aus.

![Dropdown-Liste „Filter“ der Empfängerliste, unten hervorgehobener Filter „Erweitert“…](assets/adv-filter.png)

Alternativ können Sie mit der rechten Maustaste in die Liste der zu filternden Daten klicken und **[!UICONTROL Erweiterte Filter...]** auswählen.

Definieren Sie die Filterbedingungen. Im folgenden Beispiel filtern Sie nach Empfängern, deren Kundennummer nicht mit NL beginnt und die in Paris oder Los Angeles leben.

1. Klicken Sie auf das Symbol **[!UICONTROL Ausdruck bearbeiten]** der Spalte **[!UICONTROL Ausdruck]**.

   ![Dialogfeld für erweiterten Filter mit dem Symbol Ausdruck bearbeiten in der Spalte Ausdruck](assets/edit-exp.png)

1. Wählen Sie das Feld aus, nach dem gefiltert werden soll.
1. Wählen Sie in der Dropdown-Liste den anzuwendenden Operator aus.

   ![Dialogfeld „Erweiterter Filter“ mit dem Ausdruck „Konto #&quot; und geöffneter Dropdown-Liste „Operator“](assets/select-operator.png)

1. Select hat einen erwarteten Wert aus der Spalte **[!UICONTROL Wert]** erhalten. Sie können mehrere Filter kombinieren, um Ihre Abfrage zu verfeinern. Um eine Filterbedingung hinzuzufügen, klicken Sie auf **[!UICONTROL Hinzufügen]**.

   ![Das Dialogfeld für den erweiterten Filter mit Konto Nr. beginnt mit NL und einer neuen Zeile Und wurde hinzugefügt](assets/add-an-exp.png)

   >[!NOTE]
   >
   >Mithilfe der Pfeile in der Symbolleiste können Sie die Ausdrücke hierarchisch gliedern oder die Reihenfolge der Ausdrücke der Abfrage ändern.

1. Es stehen drei Operatoren zur Kombination von Ausdrücken zur Verfügung: **Und**, **Oder**, **Außer**. Klicken Sie auf den Pfeil, um zu **Oder** zu wechseln.

   ![Dialogfeld „Erweiterter Filter“ mit der Operatorliste „Und“, „Oder“ und „Außer“, geöffnet bei der zweiten Stadt-Bedingung](assets/select-or-operator.png)

1. Klicken Sie auf **[!UICONTROL OK]**, um den Filter zu erstellen und ihn auf die aktuelle Liste anzuwenden.

Der angewendete Filter wird oberhalb der Liste angezeigt.

![Empfängerliste mit angewendetem erweiterten Filter, der als blauer Link über der Liste angezeigt wird](assets/adv-filter-link.png)

Um diesen Filter zu bearbeiten oder zu ändern, klicken Sie oberhalb der Liste auf den Link mit der Beschreibung in Blau.


### Speichern eines erweiterten Filters{#save-adv-filters}

Erweiterte Filter können als [vordefinierter Filter](#predefined-filters) gespeichert werden, sodass Sie sie wiederverwenden und für andere Campaign-Benutzer freigeben können.

Gehen Sie wie folgt vor, um einen erweiterten Filter zu speichern:

1. Klicken Sie auf die Beschreibung des Filters, um ihn zu bearbeiten.
1. Klicken Sie auf **[!UICONTROL Als Filter speichern]** rechts oben im Fenster.

   ![Dialogfeld „Erweiterter Filter“ mit dem Symbol „Als Filter speichern“ oben rechts](assets/save-as-filter.png)

1. Geben Sie einen Namen für diesen Filter ein und speichern Sie ihn.

   ![Dialogfeld „Anwendungsfilter“ mit der Bezeichnung „Paris - LA Neue Benutzer“ und den Filterbedingungen](assets/application-filter-save.png)

Der Filter wird zu den [vordefinierten Filtern](#predefined-filters) hinzugefügt. Er kann von diesem Knoten aus aktualisiert werden.

![Knoten mit vordefinierten Filtern, in dem der neue Filter „Paris - LA - Neue Benutzer“ mit seiner Definition aufgelistet ist](assets/added-to-predefined-filters.png)

>[!NOTE]
>
>Sie können einen Tastaturbefehl für Ihren Filter hinzufügen, um ihn über Ihre Tastatur zu aktivieren.



Dieser Filter ist auch in den vordefinierten Filtern der Empfängerliste verfügbar.

![Dropdown-Liste „Filter“ der Empfängerliste mit hervorgehobenem Filter „Paris - LA Neue Benutzer“](assets/access-to-new-predefined-filter.png)



### Verwenden eines Filters, um ein Segment zu definieren {#filter-as-segment}

Sie können Filter verwenden und kombinieren, um ein Segment der Zielpopulation zu erstellen.

Nach dem Speichern sind erweiterte Filter verfügbar, wenn Sie die Zielpopulation einer Nachricht im Abschnitt **[!UICONTROL Benutzerfilter]** auswählen.

![Dialogfeld „Zieltyp“ mit dem unter „Benutzerfilter“ ausgewählten Filter „Paris - LA Neue Benutzer“](assets/adv-filter-target-type.png)


>[!NOTE]
>
>Verwenden Sie die Option **[!UICONTROL Empfänger von diesem Segment ausschließen]**, um nur Kontakte auszuwählen, die nicht den Filterkriterien entsprechen.


### Verwenden von Funktionen zum Erstellen erweiterter Filter{#use-functions-adv-filters}

Verwenden Sie Funktionen zur Definition des Inhalts des Filters, um erweiterte Filterfunktionen auszuführen. Der Editor für erweiterte Filter nutzt alle Funktionen des Campaign-Abfrage-Editors.

In diesen Beispielen erfahren Sie, wie Sie erweiterte Abfragen erstellen:

* Auf [dieser Seite](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/query.html?lang=de){target="_blank"} erfahren Sie, wie Sie einfache Empfängerattribute für Ihr Targeting verwenden können.
* Auf [dieser Seite](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/designing-queries/query-many-to-many-relationship.html?lang=de){target="_blank"} erfahren Sie, wie Sie nach Empfängern filtern können, die in den letzten 7 Tagen nicht kontaktiert wurden.
* Auf dieser Seite[&#128279;](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/designing-queries/create-a-filter.html?lang=de){target="_blank"} erfahren Sie, wie Sie die Liste der Benutzer abrufen können, die nach aktiven Konten gefiltert werden können.
* Auf [dieser Seite](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/deliveries/send-a-birthday-email.html?lang=de){target="_blank"} erfahren Sie, wie Sie eine Zielgruppe für Geburtstags-E-Mails erstellen können.


### Erweiterte Parameter für vordefinierte Filter {#param-for-data-filters}

Für vordefinierte Filter sind erweiterte Parameter verfügbar. Um darauf zuzugreifen, gehen Sie zur Registerkarte **[!UICONTROL Parameter]** des Filters.

* Um den Filter standardmäßig für alle Listen anzuzeigen, die auf diesem Dokumenttyp basieren, wählen Sie die Option **[!UICONTROL Standardfilter für diesen Dokumenttyp]** aus.

  Beispielsweise wird der Filter **[!UICONTROL Nach Name oder Login]** auf Benutzende angewendet. Diese Option ist ausgewählt, sodass der Filter immer für alle Benutzerlisten angezeigt wird.

* Um einen Filter für alle Campaign-Benutzer verfügbar zu machen, wählen Sie die  Option **[!UICONTROL Mit anderen Benutzern geteilter Filter]** aus.

* Um ein Formular zur Auswahl der Filterkriterien zu definieren, wählen Sie die Option **[!UICONTROL Nutzung eines Formulars zur Parametereingabe]** aus. Dieses Formular muss in der Registerkarte **[!UICONTROL Formular]** im XML-Format eingegeben werden. Zum Beispiel zeigt der integrierte vordefinierte Filter **[!UICONTROL Empfänger, die geöffnet haben]**, der in der Empfängerliste verfügbar ist, ein Filterfeld an, mit dem Sie den Versand auswählen können, für den der Filter gilt.

Registerkarte ![Parameter eines vordefinierten Filters und dessen Dialogfeld „Erweiterte Parameter“ mit Filteroption nicht einschränken](assets/predefined-filters-parameters.png)


* Über den Link **[!UICONTROL Erweiterte Parameter]** können Sie zusätzliche Einstellungen definieren.

  * Sie können eine SQL-Tabelle mit dem Filter verknüpfen, um ihn für alle Bearbeiter freizugeben, die die Tabelle gemeinsam nutzen.
  * Um zu verhindern, dass Benutzer den Filter überschreiben, wählen Sie die Option **[!UICONTROL Filter nicht weiter einschränken]** aus. Diese Option ist beispielsweise für die Filter &quot;Versandempfänger&quot; und &quot;Empfänger von Sendungen eines bestimmten Ordners&quot; aktiv, die im Versand-Assistenten verfügbar sind. Diese Filter können nicht überschrieben werden.

