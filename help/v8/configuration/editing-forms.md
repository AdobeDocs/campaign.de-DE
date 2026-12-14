---
product: campaign
title: Bearbeiten von Formularen
description: Bearbeiten von Formularen
feature: Configuration
version: Campaign v8, Campaign Classic v7
role: Developer
exl-id: 24604dc9-f675-4e37-a848-f1911be84f3e
TQID: 'https://experienceleague.adobe.com/9HCx821ff3mVcpUhmpUziFpZdmAnPUC49ootzGDOjLQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: eff19c99-440a-4318-b319-444edc4d8d8f
    internal-label: Upgrade
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 22d1f1c0d684951999f8f49772629c0e9afceca2
workflow-type: tm+mt
source-wordcount: '1078'
ht-degree: 3%
---
# Bearbeiten von Formularen{#editing-forms}

## Übersicht

Marketer und Operatoren verwenden Eingabeformulare, um Datensätze zu erstellen, zu ändern und in der Vorschau anzuzeigen. Forms zeigt eine visuelle Darstellung von Informationen an.

Struktur, Formatierung und Steuerelemente von Eingabeformularen finden Sie unter [Eingabeformulare](../dev/forms.md).

Sie können Formulare erstellen und ändern:

* Sie können die werkseitigen Eingabeformulare ändern, die standardmäßig bereitgestellt werden. Die werkseitigen Eingabeformulare basieren auf den werkseitigen Datenschemata.
* Sie können benutzerdefinierte Eingabeformulare erstellen, die auf von Ihnen definierten Datenschemata basieren.

Forms sind Entitäten des Typs `xtk:form`. Sie können die Struktur des Eingabeformulars im Schema `xtk:form` anzeigen. Um dieses Schema anzuzeigen, wählen Sie **[!UICONTROL Administration]** > **[!UICONTROL Konfiguration]** > **[!UICONTROL Datenschemata]** aus dem Menü aus. Weitere Informationen zur [Formularstruktur](../dev/forms.md).

Um auf Eingabeformulare zuzugreifen, wählen Sie **[!UICONTROL Administration] > [!UICONTROL Konfiguration] > [!UICONTROL Eingabeformulare]** aus dem Menü:

![](assets/d_ncs_integration_form_arbo.png)

Um Formulare zu entwerfen, bearbeiten Sie den XML-Inhalt im XML-Editor:

![](assets/d_ncs_integration_form_edit.png)

