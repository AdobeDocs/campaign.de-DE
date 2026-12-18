---
title: Wozu dienen Campaign Standard-APIs?
description: Erfahren Sie mehr über Campaign Standard-APIs und deren Verwendung.
audience: developing
content-type: reference
topic-tags: campaign-standard-apis
role: Developer
level: Experienced
exl-id: ef045e5d-cd02-44a0-9a1e-d468483a38d9
TQID: 'https://experienceleague.adobe.com/LQcvDU0T852Mq-1DtFQSsQ-Wpg5eQfh5I7--MsfNBqU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '528'
ht-degree: 67%
---
# Wozu dienen Campaign Standard-APIs {#why-using-campaign-standard-apis}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Campaign Standard-APIs die Integration vorhandener Systeme mit der Campaign-Plattform ermöglichen, sodass Sie reale Probleme in Echtzeit lösen können, und wie Sie vordefinierte API-Anfragen in Postman importieren können.

>[!ENDSHADEBOX]

Adobe Campaign Standard bietet APIs, die es ermöglichen, bestehende Systeme mit der Campaign-Plattform zu integrieren, um Probleme in Echtzeit zu lösen.

Öffentliche Websites wie die Anmelde- oder Abmeldeseite müssen eine Verbindung zu Backend-Systemen herstellen, um Profildaten speichern zu können. Backend-Systeme wie Adobe Campaign erlauben es, Profildaten aufzunehmen und benutzerdefinierte Aktionen dafür auszuführen.

Hier einige Beispiele:

* Online-Registrierung potenzieller Kunden.
* Bestehendes Kundenprofil und Verwaltung der Präferenzen bei der Marketing-Kommunikation.
  <!--* Event based transactional communication triggering – order confirmation, booking Itinerary, password reset, etc.-->
* Auch E-Mail-Kommunikation bei Warenkorbabbruch.

Auf Anmelde-Landingpages können Kunden bzw. potenzielle Kunden ihren Namen und ihre E-Mail-Adresse registrieren. Sobald Campaign Standard die Profilinformationen und -voreinstellungen erfasst hat, kann es je nach den Interessen der Person personalisierte Nachrichten senden.

Diese werden mit folgenden Elementen erstellt:

1. Registrierungsformular mit Campaign-API-Listenern.

   ![Alternativtext](assets/apis_uc1.png)

1. Benutzerdefinierte Aktionen, die je nach Kontrollkästchen ausgeführt werden. Wenn ein Kunde „E-Mail-Sonderangebote“ auswählt, wird ihm eine andere benutzerdefinierte E-Mail mit einem Geschenkgutschein als beim normalen Registrierungsprozess gesendet.

   ![Alternativtext](assets/apis_uc2.png)

1. Ein Profil kann seine Details ändern, nachdem es auf den Link „Details aktualisieren“ in der E-Mail geklickt hat. Dadurch gelangt das Profil auf die Seite „Profil und Voreinstellungsdetails aktualisieren“. Zur Erledigung des Vorgangs werden die Profildetails (Pkey) an den Campaign-Server weitergeleitet und das Profil abgerufen und dargestellt. Sobald das Profil auf die Schaltfläche „Aktualisieren“ klickt, werden die Informationen im System aktualisiert (über einen PATCH-Befehl).

   ![Alternativtext](assets/apis_uc3.png)

Es stehen verschiedene Anfragen zur Verfügung, die Ihnen dabei helfen, sich mit den Anfragen der Campaign Standard-APIs vertraut zu machen. Diese Sammlung im JSON-Format besteht aus vordefinierten API-Anfragen, die gängige Anwendungsfälle repräsentieren.

In den folgenden Schritten wird ein Anwendungsfall schrittweise beschrieben, in dem Sie die Sammlung importieren und zum Erstellen eines Profils in der Campaign Standard-Datenbank verwenden.

>[!NOTE]
>
>In unserem Beispiel verwenden wir Postman. Sie können jedoch auch Ihren bevorzugten REST-Client nutzen.

1. Laden Sie die JSON-Sammlung herunter, indem Sie [hier](https://helpx.adobe.com/content/dam/help/en/campaign/kb/working-with-acs-api/_jcr_content/main-pars/download_section/download-1/KB_postman_collection.json.zip) klicken.

1. Öffnen Sie Postman und wählen Sie dann das Menü **Datei** / **Import**.

1. Ziehen Sie die heruntergeladene Datei in das Fenster. Vordefinierte API-Anfragen werden angezeigt und können verwendet werden.

   ![Alternativtext](assets/postman_collection.png)

1. Wählen Sie die Anfrage **Profil erstellen** und aktualisieren Sie dann die POST-Anfrage sowie den Tab **Kopfzeilen** mit Ihren eigenen Daten (&lt;ORGANISATION>, &lt;API_KEY>, &lt;ACCESS_TOKEN>). Weitere Informationen hierzu finden Sie unter [Einrichten des API-Zugriffs](setting-up-api-access.md).

   ![Alternativtext](assets/postman_uc1.png)

1. Füllen Sie den Tab **Hauptteil** mit den Daten aus, die Sie dem neuen Profil hinzufügen möchten, und klicken Sie dann auf die Schaltfläche **Senden**, um die Anfrage auszuführen.

   ![Alternativtext](assets/postman_uc2.png)

1. Nachdem ein Objekt erstellt wurde, wird ihm ein Primärschlüssel (PKey) zugeordnet. Er wird in der Antwort auf die Anfrage sowie in anderen Attributen angezeigt.

   ![Alternativtext](assets/postman_uc3.png)

1. Öffnen Sie Ihre Campaign Standard-Instanz und überprüfen Sie, ob das Profil mit allen Daten aus der Payload erstellt wurde.

   ![Alternativtext](assets/postman_uc4.png)
