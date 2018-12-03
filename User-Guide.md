This user guide describes the most important features for frontend users of of our job portal.
As the job portal UI is in german, this guide is in german as well.

## Übersicht
Das Jobportal ist einfach aufgebaut und jede angezeigte Seite besteht aus drei Teilen: Titelleiste, Menü und Inhalt.

![screenshot0a](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/overview_public.png)

### Menüpunkte
Je nach Art des Benutzers stehen folgende Menüpunkte zur Verfügung:
* Jobs finden
* _Jobs verwalten_
* **Benutzerverwaltung**
* _Kontoeinstellungen_

_kursiv -> nur registrierte Benutzer_ ; **fett -> nur Administratoren und Moderatoren**

Neben den Menüpunkten `Jobs verwalten` und `Benutzerverwaltung` erscheinen unter Umständen kleine Zahlen in einer blauen Umrandung. Diese geben an, wie viele Inserate ein Unternehmen hat bzw. wie viele Inserate eine Administrator oder Moderator noch akzeptieren kann und wie viele Benutzer ein Administrator oder Moderator noch akzeptieren kann.

![screenshot0b](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/fullMenu.png)

## Suchen, Filtern und Anzeigen von Jobs
Jeder Benutzer, ob registriert und eingeloggt oder nicht, kann über den Menüpunkt `Jobs finden` die publizierten Stelleninserate anzeigen, durchsuchen und filtern.

![screenshot1](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/jobsView.png)

### Suchen und filtern
Mit dem Feld `Suche` am oberen Rand der Seite, kann eine Schnellsuche durchgeführt werden, welche die Titel der Stelleninserate und die Namen der Unternehmungen durchsucht und die passende Resultate sofort anzeigt.

Eine detailliertere Suchmaske kann mit dem Button `Erweiterte Suche` geöffnet werden. Dort kann nach Jobtitel, Unternehmen, Abteilung, Pensum und Stellenantrittsdatum gefiltert werden.

![screenshot2](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/advancedSearch.png)

Beide Arten von Suche können über den Button `Suche zurücksetzen` am oberen Rand zurückgesetzt werden, damit wieder alle Stelleninserate angezeigt werden.

### Sortierung und Navigation
Die Sortierung der Stelleninserate kann am oberen Rand eingestellt werden. In der rechten unteren Ecke kann eingestellt werden, wie viele Jobs pro Seite angezeigt werden sollen und auch die Navigation zwischen den Seiten kann dort erfolgen.

### Detaillierte Informationen zu einem Stelleninserat anzeigen
Wenn man sich für ein Stelleninserat interessiert, kann man durch Klick auf den Button `Details` weiterführende Informationen zu diesem Job anzeigen. Es öffnet sich dann ein Popup-Fenster mit allen hinterlegten Informationen.

![screenshot3](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/jobViewDetails.png)

## Registrierung (Unternehmen)
Unternehmen können sich für ein neues Benutzerkonto registrieren. Dazu muss auf der Hauptseite auf den Button `Login` und danach auf den Button `Registrierung für Unternehmen` geklickt werden. Es öffnet sich dann das Registrierungsformular.

Dort müssen der Name des Unternehmens, ein Logo, eine Email Adresse, ein Benutzername und ein Kennwort angegeben werden.
Der Name des Unternehmens wird in den Stelleninseraten angezeigt, die Email Adresse kann dort auch noch abgeändert werden.
Das Logo kann entweder vom eigenen Gerät hochgeladen werden oder aus einer Websuche ausgewählt werden. Für Unternehmen ohne verfügbares Logo steht zudem die Generierung eines einfachen Logos zur Verfügung.
Sämtliche Angaben sind verbindlich.

Die Registrierung kann mit dem Button `Registrieren` abgeschlossen werden. Danach muss sie zuerst durch einen Moderator oder Administrator geprüft werden, bis das Benutzerkonto freigeschalten wird.

![screenshot4](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/registration.png)

## Login (Unternehmen, Moderatoren und Administratoren)
Registierte Benutzer können sich über den `Login` Button auf der Hauptseite oben rechts einloggen. Es öffnet sich dann das Loginformular, wo Benutzername und Passwort eingegeben werden müssen. Ein vergessenes Passwort kann nicht selbstständig zurückgesetzt werden. Dies muss ein Administrator vornehmen.

Wenn der Benutzer eingeloggt ist, wird im Menü zuoberst eine Willkommensnachricht als Bestätigung angezeigt. Der Login Button verwandelt sich in einen `Logout` Button, worüber man sich wieder abmelden kann.

![screenshot5](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/login.png)

## Stelleninserate erstellen, bearbeiten, akzeptieren und löschen
### Neues Stelleninserat erstellen (Unternehmen)
Über den Menüpunkt `Jobs verwalten` kann ein Unternehmen ein neues Stelleninserat erstellen. Dazu muss im vorgesehen Feld der Titel des Stelleninserates eingegeben und auf den Button `Job erstellen` geklickt werden.

![screenshot6](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/jobsEdit_empty.png)