[Weitere Informationen](../dev/forms.md#formatting)

Um ein Formular in der Vorschau anzuzeigen, klicken Sie auf die Registerkarte **[!UICONTROL Vorschau]**:

![](assets/d_ncs_integration_form_preview.png)

## Formulartypen

Sie können verschiedene Arten von Eingabeformularen erstellen. Der Formulartyp bestimmt, wie Benutzer im Formular navigieren:

* Konsolen-Bildschirm

  Dies ist der Standardformulartyp. Das Formular besteht aus einer einzelnen Seite.

  ![](assets/console_screen_form.png)

* Content-Management

  Verwenden Sie diesen Formulartyp für das Content-Management. Siehe diesen [Anwendungsfall](../delivery/use-case-creating-content-management.md).

  ![](assets/d_ncs_content_form13.png)

* Assistent

  Dieses Formular umfasst mehrere unverankerte Bildschirme, die in einer bestimmten Reihenfolge angeordnet sind. Benutzer navigieren von einem Bildschirm zum nächsten. [Weitere Informationen](../dev/forms.md#wizards)

* Iconbox

  Dieses Formular umfasst mehrere Seiten. Um im Formular zu navigieren, klicken Benutzer auf die Symbole links neben dem Formular.

  ![](assets/iconbox_form_preview.png)

* Notebook

  Dieses Formular umfasst mehrere Seiten. Um im Formular zu navigieren, wählen Benutzer Registerkarten oben im Formular aus.

  ![](assets/notebook_form_preview.png)

* Vertikale Trennung

  Dieses Formular zeigt einen Navigationsbaum an.

* Horizontale Trennung

  Dieses Formular zeigt eine Liste von Elementen an.

## Verweise auf Bilder

Um Bilder zu finden, wählen Sie **[!UICONTROL Administration]** > **[!UICONTROL Konfiguration]** > **[!UICONTROL Bilder]** aus dem Menü aus.

Um ein Bild mit einem Element im Formular zu verknüpfen, z. B. mit einem Symbol, können Sie einen Verweis auf ein Bild hinzufügen. Verwenden Sie das Attribut `img` beispielsweise im Element `<container>`.

Syntax: `img="`*`namespace`*`:`*`filename`*`.`*`extension`*`"`

Dieses Beispiel zeigt Verweise auf die Bilder `book.png` und `detail.png` aus dem Namespace `ncm`:

```xml
<container img="ncm:book.png" label="General">
[…]
</container>
<container img="ncm:detail.png" label="Details">
[…]
</container>
```

Diese Bilder werden für Symbole verwendet, auf die Benutzer klicken, um in einem mehrseitigen Formular zu navigieren:

![](assets/nested_forms_preview.png)


## Einfaches Formular erstellen {#create-simple-form}

Gehen Sie wie folgt vor, um ein Formular zu erstellen:

1. Wählen Sie im Menü **[!UICONTROL Administration]** > **[!UICONTROL Konfiguration]** > **[!UICONTROL Formulare]**.
1. Klicken Sie oben rechts in der Liste auf die Schaltfläche **[!UICONTROL Neu]**.

   ![](assets/input-form-create-1.png)

1. Geben Sie die Formulareigenschaften an:

   * Geben Sie den Formularnamen und den Namespace an.

     Der Formularname und der Namespace können mit dem zugehörigen Datenschema übereinstimmen.  Dieses Beispiel zeigt ein Formular für das Datenschema `cus:order`:

     ```xml
     <form entitySchema="xtk:form" img="xtk:form.png" label="Order" name="order" namespace="cus" type="iconbox" xtkschema="xtk:form">
       […]
     </form>
     ```

     Alternativ können Sie das Datenschema explizit im Attribut `entity-schema` angeben.

     ```xml
     <form entity-schema="cus:stockLine" entitySchema="xtk:form" img="xtk:form.png" label="Stock order" name="stockOrder" namespace="cus" xtkschema="xtk:form">
       […]
     </form>
     ```

   * Geben Sie den Titel an, der auf dem Formular angezeigt werden soll.
   * Geben Sie optional den Formulartyp an. Wenn Sie keinen Formulartyp angeben, wird standardmäßig der Konsolenbildschirmtyp verwendet.

     ![](assets/input-form-create-2.png)

     Wenn Sie ein mehrseitiges Formular entwerfen, können Sie den Formulartyp im Element `<form>` weglassen und den Typ in einem Container angeben.

1. Klicken Sie auf **[!UICONTROL Speichern]**.

1. Fügen Sie die Formularelemente ein.

   Um beispielsweise ein Eingabefeld einzufügen, verwenden Sie das Element `<input>`. Legen Sie das Attribut `xpath` auf den Feldverweis als XPath-Ausdruck fest. [Weitere Informationen](../dev/schema-structure.md#reference-with-xpath)

   Dieses Beispiel zeigt Eingabefelder, die auf dem Schema `nms:recipient` basieren.

   ```xml
   <input xpath="@firstName"/>
   <input xpath="@lastName"/>
   ```

1. Wenn das Formular auf einem bestimmten Schematyp basiert, können Sie die Felder für dieses Schema nachschlagen:

   1. Klicken Sie auf **[!UICONTROL Einfügen]** > **[!UICONTROL Dokumentfelder]**.

      ![](assets/input-form-create-4.png)

   1. Select das Feld aus und klicken Sie auf **[!UICONTROL OK]**.

      ![](assets/input-form-create-5.png)

1. Geben Sie optional den Feldeditor an.

   Jedem Datentyp ist ein Standardeditor für Felder zugeordnet:
   * Für ein Feld vom Typ Datum zeigt das Formular einen Eingabekalender an.
   * Für ein Feld vom Typ Auflistung zeigt das Formular eine Auswahlliste an.

   Sie können die folgenden Typen von Feldeditoren verwenden:

   | Feld-Editor | Formularattribut |
   | --- | --- |
   | Optionsfeld | `type="radiobutton"` |
   | Kontrollkästchen | `type="checkbox"` |
   | Baum bearbeiten | `type="tree"` |

   Weitere Informationen zu [Speicherlisten-Steuerelementen](../dev/forms.md#memory-list-controls).

1. Definieren Sie optional den Zugriff auf die Felder:

   | Element | Attribut | Beschreibung |
   | --- | --- | --- |
   | `<input>` | `read-only="true"` | Bietet schreibgeschützten Zugriff auf ein Feld |
   | `<container>` | `type="visibleGroup" visibleIf="`*edit-expr*`"` | Zeigt bedingt eine Gruppe von Feldern an |
   | `<container>` | `type="enabledGroup" enabledIf="`*edit-expr*`"` | Bedingte Aktivierung einer Feldergruppe |

   Beispiel:

   ```xml
   <container type="enabledGroup" enabledIf="@gender=1">
     […]
   </container>
   <container type="enabledGroup" enabledIf="@gender=2">
     […]
   </container>
   ```

1. Verwenden Sie optional Container, um Felder in Abschnitte zu gruppieren.

   ```xml
   <container type="frame" label="Name">
      <input xpath="@firstName"/>
      <input xpath="@lastName"/>
   </container>
   <container type="frame" label="Contact details">
      <input xpath="@email"/>
      <input xpath="@phone"/>
   </container>
   ```

   ![](assets/input-form-create-3.png)

## Erstellen eines mehrseitigen Formulars {#create-multipage-form}

Sie können mehrseitige Formulare erstellen. Sie können Formulare auch in anderen Formularen verschachteln. Lesen Sie mehr über [Container, Notebooks und iconbox-Formulare](../dev/forms.md#containers).

## Ändern eines werkseitigen Eingabeformulars {#modify-factory-form}

Gehen Sie wie folgt vor, um ein Factory-Formular zu ändern:

1. Ändern des werkseitigen Eingabeformulars:

   1. Wählen Sie im Menü **[!UICONTROL Administration]** > **[!UICONTROL Konfiguration]** > **[!UICONTROL Formulare]**.
   1. Select erstellt ein Eingabeformular und ändert es.

   Sie können Factory-Datenschemata erweitern, aber nicht Factory-Eingabeformulare. Es wird empfohlen, die werkseitigen Eingabeformulare direkt zu ändern, ohne sie neu zu erstellen. Bei Software-Upgrades werden Ihre Änderungen in den werkseitigen Eingabeformularen mit den Upgrades zusammengeführt. Wenn die automatische Zusammenführung fehlschlägt, können Sie die Konflikte auflösen.

   Wenn Sie beispielsweise ein Factory-Schema mit einem zusätzlichen Feld erweitern, können Sie dieses Feld dem zugehörigen Factory-Formular hinzufügen.

## Formulare validieren {#validate-forms}

Sie können Validierungssteuerelemente in Formulare einbeziehen.

### Pflichtfelder überprüfen

Sie können die obligatorischen Informationen überprüfen:

* Verwenden Sie das Attribut `required="true"` für die erforderlichen Felder.
* Verwenden Sie den Knoten `<leave>`, um diese Felder zu überprüfen und Fehlermeldungen anzuzeigen.

In diesem Beispiel ist die E-Mail-Adresse erforderlich und eine Fehlermeldung wird angezeigt, wenn der Benutzer diese Informationen nicht bereitgestellt hat:

```xml
<input xpath="@email" required="true"/>
<leave>
  <check expr="@email!=''">
    <error>The email address is required.</error>
  </check>
</leave>
```

Weitere Informationen zu [Ausdrucksfeldern](../dev/forms.md#expression-field) und [Formularkontext](../dev/forms.md#context-of-forms).

### Validieren von Werten

Sie können JavaScript SOAP-Aufrufe verwenden, um Formulardaten in der Konsole zu überprüfen. Verwenden Sie diese Aufrufe für eine komplexe Validierung, z. B. um einen Wert mit einer Liste autorisierter Werte zu vergleichen. [Weitere Informationen](../dev/forms.md#soap-methods)

1. Erstellen Sie eine Validierungsfunktion in einer JS-Datei.

   Beispiel:

   ```js
   function nms_recipient_checkValue(value)
   {
     logInfo("checking value " + value)
     if (…)
     {
       logError("Value " + value + " is not valid")
     }
     return 1
   }
   ```

   In diesem Beispiel trägt die Funktion den Namen `checkValue`. Diese Funktion wird verwendet, um den Datentyp `recipient` im Namespace `nms` zu überprüfen. Der zu überprüfende Wert wird protokolliert. Wenn der Wert ungültig ist, wird eine Fehlermeldung protokolliert. Wenn der Wert gültig ist, wird der Wert 1 zurückgegeben.

   Sie können den zurückgegebenen Wert verwenden, um das Formular zu ändern.

1. Fügen Sie im Formular das Element `<soapCall>` zum Element `<leave>` hinzu.

   In diesem Beispiel wird ein SOAP-Aufruf verwendet, um die Zeichenfolge `@valueToCheck` zu validieren:

   ```xml
   <form name="recipient" (…)>
   (…)
     <leave>
       <soapCall name="checkValue" service="nms:recipient">
         <param exprIn="@valueToCheck" type="string"/>
       </soapCall>
     </leave>
   </form>
   ```

   In diesem Beispiel werden die Methode `checkValue` und der Service `nms:recipient` verwendet:

   * Der Service ist der Namespace und der Datentyp.
   * Die Methode ist der Funktionsname. Beim Namen wird zwischen Groß- und Kleinschreibung unterschieden.

   Der Aufruf erfolgt synchron.

   Alle Ausnahmen werden angezeigt. Wenn Sie das Element `<leave>` verwenden, können Benutzer das Formular erst speichern, nachdem die eingegebenen Informationen validiert wurden.

Dieses Beispiel zeigt, wie Sie Service-Aufrufe in Formularen durchführen können:

```xml
<enter>
  <soapCall name="client" service="c4:ybClient">
    <param exprIn="@id" type="string"/>
    <param type="boolean" xpathOut="/tmp/@count"/>
  </soapCall>
</enter>
```

In diesem Beispiel ist die Eingabe eine ID, bei der es sich um einen Primärschlüssel handelt. Wenn Benutzende das Formular für diese ID ausfüllen, wird ein SOAP-Aufruf mit dieser ID als Eingabeparameter durchgeführt. Die Ausgabe ist ein boolescher Wert, der in dieses Feld geschrieben wird: `/tmp/@count`. Sie können diesen booleschen Wert im Formular verwenden. Weitere Informationen zum [Formularkontext](../dev/forms.md#context-of-forms).
