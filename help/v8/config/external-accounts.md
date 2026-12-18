---
title: Externe Konten in Campaign
description: Konfigurieren Sie externe Konten, um Campaign mit externen Systemen wie POP3-, FDA-, CRM-, Speicher- und Adobe-Lösungen zu verbinden.
feature: Application Settings, External Account
role: Admin
level: Beginner, Intermediate, Experienced
exl-id: 9634b576-2854-4ea9-ba0d-8efaab2c4aee
TQID: 'https://experienceleague.adobe.com/15Nn-l031JWcYJAEooiP6ZN4btvuwd9r1soU3a77Jqk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
  - id: ebf2bfe1-e099-5c32-ac1e-1865f8050ffc
    internal-label: External Account
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '2443'
ht-degree: 33%
---
# Externe Konten konfigurieren {#config-external-accounts}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Campaign-spezifische externe Konten, Konten für externe Datenbanken und Konten konfigurieren, die Daten übertragen, damit Sie Verbindungen mit externen Systemen einrichten können.

>[!ENDSHADEBOX]

Adobe Campaign verfügt über eine Reihe vordefinierter externer Konten. Um Verbindungen mit externen Systemen einzurichten, können Sie neue externe Konten erstellen.

Externe Konten werden von technischen Prozessen, wie technischen Workflows oder Kampagnen-Workflows, verwendet. Beispiel: Bei der Einrichtung eines Dateitransfers in einem Workflow oder bei einem Datenaustausch mit einem anderen Programm (Adobe Target, Experience Manager usw.) müssen Sie ein externes Konto auswählen.

Sie können über Adobe Campaign **[!UICONTROL Explorer]** auf externe Konten zugreifen: Navigieren Sie zu **[!UICONTROL Administration]** `>` **[!UICONTROL Plattform]** `>` **[!UICONTROL Externe Konten]**.

![Liste der externen Konten unter Administration > Platform, wobei das Android-Routing-Konto auf der Registerkarte „Allgemein“ geöffnet ist](assets/external-accounts.png)


>[!CAUTION]
>
>* Wenn Sie Managed Cloud Services-Benutzer oder -Benutzerin sind, konfiguriert Adobe externe Konten für Ihre Instanz, die nicht geändert werden dürfen.
>
>* Im Kontext einer [Enterprise (FFDA)-Bereitstellung](../architecture/enterprise-deployment.md) verwaltet ein bestimmtes externes **[!UICONTROL Full FDA]** (ffda)-Konto die Verbindung zwischen der lokalen Campaign-Datenbank und der Cloud-Datenbank ([!DNL Snowflake]).
>

## Campaign-spezifische externe Konten {#ac-external-accounts}

Die folgenden technischen Konten werden von Adobe Campaign verwendet, um bestimmte Prozesse zu aktivieren und auszuführen.

### Bounce-E-Mails {#bounce-mails-external-account}

>[!NOTE]
>
>Die Microsoft Exchange Online OAuth 2.0-Authentifizierung für POP3-Funktionen ist ab Campaign v8.3 verfügbar. Informationen zur Überprüfung Ihrer Version finden Sie in der [Kompatibilitätsmatrix für Campaign v8](../start/compatibility-matrix.md).
>

Das externe Konto **Bounce Messages** gibt das externe POP3-Konto an, das für die Verbindung mit dem E-Mail-Service verwendet werden soll. Alle Server, die für den POP3-Zugriff konfiguriert sind, können für den Empfang von Antwortsendungen verwendet werden.

Weitere Informationen über eingehende E-Mails finden Sie auf [dieser Seite](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/inbound-emails.html?lang=de){target="_blank"}.

![Externes Bounce-Mail-Konto (POP3) mit Server-, Port-, Konto-, Passwort-, Verschlüsselungs- und Funktionsfeldern](assets/bounce_external_1.png)

Um das externe Konto für **[!UICONTROL Bounce-Messages (defaultPopAccount)]** zu konfigurieren, benötigen Sie folgende Informationen:

* **[!UICONTROL Server]** – URL des POP3-Servers.

* **[!UICONTROL Port]** – Port-Nummer der POP3-Verbindung. Der Standard-Port ist 110.

* **[!UICONTROL Konto]** – Name der Benutzerin bzw. des Benutzers.