### Stelleninserate bearbeiten, zurücksetzen und löschen (Unternehmen, Moderatoren, Administratoren)
Unter dem Menüpunkt `Jobs verwalten` wird eine Übersicht über alle Jobs angezeigt, welche der eingeloggte Benutzer bearbeiten kann. Inserate mit ungeprüften Änderungen sind ebenso markiert wie Inserate, welche noch gar nicht geprüft und freigeschaltet sind.

![screenshot7](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/jobsEdit.png)

Durch Klicken auf einen bestimmten Job öffnet sich die Detailansicht, wo die hinterlegten Daten bearbeitet werden können.

Die meisten Eigenschaften sind selbsterklärend. Die Kurbeschreibung ist auf 250 Zeichen limitiert, die Detailbeschreibung ist in der Länge unbeschränkt und kann mit markdown-Syntax (auch mit dem eingebauten Editor) formatiert werden. Daten und Zeitpunkte können über das Popup-Fenster eingegeben werden, welches erscheint, wenn man auf ein entsprechendes Feld klickt. Als Email Adresse ist standardmässig die registrierte Adresse hinterlegt, sie kann aber auch für jeden Job abgeändert werden.

Durch Klicken auf den Button `Vorschau` erscheint ein Vorschaufenster, wo ersichtlich ist, wie das Inserat angezeigt würde. Durch Klicken auf den Button `Löschen` kann ein Inserat unwiderruflich gelöscht werden. Falls es ungeprüfte Änderungen gibt, erscheint zudem neben dem `Vorschau` Button ein (Pfeil zurück) Button. Damit können ungeprüfte Änderungen gelöscht und das Inserat auf den letzten akzeptierten Zustand zurückgesetzt werden.

![screenshot8](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/jobEdit.png)

### Stelleninserate freischalten und Änderungen akzeptieren (Moderatoren und Administratoren)
Wenn ein neues Inserat noch ungeprüft ist, erscheint neben dem `Vorschau` Button ein blauer `Job akzeptieren` Button. Damit kann das Inserat akzeptiert und freigeschalten werden.

![screenshot9](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/action_acceptJob.png)

Wenn ein Inserat ungeprüfte Änderungen enthält, erscheint neben dem `Job löschen` Button ein `✔️`  Button. Damit können die ungeprüften Änderungen akzeptiert und der neueste Stand des Inserates freigeschalten werden.

![screenshot10](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/action_approveChanges.png)

## Benutzerverwaltung
### Benutzerübersicht (Administratoren und Moderatoren)
In diesem oberen Teil der Benutzerverwaltung sind alle aktuell registrierten Benutzer sichtbar. Die Liste kann oben rechts sortiert werden. Neue Benutzer, welche noch nicht akzeptiert sind, haben ein grünes Symbol, Benutzer mit ungeprüften Änderungen in den Unternehmensdaten haben ein rotes Symbol. Gesperrte Benutzer erkennt man am durchgestrichenen Benutzernamen. Durch Klicken auf einen bestimmten Benutzernamen wird die Detailansicht zu diesem Benutzer geöffnet.

![screenshot11](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/usersEdit.png)

In der Detailansicht eines Benutzers ist der Benutzername, der Typ, verschiedene Buttons mit Aktionen, ein Feld um das Passwort zurückzusetzen und bei Unternehmen die Unternehmensdaten (Unternehmensname, Email und Logo) sichtbar.
Durch Klicken auf die entsprechenden Buttons `Benutzer freischalten`, `Änderungen akzeptieren`, `Benutzer sperren` und `Benutzer löschen` können die jeweiligen Aktionen (evtl. nach Bestätigung im Popup-Fenster) ausgeführt werden.

**Wichtig:** Benutzer können nur gelöscht werden, wenn Sie keine Stelleninserate mehr haben!

![screenshot12](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/userEdit.png)

### Neue Administratoren und Moderatoren erstellen (Administratoren)
In diesem unteren Teil der Benutzerverwaltung können Administratoren neue Administratoren und Moderatoren erstellen. Dazu müssen sie Benutzername und Passwort vergeben und die Eingabe durch Klicken des entsprechenden Buttons `Administrator erstellen` bzw. `Moderator erstellen` bestätigen.

![screenshot13](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/addUsers.png)

## Kontoeinstellungen (Unternehmen, Administratoren, Moderatoren)
### Profil bearbeiten (Unternehmen)
In diesem oberen Teil der Kontoeinstellungen können Unternehmen ihr Profil bearbeiten. Sie können über die jeweiligen Felder ihr Unternehmensname, Logo und ihre Email Adresse ändern und die Eingaben mit `Speichern` bestätigen. Die Änderungen müsssen von einem Moderator oder Administrator akzeptiertet werden. Wenn es noch ungeprüfte Änderungen gibt, so erscheint ein entsprechender Hinweis in roter Schrift.

### Passwort ändern (Unternehmen, Administratoren, Moderatoren)
In diesem oberen Teil der Kontoeinstellungen können Benutzer ihr Passwort ändern. Dazu muss das gewünschte neue Passwort zweimal eingegeben und die Aktion mit Klick auf den Button `Speichern` abgeschlossen werden.
 
![screenshot14](https://github.com/scg-unibe-ch/ese2018-team7/blob/master/docs/screenshots/accountSettings.png)
