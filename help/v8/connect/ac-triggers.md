---
title: Arbeiten mit Campaign und Adobe Experience Cloud Triggers
description: Erfahren Sie, wie Sie Campaign und Adobe Experience Cloud Triggers gemeinsam verwenden können
feature: Triggers
role: Admin, User
level: Beginner, Intermediate
exl-id: a2ab85c3-ef5f-49fd-a6c4-2fd397c8d21b
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/ngfwa9MAOa50OLoM-fqHX890vu4ef2D9P9P8LqsQAL8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: c3bf7e1e-1db5-4c72-9293-e2f0b1ab73d0
    internal-label: Triggers
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 46%
---
# Verwenden von Campaign und Experience Cloud Triggers

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie die Trigger-Architektur und Voraussetzungen überprüfen, dann ein OAuth-Projekt erstellen, seine Anmeldeinformationen in Adobe Campaign hinzufügen und die Pipeline so konfigurieren, dass Sie Marketing-Aktionen kurz nach einer Benutzeraktion ausführen können.

>[!ENDSHADEBOX]

>[!NOTE]
>
>Wenn Sie Managed Cloud Services verwenden, [kontaktieren Sie Adobe](../start/campaign-faq-comprehensive.md#support), um Experience Cloud Triggers in Campaign zu implementieren. Diese Funktion ist nicht im Produkt vorkonfiguriert.

Sie können Experience Cloud Triggers verwenden, um Daten mithilfe der Pipeline zwischen Adobe Campaign und Adobe Analytics zu verbinden. Die Pipeline ruft Aktionen oder Auslöser der Benutzer von Ihrer Website ab. Ein Beispiel für einen Trigger ist ein Warenkorbabbruch. Trigger werden in Adobe Campaign verarbeitet, um in nahezu Echtzeit E-Mails zu senden.

Trigger führen Marketing-Aktionen innerhalb eines kurzen Zeitraums nach der Aktion eines Benutzers aus. Die typische Reaktionszeit beträgt weniger als eine Stunde. Trigger ermöglichen agilere Integrationen, da die Konfiguration minimal ist und kein Drittanbieter beteiligt ist. Außerdem unterstützen sie hohes Traffic-Aufkommen, ohne die Leistung von Marketing-Aktivitäten zu beeinträchtigen: Beispielsweise kann die Integration eine Million Trigger pro Stunde verarbeiten.

Entdecken Sie, wie Sie [einen Experience Cloud-Trigger erstellen](https://experienceleague.adobe.com/docs/experience-cloud/triggers/create.html?lang=de){target="_blank"}, und identifizieren, definieren und überwachen Sie kritische Verbraucherverhaltensweisen.

## Trigger-Architektur {#triggers-architecture}

Der Pipeline-Prozess wird immer auf dem Adobe Campaign Marketing-Server ausgeführt. Er stellt eine Verbindung zur Pipeline her, ruft die Ereignisse ab und verarbeitet sie sofort.

![](assets/triggers_2.png)

Der Pipeline-Prozess meldet sich bei Adobe CX Enterprise mit einem Authentifizierungs-Service an und sendet einen privaten Schlüssel. Der Authentifizierungsdienst gibt ein Token zurück. Das Token dient beim Abrufen der Ereignisse zum Authentifizieren.

## Voraussetzungen {#adobe-io-prerequisites}

Bevor Sie mit dieser Implementierung beginnen, stellen Sie sicher, dass Sie über Folgendes verfügen:

* Eine gültige **Organisationskennung**: Die Organisations-ID ist die eindeutige Kennung innerhalb der Adobe CX Enterprise, die zum Beispiel für den Besucher-ID-Dienst und das IMS Single Sign-On (SSO) verwendet wird. [Weitere Informationen](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=de){target="_blank"}
* Ein **Entwicklerzugriff** auf Ihre Organisation. Der Systemadministrator der Organisation muss das Verfahren zum **Hinzufügen von Entwicklern zu einem einzelnen Produktprofil** befolgen, das [auf dieser Seite](https://helpx.adobe.com/de/enterprise/using/manage-developers.html){target="_blank"} beschrieben wird. Damit ermöglicht er den Entwicklerzugriff für das `Analytics - {tenantID}` Produktprofil des Adobe Analytics-Produkts, das mit Triggers verbunden ist.

## Implementierungsschritte {#implement}

Um Campaign- und Experience Cloud-Trigger zu implementieren, erstellen Sie ein OAuth-Projekt, fügen Sie seine Anmeldeinformationen in Adobe Campaign hinzu und konfigurieren Sie die Pipeline. Die Konfigurationsschritte werden im Abschnitt [Konfigurieren der Pipeline](../integrations/configuring-pipeline.md) beschrieben.
