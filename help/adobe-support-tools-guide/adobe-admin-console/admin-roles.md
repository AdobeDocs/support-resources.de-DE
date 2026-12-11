---
title: Administratorrollen
description: Mithilfe der Adobe Admin Console können Unternehmen eine flexible Verwaltungshierarchie definieren, die eine differenzierte Verwaltung des Zugriffs und der Verwendung von Adobe-Produkten ermöglicht.
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
exl-id: 6a7b5650-c9bf-475b-b330-1f4dba5d659b
product_v2:
  - id: f7bdf6be-dd3b-4d2d-ac52-0e62ed0d3102
    internal-label: Admin Console
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: a4ba265c36bd4ba6c7c563879834f2c59fdc58a4
workflow-type: tm+mt
source-wordcount: '1654'
ht-degree: 1%
---
# Administratorrollen

Mithilfe der Adobe Admin Console können Unternehmen eine flexible Verwaltungshierarchie definieren, die eine differenzierte Verwaltung des Zugriffs und der Verwendung von Adobe-Produkten ermöglicht. Ein oder mehrere Systemadministratoren, die während des Onboarding-Prozesses für Unternehmen bereitgestellt werden, befinden sich an der Spitze der Hierarchie. Diese Systemadmins können Zuständigkeiten an andere Admins delegieren und gleichzeitig die Gesamtkontrolle behalten.

Administratorrollen bieten den Unternehmen folgende wichtige Vorteile:

* Kontrollierte Dezentralisierung der administrativen Zuständigkeiten
* Schnellansicht der Produktzuweisungen - nach Benutzer und Produkt
* Funktion zum Zuweisen von Kontingenten an Produktadministratoren

## Verwaltungshierarchie

Gilt für: Adobe Enterprise-Kunden.

Die Verwaltungshierarchie kann verwendet werden, um die individuellen Anforderungen Ihres Unternehmens zu erfüllen. Beispielsweise kann ein Unternehmen verschiedene Administratoren ernennen, um Berechtigungen für Adobe Creative Cloud- und Adobe Marketing Cloud-Angebote zu verwalten. Alternativ kann ein Unternehmen über verschiedene Administratoren verfügen, um Berechtigungen von Benutzern zu verwalten, die zu verschiedenen Geschäftseinheiten gehören.

