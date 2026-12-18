---
title: Mit Campaign und dem CRM-System arbeiten
description: Erfahren Sie, wie Sie mit Campaign und Ihrem CRM-System arbeiten können
feature: Salesforce Integration, Microsoft CRM Integration
role: Admin, User
level: Beginner
exl-id: c2d34ee9-4427-48e7-a8cf-0ae02a801d50
version: Campaign v8, Campaign Classic v7
TQID: 'https://experienceleague.adobe.com/gYGdySWZC1j2VkvAkL9rVBes7iQvRkRjNjm-dvFsHBM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: f09afca2-2160-4624-bedb-639c4f4c236f
    internal-label: Salesforce integration
  - id: dd99420f-367d-4a14-bbc4-5140615992c2
    internal-label: Microsoft CRM integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
  - id: df401a2a-327d-468c-a5e4-b7b7ccd071a0
    internal-label: Data integration
source-git-commit: 73929647a4f71cc04911cd08fdd221a406fc2781
workflow-type: tm+mt
source-wordcount: '383'
ht-degree: 77%
---
# Campaign mit Ihrem CRM verbinden {#gs-crm}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie Adobe Campaign mit Connectoren mit Ihrem CRM verbinden und Daten mit einer speziellen Workflow-Aktivität synchronisieren können, damit Sie Ihre CRM-Daten in jedem beliebigen Kanal aktivieren können.

>[!ENDSHADEBOX]

Adobe Campaign stellt verschiedene CRM-Connectoren zur Verfügung, die die Verknüpfung der Adobe Campaign-Plattform mit Drittsystemen ermöglichen. Diese CRM-Connectoren ermöglichen z. B. das Synchronisieren von Kontakten, Konten und Käufen. Sie vereinfachen die Integration Ihrer Anwendung mit verschiedenen Drittanbietersystemen und Geschäftsanwendungen.

Diese Connectoren ermöglichen eine schnelle und einfache Datenintegration: Adobe Campaign bietet einen dedizierten Assistenten zur Erfassung und Auswahl aus den im CRM verfügbaren Tabellen. Damit ist eine bidirektionale Synchronisation gewährleistet, die sicherstellt, dass die Daten in den Systemen jederzeit aktuell sind.

Die wichtigsten Vorteile sind:

* Konsistentes Messaging zwischen Vertrieb und Marketing: Die Integration von Adobe Campaign mit Ihrem CRM ermöglicht beiden Systemen den Zugriff auf Kundeninformationen und E-Mail-Marketing-Verläufe, sodass alle Nachrichten an den Kunden das gleiche konsistente Messaging aufweisen.

* Ganzheitliche Sicht auf alle Daten von Interessenten und Kunden: Durch die Integration von Adobe Campaign mit Ihrem CRM ist es möglich, im CRM-System den E-Mail-Marketing-Verlauf für jeden Kontakt freizugeben und darauf zuzugreifen.

* Aktivieren Ihrer CRM-Daten auf jedem Kanal: Mit Kontaktdaten, die mit Adobe Campaign synchronisiert sind, können Sie unter Verwendung von Campaign über jeden Online- oder Offline-Kanal Nachrichten senden, inklusive Mobile Push, In-App, E-Mail oder Briefpost.


>[!NOTE]
>
>Diese Funktion ist in Adobe Campaign über das Package **CRM Connectoren** verfügbar.

## Kompatible Systeme {#compatible-crm-systems-and-limitations}

Unterstützte CRMs und Versionen werden in der Kompatibilitätsmatrix für Campaign [&#128279;](../start/compatibility-matrix.md) aufgeführt.

>[!CAUTION]
>
> Die Campaign-CRM-Connectoren funktionieren ausschließlich mit einer sicheren URL (https).

## Implementierungsschritte {#crm-implementation-steps}

Eine schrittweise Anleitung zum Verbinden von Campaign und Microsoft Dynamics finden Sie unter [Arbeiten mit Campaign und Microsoft Dynamics](ac-ms-dyn.md).

Eine schrittweise Anleitung zum Verbinden von Campaign und Salesforce.com finden Sie unter [Arbeiten mit Campaign und SFDC](ac-sfdc.md).

Die Datensynchronisation zwischen Adobe Campaign und dem CRM-System erfolgt über die spezifische Workflow-Aktivität. Erstellen Sie eigene Workflows, um die Synchronisierung zwischen Campaign und Ihrem CRM-System zu automatisieren. Sie können einen Workflow erstellen, der die Kontakte über Microsoft Dynamics importiert, mit den vorhandenen Adobe Campaign-Daten synchronisiert, doppelte Kontakte löscht und dann die Adobe Campaign-Datenbank aktualisiert. Weitere Informationen finden Sie unter [Datensynchronisation von CRM-Connectoren](crm-data-sync.md).
