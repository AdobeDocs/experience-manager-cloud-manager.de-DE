---
title: Versionshinweise für Cloud Manager 2026.12.0
description: Erfahren Sie mehr über die Version Cloud Manager 2026.12.0 in Adobe Managed Services.
feature: Release Information
exl-id: cc1dc94b-129d-4de7-8e57-8fc5dcba7d9f
TQID: 'https://experienceleague.adobe.com/4zfTpSYuFwrJZ-oeL1SObT14v2Rd--Z1hKn5JllHAro'
product_v2:
  - id: c68cd75e-5bca-4bc3-a60e-9e183f816441
    internal-label: Experience Manager Cloud Manager
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: f8852a4adcf4193b69455834e9bcc8ffb518993a
workflow-type: tm+mt
source-wordcount: '299'
ht-degree: 11%
---

# Versionshinweise für Cloud Manager 2026.12.0 in Adobe Managed Services {#release-notes}

<!-- add "hold: true" to metadata above to be able to commit/merge to Main WITHOUT Publishig -->

<!-- RELEASE WIKI  https://wiki.corp.adobe.com/display/DMSArchitecture/Cloud+Manager+2025.04.0+Release -->

Erfahren Sie mehr über die Version [!UICONTROL Cloud Manager] 2026.12.0 in Adobe Managed Services.

Hier finden Sie die [aktuellen Versionshinweise für Adobe Experience Manager as a Cloud Service](https://experienceleague.adobe.com/de/docs/experience-manager-cloud-service/content/release-notes/home).

## Veröffentlichungsdaten {#release-date}

Das Veröffentlichungsdatum für [!UICONTROL Cloud Manager] 2026.12.0 ist Donnerstag, der 3. Dezember 2026.
<!-- There are no significant new features or bug fixes in the May Cloud Manager release. -->

Die nächste geplante Version ist Donnerstag, der 21. Januar 2027.

<!-- SAVE FOR FUTURE POSSIBLE USE There are no significant new features or bug fixes in the May Cloud Manager release. -->

## Neue Funktionen {#new-features}

In der Cloud Manager-Version dieses Monats gibt es keine neuen Funktionen.


## Beta-Programme {#beta-program}

Es sind derzeit keine Gelegenheiten für das Beta-Programm verfügbar.

<!--
To get exclusive access to upcoming features before their general release, participate in Cloud Manager's beta programs.

>[!IMPORTANT]
>
>Beta releases contain issues and are provided without warranty of any kind. Adobe has no obligation to maintain, correct, update, change, modify or otherwise support (through Adobe Support Services or otherwise) the beta releases. Customers use beta releases at their own risk. Do not rely on the correct functioning or performance of beta releases, or on any accompanying documentation or materials. Features and APIs in beta are subject to change without notice. Any use of the beta releases is entirely at the customer's own risk.

The following beta program opportunity is currently available:
-->

## Fehlerbehebungen {#bug-fixes}

* Beim Anhalten einer geplanten Produktionsbereitstellung wurde ein Fehler zurückgegeben. Der Abbruch einer Produktionsbereitstellung beim Schritt „Zeitplan“ schlug mit einem HTTP-Fehler 500 fehl, da der Befehl „Abbrechen“ intern falsch interpretiert wurde. Das Anhalten einer geplanten Produktionsbereitstellung funktioniert jetzt ordnungsgemäß. (CMGR-82228)
* Details zur Pipeline-Ausführung wurden nicht über die erste Ergebnisseite hinaus geöffnet. Das Öffnen der Ausführungsdetails für eine Pipeline, die sich nicht auf der aktuellen Seite befand, wurde falsch umgeleitet und konnte nicht geladen werden. Die ausgewählte Pipeline wird jetzt geladen und Ausführungsdetails werden zuverlässig geöffnet, unabhängig davon, über wie viele Pipelines ein Programm verfügt. (CMGR-82574)
* Git-Push-Benachrichtigungen mit mehr als 1 MB sind über den Git-Proxy fehlgeschlagen. Ein Git-Push, dessen Paket etwa 1 MB überschreitet, ist fehlgeschlagen, weil ein HTTP-Header vorgelagert falsch weitergeleitet wurde. Große Push-Vorgänge werden jetzt erfolgreich über den Cloud Manager-Git-Proxy abgeschlossen. (CMGR-82704)
* Beim Erstellen oder Umbenennen von Token wurden keine Fehler beim Namen des Zugriffstokens angezeigt. Beim Erstellen oder Umbenennen eines Repository-Zugriffstokens wurden in der Benutzeroberfläche keine Fehler wie ein bereits verwendeter Name oder ein reservierter Name angezeigt, sodass Benutzende ohne Feedback blieben. Diese Validierungsmeldungen werden jetzt korrekt angezeigt. (CMGR-81582)


<!-- There are no significant bug fixes in the December 2027 Cloud Manager release. -->

<!-- ## Known issues {#known-issues} -->