>[!NOTE]
>
>Die Administrationshierarchie gilt nicht für Teams und Kunden. Teams-Kunden haben eine einzelne **Systemadministrator**-Rolle. Der Vertragseigentümer (_zuvor als **Primärer Administrator**&#x200B;_bezeichnet) ist der Systemadministrator mit Zugriff auf die Vertragsdetails und den Abrechnungsverlauf. Wenn Sie der aktuelle Vertragseigentümer sind, können Sie einen vorhandenen Systemadministrator (_ früher als **sekundärer Administrator**&#x200B;_ bezeichnet) als Vertragseigentümer benennen.

![Administratorbild](../assets/storage_admin.png)

_Administratorrollen-Hierarchie_

| Rolle | Beschreibung |
|--- |--- |
| **Systemadministrator** | Hauptbenutzer für das Unternehmen; darf alle Verwaltungsaufgaben in der Admin Console ausführen.<br>Außerdem berechtigt zum Delegieren der folgenden Verwaltungsfunktionen an andere Benutzer: Produktadministrator, Produktprofiladministrator, Benutzergruppenadministrator, Bereitstellungs-Administrator und Support-Administrator. |
| **Produktadministrator** | Verwaltet die Produkte, die diesem Administrator zugewiesen sind, sowie alle zugehörigen Verwaltungsfunktionen, darunter:<ul><li>Produktprofile erstellen</li><li>Hinzufügen von Benutzern und Benutzergruppen zur Organisation, aber nicht Entfernen dieser Benutzer und Gruppen</li><li>Hinzufügen oder Entfernen von Benutzenden und Benutzergruppen aus Produktprofilen</li><li>Hinzufügen oder Entfernen von Produktprofil-Administrierenden aus Produktprofilen</li><li>Hinzufügen oder Entfernen anderer Produktadministratoren aus dem Produkt</li><li>Hinzufügen oder Entfernen von Gruppenadministratoren aus Gruppen</li></ul> |
| **Produktprofil-Admin** | Verwaltet die Produktprofilbeschreibungen, die diesem Administrator zugewiesen sind, sowie alle zugehörigen Verwaltungsfunktionen, einschließlich:<ul><li>Hinzufügen von Benutzern und Benutzergruppen zur Organisation, aber nicht Entfernen dieser Benutzer und Gruppen</li><li>Hinzufügen oder Entfernen von Benutzenden und Benutzergruppen aus Produktprofilen</li><li>Zuweisen oder Widerrufen von Produktberechtigungen zu Benutzern und Benutzergruppen aus Produktprofilen</li><li>Verwalten von Produktrollen von Benutzern und Benutzergruppen für Produktprofile |
| **Benutzergruppen-Administrator** | Verwaltet die Benutzergruppenbeschreibungen, die diesem Administrator zugewiesen sind, sowie alle zugehörigen Verwaltungsfunktionen, darunter:<ul><li>Benutzer zu Gruppen hinzufügen oder daraus entfernen</li><li>Hinzufügen oder Entfernen von Benutzergruppen-Administrierenden aus Gruppen |
| **Bereitstellungs-Admin** | Erstellt, verwaltet und stellt Softwarepakete und Aktualisierungen für Endbenutzer bereit. |
| **Support-Administrator** | Nicht-administrative Rolle, die Zugriff auf Support-bezogene Informationen hat, z. B. vom Kunden gemeldete Problemberichte. |
| **Speicheradministrator** | Verwaltet die Speicherverwaltung der Organisation. Der Administrator kann den Speicherverbrauch von aktiven und inaktiven Benutzern anzeigen und Inhalte an andere Empfänger übertragen. |

Eine detaillierte Liste der Berechtigungen für jede Administratorrolle finden Sie unter [Berechtigungen](#enterprise-admins-permissions-matrix).

## Enterprise-Administratorrolle hinzufügen {#add-enterprise-role}

Gilt für: Adobe Enterprise-Kunden.

Als Administrator können Sie anderen Benutzern eine Administratorrolle zuweisen und ihnen die gleichen Berechtigungen gewähren, die Sie haben, oder Berechtigungen für eine Rolle unter Ihrer Administratorrolle in der Hierarchie, wie oben [beschrieben](#administrative-hierarchy). Beispielsweise können Sie als Produktadministrator einem Benutzer Produktadministratorberechtigungen oder Produktprofil-Administratorberechtigungen erteilen, jedoch keine Bereitstellungs-Administratorberechtigungen. Die Berechtigungen für die Admin Console finden Sie in der [Berechtigungsmatrix](#enterprise-admins-permissions-matrix).

So fügen Sie einen Administrator hinzu oder laden ihn ein:

1. Wählen Sie in der **[Adobe Admin Console](https://adminconsole.adobe.com/)** **[!UICONTROL Benutzer]** > **[!UICONTROL Administratoren]**.

   Alternativ können Sie zum entsprechenden Produkt, Produktprofil oder zur entsprechenden Benutzergruppe navigieren und zur Registerkarte **[!UICONTROL Administratoren]** gehen.

1. Klicken Sie auf **[!UICONTROL Admin hinzufügen]**.
1. Geben Sie einen Namen oder eine E-Mail-Adresse ein. Sie können nach vorhandenen Benutzern suchen oder einen neuen Benutzer hinzufügen, indem Sie eine gültige E-Mail-Adresse angeben und die Informationen auf dem Bildschirm ausfüllen.
1. Klicken Sie auf **[!UICONTROL Weiter]**. Eine Liste mit Administratorrollen wird angezeigt.

   >[!NOTE]
   >
   >* Die Optionen auf diesem Bildschirm hängen von Ihrem Konto und Ihrer Administratorrolle ab. Sie können entweder dieselben Berechtigungen wie Sie selbst gewähren oder Berechtigungen für eine Rolle in der Hierarchie gewähren, die Ihnen untergeordnet ist.
   >* Als System-Admin eines Teams können Sie nur eine einzige Admin-Rolle zuweisen: Systemadmin.

1. Select - eine oder mehrere Administratorrollen.
1. Wählen Sie für Administratortypen wie „Produktadministrator“, „Produktprofiladministrator“ und „Benutzergruppenadministrator“ die jeweiligen Produkte, Profile und Gruppen aus.

   >[!NOTE]
   >
   >Für einen Produktprofil-Administrator können Sie Profile für mehr als ein Produkt einbeziehen.

   ![Administrator hinzufügen](../assets/add-admin.png)

1. Überprüfen Sie die dem Benutzer zugewiesenen Administratorrollen und klicken Sie auf **[!UICONTROL Speichern]**.

Der Benutzer erhält eine E-Mail-Einladung zu den neuen Administratorberechtigungen von `message@adobe.com`.

Benutzer müssen in der E-Mail auf **[!UICONTROL Erste Schritte]** klicken, um der Organisation beizutreten. Wenn neue Admins den Link **[!UICONTROL Erste Schritte]** in der E-Mail-Einladung nicht verwenden, können sie sich nicht bei Admin Console anmelden.

Im Rahmen des Anmeldevorgangs werden Benutzende möglicherweise aufgefordert, ein Adobe-Profil einzurichten, wenn sie noch keines haben. Wenn Benutzende mehrere Profile mit ihrer E-Mail-Adresse verknüpft haben, müssen sie „Team beitreten“ auswählen (wenn dazu aufgefordert) und dann das mit der neuen Organisation verknüpfte Profil auswählen.

Bild mit ![Administratorrechten](../assets/admin-get-started-email.png)

## Team-Administrator hinzufügen {#add-admin-teams}

Gilt für: Adobe Teams-Kunden.

Als Administrator können Sie die Systemadministratorrolle anderen Benutzern zuweisen, sodass diese dieselben Berechtigungen erhalten wie Sie.

So fügen Sie einen Systemadministrator hinzu oder laden ihn ein:

1. Wählen Sie in der **[!UICONTROL Adobe Admin Console]** **[!UICONTROL Benutzer]** > **[!UICONTROL Administratoren]**.

   Eine Liste der vorhandenen Administratoren wird angezeigt.

1. Klicken Sie auf **[!UICONTROL Admin hinzufügen]**.

   Der Bildschirm **[!UICONTROL Administrator hinzufügen]** wird angezeigt.

1. Geben Sie einen Namen oder eine E-Mail-Adresse ein. Sie können nach vorhandenen Benutzern suchen oder einen neuen Benutzer hinzufügen, indem Sie eine gültige E-Mail-Adresse angeben und die Informationen auf dem Bildschirm ausfüllen.

   Standardmäßig ist „Systemadministrator“ ausgewählt.

1. Klicken Sie auf **[!UICONTROL Speichern]**.

![Team-Admin-Bild](../assets/teams-admin.png)

Da alle Benutzer in einer Team-Organisation Business-ID-Benutzer sind, erhalten sie eine E-Mail-Einladung zu den neuen Administratorrechten von `message@adobe.com`.
Benutzer müssen in der E-Mail auf **[!UICONTROL Erste Schritte]** klicken, um der Organisation beizutreten.

Im Rahmen des Anmeldevorgangs werden Benutzende möglicherweise aufgefordert, ein Adobe-Profil einzurichten, wenn sie noch keines haben. Wenn Benutzende mehrere Profile mit ihrer E-Mail-Adresse verknüpft haben, müssen sie „Team beitreten“ auswählen (wenn dazu aufgefordert) und dann das mit der neuen Organisation verknüpfte Profil auswählen.

Bild mit ![Administratorrechten](../assets/admin-get-started-email.png)

## Administratorrolle des Unternehmens bearbeiten

Gilt für: Adobe Enterprise-Kunden.

Als Administrator können Sie die Administratorrolle für einen anderen Administrator bearbeiten, der sich in der Verwaltungshierarchie unter Ihnen befindet. Sie können beispielsweise Adminrechte anderer Admins entfernen.

So bearbeiten Sie Administratorrollen:

1. Wählen Sie in der **[!UICONTROL Adobe Admin Console]** **[!UICONTROL Benutzer]** > **[!UICONTROL Administratoren]**. Die Liste der vorhandenen Administratoren wird angezeigt.

   Alternativ können Sie zum entsprechenden Produkt, Produktprofil oder zur entsprechenden Benutzergruppe navigieren und zur Registerkarte **[!UICONTROL Administratoren]** gehen.

1. Klicken Sie auf den Namen des Admins, der bearbeitet werden soll.
1. Klicken Sie im **[!UICONTROL Benutzerdetails]** für den Abschnitt **Administratorrechte** auf ![Symbol](../assets/one-console-ellipses.png) und wählen Sie **[!UICONTROL Administratorrechte bearbeiten]**.

   ![Administratorrechte bearbeiten](../assets/admin-rights-section.png)

1. Bearbeiten Sie die Administratorrechte und speichern Sie die Änderungen.

## Administratorrolle der Teams bearbeiten

Gilt für: Adobe Teams-Kunden.

Als Team-Systemadministrator können Sie die Systemadministratorprivilegien anderer Administratoren entfernen.

So widerrufen Sie Systemadministratorberechtigungen:

1. Wählen Sie in der **[!UICONTROL Adobe Admin Console]** **[!UICONTROL Benutzer]** > **[!UICONTROL Administratoren]**.

   Die Liste der vorhandenen Administratoren wird angezeigt.

1. Klicken Sie im **[!UICONTROL Benutzerdetails]** auf ![Symbol](../assets/one-console-ellipses.png) rechts neben dem Abschnitt **[!UICONTROL Administratorrechte]** und wählen Sie **[!UICONTROL Administratorrechte bearbeiten]**.

   ![Administratorrechte bearbeiten](../assets/admin-rights-section.png)

1. Bearbeiten Sie die Administratorrechte und speichern Sie die Änderungen.

## Entfernen eines Administrators

Gilt für: Adobe Teams Enterprise-Kunden.

Um die Administratorberechtigungen zu entziehen, wählen Sie einen Benutzer aus und klicken Sie dann auf **[!UICONTROL Administrator entfernen]**.

![Administratorbild entfernen](../assets/remove-admin.png)

>[!NOTE]
>
>Wenn Sie einen Administrator bzw. eine Administratorin entfernen, wird der/die Benutzende nicht aus der Admin Console gelöscht, sondern nur die mit der Administratorrolle verbundenen Berechtigungen.

## Matrix mit Enterprise-Administratorberechtigungen

Gilt für: Adobe Enterprise-Kunden.

In der folgenden Tabelle sind alle Berechtigungen für die verschiedenen Arten von Administratoren aufgeführt, die nach den folgenden Funktionsbereichen kategorisiert sind:

### Identitätsverwaltung

| Berechtigung | Systemadministrator | Support-Admin |
|--- |--- |--- |
| Domain hinzufügen (Domain anfordern/beanspruchen) | ✔ | |
| Anzeigen von Domain- und Domain-Listen | ✔ | |
| Verwalten von Domain-Verschlüsselungsschlüsseln | ✔ | |
| Standardkennwortrichtlinie für Organisationen verwalten | ✔ | |
| Standardkennwortrichtlinie für Organisationen anzeigen | ✔ | |

### Benutzerverwaltung

| Berechtigung | Systemadministrator | Support-Admin |
|--- |--- |--- |
| Benutzer zu Organisation hinzufügen | ✔ | |
| Benutzer aus Organisation entfernen | ✔ | |
| Anzeigen von Benutzerdetails und Auflistung | ✔ | |
| Benutzerprofil bearbeiten | ✔ | |
| Produktprofil zu Benutzer oder Gruppe hinzufügen | ✔ | |
| Produktprofil zu Benutzer oder Gruppe entfernen | ✔ | |
| Hinzufügen eines Produktprofils zu mehreren Benutzern | ✔ | |
| Anzeigen von Produktprofilen für einen Benutzer | ✔ | |
| Anzeigen der Produktbenutzerliste | ✔ | |
| Massen-Hinzufügen von Benutzern zur Organisation | ✔ | |

### Administratorverwaltung

| Berechtigung | Systemadministrator | Support-Admin |
|--- |--- |--- |
| Organisations-Admin einem Benutzer erteilen | ✔ | |
| Org-Admin einem Benutzer entziehen | ✔ | |
| Gewähren des Produktlizenz-Admins für einen Benutzer | ✔ | |
| Produktlizenzadministrator eines Benutzers widerrufen | ✔ | |
| Bereitstellungs-Admin einem Benutzer gewähren | ✔ | |
| Bereitstellungs-Admin von einem Benutzer widerrufen | ✔ | |
| Gewähren des Benutzergruppenadministrators für einen Benutzer | ✔ | |
| Widerrufen der Benutzergruppenverwaltung für einen Benutzer | ✔ | |
| Gewähren des Produktbesitzer-Admins für einen Benutzer | ✔ | |
| Widerrufen der Admin für Produkteigentümer von einem Benutzer | ✔ | |

### Verwaltung der Produktlizenzkonfiguration

| Berechtigung | Systemadministrator | Support-Admin |
|--- |--- |--- |
| Gewähren von Produktberechtigungen für die Organisation | | |
| Entfernen der Produktberechtigung aus der Organisation | | |
| Gesamtzahl der Lizenzen anzeigen, die der Organisation gehören | ✔ | |
| Verfügbare Produkte und Produktfamilien anzeigen | ✔ | |
| Produktlizenzbeschreibungen/-daten bearbeiten | ✔ | |
| Bereitstellen der Produktlizenz für einen Benutzer | ✔ | |
| Bereitstellung der Produktlizenz für einen Benutzer aufheben | ✔ | |
| Neue Produktlizenzkonfiguration hinzufügen | ✔ | |
| Konfiguration des Produktlizenzdienstes bearbeiten | ✔ | |
| Konfiguration des Produktlizenzdienstes löschen | ✔ | |
| Produktzugriff von einem Benutzer entfernen (aus allen Konfigurationen entfernen) | ✔ | |

### Speicherverwaltung

| Berechtigung | Systemadministrator | Support-Admin |
|--- |--- |--- |
| Anzeigen aktiver und inaktiver Benutzerordner | ✔ | |
| Löschen inaktiver Benutzerordner und Übertragen von Inhalten | ✔ | |

### Bereitstellung

| Berechtigung | Systemadministrator | Support-Admin |
|--- |--- |--- |
| Registerkarte Pakete anzeigen/verwenden | ✔ | |

### Support

| Berechtigung | Systemadministrator | Support-Admin |
|--- |--- |--- |
| Registerkarte „Support anzeigen“ | ✔ | |
| Support-Fälle verwalten | ✔ | ✔ |

### Benutzergruppenverwaltung

| Berechtigung | Systemadministrator | Support-Admin |
|--- |--- |--- |
| Benutzergruppe erstellen | ✔ | |
| Benutzergruppe entfernen | ✔ | |
| Benutzer zu Benutzergruppe hinzufügen | ✔ | |
| Benutzer aus Benutzergruppe entfernen | ✔ | |
| Benutzergruppe zur Produktlizenz zuweisen | ✔ | |
| Benutzergruppe aus Produktlizenz entfernen | ✔ | |
| Mitglied der Benutzergruppe anzeigen | ✔ | ✔ |
| Liste der Benutzergruppen anzeigen | ✔ | ✔ |
