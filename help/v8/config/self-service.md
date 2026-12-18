---
title: Campaign Control Panel
description: Erste Schritte mit dem Campaign Control Panel
feature: Control Panel, Monitoring
role: Admin
level: Beginner
exl-id: b8aa89ac-19f4-4df3-9f36-860aca61bea3
TQID: 'https://experienceleague.adobe.com/cAHOzLoUPZ4sRNzKa1MYQg8E5zaBB3XuBdTxrSTBlPU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: ae9127b0-c11d-467b-903d-a84cef43f6ed
    internal-label: Control Panel
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: b1e8b69916c2323ff9cbda0470f0932228b693e4
workflow-type: tm+mt
source-wordcount: '550'
ht-degree: 78%
---
# Campaign Control Panel {#ac-control-panel}

>[!BEGINSHADEBOX]

**Auf dieser Seite:** Erfahren Sie, wie Sie auf das Control Panel von Campaign zugreifen und es verwenden können, um SFTP zu verwalten, Subdomains und Zertifikate zu überwachen sowie Instanzeneinstellungen zu verwalten, damit Sie Einstellungen ändern können, ohne sich an Adobe wenden zu müssen.

>[!ENDSHADEBOX]

Das Campaign Control Panel ermöglicht Produktadministratoren von Adobe Campaign effizienteres Arbeiten. Sie können damit die Einstellungen aller Instanzen verwalten und deren Nutzung erfassen. Mit der intuitiven Benutzeroberfläche können Sie die Nutzung von Schlüsselressourcen einfach überwachen und administrative Aufgaben wie das Hinzufügen von IP-Adressen, die Überwachung von SFTP-Speicher, die Schlüsselverwaltung und vieles mehr durchführen.

Wichtigste Vorteile:

* Schnelles Ändern von Einstellungen, ohne Adobe kontaktieren zu müssen.
* Konfigurieren Sie zu unterschiedlichen Zeiten die Einstellungen entsprechend Ihren Unternehmensanforderungen.
* Erhöhen Sie die Sicherheit, indem Sie die Zugriffseinstellungen nach Bedarf steuern.

Sie können das Control Panel von Campaign auch verwenden, um Instanzeinstellungen wie IP-Zulassungsliste und URL-Berechtigungen zu konfigurieren und Informationen über Ihre Instanz abzurufen.

Weitere Informationen finden Sie in der Dokumentation zum Campaign Control Panel[&#128279;](https://experienceleague.adobe.com/docs/control-panel/using/control-panel-home.html?lang=de){target="_blank"}.

## Zugriff auf das Control Panel {#ac-control-panel-access}

Das Control Panel ist direkt unter [!DNL Adobe CX Enterprise] verfügbar. Es steht nur Administratoren zur Verfügung.

>[!IMPORTANT]
>
>Standardmäßig ist das Control Panel für Admin-Benutzende zugänglich, die zum Produktprofil der Admins gehören. Je nach Konfiguration Ihrer Organisation kann das Produktprofil unterschiedlich benannt sein („Admin“, „Admins“, „Validierungsadmin“ usw.). **Jedes Produktprofil, das das Wort „Admin“ im Namen enthält, gewährt automatisch Zugriff auf das Control Panel.**
>
>Überprüfen Sie die Benennung des Produktprofils sorgfältig, um sicherzustellen, dass nur autorisierte Benutzende Zugriff auf das Control Panel haben.

[Klicken Sie hier](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/accessing-control-panel.html?lang=de){target="_blank"}, um weitere Informationen zu erhalten.

## Control Panel – häufig gestellte Fragen {#ac-control-faq}

[Klicken Sie hier](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=de#control-panel){target="_blank"}, um die häufig gestellten Fragen zum Campaign Control Panel aufzurufen.

## SFTP-Verwaltung {#ac-control-sftp}

Über das Control Panel können Sie alle SFTP-Server verwalten, die mit den Campaign-Instanzen verbunden sind, auf die Sie Zugriff haben. Sie können ihre Speicherkapazitäten überwachen sowie IP-Adressen auf der Zulassungsliste und öffentliche SSH-Schlüssel verwalten. [Klicken Sie hier](https://experienceleague.adobe.com/docs/control-panel/using/sftp-management/about-sftp-management.html?lang=de#sftp-management){target="_blank"}, um weitere Informationen zu erhalten.

## Sub-Domains und Zertifikate {#ac-control-subdomain}

Erfahren Sie, wie Sie Ihre Subdomains und deren Zertifikate überwachen.

* [Überwachen von Subdomains](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/monitoring-subdomains.html?lang=de){target="_blank"}
* [Einrichten einer neuen Subdomain](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/setting-up-new-subdomain.html?lang=de){target="_blank"}
* [Überwachen der SSL-Zertifikate Ihrer Subdomains](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/monitoring-ssl-certificates.html?lang=de){target="_blank"}

## Überwachen der Performance

Das Control Panel bietet verschiedene Funktionen, mit denen Sie Ihre Instanzen überwachen und eine optimale Performance sicherstellen können. [Hier klicken](https://experienceleague.adobe.com/docs/control-panel/using/performance-monitoring/about-performance-monitoring.html?lang=de){target="_blank"}

Für Campaign v8 Managed Cloud Services überwacht Adobe auch Infrastruktur-, Plattform- und Softwareprozesse in Ihrem Auftrag. Weitere Informationen zur von [Adobe verwalteten Überwachung](../start/monitor.md#adobe-cloud-monitoring).


## Instanzeneinstellungen

Erfahren Sie, wie Sie die Einstellungen Ihrer Campaign-Instanzen im Control Panel verwalten.
* [IP auf der Zulassungsliste](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/ip-allow-listing-instance-access.html?lang=de){target="_blank"}
* [URL-Genehmigungen](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/url-permissions.html?lang=de){target="_blank"}
* [Details der Instanz](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/instance-details.html?lang=de){target="_blank"}
* [GPG-Schlüsselverwaltung](https://experienceleague.adobe.com/docs/control-panel/using/instances-settings/gpg-keys-management.html?lang=de){target="_blank"}