* **[!UICONTROL Passwort]** – Passwort des Benutzerkontos.

* **[!UICONTROL Verschlüsselung]** – Typ der gewählten Verschlüsselung mit den Optionen **[!UICONTROL Standardmäßig]**, **[!UICONTROL POP3 + STARTTLS]**, **[!UICONTROL POP3]** oder **[!UICONTROL POP3S]**.

* **[!UICONTROL Funktion]** - Eingehende E-Mail oder SOAP-Router.

![Externes Bounce-Mail-Konto mit aktiviertem Microsoft OAuth 2.0, das die Felder Azure-Mandant, Client-ID, Geheimnis und URL anzeigt](assets/bounce_external_2.png)

>[!CAUTION]
>
>Bevor Sie Ihr externes POP3-Konto mit Microsoft OAuth 2.0 konfigurieren, müssen Sie die Anwendung zunächst im Azure-Portal registrieren. Weiterführende Informationen hierzu finden Sie auf dieser [Seite](https://docs.microsoft.com/de-de/azure/active-directory/develop/quickstart-register-app){target="_blank"}.
>

Um ein externes POP3-Konto mit Microsoft OAuth 2.0 zu konfigurieren, markieren Sie die Option **[!UICONTROL Microsoft OAuth 2.0]** und füllen Sie die folgenden Felder aus:

* **[!UICONTROL Azure-Mandant]** – Eine Azure-ID (oder Verzeichnis-ID bzw. Mandanten-ID) finden Sie in der Dropdown-Liste **Grundlagen** der Anwendungsübersicht im Azure-Portal.

* **[!UICONTROL Azure Client ID]** – Client-ID (oder Anwendungs- (Client) ID) finden Sie in der Dropdown-Liste **Grundlagen** der Anwendungsübersicht im Azure-Portal.

* **[!UICONTROL Azure-Client-Geheimnis]** – Die Client-Geheimnis-ID finden Sie in der Spalte **Client-Geheimnisse** im Menü **Zertifikate und Geheimnisse** Ihrer Anwendung im Azure-Portal.

* **[!UICONTROL Azure-Umleitungs-URL]** – Die Umleitungs-URL finden Sie im Menü **Authentifizierung** Ihrer Anwendung im Azure-Portal. Sie sollte mit der folgenden Syntax enden: `nl/jsp/oauth.jsp`, z. B. `https://redirect.adobe.net/nl/jsp/oauth.jsp`.

Nachdem Sie Ihre Anmeldedaten eingegeben haben, klicken Sie auf **[!UICONTROL Verbindung einrichten]**, um die Konfiguration Ihres externen Kontos abzuschließen.

### Routing {#routing}

Mit dem externen **[!UICONTROL Routing]**-Konto können Sie jeden in Adobe Campaign verfügbaren Kanal abhängig von den installierten Packages konfigurieren.

Weitere Informationen zur Verwaltung externer Konten und zur Versandausführung finden Sie unter [Aufspaltung der Versandausführung](../architecture/architecture.md#split).

### Ausführungsinstanz {#execution-instance}

Im Zusammenhang mit dem Transaktionsnachrichtenversand ist die Ausführungsinstanz mit der Kontrollinstanz verknüpft und verbindet sie. Transaktionsnachrichten-Vorlagen werden in der Ausführungsinstanz bereitgestellt. Weitere Informationen zur Message Center-Architektur finden Sie in der [Message Center-Architektur](../architecture/architecture.md#transac-msg-archi).

## Zugriff auf externe Systemkonten {#external-syst-external-accounts}

### Federated Data Access (FDA) {#fda-external-accounts}

Ein externes Konto vom Typ **Externe Datenbank** wird verwendet, um über Federated Data Access (FDA) eine Verbindung mit einer externen Datenbank herzustellen. Weitere Informationen zur Option „Federated Data Access“ (FDA) finden Sie unter [Arbeiten mit Campaign und externen Datenbanken (FDA)](../connect/fda.md).

>[!NOTE]
>
>Externe Datenbanken, die mit Adobe Campaign v8 kompatibel sind, sind in der [Kompatibilitätsmatrix](../start/compatibility-matrix.md) aufgeführt. FDA-Verbindungen verwenden ODBC-Treiber. Bei Adobe Campaign Managed Cloud Services werden der ODBC-Treiber und die Konfiguration externer Konten von Adobe eingerichtet.

Die Konfigurationseinstellungen für externe Konten hängen von der Datenbank-Engine ab. Bei Adobe Campaign Managed Cloud Services wird die Konfiguration externer Konten durch Adobe durchgeführt.

Informationen zur Web-Benutzeroberfläche von Campaign (v8) finden Sie unter:

* [Externes Konto erstellen](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/create-external-account){target="_blank"}
* [Externe Datenbankkonten](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database){target="_blank"}

Die Seite der Web-Benutzeroberfläche von Campaign bietet eine umfassendere Liste von **Anbietertypen für externe Datenbanken**, einschließlich:

* **[Amazon Redshift](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#amazon-redshift){target="_blank"}** / **[Amazon Redshift (veraltet)](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#amazon-redshift-legacy){target="_blank"}** - Campaign mit AWS Redshift Cloud Data Warehouse-Umgebungen verbinden.
* **[Azure Synapse Analytics](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#azure-synapse-analytics){target="_blank"}** - Campaign mit dedizierten Microsoft Azure Synapse-SQL-Pools verbinden.
* **[Databricks](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#databricks){target="_blank"}** - Verbinden von Campaign mit Databricks SQL und Lakehouse-Workloads.
* **[Google BigQuery](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#google-bigquery){target="_blank"}** - Campaign mit Google Cloud BigQuery Analytics-Datensätzen verbinden.
* **[Microsoft SQL Server](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#microsoft-sql-server){target="_blank"}** - Campaign mit lokalen oder gehosteten SQL Server-Datenbanken verbinden.
* **[MySQL](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#mysql){target="_blank"}** - Verbinden von Campaign mit MySQL-Datenbanken für Federated Abfragen und Workflows.
* **[Netezza](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#netezza){target="_blank"}** - Campaign mit IBM Netezza-/Performance-Server-Systemen verbinden.
* **[ODBC (Sybase ASE, Sybase IQ)](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#odbc-sybase-ase-sybase-iq){target="_blank"}** - Campaign über ODBC mit Sybase Database Engines verbinden.
* **[HTTP-Weiterleitung auf Remote-Datenbank](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#http-relay-to-remote-database){target="_blank"}** - Stellen Sie über einen HTTP-Weiterleitungsendpunkt eine Verbindung zu einer Remote-Datenbank her.
* **[Oracle](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#oracle){target="_blank"}** - Verbinden von Campaign mit Oracle-Datenbanken für Anwendungsfälle mit Federated Access.
* **[PostgreSQL](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#postgresql){target="_blank"}** - Verbinden von Campaign mit PostgreSQL-Datenbanken mithilfe externer FDA-Konten.
* **[SAP HANA](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#sap-hana){target="_blank"}** - Campaign mit speicherinternen SAP HANA-Datenbankumgebungen verbinden.
* **[Snowflake](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#snowflake){target="_blank"}** - Campaign mit Snowflake Cloud Data Platform-Umgebungen verbinden.
* **[Teradata](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#teradata){target="_blank"}** - Campaign mit Teradata Enterprise Data Warehouse-Systemen verbinden.
* **[Vertica Analytics](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#vertica-analytics){target="_blank"}** - Campaign mit OpenText Vertica-Analysedatenbanken verbinden.
* **[Microsoft-Fabric](https://experienceleague.adobe.com/en/docs/campaign-web/v8/conf/external-accounts/external-account-database#fabric){target="_blank"}** - Campaign mit Microsoft Fabric SQL und Speicher-Services verbinden.

Weitere Informationen zur alten Client-Konsole und zusätzliche Verweise finden Sie in der [Dokumentation zu Adobe Campaign Classic v7](https://experienceleague.adobe.com/en/docs/campaign-classic/using/installing-campaign-classic/accessing-external-database/external-accounts){target="_blank"}.

#### Externes Databricks-Konto {#databricks-external-accounts}

Die Databricks FDA-Verbindung verwendet den Databricks ODBC-Treiber. Ab Campaign v8.9.1 unterstützen externe Datenbricks-Konten die OAuth2-Authentifizierung über den Service-Prinzipal (nicht interaktiver Fluss der Client-Anmeldeinformationen), was eine sichere Authentifizierung für den Federated Data Access bietet.

Weitere Informationen zu Service-Prinzipalen finden Sie in der [Dokumentation zu Microsoft](https://learn.microsoft.com/en-us/azure/databricks/admin/users-groups/service-principals){target="_blank"}.

So konfigurieren Sie die OAuth2-Authentifizierung über einen Service-Prinzipal in Campaign:

1. Der DataBricks Workspace-Administrator aktiviert Service-Prinzipale für den DataBricks Workspace und generiert Anmeldeinformationen. Um den Zugriff auf Ihre Azure-Datenblöcke-Ressourcen mit OAuth zu autorisieren, erstellen Sie ein OAuth-Geheimnis (das zum Generieren von OAuth-Zugriffstoken für die Authentifizierung verwendet wird).
2. Erstellen oder bearbeiten Sie in Adobe Campaign ein externes Databricks-Konto und öffnen Sie die Registerkarte **OAuth**.
3. Fügen Sie die Anmeldeinformationen in die Felder der Registerkarte OAuth des externen Datenbricks-Kontos ein.
4. Verwenden Sie **[!UICONTROL Verbindung testen]**, um die Konfiguration zu validieren.

#### Externes Snowflake-Konto {#snowflake-external-accounts}

Die Snowflake FDA-Verbindung verwendet den Snowflake ODBC-Treiber. Ab Campaign v8.9.1 unterstützen externe Snowflake-Konten die OAuth2-Authentifizierung, die eine sichere Authentifizierung für den Federated Data Access bietet.

Weitere Informationen zu OAuth in Snowflake finden Sie in der [Dokumentation zu Snowflake](https://docs.snowflake.com/en/user-guide/oauth-intro){target="_blank"}.

Führen Sie zunächst die folgenden Schritte für Snowflake aus:

1. Bevor Sie Ihr externes Snowflake-Konto mit OAuth 2.0 konfigurieren, müssen Sie zunächst eine OAuth-Sicherheitsintegration in Snowflake erstellen. Die Rolle **ACCOUNTADMIN** ist erforderlich, um die Sicherheitsintegration zu erstellen.

   Weitere Informationen zum Erstellen der OAuth-Sicherheitsintegration finden Sie in der [Dokumentation zu Snowflake](https://docs.snowflake.com/en/sql-reference/sql/create-security-integration-oauth-snowflake){target="_blank"}.

1. Sie können dann die Client-ID und den geheimen Client-Schlüssel wie folgt abfragen:

   ```sql
   select system$show_oauth_client_secrets('OAUTH_INTEGRATION_ABC'); // use uppercase letters
   ```

Gehen Sie wie folgt vor, um die OAuth2-Authentifizierung in Campaign zu konfigurieren:

1. Erstellen oder bearbeiten Sie in Adobe Campaign ein externes Snowflake-Konto und aktivieren Sie die Option **[!UICONTROL OAuth 2.0]** verwenden .

1. Legen Sie den Server, die Datenbank und das Schema fest und öffnen Sie die Registerkarte **[!UICONTROL OAuth]**.

1. Die Sicherheitsintegrationsparameter **[!UICONTROL Client-ID]**, **[!UICONTROL Client-Geheimnis]** und **[!UICONTROL Umleitungs-URL]** festlegen. Diese Parameter werden von Ihrer Snowflake OAuth-Sicherheitsintegration abgerufen. Weitere Informationen finden Sie in der [Dokumentation zu Snowflake](https://docs.snowflake.com/en/user-guide/oauth-custom){target="_blank"}.

1. Klicken Sie auf **[!UICONTROL Weiter, um sich anzumelden]**, um eine manuelle Anmeldung durchzuführen. Ein neues Browser-Fenster wird geöffnet, in dem Sie aufgefordert werden, Ihre Snowflake-Benutzeranmeldeinformationen einzugeben.

1. Nach Abschluss des Authentifizierungsprozesses wird das Konto für die in Ihrer Snowflake OAuth-Sicherheitsintegration definierte Anzahl von Tagen authentifiziert (mithilfe des Parameters `OAUTH_REFRESH_TOKEN_VALIDITY`). Das Aktualisierungs-Token wird im externen Konto gespeichert.

>[!CAUTION]
>
>Beachten Sie, dass die Umleitungs-URL immer `oauth.jsp` auf Ihrem Campaign-Anwendungs-Server-Computer über HTTPS (Port 443) auswählen sollte. Außerdem werden Server-Domains mit Unterstrichen bei der Verwendung von OAuth nicht unterstützt. Verwenden von Server-Domains ohne Unterstriche, wenn Sie OAuth verwenden möchten.

### X (früher bekannt als Twitter) {#twitter-external-account}

Ein externes Konto vom Typ **Twitter** wird verwendet, um Campaign mit Ihrem X-Konto zu verbinden und Nachrichten in Ihrem Namen zu posten. Weitere Informationen zur X-Integration in [Arbeiten mit Campaign und X (Twitter)](../connect/ac-tw.md).

## Externe Konten zur Integration von Adobe-Lösungen {#adobe-integration-external-accounts}

* **Adobe Experience Cloud** - Das externe **[!UICONTROL Adobe Experience Cloud]**-Konto wird verwendet, um Adobe Identity Management Service (IMS) für die Verbindung mit Adobe Campaign zu implementieren. Weitere Informationen zu Adobe Identity Management Service (IMS) finden Sie unter [Anmelden bei Adobe Campaign](../start/connect.md#logon-to-ac).

* **Web-Analyse** – Das externe **[!UICONTROL Web-Analyse (Adobe Analytics)]**-Konto wird verwendet, um die Datenübertragung von Adobe Analytics an Adobe Campaign zu konfigurieren. Weitere Informationen zur Integration von Adobe Campaign mit Adobe Analytics in [Arbeiten mit Campaign und Adobe Analytics](../connect/ac-aa.md).

* **Adobe Experience Manager** – Mit dem externen **[!UICONTROL AEM]**-Konto können Sie den Inhalt Ihrer E-Mail-Sendungen und Ihrer Formulare direkt in Adobe Experience Manager verwalten. Weitere Informationen zur Integration von Adobe Campaign mit Adobe Experience Manager in [Arbeiten mit Campaign und Adobe Experience Manager](../connect/ac-aem.md).


## Externe CRM-Connector-Konten {#crm-external-accounts}

* **Microsoft Dynamics CRM** – Das externe **[!UICONTROL Microsoft Dynamics CRM]**-Konto ermöglicht den Import und Export von Microsoft Dynamics-Daten in Adobe Campaign. Weitere Informationen zur Integration von Adobe Campaign mit Microsoft Dynamics CRM in [Arbeiten mit Campaign und Microsoft Dynamics](../connect/ac-ms-dyn.md).

* **Salesforce.com** – Das externe **[!UICONTROL Salesforce CRM]**-Konto ermöglicht den Import und Export von Salesforce-Daten in Adobe Campaign. Weitere Informationen zur Integration von Adobe Campaign mit dem CRM Salesforce.com in [Arbeiten mit Campaign und SFDC](../connect/ac-sfdc.md).

## Übertragen von Daten an externe Konten {#transfer-data-external-accounts}

Diese externen Konten können mithilfe einer Workflow-Aktivität vom Typ **[!UICONTROL Dateiübertragung]** zum Importieren oder Exportieren von Daten in Adobe Campaign verwendet werden. Weitere Informationen zur **Dateiübertragung** in Workflows finden Sie auf [dieser Seite](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/event-activities/file-transfer.html?lang=de){target="_blank"}.

* **FTP und SFTP** – Mit dem externen **FTP**-Konto können Sie den Zugriff auf einen Server außerhalb von Adobe Campaign konfigurieren und testen. Um Verbindungen mit externen Systemen wie SFTP- oder FTP-Servern für die Dateiübertragung einzurichten, können Sie Ihre eigenen externen Konten erstellen.

  Geben Sie dazu in diesem externen Konto die Adresse und die Anmeldedaten für die Verbindungsherstellung zum SFTP- oder FTP-Server an.

  >[!NOTE]
  >
  >Ab Version 8.5 können Sie sich jetzt bei der Konfiguration Ihres externen SFTP-Kontos sicher mit einem privaten Schlüssel authentifizieren. [Erfahren Sie mehr über die Schlüsselverwaltung](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/key-management.html?lang=de){target="_blank"}.

* **Amazon Simple Storage Service (S3)** – Die **AWS S3**-Verbindung kann zum Importieren oder Exportieren von Daten in Adobe Campaign über die Workflow-Aktivität **[!UICONTROL Datei übertragen]** verwendet werden. Beim Einrichten dieses externen Kontos müssen Sie die folgenden Details angeben:

  * **[!UICONTROL AWS S3-Kontoserver]**: URL Ihres Servers in der Form `<S3bucket name>.s3.amazonaws.com/<s3object path>`.

  * **[!UICONTROL Kennung des AWS-Zugriffsschlüssels]**: In der [Amazon-Dokumentation](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys){target="_blank"} erfahren Sie, wie Sie die Kennung Ihres AWS-Zugangsschlüssels finden.

  * **[!UICONTROL Geheimer AWS-Zugriffsschlüssel]**: Erfahren Sie in der [Amazon-Dokumentation](https://aws.amazon.com/fr/blogs/security/wheres-my-secret-access-key/){target="_blank"}, wie Sie Ihren geheimen Zugriffsschlüssel für AWS finden.

  * **[!UICONTROL AWS-Region]**: Weitere Informationen zu AWS-Regionen finden Sie in der [Amazon-Dokumentation](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/){target="_blank"}.

  * Mit dem Kontrollkästchen **[!UICONTROL Server-seitige Verschlüsselung verwenden]** können Sie Ihre Datei im S3-verschlüsselten Modus speichern. Erfahren Sie in der [Amazon-Dokumentation](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys){target="_blank"}, wie Sie die Kennung des Zugriffsschlüssels und den geheimen Zugriffsschlüssel finden.

* **Azure Blob Storage** – Das externe **Azure**-Konto kann mithilfe einer Workflow-Aktivität vom Typ **[!UICONTROL Dateiübertragung]** zum Importieren oder Exportieren von Daten in Adobe Campaign verwendet werden. Um das externe **Azure**-Konto für die gemeinsame Verwendung mit Adobe Campaign zu konfigurieren, müssen Sie die folgenden Informationen eingeben:

  * **[!UICONTROL Server]**: URL Ihres Azure Blob Storage-Servers

  * **[!UICONTROL Verschlüsselung]**: Verschlüsselungstyp: **[!UICONTROL Keine]** oder **[!UICONTROL SSL]**.

  * **[!UICONTROL Zugriffsschlüssel]**: Erfahren Sie in der [Microsoft-Dokumentation](https://docs.microsoft.com/de-de/azure/storage/common/storage-account-keys-manage?tabs=azure-portal){target="_blank"}, wie Sie Ihren **[!UICONTROL Zugriffsschlüssel]** finden.

  >[!NOTE]
  >
  >Der Azure Blob-Speicher filtert Dateien nach Namenspräfix, nicht nach Muster. Ein nachgestelltes Sternchen (`*`) in einer Dateimaske wird entfernt, sodass `TEST_EXPORT_AZURE_*` für alle Dateien gilt, die mit `TEST_EXPORT_AZURE_` beginnen. Zeichen nach dem Sternchen, z. B. in `TEST_EXPORT_AZURE_*.csv`, werden nicht unterstützt. [Weitere Informationen finden Sie in der Dokumentation zu Microsoft](https://learn.microsoft.com/en-us/rest/api/storageservices/list-blobs){target="_blank"}.

* **Microsoft Fabric** - Das externe **Microsoft Fabric**-Konto ermöglicht den Import und Export von Daten zwischen Microsoft Fabric und Adobe Campaign mithilfe der Workflow-Aktivität **[!UICONTROL Datei übertragen]**. Um diese Integration zu konfigurieren, geben Sie die folgenden Details an:

  * **[!UICONTROL Server]**: URL Ihres Microsoft Fabric-Speicher-Servers.

  * **[!UICONTROL Anwendungs-ID]**: Die eindeutige Kennung der Anwendung, die zum Authentifizieren und Zugreifen auf Microsoft Fabric-Ressourcen verwendet wird.

  * **[!UICONTROL Client-Geheimnis]**: Der mit der Anwendung verknüpfte Authentifizierungsschlüssel oder das Passwort, der bzw. das erforderlich ist, um eine sichere Verbindung mit Microsoft Fabric herzustellen.
